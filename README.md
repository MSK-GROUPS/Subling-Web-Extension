# SubLingo — Universal Live Subtitle Translator (v1.8.0)

Real-time streaming subtitle translator for PC and Android browsers. Supports 20+ languages, native CC/ASS positioning, zero ghost text, built-in free Google Translate, and optional local AI keys (Groq, Gemini, OpenRouter).

## Supported Browsers
- **Firefox (PC & Android)** — Direct 1-click `.xpi` install
- **Microsoft Edge (PC & Android)** — Official Edge Add-ons / ZIP
- **Chrome, Brave & Opera (PC)** — Unpacked ZIP install
- **Mises & Lemur Browser (Android)** — Direct `.zip` import

## GitHub Pages Setup
1. Upload all files in this folder to your GitHub repository.
2. Enable **GitHub Pages** (`Settings → Pages → Branch: main → Save`).
3. *(For Firefox 1-click install)* Submit `SubLingo_v1.8_Firefox_AMO.zip` to [Mozilla Add-ons Developer Hub](https://addons.mozilla.org/en-US/developers/) under **On your own** (free), download the signed `.xpi`, rename it to `sublingo-firefox.xpi`, and place it inside the `downloads/` folder.
4. *(Optional for Edge 1-click install)* Publish `SubLingo_Extension_v1.8_Final.zip` to [Microsoft Edge Add-ons](https://partner.microsoft.com/en-us/dashboard/microsoftedge/overview) (free) and paste your store link into `SUBLINGO_CONFIG.edgeStoreUrl` inside `index.html`.
