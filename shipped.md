# Shipped

Part of the [Product Launch Checklist by dev.express](README.md).

These are the basics every product needs before it goes in front of people, whatever kind it is. When they are right, the product is Shipped.

Each line is marked **Agent** when it can be read from outside, so your AI agent can look for itself, or **You** when only you know the answer.

A line marked *good to have* is worth doing and does not hold you back. Every other line has to be right.

## The site answers properly

- [ ] `https` The site loads over HTTPS with a valid certificate, and the HTTP address redirects to it. **Agent**
  - To fix: Turn on HTTPS at your host and redirect HTTP to HTTPS.
- [ ] `one-address` The www and bare addresses end at the same place, one redirecting to the other. **Agent**
  - To fix: Pick www or the bare domain and redirect the other to it.
- [ ] `home-loads` The home page answers 200 in under 10 seconds. **Agent**
  - To fix: Find out why the home page is slow or failing before anything else.
- [ ] `real-404` A made-up address answers with status 404, not 200. **Agent**
  - To fix: Return a 404 status for pages that do not exist.
- [ ] `own-domain` The canonical address, `og:url` and sitemap all use this domain, not a preview address such as `*.vercel.app`, `*.netlify.app`, `*.lovable.app`, `*.replit.app` or `*.pages.dev`. **Agent**
  - To fix: Replace the preview address with your own domain in the site settings and metadata.
- [ ] `viewport` The page has a viewport meta tag. **Agent**
  - To fix: Add `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- [ ] `lang` The `<html>` tag has a `lang` attribute. **Agent** *good to have*
  - To fix: Add the page language, for example `<html lang="en">`.

## What people see when the link is shared

- [ ] `title` The page has a title of 10 to 70 characters that is not a template default ("Vite + React", "Create Next App", "React App", "Document", "Home", "My App", the builder's own name). **Agent**
  - To fix: Write a title that names the product and what it does.
- [ ] `description` The page has a meta description of 50 to 160 characters. **Agent**
  - To fix: Write one or two sentences saying what the product does and for whom.
- [ ] `og-tags` `og:title`, `og:description`, `og:image` and `og:url` are all present. **Agent**
  - To fix: Add the missing Open Graph tags to the page head.
- [ ] `share-image` `og:image` is a full address that loads, is an image, is under 5 MB and is at least 600 by 315. **Agent**
  - To fix: Point `og:image` at a real image on your own domain.
- [ ] `share-image-size` The share image is 1200 by 630. **Agent** *good to have*
  - To fix: Export the share image at 1200 by 630.
- [ ] `x-card` `twitter:card` is set to `summary_large_image`. **Agent** *good to have*
  - To fix: Add `<meta name="twitter:card" content="summary_large_image">`.
- [ ] `favicon` A favicon loads and is not the default icon of a framework or builder. **Agent**
  - To fix: Replace the default icon with your own.
- [ ] `touch-icon` An `apple-touch-icon` is present. **Agent** *good to have*
  - To fix: Add a 180 by 180 `apple-touch-icon`.

## Getting found by search

- [ ] `indexable` The home page has no `noindex`, in a meta tag or in an `X-Robots-Tag` header. **Agent**
  - To fix: Remove the `noindex` left over from development.
- [ ] `robots` `/robots.txt` answers 200 as plain text and does not block the whole site for every crawler. **Agent**
  - To fix: Add a robots.txt that allows crawling.
- [ ] `sitemap` A sitemap is at `/sitemap.xml` or named in robots.txt, it parses, its addresses are on this domain and a sample of them load. **Agent**
  - To fix: Generate a sitemap that lists your real pages.
- [ ] `sitemap-named` robots.txt has a `Sitemap:` line. **Agent** *good to have*
  - To fix: Add `Sitemap: https://yourdomain/sitemap.xml` to robots.txt.
- [ ] `canonical` The home page has a canonical link that points to itself. **Agent**
  - To fix: Add `<link rel="canonical">` with the page's own address.
- [ ] `one-h1` The home page has exactly one `<h1>`. **Agent** *good to have*
  - To fix: Keep one main heading on the page.
- [ ] `structured-data` The page has JSON-LD that parses and names a known type (Organization, WebSite, SoftwareApplication or Product). **Agent** *good to have*
  - To fix: Add JSON-LD describing the product.
- [ ] `google-search-console` The domain is added in Google Search Console and the sitemap is submitted there. **You**
  - To fix: Add the domain as a Domain property in Search Console, verify it by DNS and submit the sitemap.
- [ ] `bing-webmaster` The site is added in Bing Webmaster Tools and the sitemap is submitted. **You**
  - To fix: Add the site in Bing Webmaster Tools. It can import from Search Console in one step.
- [ ] `indexnow` An IndexNow key file is on the site and new pages are sent when they go live. **You**
  - To fix: Create an IndexNow key, put the key file at the site root and send your addresses. Bing, Yandex, Naver, Seznam and Yep take part. Google does not.

## Getting found by AI

- [ ] `reads-without-js` The raw HTML, before any script runs, already contains the title, the description and the main text of the page. **Agent** *good to have*
  - To fix: Render the main content on the server or at build time.
- [ ] `ai-crawlers` robots.txt does not block AI search crawlers by accident. List which known crawlers are let in and which are not, so you can decide. **Agent** *good to have*
  - To fix: Decide which AI crawlers you want and say so in robots.txt.
