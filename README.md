# OpenSSL 3.5.10 for Tru64 UNIX V5.1B / Alpha

Native build, runtime validation, and redistribution package of **OpenSSL 3.5.10** for **Tru64 UNIX V5.1B on Alpha**.

This port was built and validated natively on a physical Alpha600-class system using **GCC 4.8.5** and the upstream `tru64-alpha-gcc` configuration 
target.

The repository preserves the compatibility changes, raw build and test logs, runtime dependency records, checksums, reproduction notes, and a 
detailed public technical report.

## Status

- Native OpenSSL 3.5.10 build: **successful**
- Installed runtime under `/usr/local/ssl35`: **verified**
- Default Provider: **active**
- Legacy Provider: **active**
- RAND, SHA-2, AES, RSA, ECDSA and X.509: **verified**
- TLS 1.3 connection to GitHub: **verified**
- Full upstream regression suite: **349 recipe files / 4,018 tests**
- Failing recipes: **4, all investigated and classified**
- Runtime archive: **created and integrity-tested**

## Validated environment

- Physical Alpha600 / Alpha EV56-class hardware
- Tru64 UNIX V5.1B
- GCC 4.8.5
- Perl 5.20.3
- `/usr/ccs/bin/ar`
- `/usr/ccs/bin/ranlib`
- OpenSSL configuration target: `tru64-alpha-gcc`

## Installed version

```text
OpenSSL 3.5.10 1 Dec 2026 (Library: OpenSSL 3.5.10 1 Dec 2026)
built on: Thu Dec 3 09:05:26 2026 UTC
platform: tru64-alpha-gcc
options: bn(64,64)
OPENSSLDIR: /usr/local/ssl35/ssl
ENGINESDIR: /usr/local/ssl35/lib/engines-3
MODULESDIR: /usr/local/ssl35/lib/ossl-modules
```

## Build configuration

```sh
perl ./Configure tru64-alpha-gcc no-shared \
  --with-rand-seed=devrandom \
  --prefix=/usr/local/ssl35 \
  AR=/usr/ccs/bin/ar \
  RANLIB=/usr/ccs/bin/ranlib

make -j1
make install
```

The installed OpenSSL 3.5.10 prefix is independent of the existing OpenSSL installations on the validation system.

```text
/usr/local/bin/openssl        OpenSSL 1.1.1
/usr/local/ssl/bin/openssl    OpenSSL 1.1.1
/usr/local/ssl3/bin/openssl   OpenSSL 3.1.8
/usr/local/ssl35/bin/openssl  OpenSSL 3.5.10
```

## Tru64 compatibility changes

Three source-level compatibility changes were required.

### 1. ML-KEM integer-width preprocessor check

The physical Alpha system has 32-bit `unsigned int` and 32-bit `uint32_t`, but the OpenSSL internal fallback definition of `UINT32_MAX` contains a C 
type cast which does not behave as intended when evaluated by the preprocessor in the ML-KEM `#if` expression on this environment.

The Tru64 build therefore excludes that false preprocessor check while preserving it for other platforms.

See the corresponding patch in `patches/`.

### 2. `strtoimax()` / `strtoumax()`

Tru64 libc does not provide `strtoimax()` or `strtoumax()`.

The four affected calls in `test/params_conversion_test.c` use `strtol()` and `strtoul()` instead. Alpha/Tru64 uses 64-bit `long` and `unsigned 
long`, which provides the required width for these test conversions.

### 3. `complex.h`

Tru64 does not provide the modern C `complex.h` expected by `test/rsa_complex.c`.

That source is a compile-time header compatibility test, not an RSA cryptographic operation test. The unsupported path is excluded for `__osf__`.

## Tru64 linker note for the Legacy Provider

The generated Legacy Provider link command used `-L. -lcrypto`. On Tru64, the linker selected the system `/usr/lib/libcrypto.a`, causing 
multiply-defined OpenSSL symbols.

Explicitly linking the newly built `./libcrypto.a` succeeded, and the resulting `legacy.so` was subsequently loaded successfully by OpenSSL 3.5.10.

This behavior and the exact command are documented in the detailed report and logs.

## Functional validation

