# tudof

tudof exists because jwks cache on JSON Web Tokens kept going wrong in our scripts.

Jwks cache checks for JSON Web Tokens (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/tudof/releases)
- [Wiki](https://github.com/tahuq/tudof/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/tudof
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m tudof sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tokens |

## The problem

What goes wrong in practice: HS256 and RS256 confusion lets a public key be used as an HMAC secret; and separately, alg none must be rejected, or anyone can forge a token.

## Checks

- Base64url drops padding, so standard base64 decoders may fail.
- The payload is only encoded, not encrypted, unless it is a JWE.
- Clock skew between issuer and verifier needs a small leeway.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

HS256 and RS256 confusion lets a public key be used as an HMAC secret. Alg none must be rejected, or anyone can forge a token. Base64url drops padding, so standard base64 decoders may fail. The payload is only encoded, not encrypted, unless it is a JWE. Clock skew between issuer and verifier needs a small leeway. Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Example run

```
[OK] tudof token=1 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] tudof token=2 alg none must be rejected, or anyone can forge a token
[FIXABLE] tudof token=3 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] tudof token=4 the payload is only encoded, not encrypted, unless it is a J
[WARN] tudof token=5 clock skew between issuer and verifier needs a small leeway
[FIXABLE] tudof token=6 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] tudof token=7 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] tudof token=8 alg none must be rejected, or anyone can forge a token
[OK] tudof token=9 base64url drops padding, so standard base64 decoders may fai
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
