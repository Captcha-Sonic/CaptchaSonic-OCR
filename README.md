<div align="center">

<img src="logo.png" alt="CaptchaSonic OCR logo" width="96">

# CaptchaSonic OCR

**Solve image-text captchas in Chrome. Pick the captcha once, and it is filled in for you on every later visit.**

[![Chrome](https://img.shields.io/badge/Chrome-116%2B-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/Captcha-Sonic/CaptchaSonic-OCR/releases)
[![License: Proprietary](https://img.shields.io/badge/license-Proprietary-lightgrey?style=for-the-badge)](#license)

[Download](https://github.com/Captcha-Sonic/CaptchaSonic-OCR/releases) · [Website](https://captchasonic.com) · [Get an API key](https://my.captchasonic.com) · [Discord](https://discord.captchasonic.com) · [Telegram](https://telegram.captchasonic.com)

</div>

<img src="picker.png" alt="The picker on a demo page: the captcha image and the answer box are picked, and the site is ready to save">

## What it does

You show CaptchaSonic OCR the captcha image and the box for the answer. From then on it finds them by itself, reads the text and types the answer.

- **Works on the sites you choose.** No code and no selectors to write. Some sites work without picking.
- **Reads many kinds of text captcha:** pictures, canvas, SVG, CSS backgrounds, page text and captchas inside iframes.
- **Sends the form only if you want it.** The submit button is optional, and auto-submit has its own switch.
- **Automatic model choice,** or pick the model that looks like your captcha.
- **Side panel** with the last captcha, its answer and what is happening on the page.
- **Dashboard** for your saved sites, with export and import.
- **25 languages.**

It does not solve "select all images" captchas, sliders, puzzles or sums. For those types, see the main [CaptchaSonic extension](https://github.com/Captcha-Sonic/CaptchaSonic-Extension) and the types it supports.

## Install

1. Download the ZIP from the [Releases page](https://github.com/Captcha-Sonic/CaptchaSonic-OCR/releases) and unzip it into a folder that you will keep.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the folder that contains `manifest.json`.

**To update:** replace the files in the same folder with the new ones, then press the **Reload** button of CaptchaSonic OCR on `chrome://extensions`. Your API key and saved sites stay.

## Use it

1. Click the extension's icon and paste your API key. It is saved at once. **Get API key** opens the CaptchaSonic dashboard.
2. Open the page with the captcha.
3. Press **Pick captcha**, then click the captcha image and the answer box.
4. Press **Save site**.

If the popup says **Known site**, you can skip steps 3 and 4.

Each captcha that is solved uses your CaptchaSonic balance or plan.

## Privacy

- To solve a captcha, the extension sends its picture, your API key, and the model and answer options for the site. It does not send the page's address.
- When you save a site, its address, the position of the captcha and the settings you chose are also sent to CaptchaSonic, so the site can work for everyone after a review. The captcha, your answers and what you type are never part of this. You can turn it off with **Share saved sites** in Preferences.
- Your API key, saved sites and activity are stored in your browser. The key is sent only to CaptchaSonic.

Read the full [Privacy Policy](https://captchasonic.com/en/privacy).

## Questions

<details>
<summary><strong>The answer is often wrong. What can I do?</strong></summary>

Open the dashboard, go to **Saved sites** and choose the model that looks most like your captcha. If the answer always has the same length, set that too.
</details>

<details>
<summary><strong>It stopped finding the captcha.</strong></summary>

The page has probably changed. Press **Pick again** in the popup.
</details>

<details>
<summary><strong>How do I move my sites to another computer?</strong></summary>

In the dashboard, open **Saved sites** and press **Export**. On the other computer, press **Import**. Export your sites before you uninstall the extension too, because uninstalling removes them.
</details>

## Feedback

Found a bug or a text captcha that isn't solved? [Open an issue](https://github.com/Captcha-Sonic/CaptchaSonic-OCR/issues) with your Chrome version, the extension's version and what happened. Never post your API key.

## License

CaptchaSonic OCR is proprietary software. This repository has the releases and the documentation, not the source code. Use is covered by the [Terms of Service](https://captchasonic.com/en/terms).
