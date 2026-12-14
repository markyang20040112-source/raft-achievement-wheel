[繁體中文](README.md) · **English**

<p align="left">
  <a href="https://markyang20040112-source.github.io/raft-achievement-wheel/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
      <img src="assets/banner-light.svg" alt="Raft Achievement Roulette Website" width="100%" />
    </picture>
  </a>
</p>

<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-badges-en-dark.svg" />
    <img src="assets/pipeline-badges-en-light.svg" alt="Workflow: Pick Pool & Weights, Spin Next Goal, Complete & Check Off, Sync via QR or Cloud" />
  </picture>
</p>

> Finished the main story and staring at unfinished achievements without knowing where to start? Turn achievement hunting into a weighted roulette mini-game right in your browser.

**[▶ Launch Raft Achievement Roulette Website](https://markyang20040112-source.github.io/raft-achievement-wheel/)** (Free, browser-based, no sign-in required)

[Showcase](#showcase) · [Key Features](#features) · [Cross-Device Sync](#sync) · [Local Setup & Data](#more)

---

<a id="showcase"></a>
## Live Website Showcase

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/showcase/01-wheel-and-list.png" alt="Weighted Wheel & Achievement Overview" width="100%" />
      <br />
      <strong>Weighted Wheel &amp; Live Pool</strong>: Sector sizes adapt to Steam global completion rates alongside your interactive checklist.
    </td>
    <td width="50%" valign="top">
      <img src="assets/showcase/02-winner-modal.png" alt="Drawn Goal & Unlock Hint Modal" width="100%" />
      <br />
      <strong>Goal Reveal &amp; Hints</strong>: Read the unlock condition immediately after each spin, then check it off once cleared.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/showcase/03-filter-search.png" alt="Category Filter & Bilingual Search" width="100%" />
      <br />
      <strong>Category Filter &amp; Search</strong>: Filter by category or search bilingual titles and requirements, with hidden-achievement tags.
    </td>
    <td width="50%" valign="top">
      <img src="assets/showcase/04-sync-modal.png" alt="QR Code Cross-Device Sync" width="100%" />
      <br />
      <strong>Account-Free QR Sync</strong>: Scan a generated QR code to carry your checklist and wheel pool straight to your phone.
    </td>
  </tr>
</table>

---

<a id="features"></a>
## Key Features

* **Dynamic Weight Modes**: Spin by Steam global completion rate (accessible goals first), equal odds, inverse challenge mode (rarest goals first), or custom weights.
* **Quick Pool Presets**: Shuffle a subset of remaining goals, isolate a single category, or toggle items in and out of the wheel anytime.
* **Instant Unlock Hints**: Every spin reveals the requirement details; mark an achievement done only after you actually unlock it in-game.
* **Desktop & Mobile Friendly**: Side-by-side panels on desktop and clean view tabs on narrow screens.

---

<a id="sync"></a>
## Cross-Device Sync Without an Account

* **Instant QR & URL Sync**: Compress your completion status and wheel pool into a shareable QR code for your phone—no login required.
* **Optional Private Cloud Sync & Backup**: Connect a personal GitHub Gist for automatic two-way sync across devices, or export/import backups anytime.

---

> *Disclaimer: Spin results are left purely to fate and the sea, not optimal achievement routing. Any back-to-back grindy endgame challenges are strictly between you and RNG—no liability accepted...*

<a id="more"></a>
<details>
<summary>Run Locally or Check Data Sources</summary>

```bash
git clone https://github.com/markyang20040112-source/raft-achievement-wheel.git
cd raft-achievement-wheel
```

Open `index.html` directly in any modern browser—zero build steps or dependencies required.

* Achievement titles, icons, and requirements: [Raft Official Wiki](https://raft.fandom.com/zh/wiki/%E6%88%90%E5%B0%B1?variant=zh-tw).
* Global completion rates: cross-referenced from Steam global achievement statistics and Exophase.

</details>

---

[Raft on Steam](https://store.steampowered.com/app/648800/Raft/) · [MIT License](LICENSE)
