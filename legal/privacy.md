# Shrinkray Privacy Notice

**Last updated: 7 December 2026**

Shrinkray runs entirely in your browser. Your videos are processed locally on your device with zero cloud uploads, and we only use a single anonymous counter to tally finished compressions. Here's exactly what happens.

## 1. Your video stays on your device

When you drop a video into Shrinkray, it never leaves your device. Decoding, resizing, re-encoding, and saving all happen locally inside your browser using your device's built-in media encoders. We never see your video, any frames from it, or any metadata about it.

Our Content Security Policy also restricts the page at the browser level so it cannot send network requests to arbitrary servers.

<h2 id="anonymous-counter">2. Anonymous Compression Counter</h2>

To show the total number of videos shrunk across the community, Shrinkray uses a lightweight counter service provided by [CounterAPI](https://counterapi.dev). It makes only two simple requests:

- **On page load:** fetches the current aggregate number to display on the page.
- **When a compression finishes:** sends a single request to add 1 to that public tally.

Nothing about your video or your device is attached to these requests: no video data, no filenames, no file sizes, no encoding settings, no cookies, and no user identifiers. As with any web request from your browser, CounterAPI's servers receive standard HTTP metadata (such as your IP address) to handle the request.

If you are offline or block third-party requests with a browser extension, Shrinkray still works normally on your device and simply shows the counter as offline.

## 3. No accounts, cookies, or tracking

Shrinkray has no accounts, no sign-ups, no ads, no cookies, and no analytics scripts.

The only browser storage Shrinkray uses is a temporary `sessionStorage` value (`sr_cached_count`) that caches the latest counter number so the display doesn't flicker between page loads in the same tab. It contains no personal data and is cleared automatically when you close the tab.

Like any website, the static infrastructure that serves the page receives standard HTTP request details (such as your IP address and browser user agent) to deliver files and protect against abuse. We do not collect, store, or inspect personal visitor logs.

## 4. Get in touch

Shrinkray is built with 💜 by [PixeLabs](https://pixelabs.net). If you have any questions or feedback, feel free to open an issue on our [GitHub repository](https://github.com/thepixelabs/shrinkray).
