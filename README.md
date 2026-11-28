# mcpb-pack

A GitHub Action that packs a compiled MCP server as an [MCP Bundle](https://github.com/modelcontextprotocol/mcpb)
(`.mcpb`), the one-file install Claude Desktop opens with a click. It runs the
[`mcpb`](https://github.com/Synphonyte/mcpb) command, so no Node or official `mcpb` CLI is needed.

A binary only runs on the OS and CPU it was built for, so the action packs the binary a job just
built for that job's runner, and a matrix of runners gives one bundle per platform:

```yaml
jobs:
  bundle:
    strategy:
      matrix:
        os: [ubuntu-latest, ubuntu-24.04-arm, macos-latest, windows-latest, windows-11-arm]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v6
      - run: cargo build --release --locked
      - uses: Synphonyte/mcpb-pack@v0
        id: mcpb
        with:
          executable: target/release/my-server # `.exe` is added on Windows
          out: dist/
      - uses: actions/upload-artifact@v4
        with:
          name: ${{ steps.mcpb.outputs.name }}
          path: ${{ steps.mcpb.outputs.bundle }}
```

The action packs `manifest.json` for the runner's platform only, checks the bundle and prints what
it holds. [mcpb-template](https://github.com/Synphonyte/mcpb-template) shows the whole thing: a
Rust server built for six targets, then one GitHub release with every bundle.

## Inputs

| Input | Default | |
| --- | --- | --- |
| `manifest` | `manifest.json` | the manifest, or its directory; its paths are relative to it |
| `executable` | the entry point | the built binary, relative to the workspace |
| `platform` | the runner's OS | `darwin`, `linux` or `win32` |
| `arch` | the runner's CPU | `x64`, `arm64` …; set it when cross-compiling, as for `x86_64-apple-darwin` on an arm64 Mac |
| `out` | the bundle's name | a file, or a directory ending in `/`; the bundle is named `<name>-<version>-<platform>-<arch>.mcpb` |
| `args` | | more `mcpb pack` arguments, such as `--tree assets --data data` |
| `mcpb-version` | `latest` | a release of `mcpb` such as `0.5.0`, or `git` for its newest commit |
| `signing-cert` | | the signer's code-signing certificate, as PEM text or a file path; with `signing-key`, signs the bundle |
| `signing-key` | | its RSA private key (PKCS#8, encrypted PKCS#8 or PKCS#1), as PEM text or a file path |
| `signing-chain` | | intermediate certificates to carry in the signature, as PEM text or a file path |
| `signing-passphrase` | | the passphrase of an encrypted `signing-key` |
| `verify-ca` | | a CA the signed bundle's chain has to reach; without it only the signature is checked |

Setting any of the signing inputs without both `signing-cert` and `signing-key` fails the step.

## Outputs

| Output | |
| --- | --- |
| `bundle` | the bundle's path |
| `name` | its file name, which suits an artifact name |
| `signed` | `true` when the action signed the bundle and verified the signature |
| `trust` | `trusted` when the chain reached `verify-ca`, otherwise `unchecked` |

The action downloads the `mcpb` binary of that release, and builds it with cargo where the release
has none for the runner.

## Signing

Give the action a code-signing certificate and its key, and it signs the bundle after packing it
and checks the signature before the job goes on. Store them as secrets, which the action takes as PEM
text:

```yaml
      - uses: Synphonyte/mcpb-pack@v0
        id: mcpb
        with:
          executable: target/release/my-server
          signing-cert: ${{ secrets.MCPB_SIGNING_CERT }}
          signing-key: ${{ secrets.MCPB_SIGNING_KEY }}
          signing-passphrase: ${{ secrets.MCPB_SIGNING_PASSPHRASE }}
          verify-ca: ${{ secrets.MCPB_SIGNING_CA }}
      # A secret that is not set is empty, as it is on a pull request from a
      # fork: a release that must be signed, and by whom, says so.
      - run: |
          test "${{ steps.mcpb.outputs.signed }}" = true
          test "${{ steps.mcpb.outputs.trust }}" = trusted
```

The certificate needs the `codeSigning` extended key usage and an RSA key of at least 2048 bits.
PEM text is written to a temporary directory that is removed when the step ends (owner-only on
Linux and macOS; on a self-hosted runner, a cancelled job can leave it behind), and the
passphrase reaches `mcpb sign` through `MCPB_PASSPHRASE`, never its arguments. Signing needs
`mcpb` 0.5.0 or newer, which `latest` is. Without `verify-ca` the action checks the signature with
`mcpb verify --no-trust`, so a certificate from a private CA does not fail the job, and says
`trust: unchecked`; with it, the chain has to reach that CA, or the step fails. An empty
`verify-ca`, as a missing secret gives, is the same as none, which is what the `trust` output is
for. Leading indentation in a PEM secret is ignored.

## Releasing

Tag and push; `.github/workflows/release.yml` moves `v0` to the tag and creates a GitHub release:

```sh
git tag -a v0.1.0 -m v0.1.0
git push origin v0.1.0
```

To list a release on the GitHub Marketplace, edit it on GitHub and tick **Publish this Action to
the GitHub Marketplace**. The first time, that asks you to accept the Marketplace developer
agreement, needs two-factor authentication, and checks the action's `name` is not taken.

## License

MIT — see [LICENSE](LICENSE).
