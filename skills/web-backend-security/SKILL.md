---
name: web-backend-security
description: >-
  Global production web and backend security standard: AuthN/AuthZ (BOLA/BFLA/Mass Assignment),
  SQLi/NoSQLi/CMD/Path injection, XSS/CSRF/CORS/CSP, race conditions, rate limiting, SSRF,
  uploads, webhooks, secrets, cache/DoW hardening, plus dedicated Vercel, Firebase, and
  Cloudflare platform security. Always apply on every web app, API, or backend task and
  confirm target hosting platform.
---

# Web & Backend Security Standard (Global)

Always apply on every web app, HTTP API, auth/session flow, database query, upload, webhook, payment, or backend architecture task. Think like an attacker: before shipping any endpoint, ask how an untrusted caller can abuse it directly (bypassing the UI).

## 0. Mandatory Hosting Platform Identification (Always Do First)
- Before designing or finalizing security/deploy config for a website or web app, determine the target upload/hosting platform(s): **Firebase**, **Vercel**, **Cloudflare**, or other/self-hosted.
- Check the prompt and repo configs first (`vercel.json`, `firebase.json`, `wrangler.toml`, `wrangler.jsonc`).
- If the hosting/deploy platform is **not yet known**, **ALWAYS ask the user which platform they will deploy to (`Firebase`, `Vercel`, `Cloudflare`, or other)** — this is an explicit user-authorized exception to the Zero Questions rule.
- Once identified, enforce the matching platform section below (Sections 12–14) AND load any relevant installed platform skills (e.g., `vercel-firewall`, `vercel-functions`, `env-vars`, `auth` for Vercel).

## 1. Authentication, Sessions & Tokens
- Hash passwords with `Argon2id` (preferred), `scrypt`, or `bcrypt` with per-user salt; compare secrets/tokens/HMACs with constant-time functions (`crypto.timingSafeEqual` / `hmac.compare_digest`).
- Browser apps: prefer `HttpOnly; Secure; SameSite=Lax` (or `Strict`) cookies over storing JWT/Bearer tokens in `localStorage`/`sessionStorage` (prevents trivial token theft via XSS).
- Rotate session ID on login and privilege changes (prevents session fixation). Invalidate server-side sessions on logout/password reset.
- If using JWT: enforce explicit algorithm allowlist (never trust header `alg` / `none`), keep access tokens short-lived (5–15m), rotate refresh tokens with reuse detection, and plan revocation.

## 2. Authorization — BOLA, BFLA & Mass Assignment
- Enforce server-side AuthN and AuthZ on **every** endpoint and action — hiding UI buttons is not security.
- **BOLA / IDOR**: verify resource ownership/tenant membership on every object access; scope DB queries directly with `WHERE id = $1 AND owner_id = $2` (or tenant RLS) rather than fetching first and checking later.
- **BFLA**: verify role/permission per function/route (regular users must not reach admin/internal handlers even with a valid token).
- **Mass Assignment / BOPLA**: validate request bodies with strict allowlist schemas (Zod/Pydantic/DTO) — never pass raw `req.body` into ORM `create`/`update`; explicitly project response fields to avoid leaking `passwordHash`, tokens, or internal flags.
- Never trust client-supplied prices, totals, discounts, user IDs, or roles.

## 3. Input Validation & Injection Defense
- **SQLi**: use parameterized queries / prepared statements everywhere. Beware raw queries in ORMs (`$queryRawUnsafe`, `sequelize.query`, string interpolation).
- **Dynamic SQL identifiers** (`ORDER BY`, table/column names): parameters cannot bind identifiers — map against a strict hardcoded allowlist.
- **NoSQLi**: enforce strict primitive types on inputs (reject objects where strings are expected to block Mongo `$ne`/`$gt`/`$regex` injection); strip keys starting with `$` or containing `.`; disable `$where`.
- **Command & Path Injection**: avoid shell interpolation (`exec`); pass argument arrays (`execFile`/`spawn` with `shell: false`). For file paths, canonicalize with `path.resolve` and assert the result stays inside the allowed base directory.

