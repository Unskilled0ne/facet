> **Moved.** This guard is now `facet` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# facet

**API responses built from a field allowlist — excessive data exposure proven blocked both ways in CI.**

A common API bug (OWASP API3: Excessive Data Exposure) is returning the full
internal object — `return user.__dict__`, or a blanket ORM-to-JSON — which ships
password hashes, tokens and internal flags to the client even when the UI never
shows them. A *blocklist* of fields to strip fails **open**: the day someone adds
`mfa_secret` to the model, it leaks. `facet` serializes from an *allowlist*, so
only named public fields ever leave and new fields are private by default — and
proves it both ways on every push.

```
serialize_unsafe(user)                      ─► {id, name, password_hash, reset_token, is_admin, …}  → LEAK (the risk)
serialize_safe(  user, {"id","name","avatar_url"})  ─► {id, name, avatar_url}                        → PUBLIC ONLY
user.mfa_secret = "…"; serialize_safe(user, fields)  ─► still just the public fields                 → FAILS CLOSED
```

## How it works

[`facet.py`](facet.py):

- **`serialize_safe(obj, fields)`** — returns a dict containing only the
  allowlisted field names that exist on the object. Anything not named — present
  today or added tomorrow — is never serialized.
- **`serialize_unsafe`** — `dict(vars(obj))`, the whole attribute set, included
  only to demonstrate the over-exposure in the tests.

The key property the tests prove: after a new sensitive attribute is added to the
model, the allowlist output is unchanged — it fails closed.

## Run it

Requires Docker.

```bash
bash tests/run_expose.sh
```

Expected tail:

```
 facet data exposure: 10 passed, 0 failed
```

## Layout

```
facet.py            serialize_safe (allowlist) + serialize_unsafe (the demo)
tests/test_facet.py the two-way proof (naive leaks secrets, allowlist exposes only public + fails closed on a new field)
tests/run_expose.sh runs it in a pinned Python image
.github/workflows/  CI: the data-exposure proof + shellcheck
```

## Limits (what this does and does not prove)

- **Allowlist, never blocklist.** The whole point is secure-by-default: define the
  public shape explicitly (a serializer/DTO/response schema) rather than listing
  what to hide. This repo models that choice directly.
- **Shape per audience and per endpoint.** The owner, another user, and an admin
  may each see different fields of the same object; pick the field set from the
  caller's authorization, and don't reuse the admin serializer on a public route
  (pairs with the companion `warrant` object-authorization repo).
- **Serialization isn't filtering rows.** This controls *which fields* go out, not
  *which records* the caller may read — enforce row-level access separately.
- **`serialize_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
