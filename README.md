<p align="center">
  <img src="images/banner.svg" alt="Product Launch Checklist: from Grind to S-tier" width="100%">
</p>

<h4 align="center">Everything to get right before your product goes live, and what to do at every stage after.</h4>

<p align="center">
  <a href="#contributing"><img src="https://img.shields.io/badge/PRs-welcome-ff7a1a.svg?style=flat-square" alt="PRs welcome"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/licence-MIT-blue.svg?style=flat-square" alt="Licence MIT"></a>
  <a href="#use-it-with-your-ai-agent"><img src="https://img.shields.io/badge/works%20with-your%20AI%20agent-8a2be2.svg?style=flat-square" alt="Works with your AI agent"></a>
</p>

<p id="table-of-contents" align="center">
  <a href="#the-stages">Stages</a> •
  <a href="#grind-to-shipped-every-product">Grind to Shipped</a> •
  <a href="#paid-web-app">Paid web app</a> •
  <a href="#open-source-project">Open source</a> •
  <a href="#one-time-product">One-time product</a> •
  <a href="#app-you-install">App</a> •
  <a href="#tool-for-developers">Developer tool</a> •
  <a href="#promote-your-product">Promote</a> •
  <a href="#contributing">Contributing</a>
</p>

---

## The stages

Every product sits on one of seven stages. Find yours, work through its list and move up.

| | Stage | What it means | Paid products | Free products |
|---|---|---|---|---|
| 🛠 | **Grind** | Still building. Nobody else can use it yet. | | |
| 🚀 | **Shipped** | It is public and it works. | | |
| 🤝 | **First** | One person you do not know chose it. | First stranger pays | First stranger uses it |
| 🍜 | **Ramen** | Enough to keep going. | $1k to $10k a month | 1k to 10k stars, users or monthly downloads |
| 🕊 | **Freedom** | Paid: it replaces the day job. Free: it no longer rests on you alone. | $10k to $30k a month | 10k+ stars, users or monthly downloads |
| 🏆 | **Made it** | A real business, or a project thousands rely on. | $30k to $100k a month | 30k+ stars or 100k+ users |
| 👑 | **S-tier** | The top of the field. | Above $100k a month | 75k+ stars or 1M+ users |

The numbers are a shared yardstick so makers can compare notes. What anyone needs to live on is different in every country.

**Priority markers** on every item: ![high] must be right before you move on, ![medium] do it soon, ![low] worth doing when you have time.

