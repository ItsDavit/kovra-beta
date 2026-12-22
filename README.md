# Kovra beta (iPhone)

Thanks for testing Kovra: food, lifting, ranks and friends in one app. This is an early test build, so expect rough edges and **tell us everything**: in the app go to **You → Settings → Send feedback** (Like, Dislike, Bug or Idea).

Competitions are **free** during the test. Nothing in the app charges money.

## Easiest: Expo Go (no computer, iPhone or Android)

1. Install **Expo Go**: [App Store](https://apps.apple.com/app/expo-go/id982107779) or [Google Play](https://play.google.com/store/apps/details?id=host.exp.exponent).
2. On your phone, open **https://itsdavit.github.io/kovra-beta/try/** and tap **Open in Expo Go**.
3. Kovra opens inside Expo Go. Next time, open Expo Go and tap Kovra under **Recently opened**.

New builds arrive on their own: close Kovra fully and open it again to get the latest. Nothing expires after 7 days.
Home Screen widgets only work in the sideloaded app below.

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

## After installing (all options)

1. On the iPhone, open **Settings → General → VPN & Device Management**, tap your Apple ID, then **Trust**.
2. If iOS asks for **Developer Mode**: **Settings → Privacy & Security → Developer Mode** → on, and let it restart.
3. Open Kovra, create an account, and confirm the 6-digit code from your email.
4. Add friends by username (You → Social → Friends), join a group, start a workout, and try the competitions.

## What to try

- Log food (search, barcode scan) and a workout; watch your ranks.
- Friends: add each other, comment on posts, nudge someone to train, see who's **training now**.
- Groups: join one and chat.
- Reels: post a meal photo or a **meal timelapse**.
- Competitions: enter today's, film an attempt, review others after it ends.

## Known limits

- No push notifications on sideloaded apps; the feed refreshes who's training every minute.
- If the app stops opening after a week, it just needs refreshing (SideStore) or re-installing (Sideloadly).
