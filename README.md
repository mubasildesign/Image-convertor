# Image converter

Convert, shrink and resize many pictures at once, right in your browser.

![Image converter](cover.jpg)

**Free. No AI. No sign up. Runs in the browser.**

Try it: https://image-converter.mubasil.me

## Why it exists

Large pictures make websites slow and get refused by upload forms. Most converter sites ask you to upload your files to their server. This one does the work on your own device, so your pictures stay with you.

## How it helps

| When you are | It helps you |
| --- | --- |
| Building a website | Turn heavy PNGs into small WebP files |
| Upload forms | Set a limit such as "under 200 KB" and it finds a quality that fits |
| Product photos | Crop a whole batch to one size |
| Client files | Convert private pictures without sending them anywhere |

## How to use it

1. Drop in one or many pictures.
2. Choose **JPG**, **PNG** or **WebP**.
3. Set the **Quality**, or switch to **File size** and type a limit in KB.
4. To resize, choose half size, fit inside, or crop to an exact size.
5. Drag the line on the preview to compare before and after.
6. Download one picture from the list, or press **Download all** for a zip.

## What is inside

| Part | What it does |
| --- | --- |
| Formats | JPG, PNG and WebP |
| Sizes | Original, half, fit inside, or crop to |
| Compare | A before and after slider with both file sizes |
| List | Old size, new size and saving for every picture |
| Background | A fill colour for see-through areas when saving as JPG |

## Your files and privacy

- Nothing you add is uploaded.
- Only your settings are remembered. The pictures are gone when you close the page.
- The fonts load from Google Fonts.

## Good to know

- PNG is always full quality, so it may not get smaller.
- It opens the formats your browser can open. HEIC photos from an iPhone may not open in Chrome.
- If a browser cannot write WebP, the tool tells you.

## How it works

Your browser already knows how to read and write these formats. The tool uses that, tries different quality levels when you set a size limit, and builds the zip on your device.

The whole tool is one file, `index.html`, written in plain HTML, CSS and JavaScript. There is nothing to install or build.

## Run it on your computer

Open `index.html` in a browser.

## Put it online

1. Push these files to a Git repo, with `index.html` at the top.
2. In Cloudflare, open Workers & Pages and create a **Pages** project from the repo.
3. Leave the build command empty and set the output folder to `/`.
4. In the project's Custom domains, add `image-converter.mubasil.me`. If your DNS is somewhere else, also add a CNAME record there named `image-converter`, pointing to the `pages.dev` address.

For a different address, replace `image-converter.mubasil.me` in `index.html` and in this file.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole tool |
| `cover.jpg` | The picture shown when the link is shared |
| `icon.svg`, `icon.png` | The icon |
| `THIRD-PARTY.txt` | Licence of the icons used inside |

Made by [Mubasil](https://mubasil.me).
