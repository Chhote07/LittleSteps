# GyanSaathi — Play • Explore • Learn

**Recommended app name:** GyanSaathi (ज्ञानसाथी)  
**Mascot:** a friendly baby elephant reading a storybook  
**Meaning:** a learning companion — simple to say in Hindi and English.

Other name ideas:
- BalGyan — traditional and educational
- Nanhe Learners — warm, child-focused
- KhelKhel Mein — playful Hindi identity
- Seekho Saathi — friendly and action-oriented

GyanSaathi is the recommended choice because it is short, memorable, bilingual-friendly, and suits the elephant companion concept. Name/domain/trademark availability has not been checked.

## Files
- `index.html` — existing learning game, branded as GyanSaathi
- `manifest.webmanifest` — installable web app metadata
- `service-worker.js` — basic offline caching for the app shell
- `assets/` — favicon, Apple touch icon, and Android/PWA icons

## Publish on GitHub Pages
Upload the contents of this folder to the root of your GitHub repository. Keep the `assets` folder intact. In Settings → Pages, choose Deploy from a branch, `main`, `/ (root)`.

Expected URL:
`https://chhote07.github.io/gyansaathi/` if the repository is named `gyansaathi`.
If you keep the existing repository name `kids-play-learn`, the URL remains:
`https://chhote07.github.io/kids-play-learn/`

## PWA note
After GitHub Pages deploys the site over HTTPS, supported browsers can offer an install option. The service worker caches the app shell. Google Fonts are external and may need internet access; browser speech voices also depend on the device. User-added pictures and learning progress remain browser-local and are not synced across devices.

## Updating the cache
When making a new release, change `CACHE_NAME` in `service-worker.js` (for example, `gyansaathi-v2`) so browsers fetch the updated app shell.
