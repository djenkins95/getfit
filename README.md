# Strength & Control
Mobile-first React PWA. No server database or account. All logged records are saved in IndexedDB on the device/browser origin. Personal targets are entered on-device. Generic conditioning plan only is included in the public code.

## Free deployment using GitHub
1. Create a **public** repository called `strength-and-control` with default branch `main` at https://github.com/new. Do not add private health data or backups to it.
2. Extract this ZIP. Upload its contents (not the parent folder) including `src`, `public`, `scripts`, and `.github/workflows/deploy.yml`. The hidden `.github` directory is essential. If using browser upload, create the workflow manually via Add file > Create new file, name `.github/workflows/deploy.yml`, and paste the supplied file contents if it was not uploaded.
3. Repository Settings > Pages > Build and deployment > Source: GitHub Actions. Then Actions > Deploy app > Run workflow > main. If Actions are disabled, enable them in repository Settings > Actions. A successful deploy shows the URL in the deploy job or Settings > Pages.
4. Open the URL in Chrome on Android. Wait for the page to load, then use Chrome menu > Add to home screen > Install (wording varies). Open the installed app, set personal targets in Settings and request persistent storage. Reopen after first online load, then test airplane mode. The service worker caches the build and successfully downloaded exercise images.
5. Export a JSON backup from Settings regularly. Store privately, never in the public repository. Restore replaces current records after confirmation. Moving to another domain/browser or clearing site data can lose records. App updates at the same origin normally retain records.

## Local development (optional)
Node 22: `npm install`, `npm run photos`, `npm run dev`. Production: `npm run build`, `npm run preview`. GitHub Actions installs dependencies and builds automatically. No local Node installation is needed for browser-based deployment.

## Photo references
The photo preparation script downloads available matching exercise photos from https://github.com/yuhonas/free-exercise-db during the build. Failed downloads and six movements without exact source IDs have online image-search links; some photos show related variations, as indicated in the instructions. Confirm source terms and attribution before redistribution. Photos have not been verified in this offline build environment. No generated photos are represented as real exercise demonstrations.

## Notes
The timer uses a clock deadline, but does not provide background notifications. The app is not medical advice. Avoid painful movements, forced ranges and impact where inappropriate. No analytics or cloud synchronization. Public app code and generic workout content are visible to anyone. Backups include private records. Settings are blank initially to avoid publishing personal target information. The initial source package has not been built or browser-tested because external package access was unavailable in the creation environment.