The following operations were validated on the physical Alpha system:

- OpenSSL CLI startup and `version -a`
- Default Provider loading
- Legacy Provider loading
- random-byte generation
- SHA-256 and SHA-512 digests
- AES-256-CBC encryption/decryption with PBKDF2
- RSA-2048 key generation, signing and verification
- ECDSA P-256 key generation, signing and verification
- X.509 self-signed certificate generation and verification
- live TLS 1.3 connection
- `openssl speed` measurements

## TLS 1.3 validation

A live connection to GitHub completed with:

```text
Protocol: TLSv1.3
Cipher: TLS_AES_128_GCM_SHA256
Peer Temp Key: X25519, 253 bits
Peer signature type: ecdsa_secp256r1_sha256
TLS client rc: 0
```

The TLS handshake succeeded.

Public CA verification was not part of this result because a current CA trust bundle had not yet been installed under the `/usr/local/ssl35` prefix. 
The observed verify code 20 (`unable to get local issuer certificate`) is therefore recorded separately from handshake success.

## Upstream regression-test results

The complete OpenSSL 3.5.10 upstream test suite reached its final summary on the physical system.

```text
Files=349
Tests=4018
Wallclock=11324 seconds
Result: FAIL
```

Total wallclock time was approximately **3 hours 8 minutes 44 seconds**.

Four recipes reported failures. All four were investigated.

### `03-test_params_api.t`

The failure is in `test_param_time_t` and involves upper or unused bytes during parameter conversion. The observed behavior is consistent with 
Tru64-specific integer/time representation, sign-extension, zero-extension, or initialization differences.

A related difference was already observed during the OpenSSL 3.1.8 Tru64 validation.

This is not classified as a cryptographic primitive failure.

### `04-test_params_conversion.t`

The failing input reaches:

```text
Line 336: extra characters at end 'inf' for double
```

This matches a Tru64 libc floating-point string-conversion difference previously observed with OpenSSL 3.1.8.

### `20-test_speed.t`

OpenSSL `speed -testmode` intentionally runs only one operation per benchmark loop.

On this Tru64 system, `app_tminterval()` uses `times()` / `tms_utime`. The measured clock rate is:

```text
sysconf(_SC_CLK_TCK) = 60
```

This gives a process CPU-time resolution of approximately **16.67 ms per tick**.

A direct reproduction gives:

```text
Doing md5 ops for 1s on 16 size blocks: 1 md5 ops in 0.00s
Floating point exception (core dumped)
direct rc=136
```

The single operation completes within one timer tick, producing a zero measured interval and a subsequent rate-calculation failure.

Normal `openssl speed` runs complete successfully and produce SHA, AES, RSA and ECDSA measurements. This is therefore classified as a Tru64 
timer-resolution / test-mode interaction rather than a failure of the cryptographic implementation.

### `04-test_bio_dgram.t`

Direct execution produced:

```text
AF_INET,  local=0  PASS
AF_INET6, local=0  SKIP
AF_INET,  local=1  FAIL
AF_INET6, local=1  SKIP
```

The separate `test_bio_dgram_pair` subtest passed all three iterations.

Tru64 headers define:

```text
IP_RECVDSTADDR
IPV6_PKTINFO
IPV6_RECVPKTINFO
```

but do not define:

```text
IP_PKTINFO
IP_SENDSRCADDR
```

OpenSSL's local-address capability detection enables `SUPPORT_LOCAL_ADDR` because receive-side destination-address support is present. However, the 
IPv4 transmit path requires `IP_PKTINFO` or `IP_SENDSRCADDR` to encode an explicit local/source address, and Tru64 provides neither.

The normal IPv4 Datagram BIO path works. The failure is limited to the explicit IPv4 local/source-address path and is classified as a platform 
capability-detection mismatch rather than a general Datagram BIO failure.

## Performance samples

Representative OpenSSL 3.5.10 measurements on the validation system:

```text
SHA-256, 16 KiB       14.276 MB/s
AES-128-CBC, 16 KiB   15.712 MB/s
AES-256-CBC, 16 KiB   12.249 MB/s
RSA-2048              20.2 sign/s, 744.6 verify/s
ECDSA P-256           75.4 sign/s, 89.4 verify/s
```

