# totp

[![BloodPkg](https://bloodpkg.org/badge/sv1ffff/totp.svg)](https://bloodpkg.org/pkg/sv1ffff/totp/)

Time-based one-time passwords: the six digits an authenticator app shows.

```
287082
07081804
otpauth://totp/Blood:sara@example.com?secret=GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ&issuer=Blood&algorithm=SHA1&digits=6&period=30
```

The first line is the code for the RFC 6238 test secret at the RFC's own
moment, and it is what every other implementation produces for that secret and
that second.

## Install

```sh
blood pkg add totp
```

## Use it

This program prints a code and the uri an authenticator scans. It runs as
written, in a package whose `entry` is `totp.main`.

```blood
namespace totp

pub fn main() -> u8 needs { std.sys.Stdio } fails { std.sys.IoError } {
    let secret = "GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ"
    let out = std.io.StdoutWriter.new()
    out.write_str("${totp(secret, 59) ?? ""}\n")?
    out.write_str("${totp_with(secret, 1111111109, 30, 8) ?? ""}\n")?
    out.write_str("${otpauth_uri("Blood", "sara@example.com", secret)}\n")?
    out.flush()?
    0
}
```

That prints:

```
287082
07081804
otpauth://totp/Blood:sara@example.com?secret=GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ&issuer=Blood&algorithm=SHA1&digits=6&period=30
```

## Checking a code

```blood
verify(secret, typed, unix_seconds, 1)   // this step, and one either side
```

That is what a login does: take the code the user typed, the secret you stored
when they enrolled, the current time, and a window of one step for a slow
clock. `true` means it matched.

The comparison looks at every digit and counts the differences, so it takes
the same time whether the code is wrong at the first digit or the last.

## Enrolling

```blood
otpauth_uri("Blood", "sara@example.com", secret)
```

That is the string behind the QR code. The secret is base32, which is what
authenticator apps expect:

```blood
secret_bytes("GEZD GNBV GY3T QOJQ")   // the bytes, spaces and lowercase allowed
```

## The primitives

- HMAC-SHA1 from `std.crypto`, the standard one for TOTP.
- Dynamic truncation as RFC 4226 defines it.
- Base32 reading as RFC 4648 defines it, forgiving of case, spaces, dashes and
  padding, and refusing anything outside the alphabet with the position.

The time is always yours to pass, so a test does not need a clock and a server
can check a code from an earlier request.

## Tests

```sh
blood test
```

Eleven tests, offline. Six of them are the RFC 6238 test vectors, which is the
proof that matters: the published values for the test secret at 59, 1111111109,
1111111111, 1234567890, 2000000000 and 20000000000 seconds all come out
exactly. The rest cover the secret decoding, that six digits are the tail of
eight, that the code changes between steps, the window in both directions, a
wrong or short code being refused, a bad character with its position, an empty
secret, the digit count limits, and the enrolment uri.

## Limits

- SHA-1 only, which is what TOTP almost always uses. There is no SHA256 or
  SHA512 variant.
- No QR image. You get the uri; drawing a QR is another package's job.
- No replay protection and no storage. Remembering which codes have been used
  is the caller's business, because only the caller knows the user.
- The window is in steps, not seconds.
- No clock. Every call takes the time as an argument.

## License

MIT. See LICENSE.
