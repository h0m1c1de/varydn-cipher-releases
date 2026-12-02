# varydn-cipher

The Varydn scanner. It finds hardcoded secrets, weak cryptography, missing
encryption and quantum-vulnerable algorithms in a codebase, and with the CNSA
profile it also reports what NSA's CNSA 2.0 retires for national security
systems: AES-128, AES-192 and SHA-256.

This repository holds release builds only. Each release has static binaries
for macOS and Linux, a `SHA256SUMS` file and the licenses of the open source
crates the binary includes.

## Install

Pick the archive for your platform from the
[latest release](https://github.com/h0m1c1de/varydn-cipher-releases/releases/latest):

| Platform | Archive |
|---|---|
| macOS, Apple silicon | `varydn-cipher-<version>-aarch64-apple-darwin.tar.gz` |
| macOS, Intel | `varydn-cipher-<version>-x86_64-apple-darwin.tar.gz` |
| Linux x86-64 (static) | `varydn-cipher-<version>-x86_64-unknown-linux-musl.tar.gz` |
| Linux arm64 (static) | `varydn-cipher-<version>-aarch64-unknown-linux-musl.tar.gz` |

```bash
VERSION=0.2.0
TARGET=x86_64-unknown-linux-musl
BASE=https://github.com/h0m1c1de/varydn-cipher-releases/releases/download/v$VERSION
curl -fsSLO "$BASE/varydn-cipher-$VERSION-$TARGET.tar.gz"
curl -fsSLO "$BASE/SHA256SUMS"
sha256sum --check --ignore-missing SHA256SUMS
tar -xzf "varydn-cipher-$VERSION-$TARGET.tar.gz"
./varydn-cipher-$VERSION-$TARGET/varydn-cipher --version
```

On macOS use `shasum -a 256 --check --ignore-missing SHA256SUMS`. The macOS
binaries are signed with Varydn's Developer ID (team `3TJBXB572V`) and
notarized by Apple, so Gatekeeper runs them however they were downloaded.
`codesign -dv --verbose=2 varydn-cipher` shows the signature.

## Verify the signature

`SHA256SUMS` is signed with [minisign](https://jedisct1.github.io/minisign/).
A valid signature on it vouches for every archive it lists, so check it before
trusting the checksums:

```bash
curl -fsSLO "$BASE/SHA256SUMS.minisig"
minisign -Vm SHA256SUMS -P RWQoNofNB5FlfrV+CvCty6Tb61u9noo7EKGwBZxlkklLbVTHiVFQDddo
```

The public key is also in [`minisign.pub`](minisign.pub). The trusted comment
names the release, so a valid signature from an older release cannot pass for
a newer one.

## Scan

```bash
varydn-cipher scan --directory .
varydn-cipher scan --profile cnsa --format json --output report.json
varydn-cipher scan --fail-on high        # non-zero exit for CI
```

`--profile cnsa` adds the CNSA 2.0 checks. `--format json` writes the report
the Varydn console reads.

## Upload to the console

Create a project token in the console (project, then CI tokens) and post the
JSON report:

```bash
curl -fsS https://app.varydn.com/api/v1/scans \
  -H "Authorization: Bearer $VARYDN_TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @report.json
```

The console tracks each finding across scans, keeps the algorithm inventory
for post-quantum planning, and links scans as evidence to CNSA 2.0, FIPS
140-3, NIST and CMMC requirements. See [varydn.com](https://varydn.com).

## Terms

The binaries are free to download and run. The source code is not published.
They are provided as is, without warranty of any kind.
