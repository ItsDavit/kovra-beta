# Macrolume beta (iPhone)

Thanks for testing Macrolume: food, lifting, ranks and friends in one app. This is an early test build, so expect rough edges and **tell us everything**: in the app go to **You → Settings → Send feedback** (Like, Dislike, Bug or Idea).

Competitions are **free** during the test. Nothing in the app charges money.

You need an iPhone on iOS 16.4 or newer and a free Apple ID. Apple limits free accounts to **3 sideloaded apps at a time**, and each install lasts **7 days** before it has to be refreshed. Pick **one** way to install:

## Option A: SideStore (recommended: updates from your phone)

You need a computer **once** to set SideStore up. After that, installs, updates and the 7-day refresh all happen on your phone.

1. Set up SideStore by following the official guide: **https://docs.sidestore.io** (about 15 minutes).
2. Open SideStore → **Sources** → **+**, and add:
   `https://raw.githubusercontent.com/ItsDavit/macrolume-beta/main/apps.json`
3. Open **Browse**, find **Macrolume**, and tap **Get**.
4. New builds show up under **My Apps**: tap **Update**. Refresh your apps at least once a week.

## Option B: Sideloadly (Windows or Mac, re-install weekly)

1. Download the app file: **https://github.com/ItsDavit/macrolume-beta/releases/latest/download/Macrolume.ipa**
2. Install **Sideloadly** (https://sideloadly.io) and iTunes from apple.com (Windows) if you don't have it.
3. Plug your iPhone in and tap **Trust** on the phone.
4. Drag `Macrolume.ipa` into Sideloadly, enter your Apple ID, and click **Start**.
5. Do it again every 7 days, or when we post a new build.

## Option C: xtool (Mac, Linux, or Windows with WSL)

```
xtool install Macrolume.ipa
```
Use the same `.ipa` link as Option B. See https://github.com/xtool-org/xtool for setup.

## After installing (all options)

1. On the iPhone, open **Settings → General → VPN & Device Management**, tap your Apple ID, then **Trust**.
2. If iOS asks for **Developer Mode**: **Settings → Privacy & Security → Developer Mode** → on, and let it restart.
3. Open Macrolume, create an account, and confirm the 6-digit code from your email.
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
