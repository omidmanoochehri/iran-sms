# Faraz SMS

> `iranpayamak` is an accepted alias for **Faraz SMS** (`https://farazsms.com`).
> The full research log is in **[`farazsms.md`](./farazsms.md)**.

**Provider id in this package:** `farazsms`
**Accepted aliases:** `iranpayamak`, `iran-payamak`, `faraz`, `faraz-sms`
**Official website:** https://farazsms.com
**Documentation URL:** https://docs.farazsms.com

```ts
// These two are identical.
new SMS({ provider: 'iranpayamak', credentials: { apiKey: process.env.FARAZSMS_API_KEY! } });
new SMS({ provider: 'farazsms', credentials: { apiKey: process.env.FARAZSMS_API_KEY! } });
```

`sms.providerId` reports `farazsms` in both cases, because that is the canonical id.

---

## API host

The official OpenAPI document declares exactly one server:
**`https://api.iranpayamak.com`**.

The current, documented API is Faraz SMS's own `ws/v1` surface with an `Api-Key` header.

## Everything else

Base URL, authentication, all 55 endpoints, request and response schemas, error handling,
pattern semantics, LBS campaigns, phonebooks, tickets, limitations and official SDKs:

→ **[`farazsms.md`](./farazsms.md)**

**Last verified:** 2026-08-16
