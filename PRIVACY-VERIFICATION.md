# Checking that ViviVert doesn't upload your files

ViviVert says your audio and image files are processed in your browser and never uploaded. You don't have to take that on trust. The Network panel in your browser's developer tools lists every request a page makes, so you can watch what happens while a file is converted.

This takes about two minutes.

## Before you start

Pick a test file that is easy to spot in the list, for example a large WAV or a photo of several megabytes. If your file were uploaded, the request carrying it would be about the same size as the file.

## Chrome (Edge and other Chromium browsers work the same way)

1. Open [https://vivivert.com/](https://vivivert.com/) in a new tab.
2. Open DevTools: press `F12`, or `Ctrl+Shift+I` (`Cmd+Option+I` on Mac).
3. Go to the **Network** tab.
4. Tick **Disable cache**, so files loaded earlier still show up.
5. Reload the page so the list starts from a clean load.
6. Optionally, click the **Fetch/XHR** filter to hide images, fonts, and scripts. Uploads normally appear as Fetch or XHR requests.
7. Drop your test file in, choose the output format, and convert it.
8. Download the result.

## Firefox

1. Open [https://vivivert.com/](https://vivivert.com/) in a new tab.
2. Open DevTools: press `F12`, or `Ctrl+Shift+E` (`Cmd+Option+E` on Mac) to open the **Network** panel directly.
3. Turn on **Disable Cache** in the Network settings (the gear icon), then reload the page.
4. Drop your test file in, convert it, and download the result.

## What you should see

While the file is converted, no request should carry your file's contents. In particular:

- There should be no large **POST** or **PUT** request around the moment you add or convert the file.
- Click a request and open its **Payload** (Chrome) or **Request** (Firefox) tab. None of them should contain your file's data.
- Sort the list by the **Size** or **Transferred** column. No request should be close to the size of your test file. Requests that *download* a decoder module can be large; those are incoming, not outgoing. Check the **Method** column and the request details to tell the direction.
- The converted file is saved by the browser itself. You may see it as a `blob:` URL, which is data held in the page, not a download from a server.

## Requests you may see, and what they are

Some network activity is normal. None of these requests contain your files:

| Request | Why it happens |
|---|---|
| `vivivert.com` HTML, CSS, JavaScript, fonts, icons | The page itself loading. |
| FFmpeg WebAssembly files (`.wasm`, and the matching `.js`) | Downloaded only when the format you chose needs FFmpeg, for example some audio formats. This is the converter being fetched to your browser, not your file being sent away. |
| HEIC decoder files | Downloaded only when you open a HEIC/HEIF photo. |
| `googletagmanager.com/gtag/js` and `google-analytics.com` / `analytics.google.com` requests | Google Analytics 4, used for basic traffic statistics such as page views. |
| `m.dyordo.com/s.js` and small POST requests to `m.dyordo.com/api/e` | Lightweight self-hosted analytics recording basic usage events (such as `convert_success` with input extension, output format, bitrate, and engine). These payloads are a few hundred bytes of JSON and never contain your files. |

ViviVert uses Google Analytics 4, and its [privacy policy](https://vivivert.com/privacy/) says it may show third-party ads. So this check is about your files: it shows that the files you convert are not sent to a server. It is not a claim that the site makes no other network requests.

## Extra check: go offline

1. Load the page and wait for it to finish loading. If you plan to convert a format that needs FFmpeg or the HEIC decoder, convert one small file of that type first so the module is downloaded.
2. Disconnect from the internet, or set the Network panel's throttling menu to **Offline**.
3. Convert your file.

If the conversion still finishes and the result downloads, the work was done on your device.

## If something looks wrong

If you see a request that seems to carry your file, please [open an issue](https://github.com/dyordo/vivivert/issues/new?template=bug_report.md) with a screenshot of the Network panel and the request details, or email [support@vivivert.com](mailto:support@vivivert.com). Don't include the private file itself.
