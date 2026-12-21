# Night Intercept: road to the App Store

## Already in the game

- 20 stages, each with its own suspect, vehicle and colour, city, weather and road style. The road styles are fast sweepers, city-block corners, rollercoaster crests, mountain switchbacks with hairpins, chicanes, long coastal bends, and a final "everything" mix.
- Stages 1–3 are free. The other 17 need a one-time **Full game** unlock, set up for StoreKit (see "In-app purchases" below).
- Three save slots, stage select, auto accelerate, touch steering, music options, home-screen install and offline play.

## 1. Getting into the App Store (needed)

| Step | What it involves |
|---|---|
| Native wrapper | Wrap the web game in **Capacitor**, or a small Swift app with a `WKWebView`. This is the quickest route and keeps one code base. |
| Apple Developer Program | £79/$99 a year. Needed for TestFlight and the store. |
| App Store Guideline 4.2 | Apple rejects apps that are "just a website". It helps to have native features: Game Center, haptics, offline play, and the game files bundled in the app, not loaded from a URL. |
| Bundle everything locally | No network needed to play. Drop the Google Fonts link and bundle the fonts. |
| Privacy | Privacy policy URL, App Privacy "nutrition label" (no data collected if there are no analytics or ads), and an age rating. Cartoon violence is probably 9+ or 12+. |
| Store listing | App name check (trademark search on "Night Intercept"), subtitle, keywords, 6.7" and 5.5" landscape screenshots, a 15–30 s preview video, a 1024×1024 icon (already generated). |
| TestFlight | Beta with 10–20 testers before release. |

## 2. In-app purchases

The game already talks to a native StoreKit layer through a simple bridge:

- page → native: `webkit.messageHandlers.iap.postMessage({cmd: 'price' | 'buy' | 'restore', product: 'night_intercept_full_game'})`
- native → page: `window.niIAP({owned: true/false, price: '£3.99', error: '…', restored: false})`

To finish it:

1. In App Store Connect, create a **non-consumable** product `night_intercept_full_game` (suggested price £2.99–£4.99).
2. In the native wrapper, use **StoreKit 2** (`Product.products`, `product.purchase()`, `Transaction.currentEntitlements`). Check entitlements every time the app launches and send them to `niIAP`. Don't trust only the stored flag.
3. **Restore Purchases** must be offered. The button is already there.
4. Remove the web-only "Preview unlock" button from the store build. It is hidden automatically when the native bridge is present.
5. Optional extras later:
   - "Stage packs" of 5 stages.
   - A one-off "Supporter pack" with cosmetic car paints and siren colours.
   - Avoid pay-to-win items and loot boxes. Apple and players both dislike them.
6. Turn on Family Sharing for the unlock.

## 3. Gameplay improvements

- **Difficulty modes**:
  - Rookie: more time and weaker suspects.
  - Normal.
  - Pursuit: less time, suspects that fight back.
  Rookie mode keeps casual players in, and Pursuit keeps experts playing.
- **Star rating per stage**:
  - 1 star: catch the suspect.
  - 2 stars: under a target time.
  - 3 stars: no traffic crashes.
  Gives a reason to replay.
- **Suspect behaviour**: weaving, brake-checking, swerving into you, dropping obstacles (oil, crates, caltrops), calling in a blocker car on later stages.
- **Boss suspects** with special abilities:
  - Stage 10: the hypercar boosts away twice.
  - Stage 20: Null's car has a shield phase.
- **Road forks**: a split where one branch is a shortcut, which is classic in chase games.
- **Pickups on the road**: turbo refill, ammo, time.
- **Endless "Patrol" mode**: unlimited suspects back to back with a leaderboard. Good for daily play.
- **Daily chase**: one seeded stage per day and the same track for everyone, with a leaderboard.
- **Upgrades between stages**, using score as currency: engine, grip, turbo count, armour. No real money.
- **Car choice**: 3–4 unmarked police cars with different handling. Can be unlocked through play or included in the full game.
- **Narrative**: a short radio briefing before each stage and a "case file" screen that fills in as you catch the gang. Stage 20 ties them together.

## 4. Controls and feel

- **Haptics**: a light tap on each gunshot hit, a heavy one on rams, a warning buzz on traffic crashes. This needs the native wrapper because iOS Safari doesn't vibrate.
- **Control options**:
  - Tilt steering (gyroscope).
  - The current thumb slide.
  - Left/right buttons.
  - Steering sensitivity and dead-zone sliders.
  - Left-handed layout (swap sides).
- **MFi / Bluetooth controller support** through the Gamepad API, which works in WKWebView.
- **Hairpin warning sign** and an audio cue before very sharp bends.
- **Rear-view / distance radar** showing traffic behind and the suspect's position.

## 5. Graphics

- **Real-time reflections**: wet-road streaks of neon on the rain stages.
- **Particle polish**: tyre smoke on hard cornering, sparks from wall scrapes, debris and glass on rams, smoke from the suspect as damage rises.
- **Arrest cut-scene**: the suspect pulls over, the police car pulls alongside, then a mugshot card.
- **Day-to-night variety**: some stages at dusk, some at dawn.
- **More roadside objects**: cranes, neon arches, overhead gantry signs, oncoming traffic on 2-way stages, parked cars, ramps.
- **60/120 fps**: ProMotion iPhones can run at 120 Hz, so cap the frame rate and add a "battery saver" 30 fps option.
- **Retina sharpness**: render the canvas at device pixel ratio, now a fixed 960×540.
- **Splash screen and animated title** with an attract-mode demo drive.

## 6. Audio

- **Licensed or commissioned synthwave tracks**: one per city, plus a menu theme. The current tracks are procedural. A composer on a buyout licence costs about £50–£300 per track.
- Apple doesn't allow Spotify inside apps. You can keep the "game music off" option so players can use their own music.
- **Radio chatter voice lines**: "Suspect heading north", "Nice hit!". Record these or use licensed voice packs.
- **Proper siren samples**, tunnel reverb, Doppler on passing traffic.
- **Separate sliders** for music, effects and engine.

## 7. Platform features

- **Game Center**:
  - Leaderboards per stage and for total score.
  - Achievements, e.g. "Catch every suspect", "No-crash run", "Hairpin hero".
- **iCloud saves** (CloudKit, or `NSUbiquitousKeyValueStore` for small data), so progress follows the player between devices.
- **Accessibility**: colour-blind safe palette option, larger HUD text, reduce flashing (lightning, muzzle flash) for photosensitivity, captions for voice lines.
- **Localisation**: French, German, Spanish, Japanese and Portuguese widen the audience cheaply.
- **iPad layout**, plus an Apple TV build with a controller later.

## 8. Business and release

- **Price model**: free download with a one-time full unlock. This is what's built. It's the friendliest model for an arcade game and avoids ads.
- **Analytics**: privacy-friendly, for example TelemetryDeck. Track which stage players quit on so you can tune difficulty. This has to be declared in App Privacy.
- **Crash reporting** for the native layer.
- **Launch plan**:
  - TestFlight beta.
  - Soft launch in one country.
  - Fix difficulty spikes.
  - Worldwide launch with a press kit, a trailer, and posts to r/synthwave and r/iosgaming.
- **Updates**: new city packs (5 stages each) every few months keep the game featured. They can be free updates or extra IAPs.

## Suggested order

1. Capacitor wrapper, with fonts bundled locally.
2. StoreKit 2 for the full-game unlock, plus haptics.
3. Game Center leaderboards and achievements.
4. TestFlight beta.
5. Difficulty modes and star ratings.
6. Original music.
7. Store listing and release.
8. Patrol mode, upgrades and new city packs as updates.
