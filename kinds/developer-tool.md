<p align="center"><a href="../README.md"><img src="../images/banner.svg" alt="Product Launch Checklist by dev.express" width="100%"></a></p>

<p align="center"><img src="../images/kinds/developer-tool.svg" width="100%" alt="Tool for developers: other developers build with it. An npm or PyPI package, a CLI, an API, an MCP server. You measure it in downloads each month."></p>

<p>
  <a href="../README.md#is-your-product-ready-for-people"><img src="../images/stages/1-grind.svg" width="13%" alt="1 Grind"></a>
  <a href="../README.md#is-your-product-ready-for-people"><img src="../images/stages/2-shipped.svg" width="13%" alt="2 Shipped"></a>
  <a href="#step-2-to-3-shipped-to-first"><img src="../images/stages/3-first.svg" width="13%" alt="3 First"></a>
  <a href="#step-3-to-4-first-to-ramen"><img src="../images/stages/4-ramen.svg" width="13%" alt="4 Ramen"></a>
  <a href="#step-4-to-5-ramen-to-freedom"><img src="../images/stages/5-freedom.svg" width="13%" alt="5 Freedom"></a>
  <a href="#step-5-and-beyond"><img src="../images/stages/6-made-it.svg" width="13%" alt="6 Made it"></a>
  <a href="#step-5-and-beyond"><img src="../images/stages/7-s-tier.svg" width="13%" alt="7 S-tier"></a>
</p>

Not published yet? Start with the [developer tool basics](../README.md#tool-for-developers). If it is open source, the [open source project](open-source.md) list applies too. If you charge for it, use the [paid web app](paid-web-app.md) list for selling it.

Every item says **how** to do it and what **done** looks like.

![high] Do it first &nbsp;&nbsp; ![medium] Do it soon after &nbsp;&nbsp; ![low] Nice to have

<br>

<p align="center"><img src="../images/dividers/divider.svg" width="100%" alt=""></p>

## Step 2 to 3: Shipped to First

<img src="../images/stages/3-first.svg" width="64" align="left" alt="Step 3"> **You get here when a developer you have never met uses it for real.**

<br clear="left">

- [ ] **Every command or call is documented with an example.** ![high]

  **How:** List every public command, function or endpoint. Give each one a short example and run it to make sure it works.<br>
  **Done when:** Nothing public is missing from the docs.

- [ ] **AI agents can learn your tool from one page.** ![high]<br>
  More developers now try a tool through their agent first.

  **How:** Write one page with what it does, how to sign in and the main calls. Give the link to an agent and ask it to use your tool.<br>
  **Done when:** The agent makes a working call without asking you anything.<br>
  📖 [llmstxt.org](https://llmstxt.org) · [Model Context Protocol](https://modelcontextprotocol.io)

- [ ] **You posted it with something real built with it.** ![high]

  **How:** Build a small real thing with your tool. Record the terminal and post it where its users are.<br>
  **Done when:** The post is up and every comment has a reply.<br>
  🛠 [VHS](https://github.com/charmbracelet/vhs) turns a script into a terminal GIF

- [ ] **It is on the lists and registries for its field.** ![medium]

  **How:** Send a pull request to the awesome lists for your language. For an MCP server, submit it to the MCP registry.<br>
  **Done when:** It is listed in at least one.

- [ ] **People can report problems and get a reply within two days.** ![high]

  **How:** Turn on Issues, or put a support email in the README. Turn on notifications.<br>
  **Done when:** No report has waited more than two days.

- [ ] **A developer you do not know uses it.** ![high]

  **How:** Keep posting and answering.<br>
  **Done when:** Downloads, an issue or a mention comes from someone you have never met. You are on step 3.

<br>

<p align="center"><img src="../images/dividers/divider.svg" width="100%" alt=""></p>

## Step 3 to 4: First to Ramen

<img src="../images/stages/4-ramen.svg" width="64" align="left" alt="Step 4"> **You get here at 1,000 downloads a month.**

<br clear="left">

- [ ] **Your docs link to three real things people built with it.** ![high]

  **How:** Ask users what they made and ask permission to link it.<br>
  **Done when:** A "Built with" section in the docs has three links.

- [ ] **Releases come out regularly and say what changed.** ![high]

  **How:** Automate the changelog and version bump so releasing takes one step.<br>
  **Done when:** Your last three releases each have notes.<br>
  🛠 [Changesets](https://github.com/changesets/changesets) · [release-please](https://github.com/googleapis/release-please)

- [ ] **There is a guide for the job most people install it for.** ![high]

  **How:** Ask users what they use it for. Write that one task from start to finish.<br>
  **Done when:** The guide is linked from the top of the README.

- [ ] **Other projects depend on it.** ![medium]

  **How:** Check the dependents tab on npm or the "Used by" count on GitHub.<br>
  **Done when:** At least a handful of public projects use it.

- [ ] **Breaking changes are announced before they land.** ![high]

  **How:** Print a deprecation warning in one release and make the change in the next.<br>
  **Done when:** Your last breaking change had a warning a release earlier.

<br>

<p align="center"><img src="../images/dividers/divider.svg" width="100%" alt=""></p>

## Step 4 to 5: Ramen to Freedom

<img src="../images/stages/5-freedom.svg" width="64" align="left" alt="Step 5"> **You get here at 10,000 downloads a month.**

<br clear="left">

- [ ] **You released 1.0 and said what stays stable.** ![high]

  **How:** List what you promise not to break. Tag `v1.0.0` and put the list in the release notes.<br>
  **Done when:** 1.0 is published with that list.<br>
  📖 [Semantic Versioning](https://semver.org)

- [ ] **Tests run on every change.** ![high]

  **How:** Add a workflow that runs your tests on each pull request.<br>
  **Done when:** Pull requests show a green tick or a red cross from the tests.

- [ ] **People know how to report a security problem privately.** ![high]

  **How:** Add a `SECURITY.md` and turn on "Private vulnerability reporting" in the repo settings.<br>
  **Done when:** The Security tab shows a "Report a vulnerability" button.

- [ ] **There is an upgrade guide from each older major version.** ![medium]

  **How:** For each major version, list what changed and what to edit.<br>
  **Done when:** A user on any older version can follow a guide to the latest.

- [ ] **Someone else can publish a release.** ![high]

  **How:** Give a second maintainer publish rights on the registry and write the steps down.<br>
  **Done when:** They have published a release without you.

- [ ] **An API or hosted tool has a public status page.** ![medium]

  **How:** Set up a status page and link it from your docs.<br>
  **Done when:** It shows current status and past incidents.<br>
  🛠 [Better Stack](https://betterstack.com) · [Instatus](https://instatus.com)

<br>

<p align="center"><img src="../images/dividers/divider.svg" width="100%" alt=""></p>

## Step 5 and beyond

Follow the [open source project](open-source.md#step-5-to-6-freedom-to-made-it) list from here, or the [paid web app](paid-web-app.md#step-5-to-6-freedom-to-made-it) list if you charge for it.

[low]: ../images/low.svg
[medium]: ../images/medium.svg
[high]: ../images/high.svg
