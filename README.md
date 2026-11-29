<div align="center">

# 🔎 ReverseScope

**Reverse-engineer a website from its front-end code — right in your browser.**

Paste a page's HTML and JavaScript and ReverseScope reconstructs the system behind it: the tech stack, the
hidden API routes, the secrets leaked into the front end — and then **rebuilds a draft of the app itself**:
an architecture blueprint, a working API client, an OpenAPI spec and a server stub.

![Dependencies](https://img.shields.io/badge/dependencies-zero-brightgreen)
![Runs](https://img.shields.io/badge/runs-100%25%20in%20your%20browser-38bdf8)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

**[▶ Live demo](https://rhizzyxvaici171-cloud.github.io/reversescope/)**

</div>

---

## What it does

Point it at an app's front-end and it works in two stages.

### 1. Analyze

- **Tech stack** — fingerprints ~28 frameworks, libraries and services (Next.js, React, Vue, Angular, Svelte,
  WordPress, Shopify, Stripe, Firebase, Supabase, Sentry, GraphQL, analytics…).
- **API & endpoint map** — pulls routes out of `fetch`, `axios` and `XMLHttpRequest` calls and string literals,
  classifies each as API / page / asset, and **flags the sensitive ones** (`/admin`, `/internal`,
  `/payments/refund`, `.env`, `/graphql`…).
- **Secrets & keys** — detects AWS keys, Google API keys, Stripe live/publishable keys, GitHub and Slack tokens,
  private-key blocks, Sentry DSNs, generic hardcoded secrets — and **decodes any JWT** to show its claims
  (the sample's token reveals `role: admin`).
- **External hosts, forms** (with password-field flags) and **disallowed paths** from `robots.txt` / `sitemap.xml`.

### 2. Reconstruct

From that evidence, ReverseScope rebuilds a **draft of the system** — not just a report:

- **🏗️ Architecture blueprint** — a generated diagram: the client (with its stack) wired to every recovered API
  route, colour-coded by severity, with the external services it talks to.
- **API client (JS)** — real `fetch` functions (`getProducts()`, `createPaymentsRefund(body)`…) with the HTTP
  method inferred and the sensitive routes flagged in comments.
- **OpenAPI 3.0 spec** — every recovered path and method, ready to import into Postman, Swagger or a codegen.
- **Express server stub** — a skeleton that implements the same routes, ready to flesh out.

Everything is copyable with one click.

## Why paste instead of a URL?

A web page **cannot fetch other websites** — the browser's same-origin / CORS policy blocks it, and routing your
target URLs through a third-party proxy would leak them. So ReverseScope works on source **you** provide:

> Open the target, use **View Source** (`Ctrl+U`) or **DevTools → Sources**, and paste the HTML and any `.js`
> bundles. You can paste several files at once.

The upside: **everything runs locally in your browser. Nothing you paste is ever uploaded.**

## Try it in 10 seconds

Open the [live demo](https://rhizzyxvaici171-cloud.github.io/reversescope/) and click **Load sample target** —
it reconstructs a deliberately-leaky `ShopFront` storefront so you can see the whole pipeline at once.

## Run it locally

It's a single, dependency-free HTML file.

```bash
git clone https://github.com/rhizzyxvaici171-cloud/reversescope
cd reversescope
# just open index.html — or serve it:
python -m http.server 8000   # then visit http://localhost:8000
```

## Safety & scope

ReverseScope performs **passive analysis of front-end code you already have**. It sends no requests to the
target, runs no exploits and tries no credentials — it only reads what the site itself ships to the browser.

Its reconstruction is a **draft inferred from front-end evidence, not a verified copy** of the real system:
paths and HTTP methods are best-guess. Only analyze applications you own or are authorized in writing to test.

## Related

ReverseScope is the browser companion to **[ScopeHound](https://github.com/rhizzyxvaici171-cloud/scopehound)** —
the scope-locked recon CLI whose `--reverse-engineer` mode does the same reconstruction across a live, authorized
engagement.

## License

MIT © Rhizzy X Vaici
