# Kovra beta (iPhone and Android)

Thanks for testing Kovra: food, lifting, ranks and friends in one app. This is an early test build, so expect rough edges and **tell us everything**: in the app go to **You → Settings → Send feedback** (Like, Dislike, Bug or Idea).

Everything in Kovra is free to enter: every competition and every challenge with friends.

**Android:** [download Kovra.apk](https://github.com/ItsDavit/kovra-beta/releases/latest/download/Kovra.apk) and tap it ([steps](#android-install-the-app)). **iPhone:** use [Expo Go](#easiest-expo-go-no-computer-iphone-or-android), or [sideload the full app](#or-sideload-the-full-app-iphone).

## Android: install the app

No computer needed, and it never expires. Needs Android 7 or newer.

1. On your Android phone, open this link: **https://github.com/ItsDavit/kovra-beta/releases/latest/download/Kovra.apk**
2. When the download finishes, tap **Open** (or find `Kovra.apk` in your **Files** app → Downloads and tap it). If the browser warns that the file might be harmful, tap **Download anyway**: it says that for every app from outside Google Play.
3. The first time, Android says your browser isn’t allowed to install apps. Tap **Settings**, turn on **Allow from this source**, then go back.
4. Tap **Install**. If Google Play Protect asks, tap **More details → Install anyway**, or let it scan the app first.
5. Open Kovra, create an account (or sign in), and confirm the 6-digit code from your email.

**Updating:** open the same link again and install over the top. Your data stays. Coming from 1.9.1 or older? Don’t uninstall first: open the new version once while online so everything saves to your account (**You → Settings → Saved data** tells you when). After that, any phone you sign in on has it. Progress photos come along too if you tapped “Save to my account” under **You → Body**; otherwise they stay on the phone.

**If it won’t install:** in some countries (Brazil, Indonesia, Singapore and Thailand so far) Google adds extra steps for apps from outside the Play Store. Follow what Android shows, or use Expo Go below. Samsung phones may also need **Settings → Security and privacy → Auto Blocker** turned off while you install; turn it back on afterwards.

**Not on Android yet:** Home Screen widgets.

## Easiest: Expo Go (no computer, iPhone or Android)

1. Install **Expo Go**: [App Store](https://apps.apple.com/app/expo-go/id982107779) or [Google Play](https://play.google.com/store/apps/details?id=host.exp.exponent).
2. On your phone, open **https://itsdavit.github.io/kovra-beta/try/** and tap **Open in Expo Go**.
3. Kovra opens inside Expo Go. Next time, open Expo Go and tap Kovra under **Recently opened**.

New builds arrive on their own: close Kovra fully and open it again to get the latest. Nothing expires after 7 days. What you log is saved to your account, so it is there if you switch to the full app or another phone.
Home Screen widgets only work in the sideloaded iPhone app below.

## Or sideload the full app (iPhone)

You need an iPhone on iOS 16.4 or newer and a free Apple ID. Apple limits free accounts to **3 sideloaded apps at a time**, and each install lasts **7 days** before it has to be refreshed. Pick **one** way to install:

## Option A: SideStore (recommended: updates from your phone)

You need a computer **once** to set SideStore up. After that, installs, updates and the 7-day refresh all happen on your phone.

1. Set up SideStore by following the official guide: **https://docs.sidestore.io** (about 15 minutes).
2. Open SideStore → **Sources** → **+**, and add:
   `https://raw.githubusercontent.com/ItsDavit/kovra-beta/main/apps.json`
3. Open **Browse**, find **Kovra**, and tap **Get**.
4. New builds show up under **My Apps**: tap **Update**. Refresh your apps at least once a week.

## Option B: Sideloadly (Windows or Mac, re-install weekly)

1. Download the app file: **https://github.com/ItsDavit/kovra-beta/releases/latest/download/Kovra.ipa**
2. Install **Sideloadly** (https://sideloadly.io) and iTunes from apple.com (Windows) if you don't have it.
3. Plug your iPhone in and tap **Trust** on the phone.
4. Drag `Kovra.ipa` into Sideloadly, enter your Apple ID, and click **Start**.
5. Do it again every 7 days, or when we post a new build.

## Option C: xtool (Mac, Linux, or Windows with WSL)

```
xtool install Kovra.ipa
```
Use the same `.ipa` link as Option B. See https://github.com/xtool-org/xtool for setup.

## After installing (all iPhone options)

1. On the iPhone, open **Settings → General → VPN & Device Management**, tap your Apple ID, then **Trust**.
2. If iOS asks for **Developer Mode**: **Settings → Privacy & Security → Developer Mode** → on, and let it restart.
3. Open Kovra, create an account, and confirm the 6-digit code from your email.
4. Add friends by username (Home → Friends → Your friends), join a group, start a workout, and try the competitions.

## What to try

- Log food (search, barcode scan) and a workout; watch your ranks.
- Lift: tap **How to** next to an exercise. Does the 3D figure move smoothly on your phone?
- Friends: add each other, comment on posts, nudge someone to train, see who's **training now**.
- Groups: join one and chat.
- Reels: post a meal photo or a **meal timelapse**.
- Friends challenges: Home → Friends → Start a challenge, send a friend the code, and take your gym selfies.
- Competitions: enter today's, film an attempt, review others after it ends.

## Known limits

- No push notifications yet; the feed refreshes who's training every minute.
- iPhone: if the app stops opening after a week, it just needs refreshing (SideStore) or re-installing (Sideloadly).
