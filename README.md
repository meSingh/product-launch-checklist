<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="images/banner-dark.svg"><img src="images/banner-light.svg" alt="Product Launch Checklist by dev.express" width="100%"></picture>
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
  <a href="#is-your-product-ready-for-people"><picture><source media="(prefers-color-scheme: dark)" srcset="images/stages/1-grind-dark.svg"><img src="images/stages/1-grind-light.svg" width="13%" alt="1 Grind: still building"></picture></a>
  <a href="#what-are-you-building"><picture><source media="(prefers-color-scheme: dark)" srcset="images/stages/2-shipped-dark.svg"><img src="images/stages/2-shipped-light.svg" width="13%" alt="2 Shipped: live and working"></picture></a>
  <a href="#what-are-you-building"><picture><source media="(prefers-color-scheme: dark)" srcset="images/stages/3-first-dark.svg"><img src="images/stages/3-first-light.svg" width="13%" alt="3 First: a stranger chose it"></picture></a>
  <a href="#what-are-you-building"><picture><source media="(prefers-color-scheme: dark)" srcset="images/stages/4-ramen-dark.svg"><img src="images/stages/4-ramen-light.svg" width="13%" alt="4 Ramen: 1k users or $1k a month"></picture></a>
  <a href="#what-are-you-building"><picture><source media="(prefers-color-scheme: dark)" srcset="images/stages/5-freedom-dark.svg"><img src="images/stages/5-freedom-light.svg" width="13%" alt="5 Freedom: 10k users or $10k a month"></picture></a>
  <a href="#what-are-you-building"><picture><source media="(prefers-color-scheme: dark)" srcset="images/stages/6-made-it-dark.svg"><img src="images/stages/6-made-it-light.svg" width="13%" alt="6 Made it: 100k users or $30k a month"></picture></a>
  <a href="#what-are-you-building"><picture><source media="(prefers-color-scheme: dark)" srcset="images/stages/7-s-tier-dark.svg"><img src="images/stages/7-s-tier-light.svg" width="13%" alt="7 S-tier: 1M users or $100k a month"></picture></a>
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

<picture><source media="(prefers-color-scheme: dark)" srcset="images/stages/1-grind-dark.svg"><img src="images/stages/1-grind-light.svg" width="64" align="left" alt="Step 1"></picture> **From step 1 to step 2: Grind to Shipped**<br>
Your product is Shipped when a stranger can open it, find it and trust it without your help. Work through the sections below from top to bottom. Once every ![high] item is ticked, you are on step 2.

<br clear="left">

Every item is written the same way:

| | |
|---|---|
| **Check** | How to test it yourself, in your browser where possible. |
| **Good** | What you should see when it is right. |
| **Fix** | What to change. You can paste this line to your AI agent or your host's support. |

Swap `yoursite.com` for your own address. Commands run in Terminal on Mac or Linux, and in Git Bash or WSL on Windows.

![high] Do it before you go live &nbsp;&nbsp; ![medium] Do it soon after &nbsp;&nbsp; ![low] Nice to have

<br>

### Does your site load properly?

