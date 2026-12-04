# OpenSSL 3.5.10 Upstream Test Failure Classification on Tru64

## Test-suite summary

The complete upstream test suite reached its final summary on a physical Alpha600 running Tru64 UNIX V5.1B.

```text
Files=349
Tests=4018
Wallclock=11324 seconds
Result: FAIL
```

Four test recipes reported failures:

```text
03-test_params_api.t
04-test_bio_dgram.t
04-test_params_conversion.t
20-test_speed.t
```

All four failures were investigated.

---

## 1. 03-test_params_api.t

### Classification

Tru64 integer/time representation difference.

### Failure

The failure occurs in:

```text
test_param_time_t
```

The observed mismatches affect upper or otherwise unused bytes during parameter conversion.

The behavior is consistent with platform-specific sign extension, zero extension, object representation, or initialization differences on Tru64.

A related difference was already observed during the OpenSSL 3.1.8 Tru64 validation.

### Assessment

This is not classified as a cryptographic primitive failure.

---

## 2. 04-test_params_conversion.t

### Classification

Tru64 libc floating-point string-conversion difference.

### Failure

The test reaches `native_types.txt` and reports:

```text
Line 336: extra characters at end 'inf' for double
```

The same behavior was previously observed during OpenSSL 3.1.8 validation on Tru64.

### Assessment

The failure is related to Tru64 libc handling of the `inf` string during floating-point conversion.

This is not classified as a cryptographic primitive failure.

---

## 3. 20-test_speed.t

### Classification

OpenSSL `speed -testmode` interaction with the coarse Tru64 process CPU-time timer.

### Reproduction

A direct reproduction gives:

```text
./apps/openssl speed -testmode -seconds 1 -bytes 16 -elapsed

Doing md5 ops for 1s on 16 size blocks:
1 md5 ops in 0.00s
Floating point exception (core dumped)

direct rc=136
```

OpenSSL test mode intentionally limits the benchmark loop to one operation.

On Tru64, `app_tminterval()` uses `times()` / `tms_utime`.

The measured clock rate is:

```text
sysconf(_SC_CLK_TCK) = 60
```

This gives a process CPU-time resolution of approximately:

```text
1 / 60 second = 16.67 ms
```

A single MD5 operation completes within one clock tick. START and STOP can therefore observe the same CPU-time tick, producing a measured interval of 
zero.

The subsequent benchmark rate calculation divides the operation count by the measured interval and causes a floating-point exception on this 
platform.

### Control result

Normal `openssl speed` execution completes successfully and produced valid measurements for:

- SHA-256
- AES-128-CBC
- AES-256-CBC
- RSA-2048
- ECDSA P-256

### Assessment

This is classified as a test-mode/timer-resolution compatibility issue, not as failure of the cryptographic implementation.

---

## 4. 04-test_bio_dgram.t

### Classification

OpenSSL Datagram BIO local-address capability detection does not fully match the capabilities exposed by Tru64 socket APIs.

### Direct reproduction

```text
AF_INET,  local=0  PASS
AF_INET6, local=0  SKIP
AF_INET,  local=1  FAIL
AF_INET6, local=1  SKIP
```

The separate `test_bio_dgram_pair` subtest passes all three iterations.

The failing IPv4 local-address case reports:

```text
dgram_sendmmsg: Destination address required
BIO routines: local address not available
```

### Tru64 socket macros

Tru64 defines:

```text
IP_RECVDSTADDR = 7
IPV6_PKTINFO = 110
IPV6_RECVPKTINFO = 121
```

Tru64 does not define:

```text
IP_PKTINFO
IP_SENDSRCADDR
```

### OpenSSL capability detection

OpenSSL enables `SUPPORT_LOCAL_ADDR` when:

```c
(defined(IP_PKTINFO) || defined(IP_RECVDSTADDR))
    && defined(IPV6_RECVPKTINFO)
    && !defined(_AIX)
```

Tru64 satisfies this check because `IP_RECVDSTADDR` and `IPV6_RECVPKTINFO` are available.

However, the IPv4 `pack_local()` transmit path requires either `IP_PKTINFO` or `IP_SENDSRCADDR` to encode an explicit local/source address.

Tru64 provides neither.

### Assessment

Receive-side destination-address capability is causing OpenSSL to infer a send-side source-address capability that is not available through the 
expected APIs on Tru64.

Normal IPv4 Datagram BIO operation succeeds.

The failure is limited to the explicit IPv4 local/source-address path.

IPv6 was not configured on the validation system, but the reproduced failure occurs in the IPv4 test and therefore is not directly caused by the 
unavailable IPv6 address family.

This is classified as a platform capability-detection mismatch rather than a general Datagram BIO failure.

---

## Overall assessment

The complete OpenSSL 3.5.10 upstream suite executed:

```text
349 recipe files
4018 tests
```

The four failing recipes were individually investigated.

No broad failure of OpenSSL cryptographic primitives was observed.

Independent functional validation successfully covered:

- RAND
- SHA-256 / SHA-512
- AES-256-CBC + PBKDF2
- RSA-2048
- ECDSA P-256
- X.509
- Default Provider
- Legacy Provider
- TLS 1.3 handshake with GitHub

For raw evidence, see the files under `logs/` and the detailed report under `reports/`.