## 4. XSS, CSRF, CORS & Browser Headers
- **XSS**: context-aware output encoding (HTML body, attribute, JS, URL). Whitelist URL protocols (`https:`, `http:`, `mailto:`) before binding `href`/`src` (blocks `javascript:`/`data:`). If rich HTML is required, sanitize with a maintained sanitizer (e.g., DOMPurify/ammonia). Remember `HttpOnly` does not stop XSS from acting inside the user's session.
- **CSP**: deploy strict Content-Security-Policy using `nonce` or `hash` (avoid `'unsafe-inline'` and `'unsafe-eval'`), `object-src 'none'`, `base-uri 'self'`, and `frame-ancestors 'none'` (or explicit origins).
- **CSRF**: for cookie-authenticated state changes, never mutate state on `GET`; combine `SameSite=Lax/Strict` with CSRF tokens (Synchronizer Token or signed Double-Submit) and/or `Origin` + `Sec-Fetch-Site` verification.
- **CORS**: whitelist explicit exact trusted origins; never reflect arbitrary `Origin` headers, never combine wildcard `*` with `Access-Control-Allow-Credentials: true`, and **NEVER allow shared cloud suffix wildcards** (`*.vercel.app`, `*.pages.dev`, `*.web.app`, `*.firebaseapp.com`) since anyone can register a subdomain there.
- **Headers**: set `Strict-Transport-Security` (HSTS), `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`.

## 5. Business Logic & Concurrency (Race Conditions)
- Guard balance debits, inventory decrements, coupon redemptions, and quota checks against TOCTOU races using DB transactions, row locks (`SELECT ... FOR UPDATE`), or atomic conditional updates (`UPDATE ... WHERE balance >= $1`).
- Require idempotency keys for payment, order creation, and external mutation endpoints.

## 6. Rate Limiting & Resource Caps
- Rate-limit sensitive endpoints (login, OTP, password reset, signup, expensive queries) and return `HTTP 429` with `Retry-After`.
- Configure `trust proxy` explicitly so callers cannot spoof `X-Forwarded-For` to bypass IP limits.
- Avoid trivial Account Lockout DoS: combine IP + account keying with exponential backoff/cooldown rather than permanent lockouts; watch for password spraying across accounts.
- Use shared atomic storage (e.g., Redis) across multiple app instances; pair with edge/CDN DDoS protection (app rate limiting alone does not stop volumetric DDoS).
- Cap request body sizes, pagination `limit`, GraphQL query depth, regex complexity, and upstream timeouts.

## 7. SSRF & Outbound Requests
- Never fetch arbitrary user-supplied URLs blindly (webhooks, link previews, image importers, PDF renderers).
- Allow only `http:`/`https:`, resolve DNS and block loopback, RFC1918 private ranges, link-local, cloud metadata (`169.254.169.254`), and IPv6 local ranges (`::1`, `fc00::/7`, `fe80::/10`) before connecting; re-check after redirects (or disable redirects) to prevent DNS rebinding / redirect bypass.

## 8. File Uploads
- Enforce strict file size limits, validate real MIME/magic bytes (never trust `Content-Type` or filename extension), generate random UUID storage names, and strip dangerous metadata if needed.
- Store uploads outside the executable webroot (object storage / separate domain) and serve with `X-Content-Type-Options: nosniff` and `Content-Disposition: attachment` (never render user-uploaded SVG/HTML inline on the app origin).

## 9. Webhooks, Secrets, Errors & Logging
- Verify inbound webhooks (payment, auth, CI) with constant-time HMAC signature checks, timestamp replay windows, and idempotent event tracking.
- Load secrets from environment/secret managers only; never hardcode or commit `.env`.
- Return generic error messages to clients (with an opaque request ID); keep stack traces and DB errors in server logs only. Never log passwords, tokens, API keys, cookies, or raw PII.
- Disable debug endpoints, verbose stack traces, and public Swagger/GraphQL introspection in production.

