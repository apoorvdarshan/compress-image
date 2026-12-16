# Compress Image

Shrink a photo to fit an upload limit or compress a whole batch into a ZIP. The web app processes images in your browser without uploading them. No sign-up required.

[Open the compressor](https://compress-image.apoorvdarshan.com) · [Try it with the sample image](assets/demo.png)

## Compress your first image

1. Drop one or more JPEG, PNG, WebP, or GIF files onto the page (up to 50 MB each).
2. Choose a compression method and an output format: **Keep Original**, **JPEG**, **PNG**, or **WebP**.
3. Click **Compress Images** and compare the original and compressed sizes. Download individual results or choose **Download as ZIP** for the batch.

| Goal | Setting to try |
| --- | --- |
| Make a photo smaller for a website | Choose **Quality-based** and start at **80%** with WebP output. |
| Fit a form’s 500 KB limit | Choose **Size-based**, enter **500** in **Target File Size (KB)**, and check the result before submitting. |

The size target is a best effort. The compressor may resize a PNG or convert it to JPEG to reach the target. Check the output format if you need transparency. Animated GIFs flatten to a single frame when re-encoded.

## Run locally

With Git and Python 3 installed:

```sh
git clone https://github.com/apoorvdarshan/compress-image.git
cd compress-image
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000. The [browser code](script.js) uses Canvas for compression, so you can skip the [Node.js server](server.js). The page still makes network requests for resources such as the ZIP library, ads, and a visit counter.

[MIT License](LICENSE) © 2025 Apoorv Darshan
