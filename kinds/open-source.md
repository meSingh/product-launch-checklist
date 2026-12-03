<p align="center"><a href="../README.md"><picture><source media="(prefers-color-scheme: dark)" srcset="../images/kinds/open-source-banner-dark.svg"><img src="../images/kinds/open-source-banner-light.svg" width="100%" alt="Product Launch Checklist for open source projects: your code is public on GitHub and anyone can use it. You measure it in GitHub stars."></picture></a></p>

<p align="center">
  <a href="../README.md#open-source-project"><picture><source media="(prefers-color-scheme: dark)" srcset="../images/kinds/open-source/1-grind-dark.svg"><img src="../images/kinds/open-source/1-grind-light.svg" width="13%" alt="Step 1: Grind"></picture></a>
  <a href="../README.md#open-source-project"><picture><source media="(prefers-color-scheme: dark)" srcset="../images/kinds/open-source/2-shipped-dark.svg"><img src="../images/kinds/open-source/2-shipped-light.svg" width="13%" alt="Step 2: Shipped"></picture></a>
  <a href="#step-2-to-3-shipped-to-first"><picture><source media="(prefers-color-scheme: dark)" srcset="../images/kinds/open-source/3-first-dark.svg"><img src="../images/kinds/open-source/3-first-light.svg" width="13%" alt="Step 3: First"></picture></a>
  <a href="#step-3-to-4-first-to-ramen"><picture><source media="(prefers-color-scheme: dark)" srcset="../images/kinds/open-source/4-ramen-dark.svg"><img src="../images/kinds/open-source/4-ramen-light.svg" width="13%" alt="Step 4: Ramen"></picture></a>
  <a href="#step-4-to-5-ramen-to-freedom"><picture><source media="(prefers-color-scheme: dark)" srcset="../images/kinds/open-source/5-freedom-dark.svg"><img src="../images/kinds/open-source/5-freedom-light.svg" width="13%" alt="Step 5: Freedom"></picture></a>
  <a href="#step-5-to-6-freedom-to-made-it"><picture><source media="(prefers-color-scheme: dark)" srcset="../images/kinds/open-source/6-made-it-dark.svg"><img src="../images/kinds/open-source/6-made-it-light.svg" width="13%" alt="Step 6: Made it"></picture></a>
  <a href="#step-6-to-7-made-it-to-s-tier"><picture><source media="(prefers-color-scheme: dark)" srcset="../images/kinds/open-source/7-s-tier-dark.svg"><img src="../images/kinds/open-source/7-s-tier-light.svg" width="13%" alt="Step 7: S-tier"></picture></a>
</p>