- [ ] **Your site opens on `https://` with the padlock.** ![high]<br>
  Browsers warn visitors away from sites that are not secure.

  **Check:** Type `http://yoursite.com` (no "s") into your browser. Or run:

  ```bash
  curl -sI http://yoursite.com | grep -iE "^HTTP|^location"
  ```

  **Good:** The address bar switches to `https://` and shows no "Not secure" warning. The command prints a `301` or `308` line and `location: https://yoursite.com/`.<br>
  **Fix:** Turn on "Always use HTTPS" or "Force HTTPS" in your host's domain settings. Vercel, Netlify and Cloudflare Pages do it for you once the domain is connected.<br>
  🛠 [SSL Labs](https://www.ssllabs.com/ssltest/)

- [ ] **With or without `www`, people end up in the same place.** ![high]<br>
  Two live copies of your site split your search ranking.

  **Check:** Open `www.yoursite.com` and `yoursite.com` in two tabs. Or run:

  ```bash
  curl -sI https://www.yoursite.com | grep -iE "^HTTP|^location"
  ```

  **Good:** Both tabs end on the same address. The command prints `301` or `308` and `location: https://yoursite.com/`. If you chose `www` as your main address, run it against `yoursite.com` and expect the same pointing to `www`.<br>
  **Fix:** Add both addresses in your host's domain settings and mark one as primary. The host then redirects the other. If `www` does not open at all, add a `CNAME` record for `www` in your DNS.

- [ ] **Your home page opens in a couple of seconds.** ![high]<br>
  People leave pages that keep them waiting.

  **Check:** Run your address through [PageSpeed Insights](https://pagespeed.web.dev) and look at the Mobile tab.<br>
  **Good:** "Largest Contentful Paint" is green, under 2.5 seconds.<br>
  **Fix:** Do the first two things the report lists. It is usually large images: compress them, save them as WebP and set their width and height.

- [ ] **A page that does not exist shows a proper "not found".** ![high]<br>
  Otherwise Google lists empty pages under your name.

  **Check:** Open `yoursite.com/no-such-page`. Then run:

  ```bash
  curl -s -o /dev/null -w "%{http_code}\n" https://yoursite.com/no-such-page
  ```

  **Good:** You see a "page not found" message and the command prints `404`.<br>
  **Fix:** If it prints `200`, add a not-found page. In Next.js that is `app/not-found.tsx`. On static hosts, add a `404.html` file.

- [ ] **Everything points to your own domain.** ![high]<br>
  Hosts give you a preview address like `yourapp.vercel.app`. It often stays behind in places visitors do not see but Google does.

  **Check:** Run:

  ```bash
  curl -s https://yoursite.com | grep -Eo "[a-z0-9-]+\.(vercel|netlify|lovable|replit)\.app|[a-z0-9-]+\.pages\.dev"
  ```

  **Good:** It prints nothing.<br>
  **Fix:** Set your site address to your own domain in your project settings. It is often called "Site URL" or an environment variable like `NEXT_PUBLIC_SITE_URL`. Then redeploy.

- [ ] **It looks right on a phone.** ![high]

  **Check:** Open the site on your phone.<br>
  **Good:** You can read it without zooming and it does not scroll sideways.<br>
  **Fix:** Add this line inside `<head>`:

  ```html
  <meta name="viewport" content="width=device-width, initial-scale=1">
  ```

- [ ] **The page says what language it is in.** ![low]<br>
  Screen readers and translation tools rely on it.

  **Check:** Right-click the page, choose "View Page Source" and look at the first lines.<br>
  **Good:** You see `<html lang="en">`, or your own language code.<br>
  **Fix:** Add `lang="en"` to the `<html>` tag. In Next.js it is in `app/layout.tsx`.

<br>

### How does your link look when someone shares it?

- [ ] **The browser tab shows your product's name and what it does.** ![high]

  **Check:** Hover over the browser tab.<br>
  **Good:** Something like "Acme: invoices for freelancers", 10 to 70 characters. Not "Vite + React", "Create Next App" or "Home".<br>
  **Fix:** Set the page title. In code it is the `<title>` tag. In a builder it is under page settings, usually "SEO title".

- [ ] **Search results show a sentence about your product.** ![high]<br>
  This is the grey text under your link on Google.

  **Check:** Paste your address into [metatags.io](https://metatags.io).<br>
  **Good:** The Google preview shows one or two sentences, 50 to 160 characters, on what it does and who it is for.<br>
  **Fix:** Add this inside `<head>`:

  ```html
  <meta name="description" content="Send invoices in a minute and get paid faster. Made for freelancers.">
  ```

- [ ] **A shared link shows a proper card with a title, text and image.** ![high]

  **Check:** Paste your address into [OpenGraph.xyz](https://www.opengraph.xyz). Or send the link to yourself on WhatsApp or Slack.<br>
  **Good:** Every preview shows your title, your sentence and your image.<br>
  **Fix:** Add these inside `<head>`:

  ```html
  <meta property="og:title" content="Your product: what it does">
  <meta property="og:description" content="One or two sentences for the person deciding whether to click.">
  <meta property="og:image" content="https://yoursite.com/og.png">
  <meta property="og:url" content="https://yoursite.com/">
  <meta name="twitter:card" content="summary_large_image">
  ```

- [ ] **The share image loads and is the right size.** ![high]

  **Check:** Copy the `og:image` address from the preview tool and open it in a new tab.<br>
  **Good:** The image opens. It is 1200 by 630 pixels and under 5 MB.<br>
  **Fix:** Use the full address starting with `https://`, not a short one like `/og.png`. Make the image at 1200 by 630 in Canva or Figma.

- [ ] **The browser tab shows your own icon.** ![high]

  **Check:** Look at the small icon in the browser tab.<br>
  **Good:** It is your logo, not the one from your framework or builder.<br>
  **Fix:** Upload your logo to [RealFaviconGenerator](https://realfavicongenerator.net), put the files it gives you in your site's public folder and paste its tags into `<head>`.

- [ ] **Saving it to a phone's home screen shows your icon.** ![low]

  **Check:** On an iPhone, open the site in Safari and tap Share, then "Add to Home Screen".<br>
  **Good:** The preview shows your icon.<br>
  **Fix:** Add a 180 by 180 PNG and this line inside `<head>`:

  ```html
  <link rel="apple-touch-icon" href="/apple-touch-icon.png">
  ```

<br>

### Can Google find you?

- [ ] **Your site is not hidden from search.** ![high]<br>
  Builders and test setups often leave a "do not list this site" switch on.

  **Check:** Run both:

  ```bash
  curl -s https://yoursite.com | grep -i noindex
  curl -sI https://yoursite.com | grep -i x-robots-tag
  ```

  **Good:** Both print nothing.<br>
  **Fix:** Remove the `noindex` tag from your page. In a builder, switch off "Hide from search engines".

- [ ] **Search engines are allowed in.** ![high]

  **Check:** Open `yoursite.com/robots.txt`.<br>
  **Good:** You see plain text like the example below. There is no `Disallow: /` under `User-agent: *`.<br>
  **Fix:** Create a file named `robots.txt` in your public folder with this in it:

  ```text
  User-agent: *
  Allow: /

  Sitemap: https://yoursite.com/sitemap.xml
  ```

- [ ] **There is a list of your pages for search engines.** ![high]<br>
  It is called a sitemap.

  **Check:** Open `yoursite.com/sitemap.xml`.<br>
  **Good:** You see a list of your pages, each starting with `https://yoursite.com`.<br>
  **Fix:** Most frameworks and builders can make one for you. In Next.js add `app/sitemap.ts`. In a builder, turn it on in the SEO settings.<br>
  📖 [Google: build a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)

- [ ] **Each page says which address is the real one.** ![high]<br>
  It stops Google treating copies of a page as separate pages.

  **Check:** Right-click the page, choose "View Page Source" and search for `canonical`.<br>
  **Good:** One line with the page's own address on your domain.<br>
  **Fix:** Add this inside `<head>`, with each page's own address:

  ```html
  <link rel="canonical" href="https://yoursite.com/">
  ```

- [ ] **Google knows your site exists.** ![high]<br>
  Search Console is also where you see what people search to find you.

  **Check:** Open [Google Search Console](https://search.google.com/search-console) and go to Sitemaps.<br>
  **Good:** Your sitemap is listed with the status "Success".<br>
  **Fix:** Click "Add property", choose "Domain" and add the TXT record it shows to your DNS. Once it is confirmed, go to Sitemaps and submit `sitemap.xml`.

- [ ] **Bing knows too.** ![medium]

  **Check:** Open [Bing Webmaster Tools](https://www.bing.com/webmasters) and go to Sitemaps.<br>
  **Good:** Your sitemap is listed.<br>
  **Fix:** Sign in and choose "Import from Google Search Console". It copies everything across.

- [ ] **Search engines can tell what your product is.** ![low]

  **Check:** Paste your address into the [Rich Results Test](https://search.google.com/test/rich-results).<br>
  **Good:** It finds an item and shows no errors.<br>
  **Fix:** Paste this inside `<head>` and change the name and address:

  ```html
  <script type="application/ld+json">
  { "@context": "https://schema.org", "@type": "SoftwareApplication",
    "name": "Your product", "url": "https://yoursite.com",
    "applicationCategory": "DeveloperApplication", "operatingSystem": "Web" }
  </script>
  ```

<br>

### Can ChatGPT and other AI tools find you?

- [ ] **Your words are there before any JavaScript runs.** ![medium]<br>
  Many AI tools read the raw page only. If your text appears a moment after loading, they see a blank page.

  **Check:** Run:

  ```bash
  curl -s https://yoursite.com | grep -i "<h1"
  ```

  **Good:** It prints your headline.<br>
  **Fix:** If it prints nothing, your page is built in the browser. Next.js, Astro and Remix render on the server by default. For a plain React app, pre-render the marketing pages or move them to static HTML.

- [ ] **You chose which AI crawlers may read your site.** ![medium]<br>
  Some hosts block them unless you say otherwise.

  **Check:** Run:

  ```bash
  curl -A "GPTBot" -s -o /dev/null -w "%{http_code}\n" https://yoursite.com
  ```

  **Good:** `200` if you want AI tools to read your site. `403` means they are blocked.<br>
  **Fix:** On Cloudflare, switch off "Block AI bots" under Security. Then name the crawlers you want in `robots.txt`:

  ```text
  User-agent: GPTBot
  Allow: /

  User-agent: ClaudeBot
  Allow: /

  User-agent: PerplexityBot
  Allow: /
  ```

- [ ] **An `llms.txt` points AI tools to your main pages.** ![low]

  **Check:** Open `yoursite.com/llms.txt`.<br>
  **Good:** A short text file with your product's name, one sentence and links.<br>
  **Fix:** Create `llms.txt` in your public folder:

  ```markdown
  # Your product

  > One sentence on what it does and who it is for.

  - [Docs](https://yoursite.com/docs)
  - [Pricing](https://yoursite.com/pricing)
  ```

  📖 [llmstxt.org](https://llmstxt.org)

- [ ] **If you have an API, one page explains it to an agent.** ![medium]

  **Check:** Give your docs link to an AI agent and ask it to make a first call to your API.<br>
  **Good:** It works without the agent asking you anything.<br>
  **Fix:** Whatever it asked you, add to the page: what the product does, how to sign in and the main calls.

<br>

### Did anything from development get left behind?

- [ ] **No placeholder text anywhere people can see.** ![high]

  **Check:** Read every page from top to bottom, footer included. Then run:

  ```bash
  curl -s https://yoursite.com | grep -iE "lorem ipsum|john doe|your company|example\.com|TODO"
  ```

  **Good:** It prints nothing.<br>
  **Fix:** Replace each match with real text.

- [ ] **Nothing points to your own computer.** ![high]<br>
  Addresses with `localhost` work for you and nobody else.

  **Check:** Run:

  ```bash
  curl -s https://yoursite.com | grep -Eo "(localhost|127\.0\.0\.1)[^\"']*"
  ```

  **Good:** It prints nothing.<br>
  **Fix:** A setting such as `API_URL` is still set to `localhost` in your host's environment variables. Change it to the live address and redeploy.

- [ ] **Every link on your home page goes somewhere.** ![high]

  **Check:** Paste your address into the [W3C Link Checker](https://validator.w3.org/checklink).<br>
  **Good:** No links are reported as broken.<br>
  **Fix:** Correct or remove each one it lists.

- [ ] **Your checkout takes real money.** ![high]

  **Check:** Click your own buy button.<br>
  **Good:** The payment page shows no "Test mode" label. Buy it yourself with a real card, then refund it.<br>
  **Fix:** In Stripe, switch to live mode and copy the live keys (they start `pk_live_` and `sk_live_`) into your host's environment variables. Create your products and webhook again in live mode.<br>
  📖 [Stripe go-live checklist](https://docs.stripe.com/get-started/checklist/go-live)

- [ ] **The builder's "Made with" badge is gone.** ![low]

  **Check:** Look at the bottom corners of your page.<br>
  **Good:** No badge from the tool you built with.<br>
  **Fix:** Switch it off in the builder's settings. It usually needs a paid plan.

- [ ] **Images describe themselves.** ![medium]<br>
  People using screen readers hear this text, and image search reads it.

  **Check:** Run PageSpeed Insights and open the Accessibility section.<br>
  **Good:** "Image elements do not have alt attributes" is not listed.<br>
  **Fix:** Add `alt="what the image shows"` to each image. For decoration, use `alt=""`.

<br>

### Is anything exposed that shouldn't be?

- [ ] **Your private files cannot be downloaded.** ![high]<br>
  `.env` files hold your passwords and keys. The `.git` folder holds your whole source code.

  **Check:** Run:

  ```bash
  for f in .env .env.local .env.production .git/HEAD .git/config; do
    echo "$f $(curl -s -o /dev/null -w '%{http_code}' https://yoursite.com/$f)"
  done
  ```

  **Good:** Every line ends in `404` or `403`.<br>
  **Fix:** A `200` means that file is public. Remove it from your public folder, redeploy and change every key that was in it.

- [ ] **No secret keys are in the page or its scripts.** ![high]

  **Check:** Open your site, press F12, press Ctrl+Shift+F (Cmd+Option+F on a Mac) and search for `sk_live`, `sk-`, `service_role`, `AKIA` and `ghp_`.<br>
  **Good:** No matches. Keys starting `pk_` and the Supabase "anon" key are meant to be public.<br>
  **Fix:** Move the call that uses the key to your server. Then revoke the key and make a new one, because the old one has already been seen.<br>
  🛠 [Gitleaks](https://github.com/gitleaks/gitleaks)

- [ ] **One user cannot read another user's data.** ![high]<br>
  This matters most if your app talks to Supabase or Firebase straight from the browser.

  **Check:** In Supabase, open the Security Advisor. Then sign in as one user and try to open another user's record.<br>
  **Good:** The advisor shows no "RLS disabled" errors and the other user's record does not load.<br>
  **Fix:** Turn on row-level security for every table and add a rule:

  ```sql
  alter table notes enable row level security;
  create policy "own rows" on notes for all using (auth.uid() = user_id);
  ```

  📖 [Supabase row level security](https://supabase.com/docs/guides/database/postgres/row-level-security) · [Firebase rules](https://firebase.google.com/docs/rules)

- [ ] **The server checks who is asking before changing anything.** ![high]<br>
  Hiding a button does not protect the action behind it.

  **Check:** Without signing in, call one of your own routes:

  ```bash
  curl -s -o /dev/null -w "%{http_code}\n" -X POST https://yoursite.com/api/your-route
  ```

  **Good:** `401` or `403`.<br>
  **Fix:** At the top of every API route and server action, check the signed-in user and stop if there is none.

- [ ] **Nobody can run up your bill.** ![high]

  **Check:** Submit your sign-in form 20 times as fast as you can.<br>
  **Good:** You get blocked with "too many requests". Your AI or SMS provider's dashboard shows a monthly spending limit.<br>
  **Fix:** Add a rate limit to sign-up, sign-in and anything that calls a paid API. Set a budget cap at the provider.<br>
  🛠 [Upstash Ratelimit](https://upstash.com/docs/redis/sdks/ratelimit-ts/overview) · [Cloudflare rate limiting](https://developers.cloudflare.com/waf/rate-limiting-rules/)

- [ ] **Your security headers are set.** ![medium]

  **Check:** Paste your address into [securityheaders.com](https://securityheaders.com).<br>
  **Good:** Grade A or B.<br>
  **Fix:** Add the headers it lists as missing in your host's config file or dashboard.

- [ ] **Nothing loads over plain `http://`.** ![medium]

  **Check:** Open your site, press F12 and look at the Console tab.<br>
  **Good:** No "Mixed Content" warnings.<br>
  **Fix:** Change each `http://` address it names to `https://`.

<br>

### Will you know when something breaks?

- [ ] **You can see who visits and where they came from.** ![high]

  **Check:** Open your site in a private window, then open your analytics dashboard.<br>
  **Good:** Your visit shows up within a minute.<br>
  **Fix:** Sign up for an analytics tool and paste its script into `<head>`.<br>
  🛠 [Plausible](https://plausible.io) · [Umami](https://umami.is) · [PostHog](https://posthog.com)

- [ ] **Errors on the live site reach you.** ![high]

  **Check:** Cause an error on purpose on the live site.<br>
  **Good:** An email or alert reaches you within a few minutes.<br>
  **Fix:** Install an error tracker. Sentry's setup wizard does it in one command for most frameworks.<br>
  🛠 [Sentry](https://sentry.io)

- [ ] **You hear about it when the site goes down.** ![medium]

  **Check:** Send a test alert from your uptime tool.<br>
  **Good:** It reaches your phone or email.<br>
  **Fix:** Create a free monitor for your home page and your sign-in page, checking every five minutes.<br>
  🛠 [UptimeRobot](https://uptimerobot.com) · [Better Stack](https://betterstack.com)

- [ ] **You can get your data back.** ![high]

  **Check:** Open the Backups page at your database host. Restore the latest one into a new, empty project.<br>
  **Good:** A backup from the last day exists and your data is there after the restore.<br>
  **Fix:** Turn on daily backups. Some hosts only include them on paid plans.

- [ ] **It is quick on a phone.** ![medium]

  **Check:** Run [PageSpeed Insights](https://pagespeed.web.dev) and look at the Mobile tab.<br>
  **Good:** A Performance score of 70 or more.<br>
  **Fix:** Do the first two things the report lists.

<br>

### Will your emails arrive?

- [ ] **Sign-up and receipt emails land in the inbox, not spam.** ![high]

  **Check:** Sign up to your own product with a Gmail address and an Outlook address. Then send one of your emails to the address [mail-tester](https://www.mail-tester.com) gives you.<br>
  **Good:** Both arrive in the inbox and mail-tester scores 9 out of 10 or more.<br>
  **Fix:** Send from your own domain through a mail service, and add the records in the next item.<br>
  🛠 [Resend](https://resend.com) · [Postmark](https://postmarkapp.com) · [Amazon SES](https://aws.amazon.com/ses/)

- [ ] **Your domain has SPF, DKIM and DMARC records.** ![high]<br>
  These three records prove to Gmail and Outlook that the email really came from you.

  **Check:** Open one of your emails in Gmail, click the three dots and choose "Show original".<br>
  **Good:** SPF, DKIM and DMARC all say `PASS`.<br>
  **Fix:** Your mail service has a "domain setup" page listing the records. Copy each one into your DNS. Keep only one SPF record. Start DMARC with:

  ```text
  _dmarc.yoursite.com  TXT  "v=DMARC1; p=none; rua=mailto:dmarc@yoursite.com"
  ```

  🛠 [MXToolbox](https://mxtoolbox.com)

- [ ] **Your privacy policy is linked from every page.** ![high]

  **Check:** Click "Privacy" in your footer.<br>
  **Good:** It opens a page that names your product and says what you collect.<br>
  **Fix:** Write one and link it in the footer.<br>
  🛠 [Termly](https://termly.io) · [iubenda](https://www.iubenda.com)

- [ ] **Your terms are linked next to it.** ![medium]

  **Check:** Click "Terms" in your footer.<br>
  **Good:** It opens your terms of service.<br>
  **Fix:** Write them and link them next to the privacy policy.

- [ ] **People can reach a real person.** ![medium]

  **Check:** Send an email to the contact address on your site.<br>
  **Good:** It reaches you.<br>
  **Fix:** Add an address like `support@yoursite.com` that forwards to your own inbox.<br>
  🛠 [Cloudflare Email Routing](https://developers.cloudflare.com/email-routing/) · [ImprovMX](https://improvmx.com)

<br>

<p align="center"><img src="images/dividers/divider.svg" width="100%" alt=""></p>

## What are you building?

Each kind of product has a few more things to get right before launch, and its own list for every step after.

<br>

<a name="paid-web-app"></a>

<p align="center"><a href="kinds/paid-web-app.md"><picture><source media="(prefers-color-scheme: dark)" srcset="images/kinds/paid-web-app-dark.svg"><img src="images/kinds/paid-web-app-light.svg" width="100%" alt="Paid web app: people pay you every month to use it in their browser. A scheduling tool, an invoicing app, an analytics dashboard, an AI writing tool. You measure it in money each month."></picture></a></p>

- [ ] **You can say what it does and who it is for in one sentence.** ![high]

  **Check:** Say it out loud to someone who has never seen the product.<br>
  **Good:** They can repeat it back, for example "It sends invoices for freelancers".<br>
  **Fix:** Cut features from the sentence until it fits. Put that sentence at the top of your home page.

- [ ] **Someone can sign up and start using it without you.** ![high]

  **Check:** Open a private window and sign up with an email address you have never used.<br>
  **Good:** You reach the working product in a few minutes. Nobody approved you and nothing was sent by hand.<br>
  **Fix:** Remove waitlists and manual approval. Make sure the confirmation email arrives.

- [ ] **Your pricing page shows a price.** ![high]

  **Check:** Open your pricing page.<br>
  **Good:** A number and what it buys, for example "$12 a month".<br>
  **Fix:** Replace "Contact us" with a price. One plan is enough to start.

- [ ] **The pay button takes real money.** ![high]

  **Check:** Click it and pay with your own card.<br>
  **Good:** The charge shows in your payment dashboard and your account is upgraded. Refund yourself after.<br>
  **Fix:** Switch your payment provider to live mode and use the live keys. See [Your checkout takes real money](#did-anything-from-development-get-left-behind).

- [ ] **You picked a launch date and told someone.** ![medium]

  **Check:** Ask yourself what date you are launching.<br>
  **Good:** You can name the day and one other person knows it.<br>
  **Fix:** Pick a day within two weeks and message a friend.

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="images/next/label-dark.svg"><img src="images/next/label-light.svg" width="15%" alt="Your next step"></picture>
  <a href="kinds/paid-web-app.md#step-2-to-3-shipped-to-first"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-first-dark.svg"><img src="images/next/to-first-light.svg" width="15%" alt="Step 3: First"></picture></a>
  <a href="kinds/paid-web-app.md#step-3-to-4-first-to-ramen"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-ramen-dark.svg"><img src="images/next/to-ramen-light.svg" width="15%" alt="Step 4: Ramen"></picture></a>
  <a href="kinds/paid-web-app.md#step-4-to-5-ramen-to-freedom"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-freedom-dark.svg"><img src="images/next/to-freedom-light.svg" width="15%" alt="Step 5: Freedom"></picture></a>
  <a href="kinds/paid-web-app.md#step-5-to-6-freedom-to-made-it"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-made-it-dark.svg"><img src="images/next/to-made-it-light.svg" width="15%" alt="Step 6: Made it"></picture></a>
  <a href="kinds/paid-web-app.md#step-6-to-7-made-it-to-s-tier"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-s-tier-dark.svg"><img src="images/next/to-s-tier-light.svg" width="15%" alt="Step 7: S-tier"></picture></a>
</p>

<br>

<a name="open-source-project"></a>

<p align="center"><a href="kinds/open-source.md"><picture><source media="(prefers-color-scheme: dark)" srcset="images/kinds/open-source-dark.svg"><img src="images/kinds/open-source-light.svg" width="100%" alt="Open source project: your code is public on GitHub and anyone can use it. A library, a framework, a self-hosted app, a CLI. You measure it in GitHub stars."></picture></a></p>

- [ ] **The top of your README says what it is and shows it working.** ![high]

  **Check:** Read only the first screen of your README.<br>
  **Good:** One sentence on what it is, one install command and a short example.<br>
  **Fix:** Move those three to the top. Everything else goes below.

- [ ] **It has a licence.** ![high]<br>
  Without one, nobody can legally use your code.

  **Check:** Look at the right-hand side of your repo page.<br>
  **Good:** It names a licence, such as "MIT license".<br>
  **Fix:** On GitHub click "Add file", name it `LICENSE` and pick a template.<br>
  🛠 [choosealicense.com](https://choosealicense.com)

- [ ] **People can install a released version.** ![high]

  **Check:** Open the Releases section of your repo, or search for your package on npm or PyPI.<br>
  **Good:** A version such as `v0.1.0` is there.<br>
  **Fix:** On GitHub click "Create a new release", add a tag and publish. For a package, run `npm publish` or the equivalent.

- [ ] **Your repo page is filled in.** ![medium]

  **Check:** Look at the "About" box on your repo page and share the repo link in a chat.<br>
  **Good:** A description, a few topics and your own preview image.<br>
  **Fix:** Click the gear next to "About". Upload the image under Settings, "Social preview".

- [ ] **People can see it in action.** ![medium]

  **Check:** Open your README.<br>
  **Good:** A screenshot or short recording near the top.<br>
  **Fix:** Record it and drag the file into the README editor on GitHub.

- [ ] **Your README works on a fresh machine.** ![high]

  **Check:** Follow your own README in a clean container:

  ```bash
  docker run -it --rm node:22 bash
  ```

  **Good:** Every command works as written, with nothing extra installed.<br>
  **Fix:** Add each missing step to the README.

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="images/next/label-dark.svg"><img src="images/next/label-light.svg" width="15%" alt="Your next step"></picture>
  <a href="kinds/open-source.md#step-2-to-3-shipped-to-first"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-first-dark.svg"><img src="images/next/to-first-light.svg" width="15%" alt="Step 3: First"></picture></a>
  <a href="kinds/open-source.md#step-3-to-4-first-to-ramen"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-ramen-dark.svg"><img src="images/next/to-ramen-light.svg" width="15%" alt="Step 4: Ramen"></picture></a>
  <a href="kinds/open-source.md#step-4-to-5-ramen-to-freedom"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-freedom-dark.svg"><img src="images/next/to-freedom-light.svg" width="15%" alt="Step 5: Freedom"></picture></a>
  <a href="kinds/open-source.md#step-5-to-6-freedom-to-made-it"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-made-it-dark.svg"><img src="images/next/to-made-it-light.svg" width="15%" alt="Step 6: Made it"></picture></a>
  <a href="kinds/open-source.md#step-6-to-7-made-it-to-s-tier"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-s-tier-dark.svg"><img src="images/next/to-s-tier-light.svg" width="15%" alt="Step 7: S-tier"></picture></a>
</p>

<br>

<a name="one-time-product"></a>

<p align="center"><a href="kinds/one-time-product.md"><picture><source media="(prefers-color-scheme: dark)" srcset="images/kinds/one-time-product-dark.svg"><img src="images/kinds/one-time-product-light.svg" width="100%" alt="One-time product: people pay once and download it. A template, a starter kit, a UI kit, a course, an ebook. You measure it in money each month."></picture></a></p>

- [ ] **You can say what the buyer ends up with in one sentence.** ![high]

  **Check:** Say it to someone who has not seen it.<br>
  **Good:** They can repeat it, for example "A Next.js starter with login and payments already working".<br>
  **Fix:** Name the result, not the contents. Put the sentence at the top of the page.

- [ ] **Your page shows what is inside.** ![high]

  **Check:** Open your sales page as a visitor.<br>
  **Good:** A live demo, a preview or a full contents list.<br>
  **Fix:** Add screenshots, a demo link or the chapter list.

- [ ] **There is a price and the buy button takes real money.** ![high]

  **Check:** Buy it yourself with a real card.<br>
  **Good:** The sale shows in your payment dashboard. Refund yourself after.<br>
  **Fix:** Switch your store to live mode.

- [ ] **Buyers get it the moment they pay.** ![high]

  **Check:** After your test purchase, look at the confirmation page and your inbox.<br>
  **Good:** A download link or access arrives within a minute.<br>
  **Fix:** Use a store that delivers files or repo access for you.<br>
  🛠 [Lemon Squeezy](https://www.lemonsqueezy.com) · [Gumroad](https://gumroad.com) · [Paddle](https://www.paddle.com)

- [ ] **Your refund terms are next to the price.** ![medium]

  **Check:** Look near your buy button.<br>
  **Good:** One sentence, for example "Refunds within 14 days".<br>
  **Fix:** Decide your terms and add the sentence.

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="images/next/label-dark.svg"><img src="images/next/label-light.svg" width="15%" alt="Your next step"></picture>
  <a href="kinds/one-time-product.md#step-2-to-3-shipped-to-first"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-first-dark.svg"><img src="images/next/to-first-light.svg" width="15%" alt="Step 3: First"></picture></a>
  <a href="kinds/one-time-product.md#step-3-to-4-first-to-ramen"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-ramen-dark.svg"><img src="images/next/to-ramen-light.svg" width="15%" alt="Step 4: Ramen"></picture></a>
  <a href="kinds/one-time-product.md#step-4-to-5-ramen-to-freedom"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-freedom-dark.svg"><img src="images/next/to-freedom-light.svg" width="15%" alt="Step 5: Freedom"></picture></a>
</p>

<br>

<a name="app-people-install"></a>

<p align="center"><a href="kinds/app.md"><picture><source media="(prefers-color-scheme: dark)" srcset="images/kinds/app-dark.svg"><img src="images/kinds/app-light.svg" width="100%" alt="App people install: people download it onto their phone, computer or browser. An iPhone or Android app, a Mac or Windows app, a browser extension. You measure it in users or installs, or money if it is paid."></picture></a></p>

- [ ] **It installs without warnings.** ![high]

  **Check:** Install it on a device that has never had it.<br>
  **Good:** It installs from the store, or the download opens with no security warning.<br>
  **Fix:** On a Mac, sign and notarise the app with your Apple Developer account. On Windows, sign the installer.<br>
  📖 [Apple: notarizing macOS software](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution)

- [ ] **Your store listing sells it.** ![high]

  **Check:** Open your listing as a visitor.<br>
  **Good:** A clear name, one line on what it does, real screenshots and your own icon.<br>
  **Fix:** Replace placeholder screenshots with real ones from the app.

- [ ] **It has a page on your own domain.** ![high]

  **Check:** Open your site.<br>
  **Good:** It says what the app does and has an install button that works.<br>
  **Fix:** Make a one-page site and run it through [the list above](#is-your-product-ready-for-people).

- [ ] **Your listing says what data the app collects.** ![high]<br>
  Stores reject apps without it.

  **Check:** Open the privacy section of your store listing.<br>
  **Good:** It is filled in and links to your privacy policy.<br>
  **Fix:** Complete the privacy questions in App Store Connect, Google Play Console or the Chrome Web Store dashboard.

- [ ] **If it is paid, a stranger can buy it.** ![high]

  **Check:** Buy it from a second account.<br>
  **Good:** The purchase goes through and the paid features unlock.<br>
  **Fix:** Finish the paid apps agreement and tax forms in your store account. Purchases stay switched off until you do.

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="images/next/label-dark.svg"><img src="images/next/label-light.svg" width="15%" alt="Your next step"></picture>
  <a href="kinds/app.md#step-2-to-3-shipped-to-first"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-first-dark.svg"><img src="images/next/to-first-light.svg" width="15%" alt="Step 3: First"></picture></a>
  <a href="kinds/app.md#step-3-to-4-first-to-ramen"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-ramen-dark.svg"><img src="images/next/to-ramen-light.svg" width="15%" alt="Step 4: Ramen"></picture></a>
  <a href="kinds/app.md#step-4-to-5-ramen-to-freedom"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-freedom-dark.svg"><img src="images/next/to-freedom-light.svg" width="15%" alt="Step 5: Freedom"></picture></a>
</p>

<br>

<a name="tool-for-developers"></a>

<p align="center"><a href="kinds/developer-tool.md"><picture><source media="(prefers-color-scheme: dark)" srcset="images/kinds/developer-tool-dark.svg"><img src="images/kinds/developer-tool-light.svg" width="100%" alt="Tool for developers: other developers build with it. An npm or PyPI package, a CLI, an API, an MCP server. You measure it in downloads each month."></picture></a></p>

- [ ] **Developers can get it where they usually look.** ![high]

  **Check:** Search for it on npm or PyPI, or open your API address.<br>
  **Good:** Your package page shows up, or the API answers.<br>
  **Fix:** Publish it with `npm publish` or the equivalent. For an API or MCP server, put it on a public address.

- [ ] **A developer goes from nothing to working in five minutes.** ![high]

  **Check:** Time yourself following your own quickstart.<br>
  **Good:** One install command, one example and a visible result in under five minutes.

  ```bash
  npm install your-tool
  npx your-tool init
  ```

  **Fix:** Cut every step that is not needed for the first result.

- [ ] **Your quickstart works on a fresh machine.** ![high]

  **Check:** Follow it in a clean container:

  ```bash
  docker run -it --rm node:22 bash
  ```

  **Good:** Every command works as written.<br>
  **Fix:** Add each missing step or dependency to the quickstart.

- [ ] **It has a version number and says what may still change.** ![medium]

  **Check:** Look at your package page and README.<br>
  **Good:** A version such as `0.3.0` and a line like "The config format may change before 1.0".<br>
  **Fix:** Add that line to the README.

- [ ] **It has a licence or API terms.** ![high]

  **Check:** Look for a `LICENSE` file in the repo, or a terms link on your API site.<br>
  **Good:** One of them is there.<br>
  **Fix:** Add a `LICENSE` file or write short terms of use.

- [ ] **Errors say what went wrong and what to do.** ![medium]

  **Check:** Run it with a wrong key or a missing setting.<br>
  **Good:** A message like "Missing API key. Set YOUR_TOOL_KEY or run your-tool login".<br>
  **Fix:** Rewrite each error to name the problem and the next step.

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="images/next/label-dark.svg"><img src="images/next/label-light.svg" width="15%" alt="Your next step"></picture>
  <a href="kinds/developer-tool.md#step-2-to-3-shipped-to-first"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-first-dark.svg"><img src="images/next/to-first-light.svg" width="15%" alt="Step 3: First"></picture></a>
  <a href="kinds/developer-tool.md#step-3-to-4-first-to-ramen"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-ramen-dark.svg"><img src="images/next/to-ramen-light.svg" width="15%" alt="Step 4: Ramen"></picture></a>
  <a href="kinds/developer-tool.md#step-4-to-5-ramen-to-freedom"><picture><source media="(prefers-color-scheme: dark)" srcset="images/next/to-freedom-dark.svg"><img src="images/next/to-freedom-light.svg" width="15%" alt="Step 5: Freedom"></picture></a>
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