## 10. Network, WAF & Zero Trust
- Keep databases, caches, queues, metrics, and admin services on private networks — never expose them directly to the public Internet.
- Prefer Zero-Trust / identity-aware access (mTLS, Tailscale/Cloudflare Access/SSM with per-service ACLs) over flat VPN access; network presence never replaces application AuthN/AuthZ.
- Treat WAF as defense-in-depth (never a substitute for secure code), and restrict origin server ingress to WAF/CDN IPs or tunnels so attackers cannot bypass the WAF via direct origin IP.

## 11. Advanced Backend Hardening
- **Cache Poisoning & Cache Deception**: mark all authenticated/personalized responses `Cache-Control: private, no-store` and `Vary: Authorization, Cookie`; never build links/redirects from unkeyed headers (`X-Forwarded-Host`, `X-Original-URL`).
- **Denial of Wallet (DoW)**: protect costly endpoints (LLM, image gen, SMS/OTP, serverless compute) with per-user + daily + global budget caps, circuit breakers, and Turnstile/App Check verification.
- **Auth Edge Cases**: prevent Account Enumeration (uniform response message and timing on login/password-reset); enforce OAuth `state` + **PKCE**; block Open Redirects (`?next=...` must be a single-slash relative path starting with `/` and NOT `//`).
- **Supply Chain & CI/CD**: use lockfiles (`npm ci`), pin third-party CI actions to commit SHAs, prefer OIDC over long-lived static cloud credentials, audit new packages and watch `postinstall` hooks.
- **AI / LLM Tool Safety**: defend against Indirect Prompt Injection — backend tools must always derive `userId`/permissions from the verified server session, never trusting `userId` or role parameters passed by an LLM.

## 12. Platform Hardening — Vercel (Next.js / Functions / Edge)
- **Never rely on `middleware.ts` / `proxy.ts` as the sole AuthZ gate** (e.g., CVE-2025-29927 class bypasses): treat middleware as UX routing only; re-verify session and permissions inside every Route Handler, Server Action, and Data Access Layer (DAL).
- **Server Actions (`"use server"`) are public POST endpoints**: validate every input with strict schemas (Zod) and re-check AuthN/AuthZ inside each action; never trust client-passed `userId`, `price`, or `role`.
- **RSC Serialization & `NEXT_PUBLIC_*` Leak Prevention**: never pass raw DB entities from Server Components into Client Components (leaks hidden fields into `__next_f` HTML); map to minimal DTOs and guard server secrets with the `server-only` package.
- **Preview Deployments**: enable Vercel Deployment Protection on previews and strictly isolate Production DB/secrets from Preview/Development environments.
- **Image Optimizer Hardening**: in `next.config`, restrict `images.remotePatterns` to explicit trusted hostnames — never use `hostname: '**'` (prevents SSRF and image-optimization quota burn).
- **Cron Routes (`/api/cron/*`)**: verify `Authorization: Bearer ${process.env.CRON_SECRET}` using constant-time comparison.
- **Platform Controls**: prefer **Vercel OIDC** over static cloud keys; enable **Vercel Firewall** (WAF + rate limits) and **Spend Management hard caps**. If `vercel-plugin` is enabled, also consult `vercel-firewall`, `env-vars`, and `auth`.

## 13. Platform Hardening — Firebase (Auth / Firestore / Storage / Functions)
- **Restrict GCP `apiKey`**: Firebase Web `apiKey` is public by design, so lock it in Google Cloud Console with **HTTP Referrer + API restrictions** to block quota theft on Maps/Identity/AI APIs.
- **Firestore / RTDB Security Rules**:
  - NEVER ship `allow read, write: if request.auth != null;`.
  - Block Mass Assignment in rules via `request.resource.data.diff(resource.data).affectedKeys()` (deny client writes to `role`, `credits`, `plan`, `isAdmin`) and enforce `keys().hasOnly([...])`, field types, and max `size()`.
  - Remember *rules are not filters*: client queries must include matching `where('ownerId', '==', uid)`.
  - Always test rules with Firebase Emulator (`@firebase/rules-unit-testing`) before deploy.