Not public yet? Start with the [open source basics](../README.md#open-source-project). If the project has a website, [Is your product ready for people?](../README.md#is-your-product-ready-for-people) applies to it too.

Every item says **how** to do it and what **done** looks like.

![high] Do it first &nbsp;&nbsp; ![medium] Do it soon after &nbsp;&nbsp; ![low] Nice to have

<br>

<p align="center"><img src="../images/dividers/divider.svg" width="100%" alt=""></p>

## Step 2 to 3: Shipped to First

<picture><source media="(prefers-color-scheme: dark)" srcset="../images/kinds/open-source/3-first-dark.svg"><img src="../images/kinds/open-source/3-first-light.svg" width="72" align="left" alt="Step 3: First"></picture> **You get here when someone you have never met stars it, opens an issue or sends a pull request.**

<br clear="left">

Your code is public and it works. Nobody has found it yet. This step is about putting it in front of the people who would use it and making it easy for them to take part.

| | |
|---|---|
| **Put your time into** | One community at a time and quick replies. |
| **Leave for later** | A docs site, a logo and a roadmap. |

- [ ] **You posted it where its users hang out.** ![high]

  **How:** Pick one place: Show HN, the subreddit for your language or framework, or the Discord of the tool it plugs into. Say what it does, why you built it and what is missing. Stay around to answer.<br>
  **Done when:** The post is up and every comment has a reply. Then do the next place.<br>
  📖 [Show HN guidelines](https://news.ycombinator.com/showhn.html)

- [ ] **Newcomers can see how to help.** ![high]

  **How:** Turn on Issues in the repo settings. Add a `CONTRIBUTING.md` with how to run the project and send a change. Label three small issues `good first issue`.<br>
  **Done when:** Your repo's "Contribute" page lists those issues.<br>
  📖 [GitHub: healthy contributions](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions)

- [ ] **Every issue gets a reply within two days.** ![high]<br>
  A slow first reply is how projects lose first-time contributors.

  **How:** Turn on email or mobile notifications for the repo. Even "thanks, looking at this" counts.<br>
  **Done when:** No open issue has waited more than two days for a first reply.

- [ ] **It is on the lists people browse for its field.** ![medium]

  **How:** Find the awesome lists for your language or tool. Read each list's rules and send a pull request adding your project.<br>
  **Done when:** Your project is merged into at least one list.<br>
  🛠 [awesome](https://github.com/sindresorhus/awesome)

- [ ] **A stranger stars it, opens an issue or sends a pull request.** ![high]

  **How:** Keep posting and replying.<br>
  **Done when:** A name you do not recognise shows up in your stars, issues or pull requests. You are on step 3.

<br>

<p align="center"><img src="../images/dividers/divider.svg" width="100%" alt=""></p>

## Step 3 to 4: First to Ramen

<picture><source media="(prefers-color-scheme: dark)" srcset="../images/kinds/open-source/4-ramen-dark.svg"><img src="../images/kinds/open-source/4-ramen-light.svg" width="72" align="left" alt="Step 4: Ramen"></picture> **You get here at 1,000 stars, when people find it without you telling each one.**

<br clear="left">

Strangers use it. This step is about becoming something people can rely on and find without you: clear docs, steady releases and your first outside contributors.

| | |
|---|---|
| **Put your time into** | Docs, releases and helping contributors get their first change merged. |
| **Leave for later** | Governance and funding. |

- [ ] **Your docs have an example for everything.** ![high]

  **How:** Go through every option and command and add a short example that runs. Move the docs to a site once the README gets long.<br>
  **Done when:** A new user can copy an example for anything they want to do.<br>
  🛠 [Docusaurus](https://docusaurus.io) · [Starlight](https://starlight.astro.build) · [VitePress](https://vitepress.dev)

- [ ] **Releases come out regularly and say what changed.** ![high]

  **How:** On GitHub click "Draft a new release", then "Generate release notes". Add a line on anything users must change.<br>
  **Done when:** Your last three releases each have notes.<br>
  📖 [Automatically generated release notes](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes)

- [ ] **You wrote the story once.** ![medium]

  **How:** Write a blog post on why you built it, how it works and what you learned. Link it from the README.<br>
  **Done when:** The post is published and shared in the places from step 3.

- [ ] **Someone outside merged their first change.** ![high]

  **How:** Review pull requests within two days and help contributors over the line.<br>
  **Done when:** A pull request from someone else is merged and they are thanked in the release notes.

- [ ] **Other projects depend on it.** ![medium]

  **How:** Look at the "Used by" count on your repo page, or the dependents tab on npm.<br>
  **Done when:** At least a handful of public projects use it.

- [ ] **Users have a place to talk.** ![medium]

  **How:** Turn on GitHub Discussions in the repo settings, or open a Discord server and link it in the README.<br>
  **Done when:** Questions go there and not into issues.

<br>

<p align="center"><img src="../images/dividers/divider.svg" width="100%" alt=""></p>

## Step 4 to 5: Ramen to Freedom

<picture><source media="(prefers-color-scheme: dark)" srcset="../images/kinds/open-source/5-freedom-dark.svg"><img src="../images/kinds/open-source/5-freedom-light.svg" width="72" align="left" alt="Step 5: Freedom"></picture> **You get here at 10,000 stars, when the project no longer rests on you alone.**

<br clear="left">

People depend on it. This step is about making sure the project does not stop when you do: shared maintenance, tests, a stable version and a way to pay for the work.

| | |
|---|---|
| **Put your time into** | Sharing control and making promises you can keep. |
| **Leave for later** | A foundation or a company around the project. |

- [ ] **Someone else can merge.** ![high]

  **How:** Invite your most regular contributor as a maintainer in the repo settings.<br>
  **Done when:** They have merged a pull request without you.

- [ ] **Your community files are in place.** ![high]

  **How:** Open Insights, then "Community Standards" on your repo and add each file it lists as missing.<br>
  **Done when:** Every line on that page has a green tick.<br>
  📖 [Contributor Covenant](https://www.contributor-covenant.org)

- [ ] **Tests run on every pull request.** ![high]

  **How:** Add this file as `.github/workflows/test.yml` and change the last line to your own test command:

  ```yaml
  on: [pull_request]
  jobs:
    test:
      runs-on: ubuntu-latest
      steps:
        - uses: actions/checkout@v4
        - run: npm ci && npm test
  ```
<br>
  **Done when:** New pull requests show a green tick or a red cross from the tests.

- [ ] **At least 3 in 10 merged changes come from other people.** ![medium]

  **How:** Open Insights, then "Contributors" and set the period to the last 90 days.<br>
  **Done when:** Other people account for 30% or more of merged pull requests.

- [ ] **You released 1.0 and said what stays stable.** ![high]

  **How:** List what you promise not to break. Tag `v1.0.0` and put the list in the release notes.<br>
  **Done when:** 1.0 is published with that list.<br>
  📖 [Semantic Versioning](https://semver.org)

- [ ] **People know how to report a security problem privately.** ![high]

  **How:** Add a `SECURITY.md` and turn on "Private vulnerability reporting" under Settings, "Code security".<br>
  **Done when:** The Security tab of your repo shows a "Report a vulnerability" button.

- [ ] **People can fund it.** ![medium]

  **How:** Set up GitHub Sponsors or Open Collective and add a `.github/FUNDING.yml` naming it.<br>
  **Done when:** A "Sponsor" button shows on your repo page.<br>
  🛠 [GitHub Sponsors](https://github.com/sponsors) · [Open Collective](https://opencollective.com)

<br>

<p align="center"><img src="../images/dividers/divider.svg" width="100%" alt=""></p>

## Step 5 to 6: Freedom to Made it

<picture><source media="(prefers-color-scheme: dark)" srcset="../images/kinds/open-source/6-made-it-dark.svg"><img src="../images/kinds/open-source/6-made-it-light.svg" width="72" align="left" alt="Step 6: Made it"></picture> **You get here at 30,000 stars.**

<br clear="left">

The project has a team. This step is about running it the way thousands of users need: releases, security and paid time that do not hang on one person.

| | |
|---|---|
| **Put your time into** | Release process, security handling and funding real hours. |
| **Leave for later** | Work that only one person can do. |

- [ ] **Releases go out without you.** ![high]

  **How:** Automate publishing with a workflow, and give another maintainer the rights to trigger it.<br>
  **Done when:** A release shipped while you were away.

- [ ] **People from more than one company contribute regularly.** ![high]

  **How:** Look at who your regular contributors work for. Invite teams that depend on the project to take on an area.<br>
  **Done when:** Regular contributors come from at least two organisations.

- [ ] **Security reports are handled within a time you have published.** ![high]

  **How:** Write the time in `SECURITY.md`, for example "We reply within three working days".<br>
  **Done when:** Your last report was answered inside that time.

- [ ] **Users can see what is coming next.** ![medium]

  **How:** Keep a public roadmap as a pinned issue or a project board.<br>
  **Done when:** The roadmap was updated in the last month.

- [ ] **Someone is paid to work on it.** ![medium]

  **How:** Use sponsorship money, a grant or an employer who funds time on it.<br>
  **Done when:** At least one person has paid hours for the project.

<br>

<p align="center"><img src="../images/dividers/divider.svg" width="100%" alt=""></p>

## Step 6 to 7: Made it to S-tier

<picture><source media="(prefers-color-scheme: dark)" srcset="../images/kinds/open-source/7-s-tier-dark.svg"><img src="../images/kinds/open-source/7-s-tier-light.svg" width="72" align="left" alt="Step 7: S-tier"></picture> **You get here at 75,000 stars.**

<br clear="left">

It is part of how people build software. This step is about making sure it outlasts everyone working on it today.

| | |
|---|---|
| **Put your time into** | Ownership, long-term support and the projects that build on you. |
| **Leave for later** | Rewrites that break those projects. |

- [ ] **The project would outlast you.** ![high]

  **How:** Move it to a foundation or a company, or publish a written plan for who takes over.<br>
  **Done when:** The repo and its accounts are owned by more than one person.<br>
  📖 [OpenJS Foundation](https://openjsf.org) · [Linux Foundation](https://www.linuxfoundation.org)

- [ ] **Well-known projects are built on it.** ![high]

  **How:** Look at your dependents list and keep in touch with the biggest ones before breaking changes.<br>
  **Done when:** Projects people recognise by name depend on it.

- [ ] **Older versions get fixes for a time you have published.** ![medium]

  **How:** Publish a support policy, for example "Each major version gets security fixes for 12 months".<br>
  **Done when:** The policy is in the README and the last security fix reached every supported version.

[low]: ../images/low.svg
[medium]: ../images/medium.svg
[high]: ../images/high.svg