- [ ] `llms-txt` `/llms.txt` exists, is Markdown, starts with a heading and its links load. **Agent** *good to have*
  - To fix: Add an llms.txt that names the product and links its main pages. It is still a proposal, so treat it as cheap and optional.
- [ ] `markdown-version` Asking for the page as `text/markdown` returns Markdown. **Agent** *good to have*
  - To fix: Offer a Markdown version of the main pages if your host makes it easy.
- [ ] `agent-notes` If the product has an API or docs, they say how an agent should use it. **You**
  - To fix: Write a short page for agents: what the product does, how to sign in and the main calls.

## Leftovers from the build

- [ ] `placeholder-text` The page has no "Lorem ipsum", "Your Company", "John Doe", "example.com" or "TODO" left in visible text. **Agent**
  - To fix: Replace the placeholder text with real content.
- [ ] `local-links` No link, image or script on the page points to `localhost`, `127.0.0.1` or a preview address. **Agent**
  - To fix: Replace development addresses with the live ones.
- [ ] `dead-links` Links from the home page to pages on the same site all load (up to 50 are tried). **Agent**
  - To fix: Fix or remove the links that lead nowhere.
- [ ] `test-payments` No test-mode payment key (for example a Stripe key starting `pk_test_`) is in the live page. **Agent**
  - To fix: Switch payments to live keys.
- [ ] `builder-badge` No "Made with" or "Built with" badge from a builder is shown. **Agent** *good to have*
  - To fix: Remove the builder's badge if your plan allows it.
- [ ] `image-alt` Images on the home page have alt text. **Agent** *good to have*
  - To fix: Add alt text that says what each image shows.

## Things left open

- [ ] `env-file` `/.env`, `/.env.local` and `/.env.production` are not served. **Agent**
  - To fix: Stop the server from serving env files and change every key that was in them.
- [ ] `git-folder` `/.git/HEAD` and `/.git/config` are not served. **Agent**
  - To fix: Block the `.git` folder on the server.
- [ ] `secret-in-code` The page and its scripts hold no secret keys: Stripe secret keys, OpenAI or Anthropic keys, AWS access keys, GitHub tokens, a Supabase service-role key or a private key block. **Agent**
  - To fix: Move the key to the server, then revoke it and make a new one. It is already public.
- [ ] `source-maps` Script source maps are not public. **Agent** *good to have*
  - To fix: Turn off source maps for the production build.
- [ ] `security-headers` The site sends `Strict-Transport-Security`, `X-Content-Type-Options`, a `Referrer-Policy` and a rule against being framed. **Agent** *good to have*
  - To fix: Add the missing headers at your host.
- [ ] `mixed-content` Nothing on the page loads over plain HTTP. **Agent** *good to have*
  - To fix: Change the remaining `http://` addresses to `https://`.
- [ ] `database-rules` If the page talks to Supabase or Firebase straight from the browser: every table has row-level security or rules that stop one user reading another's data. **You**
  - To fix: Open your database settings, list every table and confirm each has rules. Test by reading another user's row with a normal account.
- [ ] `server-side-auth` Every action that changes data checks on the server who is asking. **You**
  - To fix: Find each API route and server action and confirm it checks the signed-in user.
- [ ] `rate-limits` Sign-up, sign-in and anything that calls a paid API have a rate limit. **You**
  - To fix: Add a rate limit to those routes and a spending cap at the provider.

## Knowing what happens after

- [ ] `analytics` A known analytics script is on the page (Google Analytics, Plausible, Fathom, PostHog, Umami, Simple Analytics, Cloudflare or Vercel analytics). **Agent** *good to have*
  - To fix: Add analytics so you can see whether anyone came.
- [ ] `page-speed` The mobile PageSpeed performance score is 70 or more. **Agent** *good to have*
  - To fix: Open the PageSpeed report and fix the top two items.
- [ ] `error-reports` Errors in the live product are reported somewhere you will see them. **You**
  - To fix: Add error reporting and trigger one test error.
- [ ] `uptime` Something checks the site is up and tells you when it is not. **You**
  - To fix: Set up an uptime check on the home page and on sign-in.
- [ ] `backups` The database is backed up and a restore has been tried once. **You**
  - To fix: Turn on backups at the database host and restore one to a scratch project.

## Mail and trust

- [ ] `spf` If the domain receives or sends mail: it has one SPF record. **Agent**
  - To fix: Add an SPF record that names your mail provider.
- [ ] `dmarc` The domain has a DMARC record. **Agent** *good to have*
  - To fix: Add a DMARC record, starting with `p=none`.
- [ ] `dkim` Mail from the product is signed with DKIM for this domain. **You**
  - To fix: Turn on DKIM at your mail provider and add the records it gives you.
- [ ] `mail-lands` A sign-up or receipt email sent from the product arrives in the inbox, not in spam. **You**
  - To fix: Send one to a Gmail and an Outlook address and look.
- [ ] `privacy-page` The home page links to a privacy policy that loads. **Agent**
  - To fix: Add a privacy policy and link it in the footer.
- [ ] `terms-page` The home page links to terms that load. **Agent** *good to have*
  - To fix: Add terms and link them in the footer.
- [ ] `contact` The site shows a way to reach a person: an email address or a contact page. **Agent** *good to have*
  - To fix: Add a contact address.
