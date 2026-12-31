<div align="center">

<img src="assets/logo.svg" width="116" alt="CaptchaSonic OCR logo">

# CaptchaSonic OCR

**Pick a text captcha once. It is filled in on every visit.**

[![Chrome 116 or newer](https://img.shields.io/badge/Chrome-116%2B-0756bd?style=flat-square&logo=googlechrome&logoColor=white)](#install)
[![Manifest V3](https://img.shields.io/badge/Manifest-V3-0756bd?style=flat-square)](#install)
[![25 languages](https://img.shields.io/badge/Languages-25-0756bd?style=flat-square)](#features)
[![Discord](https://img.shields.io/badge/Discord-Join-0756bd?style=flat-square&logo=discord&logoColor=white)](https://discord.captchasonic.com)
[![Telegram](https://img.shields.io/badge/Telegram-Join-0756bd?style=flat-square&logo=telegram&logoColor=white)](https://telegram.captchasonic.com)

**[Download](https://github.com/Captcha-Sonic/CaptchaSonic-OCR/releases)** ·
**[Get an API key](https://my.captchasonic.com)** ·
[Quick start](#quick-start) ·
[Features](#features) ·
[Privacy](#privacy) ·
[Help](#help)

</div>

<br>

<p align="center">
  <a href="#quick-start">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/demo-still-dark.svg">
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/demo-still-light.svg">
      <source media="(prefers-color-scheme: dark)" srcset="assets/demo-dark.svg">
      <img src="assets/demo-light.svg" width="100%" alt="Animation: click the captcha, click the answer box, save the site. On the next visit the mascot reads the new captcha and the letters land in the answer box.">
    </picture>
  </a>
</p>

## Why CaptchaSonic OCR

Many sites have their own text captcha, so there is no ready-made solver for them. With CaptchaSonic OCR you show it the captcha **once**, with two clicks. It remembers the site and fills in the answer each time you come back.

No code, no selectors to write, and nothing to click on your next visit.

## Features

| Feature | What it means for you |
|:--|:--|
| **Pick with two clicks** | Click the captcha and the answer box. That is the whole setup. |
| **Known sites work right away** | If the popup says **Known site**, you don't need to pick anything. |
| **Reads more than pictures** | Images, canvas, SVG, CSS backgrounds and page text, also inside iframes. |
| **You decide about sending** | It fills in the answer. Sending the form is optional, with a switch for each site. |
| **Automatic model choice** | Or choose the model that looks most like your captcha. |
| **Stays out of your way** | It never overwrites what you type, and it stops after three failed tries. |
| **Works with the keyboard** | You can pick without a mouse. |
| **Speaks 25 languages** | Switch the language in the popup or the side panel. |

### What it solves

| Captcha | Supported |
|:--|:-:|
| Letters and numbers in a picture | ✅ |
| Text drawn with canvas, SVG, CSS or HTML | ✅ |
| Text captcha inside an iframe, together with its answer box | ✅ |
| "Select all images", sliders and puzzles | ❌ |
| Sums and questions | ❌ |

For the other types, see the main [CaptchaSonic extension](https://github.com/Captcha-Sonic/CaptchaSonic-Extension).

## Install

1. Download the ZIP from [Releases](https://github.com/Captcha-Sonic/CaptchaSonic-OCR/releases) and unzip it into a folder that you will keep.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose the folder that contains `manifest.json`.

<details>
<summary><strong>Update to a new version</strong></summary>

<br>

Replace the files in the same folder with the new ones. Then press **Reload** on the CaptchaSonic OCR card in `chrome://extensions`. Your API key and saved sites stay.

</details>

## Quick start

1. **Add your API key.** Click the extension's icon and paste the key. It is saved at once. You can get one from the [CaptchaSonic dashboard](https://my.captchasonic.com).
2. **Open the page** with the captcha and press **Pick captcha** in the popup.
3. **Click the captcha**, then **the answer box**.
4. **Press Save site.** The answer is filled in now, and on every later visit.

> [!NOTE]
> Each solved captcha uses your CaptchaSonic balance or plan. See [Pricing](https://captchasonic.com/en/pricing).

## Take a look

**Side panel and popup.** The side panel shows the last captcha, its answer and what is happening on the page. The popup has your balance, your API key and the **Pick captcha** button.

<p align="center">
  <a href="#take-a-look">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/side-panel-dark.png">
      <img src="assets/side-panel-light.png" width="46%" align="top" alt="Side panel: the captcha picture, the answer k7p4m and the status Answer filled">
    </picture>
  </a>
  &nbsp;
  <a href="#take-a-look">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/popup-dark.png">
      <img src="assets/popup-light.png" width="46%" align="top" alt="Popup: the balance, the hidden API key and the saved site">
    </picture>
  </a>
</p>

**Dashboard.** Search your saved sites, switch them on or off, change the model, and export them to another computer.

<p align="center">
  <a href="#take-a-look">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/dashboard-dark.png">
      <img src="assets/dashboard-light.png" width="100%" alt="Dashboard: saved sites as cards, with search, export and import">
    </picture>
  </a>
</p>

## How it works

```mermaid
flowchart LR
    A[You open<br>a saved site] --> B[The extension<br>finds the captcha]
    B --> C[CaptchaSonic<br>reads the picture]
    C --> D[The answer<br>is typed in]
    D -.->|if Auto-submit is on| E[The form<br>is sent]
```

<details>
<summary><strong>Submit and refresh buttons</strong></summary>

<br>

Both are optional in the picker.

| Button | Pick it if |
|:--|:--|
| Submit | You want the form to be sent for you. Each site then gets its own **Auto-submit** switch in the side panel. |
| Refresh | The page has a button for a new captcha. It is used when a picture cannot be read. |

</details>

<details>
<summary><strong>Pick with the keyboard</strong></summary>

<br>

| Key | What it does |
|:--|:--|
| <kbd>Space</kbd> | Select the marked element |
| <kbd>←</kbd> <kbd>→</kbd> | Go to the previous or next element |
| <kbd>↑</kbd> <kbd>↓</kbd> | Go to the outer or inner element |
| <kbd>Esc</kbd> | Close the picker |

</details>

<details>
<summary><strong>Get better answers</strong></summary>

<br>

**Automatic** works for most captchas. If the answers are often wrong, open **Saved sites** in the dashboard and choose the model that looks most like your captcha. You can also set:

- **Digits only**, if the captcha never has letters
- **Upper and lower case matter**, if the site treats `a` and `A` as different
- **Min length** and **Max length**, if the captcha always has about the same number of characters

</details>

## Privacy

| When | What is sent to CaptchaSonic |
|:--|:--|
| **A captcha is solved** | Its picture, your API key, and the model and answer options for the site. Not the page's address. |
| **You save a site** | The site's address, the position of the captcha, the settings you chose, the extension's version and your API key. Never the captcha, the answer or what you type. |

Saved sites are reviewed, and an approved site then works for everyone without picking. You can turn this off with **Share saved sites** in **Preferences**.

Your API key, saved sites and activity are stored in your browser. Read the full [Privacy Policy](https://captchasonic.com/en/privacy).

## Help

<details>
<summary><strong>The answer is often wrong</strong></summary>

<br>

Choose another model for the site in the dashboard, under **Saved sites**. If the answer always has the same length, set that too.

</details>

<details>
<summary><strong>It stopped finding the captcha</strong></summary>

<br>

The page has probably changed. Press **Pick again** in the popup.

</details>

<details>
<summary><strong>Nothing happens on a page that was already open</strong></summary>

<br>

Reload the page. Pages that were open before you installed the extension need this once.

</details>

<details>
<summary><strong>"This API key does not exist"</strong></summary>

<br>

Copy the whole key again from the [CaptchaSonic dashboard](https://my.captchasonic.com) and paste it into the popup.

</details>

<details>
<summary><strong>Move my sites to another computer</strong></summary>

<br>

Open **Saved sites** in the dashboard and press **Export**. On the other computer, press **Import**.

</details>

> [!IMPORTANT]
> Your saved sites are kept in this browser, not in your account. Export them before you uninstall the extension.

**Found a bug, or a text captcha that isn't solved?** [Open an issue](https://github.com/Captcha-Sonic/CaptchaSonic-OCR/issues) with your Chrome version, the extension's version and what happened. Never post your API key. You can also ask on [Discord](https://discord.captchasonic.com) or [Telegram](https://telegram.captchasonic.com).

**Solving captchas from your own code?** See the [Image to Text API](https://captchasonic.com/en/docs/recognition/image-to-text).

## License

CaptchaSonic OCR is proprietary software. This repository has the releases and the documentation, not the source code. Use is covered by the [Terms of Service](https://captchasonic.com/en/terms).

<br>

<div align="center">
<sub><a href="https://captchasonic.com">Website</a> · <a href="https://my.captchasonic.com">Dashboard</a> · <a href="https://captchasonic.com/en/docs">Docs</a> · <a href="https://captchasonic.com/en/contact">Contact</a></sub>
</div>
