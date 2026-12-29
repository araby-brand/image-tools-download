<div align="center">

<img src="assets/logo.png" width="110" alt="Araby Brand logo">

# Araby Image Tools

**Download every product image from an online store, compress it without visible quality loss, and get a full Excel report.**

[![Latest version](https://img.shields.io/github/v/release/araby-brand/image-tools-download?label=version&color=F2AC28)](https://github.com/araby-brand/image-tools-download/releases/latest)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-232323)
![Install](https://img.shields.io/badge/installation-not%20required-0D6A53)

### [⬇ Download for Windows](https://github.com/araby-brand/image-tools-download/releases/latest/download/ArabyImageTools.exe)

English · [العربية](README.ar.md)

</div>

---

## Overview

Araby Image Tools is a desktop app built by Araby Brand for teams that manage online stores. It replaces the manual routine of saving product images one by one, running them through a compression website, and tracking the results by hand.

Paste a store link, press **Start**, and the app does the rest.

## Features

| Feature | What it means |
|---|---|
| **Original images** | Finds the originally uploaded image rather than the smaller copy shown on the page, wherever the store makes it available. |
| **Safe compression** | Image width and height never change. If compression cannot make a file smaller, the original is kept. |
| **Quality checks** | PNG and GIF images are compared with their originals one by one. JPG images can be checked individually too. |
| **Resume** | Stopped halfway? Run the same store again and finished products are skipped. |
| **Excel report** | Every image is listed with its product link, dimensions, size before and after, saving, and status. |
| **Local images** | Compress a folder on your computer with the same engine. Your files are never modified. |

## Supported stores

| Platform | Support |
|---|---|
| Zid, Shopify, WooCommerce | Full product galleries |
| Salla | Full product galleries. Secondary images are saved at the largest size the store displays. |
| Magento and other platforms | Works with stores that publish a product sitemap. Some stores expose only the main image of each product. |

The platform is detected automatically.

## Getting started

1. **[Download the app](https://github.com/araby-brand/image-tools-download/releases/latest/download/ArabyImageTools.exe)** and open it. There is nothing to install.
2. Paste the store link and press **Scan** to see the number of products and images and the expected saving.
3. Press **Start**, then open the results with **Open folder**.

> **Seeing "Windows protected your PC"?** Windows shows this message for apps that are not digitally signed. Select **More info**, then **Run anyway**.

## Options

| Option | What it does |
|---|---|
| **Mode** | Download and compress, or download the originals only. |
| **Output format** | `same` keeps each image's format (recommended). You can also convert to WebP, JPG, or PNG. |
| **PNG photos → JPG** | Saves photos stored as PNG as much smaller JPG files. Logos and transparent images stay PNG. |
| **Image quality** | Sets how close the compressed image stays to the original. The recommended setting suits most stores. |
| **Check every image** | Picks the smallest file for each image that still meets your quality setting. Slower, with the most consistent results. |
| **Products** | Limits the run to a number of products. Leave it empty for the whole store. |

## What you get

```text
store-name/
├── originals/              the images as uploaded to the store, one folder per product
├── compressed/             the same images, ready to upload
└── store-name-report.xlsx  the full report
```

## Updates

The download link always points to the latest version. When a new version is available, the app shows a notice at the top of the window. Changes are listed under [Releases](https://github.com/araby-brand/image-tools-download/releases).

## Privacy

Images are processed on your computer and are not uploaded anywhere. The app connects to the store you enter and to GitHub to check for updates. On a computer without Microsoft Edge or Google Chrome, it also downloads a small browser component the first time you open a Salla store.

## Requirements

- Windows 10 or 11, 64-bit
- An internet connection for store downloads

---

<div align="center">

© Araby Brand. All rights reserved.

</div>
