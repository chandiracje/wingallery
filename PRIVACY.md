# Privacy Policy for WinGallery

**Effective Date:** November 29, 2026  
**Developer:** Chandira Jananath  
**Contact / Support:** https://github.com/chandiracje/wingallery/issues

## 1. Overview
WinGallery is a local-first photo and video gallery application for Windows. Your privacy is fundamental to how the app is built: **WinGallery does not collect, store, sell, or transmit your personal data, photos, videos, or usage telemetry to any developer-operated server.**

## 2. Information Processed Locally on Your Device
All core features run 100% locally on your Windows PC and store their index/cache strictly in your local Windows `AppData` directory:
- **Media Files & Folders:** WinGallery only accesses folders that you explicitly add or open. Your original photos and videos are never uploaded or modified; deleted items are moved to the Windows Recycle Bin.
- **Metadata & Thumbnails:** EXIF/video metadata, perceptual hashes (for duplicate detection), generated thumbnails, and search indexes are stored locally in an embedded SQLite database (`wingallery.db`) and local cache folder.
- **Settings & Preferences:** UI preferences (such as theme, sort order, GPU acceleration, and Eco Mode) are saved locally on your device.

## 3. Optional Network & Internet Features
WinGallery declares standard internet capability solely for optional, user-initiated features:
- **Photo Map (Offline by Default):** The Map view uses an offline world map by default. Network requests to OpenStreetMap tile servers occur only if you manually switch to the online map mode in Settings.
- **AI Semantic Search Model Download:** If you choose to enable AI Semantic Search, WinGallery downloads the required open-source CLIP ONNX model files to your local device. All image and text embeddings are then computed locally on your PC.
- **Updates & External Links:** Checking for updates or clicking "Report a Bug" opens GitHub in your default web browser, which is governed by GitHub's own privacy policy.

## 4. Third-Party Services
When you choose to use an optional online feature (such as Online Map tiles or opening GitHub), those third-party services may receive your standard IP address and HTTP request headers as required to deliver the requested content. WinGallery itself embeds no advertising SDKs, crash-reporting trackers, or analytics libraries.

## 5. Data Retention & Deletion
Because all WinGallery data lives on your device, you have full control over it at all times:
- You can clear cached thumbnails and previews from **Settings → Cache Management**.
- Uninstalling WinGallery or deleting its local `AppData` folder removes all local database and cache files.

## 6. Children's Privacy
WinGallery does not knowingly collect any personal information from anyone, including children under the age of 13.

## 7. Changes to This Policy
If future updates introduce new features that affect data handling, this Privacy Policy will be updated in the repository with a revised effective date.
