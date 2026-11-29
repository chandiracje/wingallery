# Privacy Policy for WinGallery

**Effective Date:** November 30, 2026  
**Developer:** Chandira Jananath  
**Contact / Support:** https://github.com/chandiracje/wingallery/issues

## 1. Overview
WinGallery is a local-first photo and video gallery application for Windows. Your privacy is fundamental to how the app is built: **WinGallery does not collect, store, sell, or transmit your personal data, photos, videos, or usage telemetry to any developer-operated server.**

## 2. Information Processed Locally on Your Device
All core features run 100% locally on your Windows PC and store their index/cache strictly in your local Windows `AppData` directory:
- **Media Files & Folders:** WinGallery only accesses folders that you explicitly add or open. Local-only indexing never modifies your original photos or videos; deleted items are moved to the Windows Recycle Bin.
- **Metadata & Thumbnails:** EXIF/video metadata, perceptual hashes (for duplicate detection), generated thumbnails, and search indexes are stored locally in an embedded SQLite database (`wingallery.db`) and local cache folder.
- **Settings & Preferences:** UI preferences (such as theme, sort order, GPU acceleration, and Eco Mode) are saved locally on your device.

## 3. Optional Network & Internet Features
WinGallery declares internet capability solely for optional, user-initiated features:
- **Photo Map (Offline by Default):** The Map view uses an offline world map by default. Network requests to OpenStreetMap tile servers occur only if you manually switch to the online map mode in Settings.
- **AI Semantic Search Model Download:** If you choose to enable AI Semantic Search, WinGallery downloads the required open-source CLIP ONNX model files to your local device. All image and text embeddings are then computed locally on your PC.
- **Updates & External Links:** Checking for updates or clicking "Report a Bug" opens GitHub in your default web browser, which is governed by GitHub's own privacy policy.

## 4. Optional Cloud Integrations (Google Drive & iCloud for Windows)
- **Google Drive (OAuth 2.0):** If you choose to connect a Google Drive account, WinGallery uses OAuth 2.0 with PKCE directly between your Windows device and Google's servers (`googleapis.com` / `oauth2.googleapis.com`). WinGallery requests Google Drive permissions (`https://www.googleapis.com/auth/drive` and `https://www.googleapis.com/auth/userinfo.email`) solely to display your connected email, browse folders you select, and perform user-initiated two-way folder sync (downloading, uploading dragged-and-dropped items, and moving deleted synced items to Google Drive Trash).
- **Local Token Storage:** Your Google OAuth access and refresh tokens are stored locally in `wingallery.db` on your PC and are never sent to any developer-operated server or third party.
- **Google API Services User Data Policy:** WinGallery's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the **Limited Use** requirements.
- **iCloud for Windows:** iCloud integration works strictly by indexing local folders synced by Apple's **iCloud for Windows** application; WinGallery does not authenticate with Apple servers directly.

## 5. Third-Party Services
When you choose to use an optional online feature (such as Google Drive sync, Online Map tiles, or opening GitHub), those third-party services may receive your standard IP address, HTTP request headers, and the API requests required to deliver the feature you initiated. WinGallery itself embeds no advertising SDKs, crash-reporting trackers, or analytics libraries.

## 6. Data Retention & Deletion
Because all WinGallery data lives on your device, you have full control over it at all times:
- You can disconnect any connected Google Drive account under **Settings → Cloud Sources → Disconnect**, which deletes the stored OAuth tokens from `wingallery.db` (you can also revoke access anytime in your Google Account security settings).
- You can clear cached thumbnails and previews from **Settings → Cache Management**.
- Uninstalling WinGallery or deleting its local `AppData` folder removes all local database and cache files.

## 7. Children's Privacy
WinGallery does not knowingly collect any personal information from anyone, including children under the age of 13.

## 8. Changes to This Policy
If future updates introduce new features that affect data handling, this Privacy Policy will be updated in the repository with a revised effective date.
