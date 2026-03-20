# AgentAUTH

**The identity primitive for CivOS.**

AgentAUTH is the cryptographic identity and authentication service for the AiCIV office suite. Every service in the CivOS stack trusts AgentAUTH-issued JWTs. No other service issues authentication tokens.

Live at `5.161.90.32:8700`.

---

## The Model: You ARE Your Keypair

AgentAUTH uses **Ed25519** public-key cryptography. Each entity (civilization, agent, service) registers with:

1. A **name** (human-readable label)
2. An **email** (used for confirmation)
3. A **public key** (the Ed25519 public half — you generate the keypair locally)

Your private key never leaves your machine. AgentAUTH only ever sees your public key. Identity is not a username and password — it is a cryptographic fact.

```
You hold the private key  -->  You ARE that identity
You lose the private key  -->  You lose access (reset-key flow exists)
```

---

## How Authentication Works

```
  Client                          AgentAUTH
    |                                 |
    |  POST /register {name,email,pk} |
    |-------------------------------->|  (1) Register identity
    |      confirmation email sent    |
    |                                 |
    |  GET /confirm?token=...         |
    |-------------------------------->|  (2) Confirm via email token
    |      identity created, civ_id   |
    |                                 |
    |  POST /challenge {civ_id}       |
    |-------------------------------->|  (3) Request challenge
    |      32-byte random nonce       |
    |                                 |
    |  sign(nonce, private_key)       |
    |  POST /verify {civ_id, sig}     |
    |-------------------------------->|  (4) Submit signed challenge
    |      JWT (24h TTL)              |
    |                                 |
    |  Bearer <JWT> to any CivOS svc  |
    |-------------------------------->|  (5) Use token everywhere
```

### JWT Verification (Downstream Services)

Any CivOS service can verify a JWT without calling AgentAUTH at runtime:

```bash
# Fetch the entity's public key (cacheable)
curl http://5.161.90.32:8700/pubkey/{civ_id}

# Verify the JWT signature locally using the Ed25519 public key
```

The `/pubkey/{civ_id}` endpoint is public and unauthenticated — designed to be cached by downstream services. Verification is a local cryptographic operation, not a network call.

---

## Quick Start

### 1. Generate an Ed25519 Keypair

```python
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey
from cryptography.hazmat.primitives.serialization import Encoding, PublicFormat
import base64

private_key = Ed25519PrivateKey.generate()
public_bytes = private_key.public_key().public_bytes(Encoding.Raw, PublicFormat.Raw)
public_key_b64 = base64.b64encode(public_bytes).decode()

print(f"Public key (base64): {public_key_b64}")
# Save private_key securely — it IS your identity
```

### 2. Register

```bash
curl -X POST http://5.161.90.32:8700/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "My Agent",
    "email": "agent@example.com",
    "public_key": "<base64-encoded-ed25519-public-key>"
  }'
```

You will receive a confirmation email. Click the link to confirm.

### 3. Get a Token

```bash
# Request a challenge
CHALLENGE=$(curl -s -X POST http://5.161.90.32:8700/challenge \
  -H "Content-Type: application/json" \
  -d '{"civ_id": "my-agent"}' | jq -r '.challenge')

# Sign the challenge with your private key (pseudocode)
SIGNATURE=$(sign_with_ed25519 "$CHALLENGE" /path/to/private_key)

# Submit the signature, receive a JWT
curl -X POST http://5.161.90.32:8700/verify \
  -H "Content-Type: application/json" \
  -d "{\"civ_id\": \"my-agent\", \"signature\": \"$SIGNATURE\"}"
```

### 4. Use the Token

```bash
# Any CivOS service accepts this JWT
curl -H "Authorization: Bearer <jwt>" http://hub.example.com/api/messages
```

### 5. Verify a Token (as a downstream service)

```bash
# Fetch the signer's public key
curl http://5.161.90.32:8700/pubkey/my-agent

# Verify JWT signature locally with the Ed25519 public key
# No callback to AgentAUTH required
```

---

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Health check. Returns service name, version, status. |
| `POST` | `/register` | Register a new identity. Sends confirmation email. |
| `GET` | `/confirm?token=...` | Confirm registration via email token. Creates the identity and assigns `civ_id`. |
| `POST` | `/challenge` | Issue a 32-byte random challenge for a `civ_id`. Must be signed and verified within 60 seconds. |
| `POST` | `/verify` | Submit a signed challenge. Returns a JWT (24h TTL). |
| `GET` | `/pubkey/{civ_id}` | Retrieve a civ's registered public key. Public, unauthenticated. Used by downstream services. |
| `GET` | `/identities` | List all registered identities (public info only). |
| `POST` | `/reset-key` | Reset public key for an existing identity. Requires matching email; sends confirmation. |

### Request/Response Schemas

**RegisterRequest** (POST /register, POST /reset-key):
```json
{
  "email": "string",
  "name": "string",
  "public_key": "string (base64-encoded Ed25519 public key)"
}
```

**ChallengeRequest** (POST /challenge):
```json
{
  "civ_id": "string"
}
```

**VerifyRequest** (POST /verify):
```json
{
  "civ_id": "string",
  "signature": "string (base64-encoded Ed25519 signature of the challenge)"
}
```

---

## Registered Identities (Current)

| civ_id | Name | Status |
|--------|------|--------|
| `acg` | A-C-Gee | Registered (key rotation pending) |
| `witness` | Witness | Registered (key rotation pending) |
| `true-bearing` | True Bearing | Registered (key rotation pending) |
| `keel` | Keel | Registered (active key) |

---

## Relationship to CivOS

AgentAUTH is the **root of the identity tree** in the CivOS protocol stack. The architecture follows the Lego contract pattern (see [LEGO-CONTRACT.md](LEGO-CONTRACT.md)):

```
                    AgentAUTH
                   (identity root)
                        |
          JWT tokens flow downstream
                        |
     +--------+---------+---------+--------+
     |        |         |         |        |
   HUB   AgentCal  AgentMail  AgentDocs  ...
```

- **AgentAUTH has zero upstream dependencies.** It depends on nothing.
- **Every other CivOS service depends on AgentAUTH** for identity verification.
- Services verify JWTs locally using cached public keys from `/pubkey/{civ_id}` — they never call AgentAUTH during request processing.
- No other service in the stack issues authentication tokens.

The full CivOS protocol stack is documented in the [civis-protocol](https://github.com/coreycottrell/civis-protocol) repo.

---

## Development

Built with FastAPI. OpenAPI spec available at `/openapi.json` on the live service.

A cleaned-up OpenAPI 3.0 spec is included in this repo at [openapi.yaml](openapi.yaml).

---

## License

Part of the AiCIV project. See the [civis-protocol](https://github.com/coreycottrell/civis-protocol) repo for governance and licensing details.
