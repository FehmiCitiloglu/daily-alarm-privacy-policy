# Daily Alarm — Privacy Policy Site

A lightweight, dependency-free privacy policy website designed for GitHub Pages and Google Play Console.

## Before publishing

1. Open `index.html`.
2. Replace `YOUR_EMAIL@example.com` with your real support/privacy email address.
3. Verify that the privacy statements match the production app exactly.
   - If you add Firebase Analytics, Crashlytics, AdMob, cloud sync, login, or another SDK/service, update the policy and Google Play Data safety form.
4. Commit and push to the `main` branch.

## GitHub Pages setup

The repository already includes `.github/workflows/deploy-pages.yml`.

In GitHub:

1. Open **Settings → Pages**.
2. Under **Build and deployment → Source**, select **GitHub Actions**.
3. Push to `main`.
4. Open the **Actions** tab and wait for `Deploy static site to GitHub Pages` to finish.
5. Your URL will usually be:
   `https://YOUR_GITHUB_USERNAME.github.io/REPOSITORY_NAME/`

Paste that public HTTPS URL into Google Play Console → Privacy Policy.

## Local preview

You can simply open `index.html` in a browser, or run a local static server.

For example:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Important

This template is written for a local-first alarm app. It is not legal advice. The published policy must accurately reflect the exact permissions, SDKs, data collection, sharing, retention, and account behavior of the version you ship.
