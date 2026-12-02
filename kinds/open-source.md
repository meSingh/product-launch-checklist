<h1 align="center">Open source project</h1>

<p align="center"><a href="../README.md">⬅ Product Launch Checklist</a></p>

<p id="stages" align="center">
  <a href="../README.md#open-source-project">Grind to Shipped</a> •
  <a href="#shipped-to-first">Shipped to First</a> •
  <a href="#first-to-ramen">First to Ramen</a> •
  <a href="#ramen-to-freedom">Ramen to Freedom</a> •
  <a href="#freedom-to-made-it">Freedom to Made it</a> •
  <a href="#made-it-to-s-tier">Made it to S-tier</a>
</p>

An open source project counts GitHub stars. Grind to Shipped is on the [main page](../README.md#open-source-project). If the project has a website, the [basics every product needs](../README.md#grind-to-shipped-every-product) apply to it too.

---

## Shipped to First

![Goal](https://img.shields.io/badge/goal-a%20stranger%20stars%2C%20files%20an%20issue%20or%20sends%20a%20PR-ff7a1a?style=flat-square)

- [ ] **Post it where its users are:** ![high] Show HN, the subreddit for your language or framework, the Discord or forum of the tool it plugs into. One place at a time, so you can answer every comment.
    * 📖 [Show HN guidelines](https://news.ycombinator.com/showhn.html)

- [ ] **Open the door to contributors:** ![high] Issues are switched on, there is a `CONTRIBUTING.md` and a few issues carry the `good first issue` label. GitHub surfaces those labels to people looking for something to work on.
    * 📖 [GitHub: encouraging helpful contributions](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions)

- [ ] **Answer every issue within two days:** ![high] Even a "thanks, looking at this" keeps people around. A slow first reply is how projects lose first-time contributors.

- [ ] **Get on the lists for its field:** ![medium] The awesome lists and registries people browse when choosing tools. Read each list's contributing rules first.
    * 🛠 [awesome lists index](https://github.com/sindresorhus/awesome)

- [ ] **A stranger stars it, files an issue or sends a PR:** ![high] That is First.

**[⬆ back to top](#stages)**

## First to Ramen

![Goal](https://img.shields.io/badge/goal-1%2C000%20stars-ff7a1a?style=flat-square)

People find it and use it without you telling each one.

- [ ] **Docs with real examples:** ![high] In the README or on a docs site. Every option and command has an example that runs.
    * 🛠 [Docusaurus](https://docusaurus.io) · [Starlight](https://starlight.astro.build) · [VitePress](https://vitepress.dev)

- [ ] **Regular releases with notes:** ![high] Each release says what changed and what to do when upgrading. GitHub can draft the notes from merged PRs.
    * 📖 [GitHub: automatically generated release notes](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes)

- [ ] **Write the story once:** ![medium] Why you built it and how it works, as a post on your blog or dev.to. It gets shared far more than the repo link alone.

- [ ] **First outside contribution merged:** ![high] Thank the contributor in the release notes.

- [ ] **Other projects depend on it:** ![medium] The "Used by" count on the repo page shows it.

- [ ] **A place to talk:** ![medium] GitHub Discussions or a chat server, so questions stop landing in issues.

**[⬆ back to top](#stages)**

## Ramen to Freedom

![Goal](https://img.shields.io/badge/goal-10%2C000%20stars-ff7a1a?style=flat-square)

The project no longer rests on one person.

- [ ] **A second person can merge:** ![high] Give a regular contributor maintainer rights.
- [ ] **Community files in place:** ![high] `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` and a short note on how decisions get made. The repo's Community Standards page shows what is missing.
    * 📖 [Contributor Covenant](https://www.contributor-covenant.org)
- [ ] **Tests run on every pull request:** ![high]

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

- [ ] **At least 3 in 10 merged PRs from others:** ![medium] Over the last 90 days.
- [ ] **A 1.0 release:** ![high] With a clear statement of what stays stable.
    * 📖 [Semantic Versioning](https://semver.org)
- [ ] **A security policy:** ![high] A `SECURITY.md` that says how to report a problem privately. Turn on private vulnerability reporting in the repo settings.
- [ ] **Funding switched on:** ![medium] GitHub Sponsors or Open Collective, linked from a `FUNDING.yml`.
    * 🛠 [GitHub Sponsors](https://github.com/sponsors) · [Open Collective](https://opencollective.com)

**[⬆ back to top](#stages)**

## Freedom to Made it

![Goal](https://img.shields.io/badge/goal-30%2C000%20stars-ff7a1a?style=flat-square)

- [ ] **Releases go out without the founder:** ![high]
- [ ] **Contributors from more than one company:** ![high] Regularly, not once.
- [ ] **Security reports handled on a stated timeline:** ![high] Written in `SECURITY.md`.
- [ ] **Someone is paid to work on it:** ![medium] By sponsors or an employer.

**[⬆ back to top](#stages)**

## Made it to S-tier

![Goal](https://img.shields.io/badge/goal-75%2C000%20stars-ff7a1a?style=flat-square)

- [ ] **A home that outlasts any one person:** ![high] A foundation, a company or a written succession plan.
    * 📖 [OpenJS Foundation](https://openjsf.org) · [Linux Foundation](https://www.linuxfoundation.org)
- [ ] **Well-known projects build on it:** ![high]
- [ ] **Older versions get fixes for a stated time:** ![medium] A published support policy.

**[⬆ back to top](#stages)**

[low]: ../images/low.svg
[medium]: ../images/medium.svg
[high]: ../images/high.svg
