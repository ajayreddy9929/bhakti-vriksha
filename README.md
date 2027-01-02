# Bhakti Vriksha

A simple, responsive home for weekly Bhakti Vriksha session summaries, key takeaways, practical applications, homework, and important shlokas.

## Publish with GitHub Pages

1. Open the repository **Settings**.
2. Select **Pages** in the left sidebar.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/(root)`, then click **Save**.
5. Wait a few minutes for the site to publish. The URL will be `https://ajayreddy9929.github.io/bhakti-vriksha/`.

## Update sessions

Edit `index.html`. The weekly session content is stored in the `sessions` array in the JavaScript section. Add a new session object and commit the change; GitHub Pages will redeploy automatically.

## Notes

The starter content includes the first three sessions. Please verify all shloka wording and references against the relevant Srila Prabhupada books and your Bhakti Vriksha study material before sharing publicly.

## Android app (PWA)

The site is also configured as an installable Progressive Web App named **Rupanurag Bhakti Vriksha**.

- The web app manifest is in `manifest.json`.
- The service worker in `service-worker.js` caches the app shell and session data for basic offline access after the first successful load.
- App icon artwork is in `icons/app-icon.svg`, with Android-sized PNG assets at `icons/app-icon-192.png` and `icons/app-icon-512.png`.
- All PWA paths are relative so the project works from the GitHub Pages subpath `/bhakti-vriksha/`.

### Install on Android

1. Open [Rupanurag Bhakti Vriksha](https://ajayreddy9929.github.io/bhakti-vriksha/) in Chrome on Android.
2. Allow the website to finish loading once while online.
3. Open Chrome's three-dot menu and choose **Install app** (or **Add to Home screen**, depending on the browser).
4. Confirm the app name and install.

The website remains available at the same URL and continues to work in a normal browser. Offline access is best-effort: external resources and links still require an internet connection.
