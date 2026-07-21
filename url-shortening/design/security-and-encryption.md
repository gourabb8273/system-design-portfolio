# Security & Encryption — Planning

**Status:** Planned  
**Related ADR:** — *(none yet)*

---

## Security Goals (from requirements)

- Tenant data isolation — no cross-tenant leakage in API, DB, cache, or logs
- Protect API keys and secrets
- HTTPS for all client traffic
- Validate long URLs; optional blocklist for malicious domains
- Reduce short-code enumeration risk where feasible

---

## Decisions to Make

| # | Decision | Options to explore | ADR |
|---|----------|-------------------|-----|
| 1 | Encryption in transit | TLS 1.2+ everywhere; cert management (Let's Encrypt, ACM) | — |
| 2 | Encryption at rest | DB native (AES-256), application-level field encryption | — |
| 3 | What to encrypt at rest | API keys/secrets only vs long URLs vs all PII | — |
| 4 | API key format & storage | Random token, hashed at rest (bcrypt/argon2/SHA-256+HMAC) | — |
| 5 | Auth mechanism | API key header, OAuth 2.0 client credentials, JWT for users | — |
| 6 | Secrets management | Env vars, Vault, cloud secret manager (SSM, Secrets Manager) | — |
| 7 | Short-code entropy | Length (6–8 Base62), rate limit on resolve to slow enumeration | — |
| 8 | Log redaction | Strip tokens, truncate URLs in logs | — |

---

## Encryption Scope *(draft thinking)*

| Data | In transit | At rest | Notes |
|------|------------|---------|-------|
| API keys | TLS | Hash or encrypt — **never plain text** | Compare hashed value on auth |
| Long URLs | TLS | Usually plain in DB; encrypt if compliance requires | Trade-off: can't index encrypted URL |
| Short codes | TLS | Plain (needed for lookup) | Security via entropy + rate limits |
| Click analytics (IP, UA) | TLS | Consider pseudonymization | GDPR-style concerns |

---

## Auth Flow *(sketch)*

```
Client → Authorization: Bearer <api_key>
       → Gateway validates hash lookup
       → Inject tenant_id into request context
       → All DB/cache queries scoped by tenant_id
```

---

## Open Questions

1. Do we need field-level encryption for long URLs, or is DB-at-rest + TLS enough for this portfolio?
2. Rotate API keys — support multiple active keys per tenant?
3. Custom domain TLS — who provisions certs per tenant?
4. Rate limiting layer — API gateway vs app middleware vs both?

---

## Notes / Brainstorm

*Add ideas here before promoting to an ADR.*
