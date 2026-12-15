# Domain Migration Skill

A reusable AI agent skill for moving a live website to a new domain. It covers provider discovery, DNS and HTTPS staging, permanent redirects, SEO, and phased subdomain moves.

## Use it

Clone this repository and point your agent at [`SKILL.md`](./SKILL.md), or copy the folder into the skills directory supported by your agent.

```sh
git clone https://github.com/yashbhangale/domain-migration-skill.git
```

Try this read-only request.

> Use the domain migration skill to plan the move from `old.example` to `new.example`. Identify the live host and DNS provider, list the access you need, and show how you would verify the redirect and roll back the change.

To carry out a move, specify the production project, the domains and subdomains in scope, and the changes the agent is authorized to apply. Sign in to the relevant provider tools on the machine running the agent.

## Provider guides

- [Registrars and shared hosting](references/registrars-and-shared-hosting.md) includes Hostinger, GoDaddy, Bluehost, Namecheap, Porkbun, SiteGround, IONOS, and hosting panels.
- [Deployment platforms](references/managed-platforms.md) includes Netlify, Vercel, GitHub Pages, Cloudflare Pages, AWS, Firebase, Azure, Render, Railway, Heroku, and more.
- [Website and commerce builders](references/site-builders.md) includes WordPress, Shopify, Wix, Squarespace, and Webflow.
- [DNS, tunnels, and search](references/dns-and-edge.md) includes Cloudflare, Route 53, Google Cloud DNS, Azure DNS, and Search Console.

## What to expect

- A map of existing URLs and their destinations, including exceptions.
- A staged cutover with HTTPS, redirect, and application checks.
- A record of what moved, what still needs validation, and how to roll back.
