# iOS 17 Jailbreak Simulator

An iOS 17-inspired browser simulator with a Sileo-style package manager interface and a TrollStore-style IPA file picker.

## Features
- iOS-style home screen
- Sileo-inspired Featured, Sources, Search, Installed and Queue tabs
- Sample package detail pages and simulated install queue
- TrollStore-inspired `.ipa` file picker that lists selected files for the current browser session

## Important limitations
This is an independent visual simulator, not the official Sileo, Cydia or TrollStore software. Package entries are sample data and do not connect to repositories. The IPA picker only selects and lists files; it cannot sign, install, persistently sideload, or launch iOS apps. Real installation requires the genuine TrollStore app on a supported device.

## Run locally on Ubuntu
Open `index.html` in Firefox or Chromium, or run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages
In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. Once published, open the Pages URL in iPhone Safari and choose **Share → Add to Home Screen**.
