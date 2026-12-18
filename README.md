# TokenMon builds

Test builds of **TokenMon**, an open-world creature-collecting game for phones, and its web
version. This repository holds no source code and no art: only what the game's (private)
build workflows publish here.

- **Android test app (APK):**
  https://github.com/matteocalbi89-a11y/TokenMon/releases/download/android-test/tokenmon-test.apk
  (release page: https://github.com/matteocalbi89-a11y/TokenMon/releases/tag/android-test).
  A personal test build signed with a test key, not for distribution. Open the file on the
  phone and allow the browser to install unknown apps when Android asks. A newer build installs
  over the old one and keeps the save; the app also finds newer builds by itself at start.
- **Web game:** https://matteocalbi89-a11y.github.io/TokenMon/ (current Chrome, Edge, Firefox
  and Safari, on desktop and phones).

## What is here

- Release `android-test`: `tokenmon-test.apk` and `tokenmon-version.json` (what the in-game
  update reads: the build's number, version code, size and SHA-256), replaced with every build.
- Release `web`: `web.zip`, the web game's files, replaced with every build.
- `.github/workflows/deploy-web.yml`: unzips `web.zip` and publishes it on GitHub Pages. The
  game's build workflow starts it (a `repository_dispatch` of type `deploy-web`); it can also be
  run by hand from the Actions tab.
