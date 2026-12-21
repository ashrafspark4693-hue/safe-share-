# SafeShare

**Check what a photo reveals before you share it.**

A photo taken at home can include the coordinates of your front door, even if the picture only shows your cat. SafeShare lets you inspect common EXIF metadata and download a clean PNG copy. Your browser processes the photo on your device and leaves the original unchanged.

[**Try SafeShare →**](https://ashrafspark4693-hue.github.io/safe-share-/)

## Try it without a personal photo

1. Open SafeShare and select **Try a sample photo**.
2. Look for the GPS warning. The sample contains coordinates, a camera model, a date and an author.
3. Select **Remove metadata** to compare the original details with the cleaned copy.
4. Select **Download clean photo** to save `safeshare.png`.

To check the result yourself, select **Start over** and open the downloaded PNG. The GPS coordinates and camera details should no longer appear.

## What the scan checks

EXIF is information a camera or app can store inside a photo. SafeShare checks for GPS coordinates, camera make and model, lens, ISO speed, date, author, copyright, editing software and description.

**A scan with no results can still miss metadata.** You can create a clean copy even when the scanner finds nothing.

## How the cleanup works

SafeShare uses HTML, CSS and JavaScript in a single `index.html` file hosted on GitHub Pages.

1. **Read the original.** The bundled [exifr](https://github.com/MikeKovarik/exifr) library reads common tags and flags embedded GPS coordinates.
2. **Rebuild the image.** The browser draws the photo onto an HTML canvas and encodes the pixels as a new PNG. This keeps the cleanup independent of which tags the scanner recognises.
3. **Filter and verify.** SafeShare keeps only the PNG header (`IHDR`), image data (`IDAT`) and end marker (`IEND`). It reopens the result and checks its dimensions before offering the download.

## Privacy and limits

SafeShare does not upload selected photos or require an account. The web host receives the usual requests to load the page. The sample image and metadata reader are bundled with the app.

| | Supported |
| --- | --- |
| Input | JPEG, PNG or WebP, one image at a time |
| Maximum file size | 20 MiB |
| Maximum resolution | 25 megapixels, up to 16,384 pixels per side |
| Output | A still PNG. File size and colours may change. |

HEIC files need conversion before use. Animated images become a single frame.

**Check the picture itself before sharing.** Faces, addresses, reflections and visible location clues remain in the pixels. SafeShare does not blur or redact them.

## Run locally

Download [index.html](https://github.com/ashrafspark4693-hue/safe-share-/blob/main/index.html) using GitHub's **Download raw file** button. Open the saved file in a modern browser. All required code and assets are included.

## Planned improvements

- Support HEIC photos from iPhones.
- Clean multiple photos in one session.
- Expand testing across mobile and desktop browsers.

## Project owner

[@ashrafspark4693-hue](https://github.com/ashrafspark4693-hue)
