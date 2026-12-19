# iOS 17 Jailbreak Simulator

A browser-based iOS 17-style jailbreak simulator designed to run on Ubuntu/Linux laptops and modern desktop or mobile browsers. No Mac, Xcode, or local build tools are required.

## Run the simulator

Open [index.html](index.html) in a modern browser, or enable GitHub Pages:

1. Open **Settings → Pages** in this repository.
2. Choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then save.
4. Open the Pages URL shown by GitHub.

## Features

- iPhone-style home screen, status bar, live clock, widgets, app icons, and dock.
- Cileo-inspired package manager with featured packages, search, sources, installed list, and change queue.
- Cydia-style package catalogue preview.
- TrollStore-inspired IPA import workflow.
- IPA archive inspection: reads `Payload/*.app/Info.plist` and displays app name, bundle identifier, and version when available.
- Imported IPA metadata persists in browser local storage.
- Responsive layout for laptop and mobile screens.

## Important

This is a **browser UI simulator**, not a real iOS virtual machine or jailbreak. It does not exploit devices, sign IPA files, install apps on an iPhone, or execute iOS binaries. Package actions and repositories are simulated. IPA files are not uploaded to GitHub; only extracted metadata is stored in the current browser. JSZip is loaded from jsDelivr for IPA archive inspection, so that feature requires an internet connection.

## Project files

- `index.html` — simulator interface and client-side logic.
