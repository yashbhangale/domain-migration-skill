---
name: domain-migration-skill
description: Plan or execute a website move from one domain to another. Use when a live site needs a new hostname, DNS and TLS staging, permanent URL redirects, search-engine migration, or a phased move of related subdomains across hosting providers.
---

# Migrate a website to a new domain

Track the old and new domains, the production site, the authoritative DNS provider, and which hostnames are approved to move. Treat the registrar, DNS provider, web host, redirect layer, and application as separate roles. A DNS alias routes traffic, while an HTTP redirect tells browsers and crawlers that a URL moved.

## 1. Identify the live setup and access

- Verify the actual origin from live DNS and HTTP responses, the hosting account, and the deployed commit or artifact. Record the production project, deployment branch, authoritative zone, proxy status, certificate coverage, and redirect layer.
- Inventory the apex, `www`, and each in-scope subdomain. Record its target, purpose, current response, and access controls. Identify mail, verification records, SaaS integrations, and private applications before changing any shared DNS settings.
- Build the old-to-new URL map from live sitemaps, existing redirects, analytics, Search Console exports, and known backlinks. Flag changed slugs and retired pages explicitly. Keep the path and query string when they still have the same meaning.
- For a planning request, stop after the inventory, proposed changes, and access gaps. For execution, use the authority already granted for this move. Confirm the account, team, project, and zone through read-only commands before making production changes. Use only the permissions needed for the work. Keep tokens, keys, and private exports out of chat, logs, and commits.

## 2. Select and configure the tools

Use the official CLI, API, or dashboard supported by the specific product and account plan. Prefer the provider's browser sign-in or an existing credential store and use scoped credentials where supported. A CLI may manage deployments while domain binding, DNS, forwarding, or TLS requires a separate API permission or a dashboard action.

Read the provider guidance that matches the live setup.

- [Registrars, shared hosting, and control panels](references/registrars-and-shared-hosting.md) covers Hostinger, GoDaddy, Bluehost, HostGator, Namecheap, Porkbun, Squarespace Domains, SiteGround, DreamHost, IONOS, OVHcloud, Kinsta, WP Engine, Cloudways, cPanel, and Plesk.
- [Managed deployment platforms](references/managed-platforms.md) covers Netlify, Vercel, GitHub Pages, GitLab Pages, Cloudflare Pages and Workers, AWS Amplify and CloudFront, Firebase Hosting and App Hosting, Google Cloud Run, Azure Static Web Apps and App Service, Render, Railway, DigitalOcean App Platform, Fly.io, and Heroku.
- [Website and commerce builders](references/site-builders.md) covers WordPress.com, self-hosted WordPress, Shopify, BigCommerce, Wix, Squarespace, Webflow, Google Sites, and Blogger.
- [DNS, tunnels, and search tooling](references/dns-and-edge.md) covers Cloudflare DNS, redirects and Tunnel, Route 53, Google Cloud DNS, Azure DNS, and Google Search Console.

For another provider or a different product from the same company, find its official custom-domain and TLS documentation. Check available operations with a read-only list or inspection call. For self-managed hosting, use the existing reverse proxy or ingress and confirm the server or cluster context first. If a required operation is dashboard-only, tell the operator the exact action and value, then verify the result through DNS and HTTP.

A site move usually keeps the current registrar and authoritative DNS provider. If the scope includes changing nameservers, prepare and compare the entire replacement zone, including mail, verification, CAA, child delegations, and DNSSEC. Use the providers' delegation and DNSSEC procedures and verify resolution before retiring the old zone. Treat a registrar transfer as a separate operation.

## 3. Stage and cut over

1. Save the current DNS records, host bindings, redirects, and previous deploy or config revision for rollback. Use the actual deploy system's source of truth. A push to a watched branch may deploy immediately.
2. Add the destination hostname to the production project or the approved replacement origin. Follow the provider's verification and DNS instructions for the apex and any applicable aliases. Stage the new domain alongside the old one when the platform supports it. If the platform supports only one custom domain, prepare a separate HTTPS redirect layer for the old host before switching the binding.
3. Confirm DNS from public resolvers and verify certificate coverage and normal HTTPS responses on the destination. Keep the old host's certificate valid so HTTPS requests can receive a redirect. Follow the provider's proxy requirements for certificate issuance and origin validation.
4. Prepare the destination's self-referencing canonicals, sitemap, robots rules, internal links, and public metadata. Check assets, API routes, forms, and callbacks on the new host. Preserve existing site content and URLs when the domain move is the only requested change. Remove any staging-only `noindex` or crawl blocks on the live destination as part of cutover.
5. Once the destination is healthy, make it primary and activate `301` or `308` redirects for the approved source website hosts. Map each old URL to its matching new URL, including valid deep links. Use a direct hop when possible and test HTTP, HTTPS, apex, and `www` as applicable. Keep genuinely removed pages on an appropriate `404` or `410` when there is no replacement. Review API endpoints separately before redirecting methods that carry request bodies or credentials.
6. Move application subdomains independently. Bring up the new name alongside the old, preserve applicable access policies, and check trusted hosts, cookies, OAuth callbacks, CORS, webhooks, WebSockets, and app clients as relevant. Validate signed-in workflows before changing client defaults or retiring a working endpoint. Record any baseline failures separately from cutover regressions.

## 4. Verify, tell search engines, and retain the old domain

- Check actual responses with `dig` and `curl`. Capture each source status and `Location`, then confirm that the destination returns the expected page with valid TLS and the expected canonical. Test representative deep links, query strings, legacy exceptions, the sitemap and robots file, and an out-of-scope subdomain. A provider's successful API response only confirms that it accepted the change.
- For Google, verify ownership of the old and new properties under the same account. After redirects work, submit **Change of Address** from the old site when eligible, then submit the new sitemap. Review moved subdomains and verified variants individually. Monitor indexing, crawl errors, search performance, and leading landing pages. Retain old DNS, TLS, and redirects for at least one year. Keep them longer while important old links or clients still rely on them. [Google site-move guide](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes) · [Change of Address](https://support.google.com/webmasters/answer/9370220)
- If the destination fails its checks, keep the old entry point live or restore its last good deploy, domain binding, and routing together. Stop advancing the rollout until the target is healthy. Account for cached permanent redirects when recovering, since some clients will continue to reach the new hostname.
- Summarize the exact domains and records changed, test results, known exceptions, and remaining operator actions. Mark the application and search handoffs complete only when their checks pass.
