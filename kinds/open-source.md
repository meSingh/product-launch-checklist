<p align="center"><a href="../README.md"><img src="../images/banner.svg" alt="Product Launch Checklist by dev.express" width="100%"></a></p>

<p align="center"><img src="../images/kinds/open-source.svg" width="100%" alt="Open source project: your code is public on GitHub and anyone can use it. A library, a framework, a self-hosted app, a CLI. You measure it in GitHub stars."></p>

<p>
  <a href="../README.md#is-your-product-ready-for-people"><img src="../images/stages/1-grind.svg" width="13%" alt="1 Grind"></a>
  <a href="../README.md#is-your-product-ready-for-people"><img src="../images/stages/2-shipped.svg" width="13%" alt="2 Shipped"></a>
  <a href="#step-2-to-3-shipped-to-first"><img src="../images/stages/3-first.svg" width="13%" alt="3 First"></a>
  <a href="#step-3-to-4-first-to-ramen"><img src="../images/stages/4-ramen.svg" width="13%" alt="4 Ramen"></a>
  <a href="#step-4-to-5-ramen-to-freedom"><img src="../images/stages/5-freedom.svg" width="13%" alt="5 Freedom"></a>
  <a href="#step-5-to-6-freedom-to-made-it"><img src="../images/stages/6-made-it.svg" width="13%" alt="6 Made it"></a>
  <a href="#step-6-to-7-made-it-to-s-tier"><img src="../images/stages/7-s-tier.svg" width="13%" alt="7 S-tier"></a>
</p>

Not public yet? Start with the [open source basics](../README.md#open-source-project). If the project has a website, [Is your product ready for people?](../README.md#is-your-product-ready-for-people) applies to it too.

![high] Do it first &nbsp;&nbsp; ![medium] Do it soon after &nbsp;&nbsp; ![low] Nice to have

<br>

<p align="center"><img src="../images/dividers/divider.svg" width="100%" alt=""></p>

## Step 2 to 3: Shipped to First

<img src="../images/stages/3-first.svg" width="64" align="left" alt="Step 3"> **You get here when someone you have never met stars it, opens an issue or sends a pull request.**

<br clear="left">

- [ ] **You posted it where its users hang out.** ![high]<br>
  Show HN, the subreddit for your language or framework, the Discord or forum of the tool it plugs into. One place at a time, so you can answer every comment.<br>
  📖 [Show HN guidelines](https://news.ycombinator.com/showhn.html)

- [ ] **Newcomers can see how to help.** ![high]<br>
  Issues are on, there is a `CONTRIBUTING.md` and a few issues are labelled `good first issue`. GitHub shows those labels to people looking for something to work on.<br>
  📖 [GitHub: healthy contributions](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions)

- [ ] **Every issue gets a reply within two days.** ![high]<br>
  Even "thanks, looking at this" keeps people around. A slow first reply is how projects lose first-time contributors.

- [ ] **It is on the lists people browse for its field.** ![medium]<br>
  The awesome lists and registries for your language or tool. Read each list's rules first.<br>
  🛠 [awesome](https://github.com/sindresorhus/awesome)

- [ ] **A stranger stars it, opens an issue or sends a pull request.** ![high]<br>
  You are on step 3.

<br>

<p align="center"><img src="../images/dividers/divider.svg" width="100%" alt=""></p>

## Step 3 to 4: First to Ramen

<img src="../images/stages/4-ramen.svg" width="64" align="left" alt="Step 4"> **You get here at 1,000 stars, when people find it without you telling each one.**

<br clear="left">

- [ ] **Your docs have an example for everything.** ![high]<br>
  In the README or on a docs site. Every option and command has an example that runs.<br>
  🛠 [Docusaurus](https://docusaurus.io) · [Starlight](https://starlight.astro.build) · [VitePress](https://vitepress.dev)

- [ ] **Releases come out regularly and say what changed.** ![high]<br>
  GitHub can write the notes from merged pull requests.<br>
  📖 [Automatically generated release notes](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes)

- [ ] **You wrote the story once.** ![medium]<br>
  Why you built it and how it works, as a blog post. It gets shared far more than a repo link.

- [ ] **Someone outside merged their first change.** ![high]<br>
  Thank them in the release notes.

- [ ] **Other projects depend on it.** ![medium]<br>
  The "Used by" count on your repo page shows it.

- [ ] **Users have a place to talk.** ![medium]<br>
  GitHub Discussions or a chat server, so questions stop landing in issues.

<br>

<p align="center"><img src="../images/dividers/divider.svg" width="100%" alt=""></p>

## Step 4 to 5: Ramen to Freedom

<img src="../images/stages/5-freedom.svg" width="64" align="left" alt="Step 5"> **You get here at 10,000 stars, when the project no longer rests on you alone.**

<br clear="left">

- [ ] **Someone else can merge.** ![high]<br>
  Give a regular contributor maintainer rights.

- [ ] **Your community files are in place.** ![high]<br>
  `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` and a short note on how decisions get made. Your repo's Community Standards page shows what is missing.<br>
  📖 [Contributor Covenant](https://www.contributor-covenant.org)

- [ ] **Tests run on every pull request.** ![high]

  ```yaml
  # .github/workflows/test.yml
  on: [pull_request]
  jobs:
    test:
      runs-on: ubuntu-latest
      steps:
        - uses: actions/checkout@v4
        - run: npm ci && npm test
  ```

- [ ] **At least 3 in 10 merged changes come from other people.** ![medium]<br>
  Over the last 90 days.

- [ ] **You released 1.0 and said what stays stable.** ![high]<br>
  📖 [Semantic Versioning](https://semver.org)

- [ ] **People know how to report a security problem privately.** ![high]<br>
  A `SECURITY.md`, and private vulnerability reporting switched on in the repo settings.

- [ ] **People can fund it.** ![medium]<br>
  🛠 [GitHub Sponsors](https://github.com/sponsors) · [Open Collective](https://opencollective.com)

<br>

<p align="center"><img src="../images/dividers/divider.svg" width="100%" alt=""></p>

## Step 5 to 6: Freedom to Made it

<img src="../images/stages/6-made-it.svg" width="64" align="left" alt="Step 6"> **You get here at 30,000 stars.**

<br clear="left">

- [ ] **Releases go out without you.** ![high]
- [ ] **People from more than one company contribute regularly.** ![high]
- [ ] **Security reports are handled within a time you have published.** ![high]
- [ ] **Someone is paid to work on it.** ![medium]<br>
  Through sponsors or an employer.

<br>

<p align="center"><img src="../images/dividers/divider.svg" width="100%" alt=""></p>

## Step 6 to 7: Made it to S-tier

<img src="../images/stages/7-s-tier.svg" width="64" align="left" alt="Step 7"> **You get here at 75,000 stars.**

<br clear="left">

- [ ] **The project would outlast you.** ![high]<br>
  A foundation, a company or a written plan for who takes over.<br>
  📖 [OpenJS Foundation](https://openjsf.org) · [Linux Foundation](https://www.linuxfoundation.org)
- [ ] **Well-known projects are built on it.** ![high]
- [ ] **Older versions get fixes for a time you have published.** ![medium]

[low]: ../images/low.svg
[medium]: ../images/medium.svg
[high]: ../images/high.svg
