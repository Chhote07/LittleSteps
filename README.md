# LittleSteps

**Little Minds. Big Discoveries.**

LittleSteps is a browser-based early-learning app. This package contains the main app, its image manifest, and the English/Hindi learning pictures.

## Package contents

```text
.
├── index.html
├── README.md
└── assets/
    ├── manifest.js
    ├── english/
    │   └── A–Z picture assets (.png)
    └── hindi/
        └── Hindi letter picture assets (.png)
```

## Run locally

1. Keep `index.html` and the `assets` folder in the same directory.
2. Open `index.html` in a modern browser.
3. If your browser restricts local asset loading, run the folder with a local static server (for example, VS Code Live Server).

## Publish with GitHub Pages

1. Extract this package.
2. Open your existing GitHub repository.
3. Upload the **contents** of this folder to the repository's publishing root—not the outer folder itself.
4. Confirm that `index.html` and `assets/` appear at the same level in the repository.
5. Commit the changes to the branch/folder configured in **Settings → Pages**.
6. Open **Actions** and check the latest Pages deployment. A green check means the deployment completed.

The expected repository layout is:

```text
repository-root/
├── index.html
├── README.md
└── assets/
    ├── manifest.js
    ├── english/
    └── hindi/
```

## Troubleshooting

- **“Some content is hidden” / “Large diffs are not rendered by default”:** This is a normal GitHub commit-page notice for large changes, especially image files. It does not mean the commit failed. Use the **Actions** tab to check deployment status.
- **Images do not appear:** Check that `assets/manifest.js`, `assets/english/`, and `assets/hindi/` were uploaded with the same names and folder structure. GitHub paths are case-sensitive.
- **Old version still appears:** Wait for Pages deployment to finish, then hard-refresh the browser or open the site in a private/incognito tab.
- **404 page:** Check **Settings → Pages** and confirm the publishing source points to the branch and folder where `index.html` is located.

## Notes

- Do not rename or move the `assets` folders unless the paths in the app are updated too.
- The app is a static website; no backend server or database is required for GitHub Pages hosting.


## Install LittleSteps as an app (PWA)

This package includes a web app manifest, app icons and a service worker. Upload the **contents** of this folder to the root of the GitHub Pages publishing branch/folder, keeping `index.html`, `manifest.json`, `service-worker.js`, `icons/` and `assets/` together.

After the latest GitHub Pages deployment succeeds, open `https://chhote07.github.io/LittleSteps/` in Chrome. On desktop, use the install icon in the address bar (or Chrome menu → Cast, save and share → Install page as app). On Android Chrome, use the three-dot menu → Install app (or Add to Home screen). On iPhone/iPad Safari, use Share → Add to Home Screen.

The first visit must be online so the service worker can install. If Chrome still says the app cannot be installed, check DevTools → Application → Manifest and Service Workers, and confirm all three PWA files return successfully from the site.


## My Pictures gallery

Open **Explore More → My Pictures** to browse the built-in English and Hindi picture collections. The gallery loads its images directly from `assets/english/` and `assets/hindi/` using `assets/manifest.js`; no manual photo import is needed. Use the All, English, हिंदी, and My own filters. Parents can still add personal photos in the Parent area.


## App icon
The app uses the supplied LittleSteps elephant artwork for the browser favicon, Android/PWA icons (192px and 512px), maskable icon, and iOS home-screen icon.
