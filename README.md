# varydn-cipher

The Varydn scanner. It finds hardcoded secrets, weak cryptography, missing
encryption and quantum-vulnerable algorithms in a codebase. That includes the
leaks generated apps tend to ship: OpenAI and Anthropic keys, Supabase service
role keys, and server secrets given a `NEXT_PUBLIC_` or `VITE_` prefix that
compiles them into the browser bundle, and passwords and keys left in a
committed `.env` file or a database URL.

It also checks Dockerfiles and Compose files: containers that run as root,
`curl | sh` installs, secrets passed through `ARG` or `ENV`, unpinned base
images, privileged containers and host namespaces. Findings are in the
`container_hardening` category.

Quantum-vulnerable findings name the elliptic curve where the line does:
P-256, P-384, P-521, secp256k1, Ed25519, X25519, Brainpool and the rest, by
their FIPS 186 or RFC 8032 names. The JSON report carries it as `curve`, and
the console lists every curve an organization depends on.

Two profiles go further. `--profile fips` reports cryptography FIPS 140-3 does
not approve, such as ChaCha20, bcrypt and libraries with no validated module.
`--profile cnsa` reports what NSA's CNSA 2.0 retires for national security
systems: AES-128, AES-192 and SHA-256.

It hardens container builds: `harden` pins every base image by digest and
drops root, or writes a distroless multi-stage Dockerfile, and `build` makes a
reproducible image with an SBOM and provenance, refuses one that runs as root,
and signs it with cosign.

Each release also carries Varydn Cipher, the encryption libraries for Ruby and
Node: AES-256-GCM under keys derived per purpose, tenant and version from a
root your KMS holds, with self-describing ciphertext and rotation that does
not break reads.

This repository holds release builds only. Each release has binaries for
macOS, Linux and Windows, the Ruby gem and the npm package, a signed
`SHA256SUMS` file and the licenses of the open source crates the binary
includes.

## Install

Pick the archive for your platform from the
[latest release](https://github.com/h0m1c1de/varydn-cipher-releases/releases/latest):

| Platform | Archive |
|---|---|
| macOS, Apple silicon | `varydn-cipher-<version>-aarch64-apple-darwin.tar.gz` |
| macOS, Intel | `varydn-cipher-<version>-x86_64-apple-darwin.tar.gz` |
| Linux x86-64 (static) | `varydn-cipher-<version>-x86_64-unknown-linux-musl.tar.gz` |
| Linux arm64 (static) | `varydn-cipher-<version>-aarch64-unknown-linux-musl.tar.gz` |
| Windows x86-64 | `varydn-cipher-<version>-x86_64-pc-windows-gnu.zip` |
| Ruby gem | `varydn-cipher-<version>.gem` |
| npm package | `varydn-cipher-<version>.tgz` |

```bash
VERSION=0.7.2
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

On Windows, in PowerShell:

```powershell
$Version = "0.7.2"
$Base = "https://github.com/h0m1c1de/varydn-cipher-releases/releases/download/v$Version"
Invoke-WebRequest "$Base/varydn-cipher-$Version-x86_64-pc-windows-gnu.zip" -OutFile varydn-cipher.zip
(Get-FileHash varydn-cipher.zip -Algorithm SHA256).Hash   # compare with SHA256SUMS
Expand-Archive varydn-cipher.zip -DestinationPath .
.\varydn-cipher-$Version-x86_64-pc-windows-gnu\varydn-cipher.exe --version
```

The Windows build is not Authenticode signed, so SmartScreen may ask before the
first run. The minisign signature below covers it like every other archive.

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
varydn-cipher scan --profile fips --format json --output report.json
varydn-cipher scan --profile cnsa --format json --output report.json
varydn-cipher scan --fail-on high        # non-zero exit for CI
```

`--profile fips` adds the FIPS 140-3 checks and `--profile cnsa` the CNSA 2.0
checks. `--format json` writes the report the Varydn console reads, and
`--format sarif` writes SARIF 2.1.0 for GitHub code scanning.

In GitHub Actions, `--annotations github` marks each finding on its line in
the pull request diff:

```bash
varydn-cipher scan --format json --output report.json --annotations github --fail-on high
```

## Fix

```bash
varydn-cipher fix > fixes.patch    # a unified diff to review and git apply
varydn-cipher fix --write          # or change the files in place
```

Secret literals become environment lookups, RSA keys under 2048 bits become
3072, and TLS minimums below 1.2 become 1.2. Rotate any secret it moves: the
old value is still in the history.

## Harden and build images

```bash
varydn-cipher harden                # a diff: base images pinned by digest, root dropped
varydn-cipher harden --write        # or change the Dockerfile in place
                                    # run it again to move old pins to today's images
varydn-cipher harden --new          # write a distroless multi-stage Dockerfile (Go, Rust, Node, Python)
```

`build` needs docker with buildx, and cosign to sign. It refuses a Dockerfile
that fails the container checks or has an unpinned base, stamps the image with
the commit's time, attaches an SPDX SBOM and provenance, and refuses to sign or
register an image that runs as root:

```bash
varydn-cipher build --tag ghcr.io/acme/payments:$GITHUB_SHA \
  --sign-key env://COSIGN_PRIVATE_KEY --registration image.json --scan-id "$(jq -r .id verdict.json)"
curl -fsS https://app.varydn.com/api/v1/images \
  -H "Authorization: Bearer $VARYDN_TOKEN" -H "Content-Type: application/json" --data-binary @image.json
```

`--check-reproducible` builds again with no cache and fails unless the image is
identical.

## Encrypt with Varydn Cipher

```bash
gem install ./varydn-cipher-0.7.2.gem          # Ruby 3.2 or later
npm install ./varydn-cipher-0.7.2.tgz          # Node 20 or later
```

```ruby
cipher = Varydn::Cipher.new(
  roots: { "primary" => Varydn::Cipher::RootKey.from_aws_kms(ciphertext_blob: ENV.fetch("VARYDN_WRAPPED_ROOT")) },
  service: "billing",
  reporter: Varydn::Cipher::UsageReporter.new(token: ENV.fetch("VARYDN_PROJECT_TOKEN"))
)
stored = cipher.encrypt("customer.email", "ada@example.com", tenant: "acme")
cipher.decrypt_text(stored)
```

Root keys come from AWS KMS or Cloud KMS. The usage reporter sends counts per
key, never values, to the console's Keys page.

## Upload to the console

Create a project token in the console (project, then CI tokens) and post the
JSON report:

```bash
curl -fsS https://app.varydn.com/api/v1/scans \
  -H "Authorization: Bearer $VARYDN_TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @report.json --output verdict.json
jq -e '.policy.passed != false' verdict.json > /dev/null   # fail on the organization's CI policy
```

The console tracks each finding across scans, keeps the algorithm inventory
for post-quantum planning, and links scans as evidence to CNSA 2.0, FIPS
140-3, NIST and CMMC requirements. See [varydn.com](https://varydn.com).

## Terms

The binaries are free to download and run. The source code is not published.
They are provided as is, without warranty of any kind.
