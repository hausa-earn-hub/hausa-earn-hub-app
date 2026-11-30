# Hausa Earn Hub — your project
Plain HTML/CSS/JavaScript. No framework, no libraries, no backend, no account of mine needed. Everything is yours. Licence: you own it; no third-party code is included.

## Files
- index.html – whole app (design, text, content)
- manifest.json – app name/colours for installing
- sw.js – offline support; icon.svg – logo

## Test on your phone (free)
1. Make a free GitHub account → New repository → upload these 4 files → Settings → Pages → deploy from main branch. (Netlify Drop or Cloudflare Pages also work, free.)
2. Open the link in Chrome on your phone → menu → "Install app". It now works like an app.
Quick local test: copy the folder to your phone and open index.html in Chrome (offline/install features need hosting).

## Build the APK (free)
Easiest: go to pwabuilder.com → paste your hosted link → Package for Android → download. Keep the signing key file it gives you SAFE (back it up in 2 places) – you need it for every update.
Alternative: Capacitor + Android Studio (free) – needed if you want AdMob (see below).
Google Play needs a one-time US$25 developer fee. Sharing the APK directly costs nothing.

## Edit things
- Colours: top of <style>, the :root variables (--g green, --gold).
- App name: <title>, manifest.json, and the "HAUSA EARN" text in the header/onboarding.
- Logo: replace icon.svg; the "HEH" badge is in the .logo CSS/HTML.
- Contact: edit CFG (email, WhatsApp number, format 2348012345678) near the top of the script.
- Content: in the D object, copy any item and change it: {ic:"🎯",t:["Hausa title","English title"],d:["Hausa text","English text"],u:"https://official-link"}. Put your own affiliate link in u. Videos: use real YouTube links (https://youtu.be/ID) as u.
- New section/page: add an array to D, a nav/tile entry, and a branch in body(). Images: put files in an images/ folder and use <img src="images/x.jpg"> in d or card().
- Always disclose affiliate links ("I may earn a commission"); keep the notes on Jobs/Affiliate screens.

## Update the app
Edit files → upload to the same GitHub repo → website updates. Change C="heh-v1" in sw.js to "heh-v2" so phones refresh. For a Play Store/APK build, rebuild with a higher version number and the SAME signing key.

## Ads later (AdMob)
AdMob needs approval and a native app: wrap with Capacitor and add a community AdMob plugin (e.g. @capacitor-community/admob). A PWABuilder/TWA package can't show AdMob. Use only AdMob's test ads until approved; never click your own ads. Add a privacy policy page (required by Play and AdMob; free generators exist).

## Backup
Keep the folder in a GitHub repo (free, version history) AND a copy on Google Drive/flash drive. Back up your Android signing key separately.

## Costs / third parties
Free: GitHub Pages, PWABuilder, Android Studio, AdMob account. Possible: Play Store US$25 once; custom domain ~₦10,000+/year (optional). Affiliate/AdMob programmes have their own terms and payout rules; read them. No monthly fees are required.

## Honest limits
- Sample content only; verify every link/programme is still active and check its terms before publishing.
- Hausa text was written by an AI: have a native speaker review it.
- Profile is stored on the phone only (no accounts, no cloud).
- Not tested on a real device or built into an APK by me (no build tools/internet here).
