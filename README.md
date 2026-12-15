# Domain Migration Skill

A reusable AI agent skill for moving a live website to a new domain. It covers provider discovery, DNS and HTTPS staging, permanent redirects, SEO, and phased subdomain moves.

## Use it

Clone this repository and point your agent at [`SKILL.md`](./SKILL.md), or copy the folder into the skills directory supported by your agent.

```sh
git clone https://github.com/yashbhangale/domain-migration-skill.git
```

Try this read-only request.

> Use the domain migration skill to plan the move from `old.example` to `new.example`. Identify the live host and DNS provider, list the access you need, and show how you would verify the redirect and roll back the change.

To carry out a move, specify the production project, the domains and subdomains in scope, and the changes the agent is authorized to apply. Sign in to the relevant provider tools on the machine running the agent. The skill includes setup guidance for Netlify, Vercel, Cloudflare, GitHub Pages, Route 53, and self-managed hosting. It also explains which Google Search Console step requires the dashboard.

## What to expect

- A map of existing URLs and their destinations, including exceptions.
- A staged cutover with HTTPS, redirect, and application checks.
- A record of what moved, what still needs validation, and how to roll back.
