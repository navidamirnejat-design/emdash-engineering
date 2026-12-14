# EmDash Engineering

EmDash on Astro: Portable Text, sandboxed plugins with capabilities, Cloudflare or Node.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Format](https://img.shields.io/badge/format-SKILL.md-blue)
![Language](https://img.shields.io/badge/language-English%20%2F%20فارسی-blue)
![Updated](https://img.shields.io/badge/updated-December%202026-purple)
![Pack](https://img.shields.io/badge/pack-product--cms--skills-orange)

> **در یک نگاه:** ام‌دش: کالکشن، Portable Text، پلاگین سندباکس‌شده و استقرار روی Cloudflare یا Node.

## Why this exists

EmDash is a full-stack TypeScript CMS built on Astro. It takes WordPress's admin/content/plugin model and rebuilds it on a typed schema, Portable Text, Astro rendering, and **sandboxed plugins with declared capabilities**. It runs on Cloudflare (D1 + R2 + Workers) or Node (SQLite/Postgres), and is MIT licensed.

## When to use it

- Building a content site, blog, marketing site, or small storefront on EmDash.
- Modeling collections/fields, Portable Text, taxonomies, menus, widgets, layouts.
- Building a sandboxed or native plugin.
- Porting a WordPress theme/plugin or importing content.
- Deploying to Cloudflare or Node.
- Auditing plugin security, capabilities, uploads, or performance.
- Choosing between EmDash, WordPress, Payload, Directus, and static Astro.

## What it covers

- Non-negotiables
- Stack baseline
- Build workflow
- Content modeling
- Plugins and capabilities
- Security
- Performance
- Internationalization and RTL
- Deployment and operations
- WordPress migration and porting
- Productization and marketplace notes
- Common pitfalls

## How an agent uses it

This is an operating procedure, not a checklist dump. Given a real project, the agent will:

1. Ask the intake questions it cannot infer from the repository.
2. Propose architecture and a file tree before writing files.
3. Build in slices, with lint and tests after each slice.
4. Finish against the definition of done below and report what is still open.

## Definition of done

- [ ] Admin user created; setup routes closed; passkeys/2FA/OAuth configured.
- [ ] Roles and capabilities reviewed; sandbox enabled; native plugins vetted.
- [ ] `allowedHosts` minimal; secrets in platform store.
- [ ] Uploads validated/stored in R2/S3; served safely.
- [ ] Rate limits, CORS, security headers, HTTPS.
- [ ] Route/object caching configured; images optimized.
- [ ] Persian/RTL and locales verified; slugs/fallbacks correct.
- [ ] Backups (DB + media + secrets) restore-tested.
- [ ] Migrations tested; deploy/rollback documented.
- [ ] Advisories subscribed; version pinned; upgrade procedure documented.
- [ ] Handoff docs: roles, publish flow, plugins, backups, support.

## Install

```bash
# Shared agent skills directory
git clone https://github.com/navidamirnejat-design/emdash-engineering.git ~/.agents/skills/emdash-engineering

# Claude Code
git clone https://github.com/navidamirnejat-design/emdash-engineering.git ~/.claude/skills/emdash-engineering
```

Start a new session so the skill is discovered. To update later:

```bash
git -C ~/.agents/skills/emdash-engineering pull
```

## Use it

Ask naturally — the skill description contains Persian and English triggers:

- یک سایت EmDash با کالکشن و قالب سفارشی بساز
- برای EmDash یک پلاگین سندباکس‌شده با capability بنویس
- این سایت EmDash را برای استقرار روی Cloudflare آماده کن

Or name it explicitly: *"Use the `emdash-engineering` skill on this project."*

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — this is what the agent loads |
| `CHANGELOG.md` | Version history and behavior changes |
| `LICENSE` | MIT |

## Related skills

- [`payload-cms-engineering`](https://github.com/navidamirnejat-design/payload-cms-engineering) — Payload CMS Engineering
- [`wordpress-theme-engineering`](https://github.com/navidamirnejat-design/wordpress-theme-engineering) — WordPress Theme Engineering
- [`cms-engineering`](https://github.com/navidamirnejat-design/cms-engineering) — CMS Engineering

Part of the [`product-cms-skills`](https://github.com/navidamirnejat-design/product-cms-skills) pack.

## License

MIT © 2026 [Navid Amirnejat](https://github.com/navidamirnejat-design)
