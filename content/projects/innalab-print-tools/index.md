---
title: "InnaLab Print Tools: QR and Lithophane Generators in the Browser"
description: "Two free generators for 3D printing that build the model in your browser: a scan-checked QR plate and sign, and a lithophane from a photo. STL and 3MF, nothing uploaded."
date: 2026-12-18
tags: ["3d-printing", "astro", "typescript", "webassembly", "three.js", "qr-code", "lithophane"]
categories: ["projects", "development"]
---

# InnaLab Print Tools: QR and Lithophane Generators in the Browser

[InnaLab](https://innalab.com/) is Inna Likhacheva's 3D modelling and printing studio in Kokkola, Finland. Inna built two free generators for people who own a printer, and I run the sites they live on.

The studio's files used to go out as 3MF set up for Bambu printers, which is awkward if you own a Prusa, a Creality or anything with a single colour. A generator fixes that: you pick the size and the format, and get a file your own slicer can open. Inna wrote both generators. My part is the site around them.

## QR plate and sign

[design.innalab.com/tools/qr/](https://design.innalab.com/tools/qr/)

Type a link or a line of text and download a printable QR plate or sign as STL or 3MF.

- Round, square or rectangular base, with an optional caption.
- The code is either flush with the surface or raised, and a flush code can be printed face down on the bed.
- The 3MF keeps base, code and text as separate parts, so a multi-colour printer gets one filament per part. For a single-colour printer the page tells you at which layer to change filament.
- Before the download unlocks, the finished model is run through a QR decoder. If it does not read back as exactly what you typed, there is no file.

## Lithophane

[design.innalab.com/tools/lithophane/](https://design.innalab.com/tools/lithophane/)

Choose a photo and download a lithophane as STL or 3MF: a flat panel, a curved one, or a full cylinder for a lamp shade. The panel can be cut to a circle, an oval or a heart.

The photo is not sent anywhere. The model is built on your own computer.

## How it is built

Both tools are pages of an [Astro](https://astro.build/) site. The geometry runs in a web worker on the Manifold library compiled to WebAssembly, and the preview is three.js. Everything is built in your browser, with no server doing the work.

The QR generator started as a desktop program in Python. Running it on a server would have meant another host to pay for and a wait after every change, so Inna rewrote it in TypeScript instead. The preview follows your edits, and a lithophane photo has no reason to leave your computer.

## No printer?

Each generator page ends with the pieces InnaLab prints to order, such as QR keychains and stands or a lithophane lamp. The rest is in the [shop](https://design.innalab.com/shop/).

## Links

- Generators: [design.innalab.com/tools/](https://design.innalab.com/tools/)
- Studio: [innalab.com](https://innalab.com/)
- Inna's desktop QR generator for Windows: [printable-qr on GitHub](https://github.com/ILikhacheva/printable-qr)
