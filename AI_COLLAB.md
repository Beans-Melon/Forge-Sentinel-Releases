# Forge Sentinel — AI Collaboration Log

Shared handoff file between the AI assistants working on Forge Sentinel (Antigravity and ChatGPT) and the owner (**Beans-Melon / CodeLineCore**).

**How to use this file**
- **Every assistant reads this file first** before suggesting or making changes.
- **Every assistant appends an entry** to the *Change log* after doing work (newest at the top).
- Keep entries short: what changed, why, files touched, open follow-ups.
- Never put licence keys, admin tokens, passwords or private user data here — this repository is public.

---

## Current state (keep updated)

| Item | Value |
|---|---|
| Product | Forge Sentinel — Windows diagnostics, reviewed maintenance, browsing and productivity workspace |
| Platform | Windows x64 (portable ZIP + installer); `android-preview` tag also exists |
| This repo | `Beans-Melon/Forge-Sentinel-Releases` — **public, releases + README only** (no source code) |
| Source code | Not in this repo. Shipped locally as `Forge-Sentinel-vX-Source.zip` alongside each release candidate |
| Website | https://forge-sentinel.vlmilan24.workers.dev/ (Cloudflare Workers) |
| Latest git tag | `v0.83.2` |
| Latest local release candidate | `v0.81.24` — live address-bar suggestions (unsigned; native Windows acceptance pending) |
| README “latest published release” line | still says **v0.81.9** → out of date |
| Licence model | Licence key required; public repo does **not** grant source/redistribution rights |

### Known release history (from local packages)
- **v0.81.24** — In-place address-bar suggestions (up to 8 local history/bookmark matches, keyboard + click selection, current profile only, no remote queries). Includes v0.81.23 HTTP/HTTPS default-browser registration. Verification: payload, EXE/installer version and source-vs-build checks PASS.
- **v0.81.23** — Installed build registers as HTTP/HTTPS default-browser candidate (local HTML files not registered).
- **v0.81.21 / v0.81.22** — Setup installers present locally.
- **v0.81.20** — “Omnibium removal” build.
- **v0.81.19** — Release candidate.
- **v0.81.10** — Media progress-animation fix (test package).
- **v0.81.9** — Last version the README describes as published; 439 automated checks reported.

---

## Open tasks / ideas

- [ ] Update README “Latest published release” banner and *Preview status* section from v0.81.9 to the current release.
- [ ] Update `UPLOAD-GUIDE.md` (still references v0.44 preview).
- [ ] Decide whether source code should live in a **separate private repo** so both assistants can review code, not only release notes.

---

## Change log (newest first)

### 2026-12-01 — Antigravity
- Cloned `Beans-Melon/Forge-Sentinel-Releases` locally (`Downloads/ForgeSentinel/repo`).
- Reviewed README (78 capabilities, 9 groups), UPLOAD-GUIDE, tags (v0.30 → v0.83.2) and local v0.81.24 release candidate.
- Created this `AI_COLLAB.md` handoff file.
- Noted that README and UPLOAD-GUIDE versions are stale (see Open tasks).

---

## Entry template

```
### YYYY-MM-DD — <Antigravity | ChatGPT | Owner>
- What changed:
- Why:
- Files touched:
- Follow-ups / questions:
```