**[⬆ back to top](#table-of-contents)**

---

## Grind to Shipped: every product

![Stage](https://img.shields.io/badge/stage-Grind%20%E2%86%92%20Shipped-ff7a1a?style=flat-square)

Whatever you are building, these have to be right before it goes in front of people. Most can be checked from outside in a few minutes. Your kind of product has a few more items of its own [further down](#pick-your-kind).

### The site answers properly

- [ ] **HTTPS everywhere:** ![high] The site loads over HTTPS with a valid certificate and the plain `http://` address redirects to it. Browsers mark HTTP pages as not secure and many visitors leave.
    * 🛠 [SSL Labs server test](https://www.ssllabs.com/ssltest/)

- [ ] **One address:** ![high] `www.yoursite.com` and `yoursite.com` end at the same place, one redirecting to the other. Two live copies split your search ranking.

    ```bash
    curl -sI http://www.yoursite.com | grep -i location
    curl -sI http://yoursite.com | grep -i location
    ```

- [ ] **Home page is fast and up:** ![high] The home page answers `200` in under a few seconds. If it is slow or failing, fix that before anything else on this list.
    * 🛠 [PageSpeed Insights](https://pagespeed.web.dev)

- [ ] **A real 404:** ![high] A made-up address like `/this-does-not-exist` answers with status `404`, not `200`. Single-page apps often get this wrong, and search engines then index empty pages.

    ```bash
    curl -s -o /dev/null -w "%{http_code}\n" https://yoursite.com/this-does-not-exist
    ```

- [ ] **Your own domain, not the preview one:** ![high] The canonical address, `og:url` and sitemap all use your domain, not `*.vercel.app`, `*.netlify.app`, `*.lovable.app`, `*.replit.app` or `*.pages.dev`. Builders leave the preview address in metadata more often than you would think.

- [ ] **Viewport tag:** ![high] Without it the page renders as a tiny desktop page on phones.

    ```html
    <meta name="viewport" content="width=device-width, initial-scale=1">
    ```

- [ ] **Page language:** ![low] Screen readers and translators use it.

    ```html
    <html lang="en">
    ```

### What people see when the link is shared

- [ ] **A real title:** ![high] 10 to 70 characters that name the product and what it does. Not a template default like "Vite + React", "Create Next App", "React App", "Document" or "Home".
- [ ] **Meta description:** ![high] 50 to 160 characters saying what it does and for whom. This is the grey text under your link in search results.
- [ ] **Open Graph tags:** ![high] `og:title`, `og:description`, `og:image` and `og:url` are all present, so the link shows a proper card on X, LinkedIn, Slack, WhatsApp and Discord.

    ```html
    <meta property="og:title" content="Your product: what it does">
    <meta property="og:description" content="One or two sentences for the person deciding whether to click.">
    <meta property="og:image" content="https://yoursite.com/og.png">
    <meta property="og:url" content="https://yoursite.com/">
    <meta name="twitter:card" content="summary_large_image">
    ```

    * 🛠 [OpenGraph.xyz preview](https://www.opengraph.xyz)
    * 🛠 [metatags.io](https://metatags.io)
    * 📖 [The Open Graph protocol](https://ogp.me)

- [ ] **Share image that loads:** ![high] `og:image` is a full `https://` address on your domain, under 5 MB and ideally 1200 by 630.
- [ ] **Large card on X:** ![medium] `twitter:card` is `summary_large_image`, as in the snippet above.
- [ ] **Your own favicon:** ![high] Not the default icon of your framework or builder. Pin the tab to see how it looks small.
    * 🛠 [RealFaviconGenerator](https://realfavicongenerator.net)
- [ ] **Apple touch icon:** ![low] A 180 by 180 icon for when someone adds the site to their home screen.

    ```html
    <link rel="apple-touch-icon" href="/apple-touch-icon.png">
    ```

**[⬆ back to top](#table-of-contents)**

### Getting found by search

- [ ] **Not set to noindex:** ![high] No `noindex` in a meta tag or an `X-Robots-Tag` header. Builders and staging setups often leave it on, and Google then ignores the whole site.

    ```bash
    curl -sI https://yoursite.com | grep -i x-robots-tag
    curl -s https://yoursite.com | grep -i noindex
    ```

- [ ] **robots.txt:** ![high] `/robots.txt` loads as plain text and does not block the whole site.

    ```text
    User-agent: *
    Allow: /

    Sitemap: https://yoursite.com/sitemap.xml
    ```

    * 📖 [Google: introduction to robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro)

- [ ] **Sitemap:** ![high] A sitemap at `/sitemap.xml` that lists your real pages on your own domain. If pages are added often, it updates itself.
    * 📖 [Google: build and submit a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)
- [ ] **Canonical link:** ![high] Each page says which address is the real one.

    ```html
    <link rel="canonical" href="https://yoursite.com/">
    ```

- [ ] **One main heading:** ![low] The home page has exactly one `<h1>`.
- [ ] **Structured data:** ![low] JSON-LD that names the product as `SoftwareApplication`, `Product`, `Organization` or `WebSite`.

    ```html
    <script type="application/ld+json">
    {
      "@context": "https://schema.org",
      "@type": "SoftwareApplication",
      "name": "Your product",
      "url": "https://yoursite.com",
      "applicationCategory": "DeveloperApplication",
      "operatingSystem": "Web"
    }
    </script>
    ```

    * 🛠 [Rich Results Test](https://search.google.com/test/rich-results)
    * 🛠 [Schema Markup Validator](https://validator.schema.org)

- [ ] **Google Search Console:** ![high] Add your domain as a Domain property, confirm it with a DNS record and submit the sitemap. This is how Google finds out you exist and how you see what people search to find you.
    * 🛠 [Google Search Console](https://search.google.com/search-console)
- [ ] **Bing Webmaster Tools:** ![medium] Add the site and submit the sitemap. It can import everything from Search Console in one step.
    * 🛠 [Bing Webmaster Tools](https://www.bing.com/webmasters)
- [ ] **IndexNow:** ![low] Tell Bing, Yandex, Naver, Seznam and Yep about new pages the moment they go live. Google does not take part.
    * 📖 [IndexNow](https://www.indexnow.org)

### Getting found by AI

- [ ] **Readable without JavaScript:** ![medium] The raw HTML already holds the title, description and main text. Many AI crawlers do not run scripts, so a blank shell that fills in later is invisible to them.

    ```bash
    curl -s https://yoursite.com | grep -i "<h1"
    ```

- [ ] **AI crawlers let in on purpose:** ![medium] Decide which AI crawlers you want (`GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`) and say so in robots.txt. Some hosts and firewalls block them by default.
- [ ] **llms.txt:** ![low] A short Markdown file at `/llms.txt` that names the product and links its main pages. It is still a proposal, so treat it as cheap and optional.
    * 📖 [llmstxt.org](https://llmstxt.org)
- [ ] **A page for agents:** ![medium] If the product has an API or docs, one page says what it does, how to sign in and the main calls, written so an agent can follow it.

**[⬆ back to top](#table-of-contents)**

### Leftovers from the build

- [ ] **No placeholder text:** ![high] No "Lorem ipsum", "Your Company", "John Doe", "example.com" or "TODO" anywhere a visitor can see.
- [ ] **No local addresses:** ![high] No link, image or script points to `localhost`, `127.0.0.1` or a preview address.

    ```bash
    curl -s https://yoursite.com | grep -Eo "(localhost|127\.0\.0\.1)[^\"']*"
    ```

- [ ] **No dead links:** ![high] Every link from the home page to your own pages loads.
    * 🛠 [W3C Link Checker](https://validator.w3.org/checklink)
- [ ] **Live payment keys:** ![high] No test-mode key (a Stripe key starting `pk_test_`) in the live page. Customers cannot pay you with a test key.
    * 📖 [Stripe go-live checklist](https://docs.stripe.com/get-started/checklist/go-live)
- [ ] **No builder badge:** ![low] Remove the "Made with" or "Built with" badge if your plan allows it.
- [ ] **Alt text on images:** ![medium] Say what each image shows. Screen readers and image search both use it.

### Nothing left open

- [ ] **Env files not served:** ![high] `/.env`, `/.env.local` and `/.env.production` return `404`. If one ever loaded, change every key that was in it.

    ```bash
    for f in .env .env.local .env.production .git/HEAD .git/config; do
      echo "$f $(curl -s -o /dev/null -w '%{http_code}' https://yoursite.com/$f)"
    done
    ```

- [ ] **.git folder not served:** ![high] `/.git/HEAD` and `/.git/config` return `404`. A served `.git` folder hands out your whole source code.
- [ ] **No secret keys in the page:** ![high] No Stripe secret keys, OpenAI or Anthropic keys, AWS access keys, GitHub tokens, Supabase service-role keys or private keys in the page or its scripts. If one is there, move it to the server, then revoke it and make a new one. It is already public.
    * 🛠 [Gitleaks](https://github.com/gitleaks/gitleaks)
- [ ] **Database rules:** ![high] If the browser talks to Supabase or Firebase directly, every table has row-level security or rules that stop one user reading another's data. Test it by reading another user's row with a normal account.
    * 📖 [Supabase: row level security](https://supabase.com/docs/guides/database/postgres/row-level-security)
    * 📖 [Firebase security rules](https://firebase.google.com/docs/rules)
- [ ] **Server-side checks:** ![high] Every action that changes data checks on the server who is asking. Hiding a button is not a check.
- [ ] **Rate limits:** ![high] Sign-up, sign-in and anything that calls a paid API have a rate limit, and the paid API has a spending cap. One script can run up a bill overnight.
- [ ] **Security headers:** ![medium] `Strict-Transport-Security`, `X-Content-Type-Options`, a `Referrer-Policy` and a rule against being framed.
    * 🛠 [securityheaders.com](https://securityheaders.com)
- [ ] **No public source maps:** ![low] Turn them off for the production build.
- [ ] **No mixed content:** ![medium] Nothing on the page loads over plain `http://`.

**[⬆ back to top](#table-of-contents)**

### Knowing what happens after

- [ ] **Analytics:** ![high] You can see whether anyone came and where from.
    * 🛠 [Plausible](https://plausible.io) · [Umami](https://umami.is) · [PostHog](https://posthog.com) · [Google Analytics](https://analytics.google.com)
- [ ] **Error reports:** ![high] Errors in the live product reach you. Trigger one test error to be sure.
    * 🛠 [Sentry](https://sentry.io)
- [ ] **Uptime check:** ![medium] Something checks the home page and sign-in and tells you when they are down.
    * 🛠 [UptimeRobot](https://uptimerobot.com) · [Better Stack](https://betterstack.com)
- [ ] **Backups that restore:** ![high] The database is backed up and you have restored one to a scratch project at least once.
- [ ] **Mobile speed:** ![medium] A PageSpeed performance score of 70 or more on mobile. Fix the top two items the report lists.
    * 🛠 [PageSpeed Insights](https://pagespeed.web.dev)

### Mail and trust

- [ ] **SPF:** ![high] If the domain sends or receives mail, it has exactly one SPF record naming your mail provider.
- [ ] **DKIM:** ![high] Mail from the product is signed for your domain. Your mail provider gives you the records.
- [ ] **DMARC:** ![medium] Start with `p=none` and tighten it once reports look clean.

    ```text
    _dmarc.yoursite.com  TXT  "v=DMARC1; p=none; rua=mailto:dmarc@yoursite.com"
    ```

    * 🛠 [MXToolbox](https://mxtoolbox.com)
- [ ] **Mail lands in the inbox:** ![high] Send a sign-up or receipt email to a Gmail and an Outlook address and look. Spam folder means your SPF, DKIM or DMARC needs work.
    * 🛠 [mail-tester](https://www.mail-tester.com)
- [ ] **Privacy policy:** ![high] Linked from the home page footer.
- [ ] **Terms:** ![medium] Linked from the footer next to privacy.
- [ ] **A way to reach you:** ![medium] An email address or a contact page.

**[⬆ back to top](#table-of-contents)**

---

## Pick your kind

Each kind of product has a few Grind items of its own, then its own list for every stage after Shipped.

### Paid web app

![Paid web app](https://img.shields.io/badge/counts-money%20a%20month-2ea44f?style=flat-square)

- [ ] **One sentence:** ![high] Say what it does and who it is for. If you cannot, cut features until you can.
- [ ] **Sign up without you:** ![high] A stranger can sign up and reach the product with nothing done by hand.
- [ ] **A price on the pricing page:** ![high] Not "contact us". People who cannot see a price leave.
- [ ] **Live checkout:** ![high] The pay button reaches a live payment page, not a test one.
- [ ] **A ship date:** ![medium] Pick one and tell one person.

**Next:** [Shipped to First](kinds/paid-web-app.md#shipped-to-first) › [First to Ramen](kinds/paid-web-app.md#first-to-ramen) › [Ramen to Freedom](kinds/paid-web-app.md#ramen-to-freedom) › [Freedom to Made it](kinds/paid-web-app.md#freedom-to-made-it) › [Made it to S-tier](kinds/paid-web-app.md#made-it-to-s-tier)

### Open source project

![Open source](https://img.shields.io/badge/counts-GitHub%20stars-2ea44f?style=flat-square)

- [ ] **The top of the README does the work:** ![high] What it is, one install command and a small example that runs.
- [ ] **A licence file:** ![high] Without one, nobody can legally use your code.
    * 🛠 [choosealicense.com](https://choosealicense.com)
- [ ] **A release:** ![high] A tagged release, or the package published where people install it.
- [ ] **Repo details filled in:** ![medium] A description, topics and a social preview image in the repo settings.
- [ ] **A screenshot or recording:** ![medium] In the README, near the top.
- [ ] **Works on a clean machine:** ![high] Follow your own README on a fresh machine or container.

**Next:** [Shipped to First](kinds/open-source.md#shipped-to-first) › [First to Ramen](kinds/open-source.md#first-to-ramen) › [Ramen to Freedom](kinds/open-source.md#ramen-to-freedom) › [Freedom to Made it](kinds/open-source.md#freedom-to-made-it) › [Made it to S-tier](kinds/open-source.md#made-it-to-s-tier)

### One-time product

A template, a starter kit or a course.

![One-time product](https://img.shields.io/badge/counts-money%20a%20month-2ea44f?style=flat-square)

- [ ] **What the buyer ends up with:** ![high] One sentence.
- [ ] **Show what is inside:** ![high] A preview, a demo or a contents list on the page.
- [ ] **A price and a live buy button:** ![high]
- [ ] **Delivery without you:** ![high] After paying, the buyer gets the product with nothing sent by hand.
- [ ] **Refund line:** ![medium] One sentence on refunds next to the price.

**Next:** [Shipped to First](kinds/one-time-product.md#shipped-to-first) › [First to Ramen](kinds/one-time-product.md#first-to-ramen) › [Ramen to Freedom](kinds/one-time-product.md#ramen-to-freedom)

### App you install

Mac, phone, desktop or browser extension.

![App](https://img.shields.io/badge/counts-users%20or%20money-2ea44f?style=flat-square)

- [ ] **Installs without warnings:** ![high] In the store, or a public download that opens cleanly (signed and notarised on a Mac).
- [ ] **A proper listing:** ![high] A clear name, a one-line description, real screenshots and your own icon.
- [ ] **A page on your domain:** ![high] That passes the list above and links to the install.
- [ ] **Privacy details:** ![high] What the app collects, linked from the store listing. Stores reject apps without it.
- [ ] **Buying without you:** ![high] If it is paid, the price is shown and a stranger can buy.

**Next:** [Shipped to First](kinds/app.md#shipped-to-first) › [First to Ramen](kinds/app.md#first-to-ramen) › [Ramen to Freedom](kinds/app.md#ramen-to-freedom)

### Tool for developers

A package, a CLI, an API or an MCP server.

![Developer tool](https://img.shields.io/badge/counts-downloads%20a%20month-2ea44f?style=flat-square)

- [ ] **Published where developers look:** ![high] npm, PyPI, a container registry or a public address for an API or MCP server.
- [ ] **A five-minute quickstart:** ![high] One install command and one example that runs as written.

    ```bash
    npm install your-tool
    npx your-tool init
    ```

- [ ] **Works on a clean machine:** ![high] Follow the quickstart in a fresh container.
- [ ] **A version number:** ![medium] And a line on what may still change before 1.0.
- [ ] **A licence or API terms:** ![high]
- [ ] **Helpful errors:** ![medium] Every error says what went wrong and what to do next.

**Next:** [Shipped to First](kinds/developer-tool.md#shipped-to-first) › [First to Ramen](kinds/developer-tool.md#first-to-ramen) › [Ramen to Freedom](kinds/developer-tool.md#ramen-to-freedom)

**[⬆ back to top](#table-of-contents)**

---

## Use it with your AI agent

Paste this into the agent you build with and fill in the two blanks:

```text
Read https://github.com/meSingh/product-launch-checklist
My product is at ______. It is a ______ (paid web app, open source project, one-time product, app or developer tool).
Work out which stage it is at, then go through the list for the next stage.
Check every item you can see from outside yourself. Ask me about the rest.
Then tell me the three things to do first.
```

## Promote your product

![Coming next](https://img.shields.io/badge/status-coming%20next-ff7a1a?style=flat-square)

Where to post, what to say and how to keep people coming back, for every kind and every stage. **Watch** this repo to hear when it lands.

---

## Contributing

If something is wrong, out of date or missing, open an issue or send a pull request. Keep each stage list short: if you add an item, say which one it replaces.

If this helped, a star helps other makers find it.

## Licence

[MIT](LICENSE.md)

**[⬆ back to top](#table-of-contents)**

[low]: images/low.svg
[medium]: images/medium.svg
[high]: images/high.svg
