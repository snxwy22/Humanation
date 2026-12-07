# Humanation

Windows app for the Humanation game, with automatic updates through GitHub Releases.

## Release a version
1. Change the game in `game/index.html`, commit and push.
2. Create a tag and push it:
   ```
   git tag v1.0.0
   git push origin v1.0.0
   ```
   (or use GitHub: Releases > Draft a new release > create tag `v1.0.0` > Publish)
3. GitHub Actions builds the installer. After about 5-10 minutes it appears on the Releases page.
4. Installed copies check for a newer release each time the game starts and update themselves.

The version number is taken from the tag, so use a higher number every time (v1.0.1, v1.1.0, ...).
The repository must be **public** for updates to work without extra setup.

## Run it locally
```
npm install
npm start
```
Build the installer locally (Windows): `npm run dist` -> `dist/Humanation Setup.exe`
