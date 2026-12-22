# Prevision — GitHub Auto-Build APK
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          ref: ${{ github.ref_name }}

This repository automatically builds an installable Android `.apk` using **GitHub Actions** (no Android Studio needed).

## How to Build & Download Your APK
1. Create a new repository on [GitHub](https://github.com/new) named `Prevision`.
2. Upload **all files and folders** from this zip into that repository (including the hidden `.github/workflows/build-apk.yml` folder).
3. Go to the **Actions** tab in your GitHub repository.
4. Click **Build Prevision Android APK** (if it hasn't started automatically, click **Run workflow**).
5. Wait ~2–4 minutes until the green checkmark appears.
6. Click the completed run → scroll to **Artifacts** → download **`Prevision-APK`**.
7. Unzip it on your Android phone, tap **`app-debug.apk`**, allow **Install unknown apps**, and install **Prevision**!

## Optional: GitHub Pages (Instant Web App Link)
In your repo, go to **Settings → Pages**, select branch `main` and folder `/www` (or copy `www/*` to root). Open the link in Chrome on Android and tap **⋮ → Install app**.
