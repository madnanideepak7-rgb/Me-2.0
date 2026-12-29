# ME 2.O VERSION

A mobile-first, local-first Progressive Web App for daily discipline, manual water tracking, study sessions, growth activities, habit reflection, reports and backups.

## Run locally

This is a static PWA. Serve the project folder over HTTP (service workers require localhost or HTTPS):

```bash
python -m http.server 8080
```

Open `http://localhost:8080`.

## Deploy with GitHub Pages

1. Create a GitHub repository (for example `me-2o-version`).
2. Upload the contents of this folder to the repository root.
3. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`.
4. Wait for GitHub Pages to publish the HTTPS site.
5. Open the published URL in Chrome on Android.
6. Use Chrome menu → **Install app** or **Add to Home screen**.

If deploying under a repository subpath, this app's relative asset paths are already compatible with GitHub Pages project sites.

## Data and privacy

The app stores records in IndexedDB on the current browser profile. There is no account system, backend or cloud synchronization. Browser data can be removed by the user, browser cleanup, or device reset; export JSON backups regularly. JSON restore replaces current records. CSV export provides a compact daily summary.

## Current implementation notes

- Daily tracking date rolls over at 00:30 local device time; older records are retained.
- Water entries are manually entered and editable/deletable. Water body animation is tied to the daily goal progress.
- Study sessions are saved when **Stop & save** is pressed. The running timer continues using timestamps while the page is backgrounded; the user should save the session to persist it.
- Notifications are permission-gated. Reminder scheduling is not implemented in this initial build; the setting stores the preference and requests browser permission where available.
- Category weights are visible in the UI. The task mapping is documented in the code; categories with multiple required tasks use their required-task completion ratio. Optional tasks are not counted against completion.
- The six-month milestone reward is not automatically awarded in this initial build. The 7-day and 30-day reward rules are implemented; milestone logic should be expanded after the intended calendar-month definition is confirmed.
- This is a static PWA, not an APK. Android can install it from Chrome when hosted over HTTPS.

## App identity

The uploaded artwork is retained as `public/assets/app-icon-original.png`. Derived PNG sizes are generated from that original image for PWA and browser icon requirements.
