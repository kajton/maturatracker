# Matura 2027 Tracker

A dependency-light, single-page study tracker for Extended Mathematics, Extended Computer Science, and English. It runs as a static site on GitHub Pages; no server or build step is needed.

## Run and publish

Open `index.html` directly for local use, or publish the repository with GitHub Pages. The tracker stores progress in the browser's `localStorage`, so each browser/device has its own copy until you configure GitHub Gist Sync.

## Privacy and integrations

- Study activity, curriculum edits, and review topics stay in the current browser unless you export a backup or enable Gist Sync.
- GitHub Pages may make the **website itself public**, depending on repository and account settings. Do not put personal tracker data in the repository.
- Gemini is optional. Add a Google AI Studio API key in Settings; the key is stored in this browser and sent to Google's Gemini API only when you use an AI feature. Quick updates send the tracker state and your message; practice generation sends the selected review topics.
- Gist Sync is optional. Use a private Gist and a GitHub token with the `gist` scope. The token is stored in this browser's `localStorage`; only the tracker JSON is uploaded. Choose **Load from Gist** or **Save to Gist** to connect, after which local changes sync automatically.
- Export and import JSON backups from the footer. Imported files replace tracker data in the current browser.