<p align="center">
  <img src="images/banner.svg" alt="Product Launch Checklist by dev.express" width="100%">
</p>

<p align="center">
  <a href="#where-is-your-product-right-now">Your stage</a> •
  <a href="#is-your-product-ready-for-people">Ready for people?</a> •
  <a href="#what-are-you-building">What are you building?</a> •
  <a href="#check-it-with-your-ai-agent">With your AI agent</a> •
  <a href="#getting-the-word-out">Getting the word out</a>
</p>

<p align="center">
  <a href="#help-make-this-list-better"><img src="https://img.shields.io/badge/PRs-welcome-ff7a1a.svg?style=flat-square" alt="PRs welcome"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/licence-MIT-blue.svg?style=flat-square" alt="Licence MIT"></a>
</p>

<br>

<p align="center"><img src="images/dividers/divider.svg" width="100%" alt=""></p>

## Where is your product right now?

Every product climbs the same seven steps. Find the one you are on and open its list.

<p align="center">
  <a href="#is-your-product-ready-for-people"><img src="images/stages/1-grind.svg" width="13%" alt="1 Grind: still building"></a>
  <a href="#what-are-you-building"><img src="images/stages/2-shipped.svg" width="13%" alt="2 Shipped: live and working"></a>
  <a href="#what-are-you-building"><img src="images/stages/3-first.svg" width="13%" alt="3 First: a stranger chose it"></a>
  <a href="#what-are-you-building"><img src="images/stages/4-ramen.svg" width="13%" alt="4 Ramen: 1k users or $1k a month"></a>
  <a href="#what-are-you-building"><img src="images/stages/5-freedom.svg" width="13%" alt="5 Freedom: 10k users or $10k a month"></a>
  <a href="#what-are-you-building"><img src="images/stages/6-made-it.svg" width="13%" alt="6 Made it: 100k users or $30k a month"></a>
  <a href="#what-are-you-building"><img src="images/stages/7-s-tier.svg" width="13%" alt="7 S-tier: 1M users or $100k a month"></a>
</p>

| Step | You are here when | If you charge | If it is free |
|---|---|---|---|
| **1. Grind** | You are still building and nobody else can use it yet. | | |
| **2. Shipped** | Anyone can open it and it works. | | |
| **3. First** | Someone you have never met chose it. | They paid | They use it, star it or install it |
| **4. Ramen** | It earns enough to keep going. | $1k to $10k a month | 1k to 10k users, stars or monthly downloads |
| **5. Freedom** | It replaces your day job, or no longer rests on you alone. | $10k to $30k a month | 10k+ users, stars or monthly downloads |
| **6. Made it** | It is a real business, or thousands rely on it. | $30k to $100k a month | 100k+ users or 30k+ stars |
| **7. S-tier** | It is one of the best known in its field. | Over $100k a month | 1M+ users or 75k+ stars |

<sub>The numbers give makers a common yardstick. What anyone needs to live on is different in every country.</sub>

<br>

<p align="center"><img src="images/dividers/divider.svg" width="100%" alt=""></p>

## Is your product ready for people?

<img src="images/stages/1-grind.svg" width="64" align="left" alt="Step 1"> **Step 1 to 2: Grind to Shipped.** Whatever you built, get these right before strangers see it. Most take a few minutes to check.

<br clear="left">

![high] Do it before you go live &nbsp;&nbsp; ![medium] Do it soon after &nbsp;&nbsp; ![low] Nice to have

<br>

### Does your site load properly?

