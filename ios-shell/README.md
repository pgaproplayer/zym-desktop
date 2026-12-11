# Zym iOS shell

A Capacitor wrapper around the phone build, so the same shell can become a
native `.ipa` instead of a Home-screen web app.

There is no Mac in this shop, so the build runs on a macOS runner. That is the
only reason this folder exists separately: Xcode cannot be faked on Windows.

## What it is

- `capacitor.config.json` — appId `com.zym.client`, app name `Zym`, `webDir: www`,
  background `#0a0a0c` so the cold start does not flash white
- `ios/` — the generated Xcode project, icons and splash already Zym
- `www/` — not committed. It is the shell from the `gh-pages` branch, dropped in
  by the workflow, so there is one copy of the app and not two that drift

## Build the unsigned .ipa

1. Copy `workflow-ios.yml` to `.github/workflows/ios.yml` (the GitHub web editor
   works: repo → *Add file* → *Create new file* → path `.github/workflows/ios.yml`).
2. Actions → **iOS shell** → *Run workflow*.
3. Download the `zym-ios-unsigned` artifact when it goes green.

## Install it on the phone

An unsigned `.ipa` cannot be installed by tapping it. On Windows use
**Sideloadly** (`sideloadly.io`) with the Apple ID:

1. Sideloadly → drag `Zym.ipa` in → enter the Apple ID → Start
2. On the iPhone: Impostazioni → Generali → VPN e gestione dispositivo →
   trust the developer certificate
3. The app runs for 7 days, then re-sideload to renew

Free Apple ID is enough. A paid account (99 $/anno) lifts the 7-day limit and the
3-app cap.

## One string to change

`capacitor.config.json` has `server.hostname: app.zym.local`. In the shell that
builds today, every request under it is answered from the bundle and everything
else goes to the network, which is why the api works from inside the app. If you
change the hostname, the origin the app reports to the api changes with it.

## Local (no Mac, just typechecking)

```bash
npm install
npx cap sync ios
```

`cap sync` needs the `www/` folder present; put the contents of the `gh-pages`
branch there and it copies them into `ios/App/App/public`.