- **Firebase Storage Rules**: enforce strict `request.resource.size` limits, allowlist safe MIME types (block `image/svg+xml` and `text/html`), and scope paths by `request.auth.uid`.
- **Enforce Firebase App Check**: enable and enforce App Check (reCAPTCHA Enterprise/Turnstile on web; Play Integrity/App Attest on mobile) on Firestore, Storage, and Functions to block headless scripts and DB quota burn.
- **Auth Claims & Revocation**: store admin/roles in **Custom Claims** (Admin SDK only) or admin-only collections. Since ID tokens live up to 60 minutes, call `revokeRefreshTokens(uid)` on ban/role-change and pass `checkRevoked: true` (`verifyIdToken(token, true)`) on sensitive routes. Enable **Email Enumeration Protection**.
- **Cloud Functions IAM & Billing Kill-Switch**: assign least-privilege custom Service Accounts (avoid default Editor SA), require `auth` + `app` verification in callable/HTTP functions, and wire **GCP Budget Alerts → Pub/Sub → Kill-Switch Function** (Blaze has no default hard cap).

## 14. Platform Hardening — Cloudflare (Workers / Pages / R2 / D1 / WAF)
- **Lock Origin Server (Prevent Direct-IP WAF Bypass)**: orange-cloud proxy alone is bypassable if origin IP leaks. Prefer in order: (1) **Cloudflare Tunnel (`cloudflared`)** with zero public inbound ports, (2) **Authenticated Origin Pulls (mTLS with Per-Hostname / Custom CA)** — avoid relying on the shared global cert alone, or (3) Origin firewall restricted to Cloudflare IPs + strict `Host` + secret header check.
- **SSL/TLS Mode**: enforce **`Full (Strict)`** with Cloudflare Origin CA cert + Always Use HTTPS + HSTS; NEVER use `Flexible` (plaintext origin) or unverified `Full`.
- **Trusted Client IP**: trust `CF-Connecting-IP` ONLY after the origin is locked to Cloudflare; otherwise attackers can spoof `CF-Connecting-IP` directly.
- **Workers / Pages / R2 / D1**:
  - Store secrets via `wrangler secret put` / Secrets Store — NEVER put secrets in `[vars]` of `wrangler.toml`.
  - Workers `fetch()` proxy/outbound calls: enforce domain allowlists and strip sensitive incoming headers (`Cookie`, `Authorization`) before forwarding.
  - **R2**: keep private buckets off public `r2.dev` (bypasses WAF/rate limits); serve through Custom Domain behind Cloudflare Proxy and issue short-lived (1–5m) **Presigned URLs** pinned to `Content-Type`/`Content-Length` for uploads.
  - **D1**: always use `.prepare(...).bind(...)`, never interpolate user input into SQL strings.
  - **Pages Previews (`*.pages.dev`)**: protect staging/internal previews behind **Cloudflare Access**.
- **Verify Firebase JWT in Cloudflare Workers**: verify signature against **Google JWKS public keys** (cached per `Cache-Control`) and strictly check `aud == projectId`, `iss`, `exp`, and `sub` — never just base64-decode payloads.
- **Cache & Edge Protection**: configure Cache Rules to **Bypass Cache** on `/api/*` and cookie-authenticated routes; wrap `/admin` and internal UIs behind **Cloudflare Access (Zero Trust)** and protect auth/checkout/AI routes with **Cloudflare Turnstile**.

## Pre-Ship Security Gate
Before finishing any web/backend change:
1. Confirm target hosting platform (`Firebase`, `Vercel`, `Cloudflare`, or other) and verify its platform checklist (Sections 12–14) is applied.
2. Verify AuthN, AuthZ (ownership + role), strict input/output allowlists, cache headers, and CORS exact-origin rules on every touched route.
3. Confirm no string-interpolated queries/commands, no raw `req.body` writes, no unguarded money/stock races, no leaked secrets/stack traces, and no Denial-of-Wallet unprotected cost sinks.
4. Leave at least one focused negative test (unauthorized user, cross-user IDOR, invalid payload, or Firebase Rules test) on critical auth/permission/payment paths.