- [ ] **Your site opens on `https://` with the padlock.** ![high]<br>
  Typing the plain `http://` address takes people to the secure one. Browsers warn visitors away from sites without it.<br>
  🛠 [SSL Labs](https://www.ssllabs.com/ssltest/)

- [ ] **With or without `www`, people end up in the same place.** ![high]<br>
  Pick one and send the other to it. Two live copies split your search ranking.

  ```bash
  curl -sI http://www.yoursite.com | grep -i location
  ```

- [ ] **Your home page opens in a couple of seconds.** ![high]<br>
  If it is slow or broken, fix that before anything else here.<br>
  🛠 [PageSpeed Insights](https://pagespeed.web.dev)

- [ ] **A page that does not exist shows a proper "not found".** ![high]<br>
  It should answer with a `404`, not a blank page that says `200`. Otherwise Google lists empty pages under your name.

  ```bash
  curl -s -o /dev/null -w "%{http_code}\n" https://yoursite.com/no-such-page
  ```

- [ ] **Everything points to your own domain.** ![high]<br>
  Not the preview address your host gave you, like `yourapp.vercel.app`, `.netlify.app`, `.lovable.app`, `.replit.app` or `.pages.dev`. Check your canonical link, `og:url` and sitemap.

- [ ] **It looks right on a phone.** ![high]<br>
  Without this one tag, phones show a shrunk desktop page.

  ```html
  <meta name="viewport" content="width=device-width, initial-scale=1">
  ```

- [ ] **The page says what language it is in.** ![low]<br>
  `<html lang="en">` helps screen readers and translation.

<br>

### How does your link look when someone shares it?

- [ ] **The browser tab shows your product's name and what it does.** ![high]<br>
  10 to 70 characters. Not "Vite + React", "Create Next App", "React App" or "Home".

- [ ] **Search results show a sentence about your product.** ![high]<br>
  That is your meta description: 50 to 160 characters on what it does and who it is for.

- [ ] **A shared link shows a proper card with a title, text and image.** ![high]<br>
  On X, LinkedIn, Slack, WhatsApp and Discord.

  ```html
  <meta property="og:title" content="Your product: what it does">
  <meta property="og:description" content="One or two sentences for the person deciding whether to click.">
  <meta property="og:image" content="https://yoursite.com/og.png">
  <meta property="og:url" content="https://yoursite.com/">
  <meta name="twitter:card" content="summary_large_image">
  ```

  🛠 [OpenGraph.xyz](https://www.opengraph.xyz) · [metatags.io](https://metatags.io)

- [ ] **The share image loads and is the right size.** ![high]<br>
  A full `https://` address on your domain, 1200 by 630, under 5 MB.

- [ ] **The browser tab shows your own icon.** ![high]<br>
  Not the default one from your framework or builder.<br>
  🛠 [RealFaviconGenerator](https://realfavicongenerator.net)

- [ ] **Saving it to a phone's home screen shows your icon.** ![low]<br>
  Add a 180 by 180 `apple-touch-icon`.

<br>

### Can Google find you?

- [ ] **Your site is not hidden from search.** ![high]<br>
  Builders and staging setups often leave a `noindex` switched on. With it, Google ignores the whole site.

  ```bash
  curl -s https://yoursite.com | grep -i noindex
  curl -sI https://yoursite.com | grep -i x-robots-tag
  ```

- [ ] **Search engines are allowed in.** ![high]<br>
  `/robots.txt` loads and does not block the site.

  ```text
  User-agent: *
  Allow: /

  Sitemap: https://yoursite.com/sitemap.xml
  ```

- [ ] **There is a list of your pages for search engines.** ![high]<br>
  A sitemap at `/sitemap.xml` with your real pages on your own domain.<br>
  📖 [Google: build a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)

- [ ] **Each page says which address is the real one.** ![high]

  ```html
  <link rel="canonical" href="https://yoursite.com/">
  ```

- [ ] **Google knows your site exists.** ![high]<br>
  Add your domain to Google Search Console and submit the sitemap. It also shows what people search to find you.<br>
  🛠 [Google Search Console](https://search.google.com/search-console)

- [ ] **Bing knows too.** ![medium]<br>
  Bing Webmaster Tools can copy everything from Search Console in one step.<br>
  🛠 [Bing Webmaster Tools](https://www.bing.com/webmasters)

- [ ] **Search engines can tell what your product is.** ![low]<br>
  A small block of structured data describing it.

  ```html
  <script type="application/ld+json">
  { "@context": "https://schema.org", "@type": "SoftwareApplication",
    "name": "Your product", "url": "https://yoursite.com",
    "applicationCategory": "DeveloperApplication", "operatingSystem": "Web" }
  </script>
  ```

  🛠 [Rich Results Test](https://search.google.com/test/rich-results)

<br>

### Can ChatGPT and other AI tools find you?

- [ ] **Your words are there before any JavaScript runs.** ![medium]<br>
  Many AI crawlers read the raw HTML only. If your page fills in later, they see a blank page.

  ```bash
  curl -s https://yoursite.com | grep -i "<h1"
  ```

- [ ] **You chose which AI crawlers may read your site.** ![medium]<br>
  `GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot` and `Google-Extended` are named in robots.txt the way you want. Some hosts block them by default.

- [ ] **An `llms.txt` points AI tools to your main pages.** ![low]<br>
  Short and cheap to add.<br>
  📖 [llmstxt.org](https://llmstxt.org)

- [ ] **If you have an API, one page explains it to an agent.** ![medium]<br>
  What it does, how to sign in and the main calls.

<br>

### Did anything from development get left behind?

- [ ] **No "Lorem ipsum", "John Doe", "example.com" or "TODO" anywhere people can see.** ![high]

- [ ] **Nothing points to `localhost` or a preview address.** ![high]

  ```bash
  curl -s https://yoursite.com | grep -Eo "(localhost|127\.0\.0\.1)[^\"']*"
  ```

- [ ] **Every link on your home page goes somewhere.** ![high]<br>
  🛠 [W3C Link Checker](https://validator.w3.org/checklink)

- [ ] **Your checkout takes real money.** ![high]<br>
  No Stripe test key (`pk_test_`) on the live site.<br>
  📖 [Stripe go-live checklist](https://docs.stripe.com/get-started/checklist/go-live)

- [ ] **The builder's "Made with" badge is gone.** ![low]<br>
  If your plan allows it.

- [ ] **Images describe themselves.** ![medium]<br>
  Alt text on every image, for screen readers and image search.

<br>

### Is anything exposed that shouldn't be?

- [ ] **Your `.env` files cannot be downloaded.** ![high]<br>
  If one ever could, change every key that was in it.

  ```bash
  for f in .env .env.local .env.production .git/HEAD .git/config; do
    echo "$f $(curl -s -o /dev/null -w '%{http_code}' https://yoursite.com/$f)"
  done
  ```

- [ ] **Your `.git` folder cannot be downloaded.** ![high]<br>
  If it can, anyone can download your whole source code.

- [ ] **No secret keys are in the page or its scripts.** ![high]<br>
  Stripe secret keys, OpenAI or Anthropic keys, AWS keys, GitHub tokens, Supabase service-role keys. If you find one, move it to the server, then revoke it and make a new one.<br>
  🛠 [Gitleaks](https://github.com/gitleaks/gitleaks)

- [ ] **One user cannot read another user's data.** ![high]<br>
  If your app talks to Supabase or Firebase from the browser, every table has row-level security or rules. Try reading someone else's row with a normal account.<br>
  📖 [Supabase row level security](https://supabase.com/docs/guides/database/postgres/row-level-security) · [Firebase rules](https://firebase.google.com/docs/rules)

- [ ] **The server checks who is asking before changing anything.** ![high]<br>
  Hiding a button in the interface does not protect the action behind it.

- [ ] **Nobody can run up your bill.** ![high]<br>
  Sign-up, sign-in and anything calling a paid API have a rate limit, and the paid API has a spending cap.

- [ ] **Your security headers are set.** ![medium]<br>
  🛠 [securityheaders.com](https://securityheaders.com)

- [ ] **Nothing loads over plain `http://`.** ![medium]

<br>

### Will you know when something breaks?

- [ ] **You can see who visits and where they came from.** ![high]<br>
  🛠 [Plausible](https://plausible.io) · [Umami](https://umami.is) · [PostHog](https://posthog.com)

- [ ] **Errors on the live site reach you.** ![high]<br>
  Trigger one on purpose to be sure.<br>
  🛠 [Sentry](https://sentry.io)

- [ ] **You hear about it when the site goes down.** ![medium]<br>
  🛠 [UptimeRobot](https://uptimerobot.com) · [Better Stack](https://betterstack.com)

- [ ] **You can get your data back.** ![high]<br>
  Backups are on and you have restored one at least once.

- [ ] **It is quick on a phone.** ![medium]<br>
  A mobile PageSpeed score of 70 or more.

<br>

### Will your emails arrive?

- [ ] **Sign-up and receipt emails land in the inbox, not spam.** ![high]<br>
  Send one to a Gmail and an Outlook address and look.<br>
  🛠 [mail-tester](https://www.mail-tester.com)

- [ ] **Your domain has SPF, DKIM and DMARC records.** ![high]<br>
  Your mail provider gives you the first two. Start DMARC at `p=none`.

  ```text
  _dmarc.yoursite.com  TXT  "v=DMARC1; p=none; rua=mailto:dmarc@yoursite.com"
  ```

  🛠 [MXToolbox](https://mxtoolbox.com)

- [ ] **Your privacy policy is linked from every page.** ![high]

- [ ] **Your terms are linked next to it.** ![medium]

- [ ] **People can reach a real person.** ![medium]<br>
  An email address or a contact page.

<br>

<p align="center"><img src="images/dividers/divider.svg" width="100%" alt=""></p>

## What are you building?

Each kind of product has a few more things to get right before launch, and its own list for every step after.

<br>

<a name="paid-web-app"></a>

<p align="center"><a href="kinds/paid-web-app.md"><img src="images/kinds/paid-web-app.svg" width="100%" alt="Paid web app: people pay you every month to use it in their browser. A scheduling tool, an invoicing app, an analytics dashboard, an AI writing tool. You measure it in money each month."></a></p>

- [ ] **You can say what it does and who it is for in one sentence.** ![high]<br>
  If you cannot, cut features until you can.
- [ ] **Someone can sign up and start using it without you.** ![high]<br>
  No manual approval, no "we'll email you an invite". Test it in a private window with a new email address.
- [ ] **Your pricing page shows a price.** ![high]<br>
  A number people can see, not "contact us".
- [ ] **The pay button takes real money.** ![high]<br>
  It opens a live checkout, not a test one.
- [ ] **You picked a launch date and told someone.** ![medium]

<p>
  <img src="images/next/label.svg" width="15%" alt="Your next step">
  <a href="kinds/paid-web-app.md#step-2-to-3-shipped-to-first"><img src="images/next/to-first.svg" width="15%" alt="Step 3: First"></a>
  <a href="kinds/paid-web-app.md#step-3-to-4-first-to-ramen"><img src="images/next/to-ramen.svg" width="15%" alt="Step 4: Ramen"></a>
  <a href="kinds/paid-web-app.md#step-4-to-5-ramen-to-freedom"><img src="images/next/to-freedom.svg" width="15%" alt="Step 5: Freedom"></a>
  <a href="kinds/paid-web-app.md#step-5-to-6-freedom-to-made-it"><img src="images/next/to-made-it.svg" width="15%" alt="Step 6: Made it"></a>
  <a href="kinds/paid-web-app.md#step-6-to-7-made-it-to-s-tier"><img src="images/next/to-s-tier.svg" width="15%" alt="Step 7: S-tier"></a>
</p>

<br>

<a name="open-source-project"></a>

<p align="center"><a href="kinds/open-source.md"><img src="images/kinds/open-source.svg" width="100%" alt="Open source project: your code is public on GitHub and anyone can use it. A library, a framework, a self-hosted app, a CLI. You measure it in GitHub stars."></a></p>

- [ ] **The top of your README says what it is and shows it working.** ![high]<br>
  One install command and a small example that runs.
- [ ] **It has a licence.** ![high]<br>
  Without one, nobody can legally use your code.<br>
  🛠 [choosealicense.com](https://choosealicense.com)
- [ ] **People can install a released version.** ![high]<br>
  A tagged release, or a package on npm, PyPI or similar.
- [ ] **Your repo page is filled in.** ![medium]<br>
  A description, topics and a social preview image in the repo settings.
- [ ] **People can see it in action.** ![medium]<br>
  A screenshot or short recording near the top of the README.
- [ ] **Your README works on a fresh machine.** ![high]<br>
  Follow it yourself in a clean container.

<p>
  <img src="images/next/label.svg" width="15%" alt="Your next step">
  <a href="kinds/open-source.md#step-2-to-3-shipped-to-first"><img src="images/next/to-first.svg" width="15%" alt="Step 3: First"></a>
  <a href="kinds/open-source.md#step-3-to-4-first-to-ramen"><img src="images/next/to-ramen.svg" width="15%" alt="Step 4: Ramen"></a>
  <a href="kinds/open-source.md#step-4-to-5-ramen-to-freedom"><img src="images/next/to-freedom.svg" width="15%" alt="Step 5: Freedom"></a>
  <a href="kinds/open-source.md#step-5-to-6-freedom-to-made-it"><img src="images/next/to-made-it.svg" width="15%" alt="Step 6: Made it"></a>
  <a href="kinds/open-source.md#step-6-to-7-made-it-to-s-tier"><img src="images/next/to-s-tier.svg" width="15%" alt="Step 7: S-tier"></a>
</p>

<br>

<a name="one-time-product"></a>

<p align="center"><a href="kinds/one-time-product.md"><img src="images/kinds/one-time-product.svg" width="100%" alt="One-time product: people pay once and download it. A template, a starter kit, a UI kit, a course, an ebook. You measure it in money each month."></a></p>

- [ ] **You can say what the buyer ends up with in one sentence.** ![high]
- [ ] **Your page shows what is inside.** ![high]<br>
  A preview, a demo or a contents list.
- [ ] **There is a price and the buy button takes real money.** ![high]
- [ ] **Buyers get it the moment they pay.** ![high]<br>
  Nothing sent by hand.<br>
  🛠 [Lemon Squeezy](https://www.lemonsqueezy.com) · [Gumroad](https://gumroad.com) · [Paddle](https://www.paddle.com)
- [ ] **Your refund terms are next to the price.** ![medium]

<p>
  <img src="images/next/label.svg" width="15%" alt="Your next step">
  <a href="kinds/one-time-product.md#step-2-to-3-shipped-to-first"><img src="images/next/to-first.svg" width="15%" alt="Step 3: First"></a>
  <a href="kinds/one-time-product.md#step-3-to-4-first-to-ramen"><img src="images/next/to-ramen.svg" width="15%" alt="Step 4: Ramen"></a>
  <a href="kinds/one-time-product.md#step-4-to-5-ramen-to-freedom"><img src="images/next/to-freedom.svg" width="15%" alt="Step 5: Freedom"></a>
</p>

<br>

<a name="app-people-install"></a>

<p align="center"><a href="kinds/app.md"><img src="images/kinds/app.svg" width="100%" alt="App people install: people download it onto their phone, computer or browser. An iPhone or Android app, a Mac or Windows app, a browser extension. You measure it in users or installs, or money if it is paid."></a></p>

- [ ] **It installs without warnings.** ![high]<br>
  It is in the store, or a download that opens cleanly. On a Mac that means signed and notarised.
- [ ] **Your store listing sells it.** ![high]<br>
  A clear name, a one-line description, real screenshots and your own icon.
- [ ] **It has a page on your own domain.** ![high]<br>
  That passes [the list above](#is-your-product-ready-for-people) and links to the install.
- [ ] **Your listing says what data the app collects.** ![high]<br>
  Stores reject apps without it.
- [ ] **If it is paid, a stranger can buy it.** ![high]

<p>
  <img src="images/next/label.svg" width="15%" alt="Your next step">
  <a href="kinds/app.md#step-2-to-3-shipped-to-first"><img src="images/next/to-first.svg" width="15%" alt="Step 3: First"></a>
  <a href="kinds/app.md#step-3-to-4-first-to-ramen"><img src="images/next/to-ramen.svg" width="15%" alt="Step 4: Ramen"></a>
  <a href="kinds/app.md#step-4-to-5-ramen-to-freedom"><img src="images/next/to-freedom.svg" width="15%" alt="Step 5: Freedom"></a>
</p>

<br>

<a name="tool-for-developers"></a>

<p align="center"><a href="kinds/developer-tool.md"><img src="images/kinds/developer-tool.svg" width="100%" alt="Tool for developers: other developers build with it. An npm or PyPI package, a CLI, an API, an MCP server. You measure it in downloads each month."></a></p>

- [ ] **Developers can get it where they usually look.** ![high]<br>
  npm, PyPI, a container registry, or a public address for an API or MCP server.
- [ ] **A developer goes from nothing to working in five minutes.** ![high]<br>
  One install command and one example that runs as written.

  ```bash
  npm install your-tool
  npx your-tool init
  ```

- [ ] **Your quickstart works on a fresh machine.** ![high]
- [ ] **It has a version number and says what may still change.** ![medium]
- [ ] **It has a licence or API terms.** ![high]
- [ ] **Errors say what went wrong and what to do.** ![medium]

<p>
  <img src="images/next/label.svg" width="15%" alt="Your next step">
  <a href="kinds/developer-tool.md#step-2-to-3-shipped-to-first"><img src="images/next/to-first.svg" width="15%" alt="Step 3: First"></a>
  <a href="kinds/developer-tool.md#step-3-to-4-first-to-ramen"><img src="images/next/to-ramen.svg" width="15%" alt="Step 4: Ramen"></a>
  <a href="kinds/developer-tool.md#step-4-to-5-ramen-to-freedom"><img src="images/next/to-freedom.svg" width="15%" alt="Step 5: Freedom"></a>
</p>

<br>

<p align="center"><img src="images/dividers/divider.svg" width="100%" alt=""></p>

## Check it with your AI agent

Paste this into the agent you build with and fill in the two blanks.

```text
Read https://github.com/meSingh/product-launch-checklist
My product is at ______. It is a ______ (paid web app, open source project, one-time product, app or developer tool).
Work out which step it is on, then go through the list for the next step.
Check everything you can see from outside yourself and ask me about the rest.
Then tell me the three things to do first.
```

<br>

<p align="center"><img src="images/dividers/divider.svg" width="100%" alt=""></p>

## Getting the word out

![Coming next](https://img.shields.io/badge/coming-next-ff7a1a?style=flat-square)

Where to post, what to say and how to keep people coming back, for every kind of product and every step. **Watch** this repo to hear when it is out.

<br>

<p align="center"><img src="images/dividers/divider.svg" width="100%" alt=""></p>

## Help make this list better

Spotted something wrong, out of date or missing? Open an issue or send a pull request. Keep each list short: if you add an item, say which one it replaces.

If this helped you, a star helps other makers find it.

## Licence

[MIT](LICENSE.md)

[low]: images/low.svg
[medium]: images/medium.svg
[high]: images/high.svg