These values are validation data for this hardware and build. They are not performance guarantees for every Alpha system.

Earlier OpenSSL 3.1.8 measurements used a compiler/build situation that included EV67-targeted GCC execution on EV56 hardware. Direct percentage 
comparisons with the OpenSSL 3.5.10 measurements should therefore be treated as reference-only until both releases are rebuilt under identical 
EV56-targeted compiler conditions.

## Runtime dependencies

The installed OpenSSL CLI depends only on Tru64 system libraries:

```text
librt.so
libpthread.so
libmach.so
libexc.so
libc.so
```

The build uses `no-shared`, so the CLI does not require shared `libcrypto.so` or `libssl.so` libraries.

The Legacy Provider additionally requires:

```text
libgcc_s.so.1
```

The GCC 4.8.5 runtime library is bundled in:

```text
/usr/local/ssl35/lib/tru64-runtime/libgcc_s.so.1
```

The bundled `libgcc_s.so.1` itself depends only on Tru64 `libc.so`.

Legacy Provider loading was verified with:

```sh
LD_LIBRARY_PATH=/usr/local/ssl35/lib/tru64-runtime:/usr/shlib \
/usr/local/ssl35/bin/openssl list -providers \
  -provider legacy \
  -provider default
```

Both providers reported `status: active` with rc=0.

## Runtime archive

The complete installed prefix is packaged as:

```text
openssl-3.5.10-tru64-alpha-runtime.tar.gz
```

Archive size:

```text
16,993,722 bytes
```

SHA-256:

```text
66097ab97546a9db502dc9271bc063f4f3eb8a0cc7abf58d4ecd863880668a90
```

Archive integrity was verified with `gzip -t` and returned rc=0.

The SHA-256 digest was calculated independently using both `sha256sum` and the newly installed OpenSSL 3.5.10 command, and the results matched.

The runtime archive is intended to be distributed as a **GitHub Release asset**, while this repository preserves the readable documentation, patches, 
logs, and checksum.

## Installation

Review the archive before installation.

Install under `/usr/local`:

```sh
cd /usr/local
gzip -dc /path/to/openssl-3.5.10-tru64-alpha-runtime.tar.gz | tar xf -
```

For Legacy Provider support:

```sh
LD_LIBRARY_PATH=/usr/local/ssl35/lib/tru64-runtime:/usr/shlib:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH
```

Verify the installation:

```sh
/usr/local/ssl35/bin/openssl version -a
/usr/local/ssl35/bin/openssl list -providers
/usr/local/ssl35/bin/openssl list -providers \
  -provider legacy \
  -provider default
```

## Repository contents

```text
patches/     Tru64 compatibility patches
logs/        raw build, test, TLS and focused reproduction logs
notes/       build environment, runtime and failure-analysis notes
reports/     detailed public technical report
checksums/   release checksums
```

For the detailed validation record, see:

```text
reports/OpenSSL_3.5.10_Tru64_Alpha600_Public_Report.txt
```

## Known limitations

- A public CA trust bundle is not bundled.
- IPv6 was not configured on the validation host; IPv6 Datagram BIO cases were skipped.
- Two parameter-conversion recipes exhibit Tru64-specific representation/libc differences.
- `speed -testmode` can trigger a floating-point exception because the Tru64 process CPU timer has 60 Hz resolution while test mode performs only one 
operation.
- Explicit IPv4 local/source-address Datagram BIO handling is not available through the APIs OpenSSL expects on Tru64.
- The runtime archive has not yet been validated on a second independent Tru64 installation.
- The build has not been validated on every Alpha CPU model or every Tru64 patch level.

## Purpose

This port is part of an effort to preserve and modernize the native development environment available to Tru64 UNIX users on Alpha.

OpenSSL 3.5.10 provides a modern OpenSSL 3.5 LTS cryptographic base for additional Tru64/Alpha software ports while older OpenSSL installations can 
remain available in separate prefixes for compatibility.

Please preserve the checksums, compatibility patches, raw logs, and validation records alongside redistributed binaries whenever possible.

