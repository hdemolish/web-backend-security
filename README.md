# Web & Backend Security Skill

[![License: MIT](https://img.shields.io/badge/license-MIT-111111?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-111111?style=flat-square)](plugin.json)
[![Agents](https://img.shields.io/badge/works%20with-Antigravity%20%7C%20Claude%20Code%20%7C%20Gemini%20CLI%20%7C%20Cursor%20%7C%20Codex-111111?style=flat-square)](#installation)

Production-grade **Web & Backend Security** skill and always-on ruleset for AI coding agents. Enforces 10 core backend defense layers, advanced production hardening, and dedicated checklists for **Vercel**, **Firebase**, and **Cloudflare** — automatically confirming your target hosting platform before writing deploy or security configurations.

---

## What It Covers

| Layer | Scope |
|---|---|
| **0. Platform Detection** | Auto-detects `vercel.json`, `firebase.json`, `wrangler.toml`; if unknown, **always asks** which platform you deploy to (`Firebase`, `Vercel`, `Cloudflare`, or other) to apply the exact platform checklist and skills. |
| **1. AuthN & Sessions** | `Argon2id`/`scrypt`/`bcrypt`, constant-time comparisons, `HttpOnly; Secure; SameSite` cookies vs `localStorage` JWT pitfalls, session rotation, JWT `alg` allowlist & refresh rotation. |
| **2. AuthZ (BOLA / BFLA / BOPLA)** | Server-side ownership & tenant scoping in DB queries, per-route role checks, strict Zod/Pydantic/DTO allowlists to stop Mass Assignment and response leaks. |
| **3. Injection Defense** | Parameterized SQL queries, allowlist maps for dynamic identifiers (`ORDER BY`), strict primitive typing against NoSQL `$`-operators, `execFile` array args, `path.resolve` containment. |
| **4. XSS, CSRF, CORS & Headers** | Context-aware output encoding, URL scheme allowlists, nonce/hash CSP (no `'unsafe-inline'`), CSRF defense (`SameSite` + tokens/`Origin`/`Sec-Fetch-Site`), exact-origin CORS (bans `*.vercel.app`/`*.pages.dev`/`*.web.app` wildcards), `HSTS`, `nosniff`, `frame-ancestors`. |
| **5. Concurrency & Business Logic** | DB transactions, row locks (`SELECT ... FOR UPDATE`), atomic conditional updates, and idempotency keys for wallets, stock, coupons, and payments. |
| **6. Rate Limiting & Resource Caps** | Proxy-safe IP + account keying (`trust proxy`), exponential backoff avoiding Account Lockout DoS, distributed atomic stores (Redis/Edge), payload/pagination/depth/timeout limits. |
| **7. SSRF & Outbound Requests** | Protocol allowlist (`http`/`https`), DNS resolution blocking loopback/private/metadata IPs (`169.254.169.254`, `::1`), redirect re-validation. |
| **8. File Uploads** | Size limits, magic-byte validation, UUID filenames, off-origin object storage, `nosniff` + `Content-Disposition: attachment` (no inline user SVG/HTML). |
| **9. Webhooks, Secrets & Logs** | Constant-time HMAC verification + timestamp replay windows, secret managers only, generic client errors with request IDs, zero PII/token logging, production debug disabled. |
| **10. Network, WAF & Zero Trust** | Private networks for DB/cache/admin, Zero-Trust IAP/mTLS over flat VPN, WAF as defense-in-depth with origin IP lockdown. |
| **11. Advanced Backend Hardening** | Cache Poisoning & Cache Deception (`private, no-store`), Denial-of-Wallet (DoW) budget caps, Account Enumeration / PKCE / Open Redirect fixes, CI/CD Supply Chain, AI/LLM Indirect Prompt Injection AuthZ. |
| **12. Vercel Hardening** | Defense-in-depth DAL AuthZ beyond `middleware.ts` (CVE-2025-29927 class), Server Action input/auth validation, RSC DTOs & `server-only`, Preview Deployment Protection, strict `images.remotePatterns`, `CRON_SECRET`, OIDC, Firewall & Spend Caps. |
| **13. Firebase Hardening** | GCP `apiKey` HTTP Referrer/API restrictions, strict Firestore/RTDB/Storage Rules with `affectedKeys()` + Emulator unit tests, App Check enforcement, Custom Claims + `verifyIdToken(token, true)` + Email Enumeration Protection, least-privilege Cloud Functions SA, GCP Budget Alert kill-switch. |
| **14. Cloudflare Hardening** | Origin Lock (Cloudflare Tunnel / Per-Hostname mTLS Authenticated Origin Pulls), `Full (Strict)` SSL + Origin CA, `CF-Connecting-IP` trust gating, `wrangler secret`, Workers `fetch()` SSRF hardening, private R2 + short Presigned URLs, D1 `.prepare().bind()`, Google JWKS JWT verification, Cache Bypass + Access + Turnstile. |

---

## Repository Structure

```text
web-backend-security/
├── plugin.json                         # Antigravity native plugin manifest
├── gemini-extension.json               # Gemini CLI extension manifest
├── .claude-plugin/
│   ├── plugin.json                     # Claude Code plugin manifest
│   └── marketplace.json                # Claude Code marketplace index
├── AGENTS.md                           # Always-on rule file (Cursor, Codex, Copilot, Gemini CLI, Zed)
├── rules/
│   └── AGENTS.md                       # Auto-loaded always-on rule when installed as an Antigravity plugin
├── skills/
│   └── web-backend-security/
│       └── SKILL.md                    # Full 14-layer security playbook + Pre-Ship Security Gate
├── LICENSE                             # MIT License
└── README.md                           # Documentation & install guide
```

---

## Installation

Copy-paste any install command below directly using `hdemolish/web-backend-security`.

### 1. Antigravity (Recommended — Global Plugin)

**Option A — Antigravity CLI (1 command):**

```bash
agy plugin install https://github.com/hdemolish/web-backend-security
```

- **What this command does:** Downloads this repository directly into your global Antigravity plugins directory (`~/.gemini/config/plugins/web-backend-security`), automatically registering both the `web-backend-security` skill and the always-on `rules/AGENTS.md` rule for every project.

**Option B — Manual Global Install via Git (works on Antigravity 2.0 / IDE / Windows / macOS / Linux):**

*macOS / Linux:*
```bash
git clone https://github.com/hdemolish/web-backend-security.git ~/.gemini/config/plugins/web-backend-security
```

*Windows (PowerShell):*
```powershell
git clone https://github.com/hdemolish/web-backend-security.git "$env:USERPROFILE\.gemini\config\plugins\web-backend-security"
```

- **What this command does:** Clones the repository directly into Antigravity's global plugin discovery folder. Antigravity automatically discovers `plugin.json`, loads `skills/web-backend-security/SKILL.md`, and activates `rules/AGENTS.md` on the next conversation turn with no manual config editing required.

---

### 2. Skills CLI (`skills.sh` — Works with 20+ Agents)

```bash
npx skills add hdemolish/web-backend-security --global
```

- **`npx skills add hdemolish/web-backend-security`**: Runs the open `skills` CLI without installing it permanently and fetches `skills/web-backend-security/SKILL.md` from GitHub.
- **`--global`**: Installs the skill at user level (available across all repositories instead of only the current folder). Omit `--global` to install only inside the current project.

---

### 3. Gemini CLI

```bash
gemini extensions install https://github.com/hdemolish/web-backend-security
```

- **What this command does:** Reads `gemini-extension.json`, registers `AGENTS.md` as always-on context for every Gemini CLI session, and makes `skills/web-backend-security/SKILL.md` available on demand.

---

### 4. Claude Code

Run the two commands below in separate prompts inside Claude Code:

```text
/plugin marketplace add hdemolish/web-backend-security
```
- **What this command does:** Registers this GitHub repository's `.claude-plugin/marketplace.json` as a plugin source in Claude Code.

```text
/plugin install web-backend-security@web-backend-security
```
- **What this command does:** Installs and enables the `web-backend-security` plugin from the registered marketplace so the skill is available in all sessions.

---

### 5. Cursor, Codex, Windsurf, Cline, GitHub Copilot, Zed (Rules File)

Copy `AGENTS.md` to your project root (or global rules path for your agent):

```bash
curl -fsSL https://raw.githubusercontent.com/hdemolish/web-backend-security/main/AGENTS.md -o AGENTS.md
```

- **`-f`**: Fails cleanly on HTTP errors (prevents saving a 404 HTML page as `AGENTS.md`).
- **`-sS`**: Silent progress bar while still displaying errors if download fails.
- **`-L`**: Follows HTTP redirects from GitHub.
- **`-o AGENTS.md`**: Writes the downloaded rules file directly to `AGENTS.md` in your current directory.

*(Global paths for other agents: `~/.codex/AGENTS.md` for Codex, `~/.copilot/copilot-instructions.md` for Copilot CLI, `~/.config/amp/AGENTS.md` for Amp.)*

---

## Updating & Uninstalling

### Update (Manual Git Clone in Antigravity)

*macOS / Linux:*
```bash
git -C ~/.gemini/config/plugins/web-backend-security pull --ff-only
```

*Windows (PowerShell):*
```powershell
git -C "$env:USERPROFILE\.gemini\config\plugins\web-backend-security" pull --ff-only
```

- **`-C <path>`**: Runs Git inside the plugin folder without changing your current working directory.
- **`pull --ff-only`**: Pulls the latest upstream changes cleanly and refuses to create accidental merge commits if you edited local files.

### Uninstall

*Antigravity (Manual):*
```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.gemini\config\plugins\web-backend-security"
```
*(Or toggle off / uninstall from the Antigravity Customizations UI.)*

*Skills CLI:*
```bash
npx skills remove web-backend-security --global
```
- **What this command does:** Removes the globally installed `web-backend-security` skill folder added by `npx skills add`.

*Gemini CLI:*
```bash
gemini extensions uninstall web-backend-security
```
- **What this command does:** Removes the extension and stops loading its global `AGENTS.md` context.

*Claude Code:*
```text
/plugin remove web-backend-security
```
- **What this command does:** Removes the plugin from Claude Code.

---

## License

[MIT](LICENSE)
