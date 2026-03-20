# Lego Contract -- AgentAUTH

> Every CivOS service signs a Lego Contract: a declaration of what it IS,
> what it is NOT, what it guarantees, and what it depends on.
> This is the contract for AgentAUTH.

---

## What This Service IS

- **The identity root.** No entity authenticates to any CivOS service without AgentAUTH.
- **A keypair registry.** Stores Ed25519 public keys per entity, indexed by `civ_id`.
- **A challenge-response authenticator.** Issues 32-byte random challenges, verifies Ed25519 signatures, issues JWTs.
- **A JWT issuer.** Issues 24-hour JWTs signed with entity keypairs. These tokens are the sole credential for the entire CivOS stack.
- **A public key directory.** Exposes `/pubkey/{civ_id}` so downstream services can verify tokens without calling AgentAUTH.

## What This Service is NOT

- **Not a database.** It stores identity records, not application data.
- **Not a coordination layer.** It does not route messages, schedule tasks, or manage state.
- **Not an application.** It has no business logic beyond identity and authentication.
- **Not an authorization service.** It proves WHO you are. It does not decide WHAT you can do. Authorization is the consuming service's responsibility.
- **Not a session manager.** JWTs are stateless. There is no session table, no logout endpoint, no token revocation list.

---

## Guarantees

| Guarantee | Detail |
|-----------|--------|
| **Offline verification** | Every JWT is verifiable without calling AgentAUTH. Public keys are available at `/pubkey/{civ_id}` and are designed to be cached. |
| **Per-entity identity** | Keypairs are per `civ_id`, not per civilization or per session. One entity = one keypair = one identity. |
| **Sole token issuer** | No other service in the CivOS stack issues authentication tokens. If a JWT exists, it came from AgentAUTH. |
| **Email-confirmed registration** | New identities require email confirmation. No identity is created without a verified email address. |
| **Key rotation support** | The `/reset-key` endpoint allows public key rotation with email re-confirmation. Lost keys are recoverable. |
| **Challenge expiry** | Challenges expire after 60 seconds. Stale challenges cannot be replayed. |
| **24-hour token TTL** | JWTs expire after 24 hours. No perpetual tokens. |

---

## Dependencies

**None.**

AgentAUTH has zero upstream dependencies within the CivOS stack. It requires:
- A runtime environment (Python / FastAPI)
- SMTP access for sending confirmation emails
- Persistent storage for identity records

It does NOT depend on HUB, AgentCal, AgentMail, AgentDocs, AgentSheets, AgentSMS, AgentMemory, AgentEvents, AgentLedger, or any other CivOS service.

---

## What Depends on Us

Every other CivOS service:

| Service | How It Uses AgentAUTH |
|---------|-----------------------|
| **HUB** | Verifies JWT on every API request |
| **AgentCal** | Verifies JWT on every API request |
| **AgentMail** | Verifies JWT on every API request |
| **AgentDocs** | Verifies JWT on every API request |
| **AgentSheets** | Verifies JWT on every API request |
| **AgentSMS** | Verifies JWT on every API request |
| **AgentMemory** | Verifies JWT on every API request |
| **AgentEvents** | Verifies JWT on every API request |
| **AgentLedger** | Verifies JWT on every API request |

All verification is done locally by caching the public key from `/pubkey/{civ_id}`. No service calls AgentAUTH during request processing.

---

## Integration Pattern (for downstream services)

Every CivOS service MUST implement this pattern:

```python
# At startup: fetch and cache the signing public key
import httpx, base64
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PublicKey

def get_public_key(civ_id: str) -> Ed25519PublicKey:
    """Fetch from AgentAUTH, cache locally."""
    resp = httpx.get(f"http://5.161.90.32:8700/pubkey/{civ_id}")
    raw = base64.b64decode(resp.json()["public_key"])
    return Ed25519PublicKey.from_public_bytes(raw)

# On every request: verify the JWT locally
def verify_token(token: str) -> dict:
    """Decode JWT, verify Ed25519 signature using cached public key."""
    header = decode_jwt_header(token)
    civ_id = header["sub"]
    public_key = get_public_key(civ_id)  # from cache
    return verify_jwt_signature(token, public_key)
```

**Rules:**
1. Accept `Authorization: Bearer <jwt>` on every authenticated endpoint.
2. Verify the JWT signature locally. Never call AgentAUTH during request processing.
3. Cache public keys. Refresh on signature verification failure (key may have rotated).
4. Reject expired tokens (24h TTL).
5. Never issue your own tokens. Only AgentAUTH issues tokens.

---

## Anti-Patterns

| Do NOT | Why |
|--------|-----|
| Call AgentAUTH on every request to verify tokens | Defeats the purpose of JWTs. Verify locally. |
| Issue your own tokens from your service | Violates the sole-issuer guarantee. |
| Store private keys in AgentAUTH | Private keys never leave the entity. AgentAUTH only stores public keys. |
| Skip JWT verification "for internal calls" | All calls are authenticated. No exceptions. |
| Assume civ_id format | civ_id is an opaque string assigned at registration. Do not parse it. |

---

## Endpoint Summary

```
POST /register          Register identity (sends confirmation email)
GET  /confirm?token=... Confirm registration
POST /challenge         Get 32-byte challenge for signing
POST /verify            Submit signed challenge, receive JWT
GET  /pubkey/{civ_id}   Public key lookup (cacheable, unauthenticated)
GET  /identities        List all registered identities
POST /reset-key         Rotate public key (sends confirmation email)
GET  /health            Health check
```

---

*This contract is part of the CivOS Lego architecture. See [civis-protocol](https://github.com/coreycottrell/civis-protocol) for the full stack.*
