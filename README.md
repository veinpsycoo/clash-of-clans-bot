# Clash of Clans Bot (cocbot) — CoC Bot for Android & PC

cocbot is a Clash of Clans bot that runs directly on an Android phone as an APK: no PC, no emulator and no root needed. It reads the game screen and taps for you: farming, attacks, wall and building upgrades, and laboratory research. It is actively updated; the latest release is **0.1-1231c** (2 January 2027).

| At a glance | |
|---|---|
| Runs on | Android 8.0+ phone or tablet (APK, 64-bit), PC with LDPlayer, iPhone and iPad through the iOS Cloud Plan |
| Root | Not required |
| Game languages | 22, including English, Spanish, French, German, Italian, Portuguese, Polish, Russian, Turkish, Arabic, Persian and Indonesian |
| Free trial | 1 day, all features |
| Price | US$24.99 a month or US$109.99 a year (Android and PC) |
| Latest release | 0.1-1231e, 2 January 2027 |
| Publisher | Independent software, not affiliated with Supercell |

**Website:** [https://getcocbot.com/](https://getcocbot.com/)  
**Download:** [https://getcocbot.com/indir/](https://getcocbot.com/indir/)  
**Türkçe:** [https://getcocbot.com/tr/](https://getcocbot.com/tr/)  
**English:** [https://getcocbot.com/en/](https://getcocbot.com/en/)

![cocbot Android app: home, activity and settings](https://getcocbot.com/assets/current-panel-20261224/en-desktop.webp)

## Latest release: 0.1-1231e (2 January 2027)

*   With the game in English, the bot could miss the wall row in the upgrade list or give up at the upgrade confirmation. Fixed.

### Earlier improvements (included)

*   The bot could get stuck on the piggy bank rewards screen at the start of the month. It now recognizes the screen and taps Continue.
*   If a reward screen stops responding, the bot reopens the game by itself.
*   During the card event, the card pack shown after a battle now opens faster, so the bot gets back to the village and the next battle sooner.
*   If you start the bot while scouting an opponent, it no longer waits for a long time; it returns to the village and carries on.
*   On some phones the bot took the laboratory counter for the builder counter and skipped walls even with a free builder. Fixed.
*   After the card event, button positions were measured wrong on phones with a notch. Fixed.
*   The card event that arrived on January 1 was stopping the bot. The bot now gets past the card pack screens on its own.
*   The event changed the look of the Attack button, and the bot could not recognize the village. Fixed.
*   If the connection lost window stays open for a long time, the bot reloads the game.
*   If you can't afford a wall after the share kept in storage, the bot remembers its price for up to 30 minutes and goes straight to the next attack instead of scanning the wall list after every battle.
*   After picking the Revive spell, the bot now waits a little longer for the card to respond on slow phones instead of giving up right away.
*   The bot now tries the Revive spell on every fallen hero. Before, it did not recognize the grayed-out cards of the King, Queen and Warden, and the spells were left unused.
*   It no longer uses the Revive spell on heroes that are still alive with low health.
*   If a hero is down and a Revive spell is left, the bot doesn't leave the battle just because the screen is quiet.
*   After a single troop (e.g. an Ice Golem) lands, the bot moves on to the next troop instead of tapping the same card and waiting.
*   If no troop lands in a 4-side attack, the bot tries again from two corners in the same battle instead of letting it run out.
*   If the building list closes during a wall search, the bot no longer drags the map around. It also remembers a wall price you can't afford for up to 10 minutes after Stop/Start instead of scanning the list again right away.
*   With wall upgrades on, the bot gets to its first attack sooner after you start it: it no longer searches the list for new, unplaced walls first. That search now happens on a later round.
*   Fixed the bot often not leaving the battle when destruction reached the percentage you set. With the game in Turkish, it now also confirms the exit much faster.
*   Less waiting on slow phones: the bot recognizes screens faster, so returning to the village after a battle takes less time.
*   Fixed Totem Spells being dropped around and behind your own troops: the bot was mistaking the Totem card for Invisibility. It now recognizes Totems and places them ahead of your troops, toward the center of the village.
*   Fixed some hero upgrades never starting: the bot's own button was covering the title of the upgrade window. It is now hidden while the bot reads that window.
*   If a suggested upgrade fails twice, the bot skips it for the rest of the day and moves on to the next one instead of getting stuck.
*   Hero abilities are no longer used on landing: the bot waits until the hero loses health, or about 15 seconds at most (no wait if automatic exit is below 70%).
*   Fixed heroes on the field whose ability was never used.
*   When upgrading walls in a row, the bot first looks for the next one where it left off.
*   Fixed the bot scrolling on and on at the end of the list while choosing a wall.
*   Support spells such as Rage no longer mistake the heroes defending the village for your own troops.
*   Large armies whose card bar does not fit on the screen: troops and spells no longer stay unused; the bot scrolls the bar and finds the Lightning, Rage and Freeze spells.
*   Fixed walls not being upgraded while the village had unplaced decorations or buildings.
*   Fixed the bot getting stuck without attacking when a Treasure Hunt chest appeared on 16:9 screens such as LDPlayer and cloud phones.
*   The bot opens the chest with the free hammers or with Skip and goes on attacking.
*   Fixed walls not being upgraded while the storages were full: the bot's on-screen button covered the title of the wall window.
*   With the game in Turkish, upgrading several walls with one confirmation now also supports 1080p and 1440p screens.
*   On reward and tutorial screens the bot does not press a button that shows gems.
*   Before placing a new building or wall, the bot checks the list row again at the last moment and does not tap if it has changed.
*   The bot button on top of the game is twice as big and much easier to tap.
*   Less processor load during battles on OPPO, realme and OnePlus phones.
*   If the app restarts in the middle of a battle, the bot waits for it to end and carries on.
*   Multiple accounts: switching to accounts further down the list is fixed.
*   If the game gets stuck while starting or the screen image freezes, the bot recovers by itself.
*   The goblin gem offer shown when the laboratory is busy is closed; no gems are spent.
*   Walls: when the game language is Turkish, several walls are upgraded with one confirmation.
*   The app has been redesigned: one big Start button, 3D buttons and four tabs.
*   Faster screen and card recognition on slow phones: the army lands sooner.
*   Air defenses are now found on high-level bases, so lightning spells are used there.
*   Fixed confirmed ranked attacks sometimes being wasted.
*   Prices and building names in the upgrade list no longer get mixed up; skipped upgrades go through.
*   Fixed skipped wall rounds and the village not being recognized on wide screens.
*   Fixed walls not being upgraded with full storages; walls are found even when the in-game list is sorted.
*   Free new walls are placed.
*   The app uses less mobile data and storage.

All versions: [CHANGELOG](CHANGELOG.md) · [release notes](https://getcocbot.com/en/release-notes/)

## Features

*   **Auto farm:** Reads opponent loot, filters by minimum loot requirements, and attacks using the army in the bottom bar day and night.
*   **Smart attack:** Locates Air Defenses, triggers hero abilities at the right time, and spreads troops across 9 deployment points.
*   **Wall upgrades:** Spends full storages on walls with gold and elixir; wall mode reserves one builder specifically for walls.
*   **Auto upgrades:** Initiates building and hero upgrades recommended by the game and verifies spending.
*   **Laboratory:** Starts research automatically so the queue never sits empty.
*   **Clan and rewards:** Requests Clan Castle reinforcements and collects achievements and rewards.
*   **Telegram control:** Manage the bot remotely with `/durum`, `/baslat`, and `/durdur` commands plus hourly summaries.
*   **Multiple accounts:** Cycles through saved accounts on the device sequentially.
*   **Exit at percent:** Leaves battles when destruction hits your target percentage; supports separate minimums for gold, elixir, and dark elixir.
*   **On-screen log:** Displays latest actions, loot gained per attack, and session summary directly over the game interface.
*   **In-app updates:** Prompts to download new versions automatically while keeping settings and license intact.
*   **Gems: only with approval:** Gem spending and speed-ups occur only if you manually tick the checkbox; it never spends real money.
*   **Two-corner attacks:** Drops troops on left and right corners alternately, changing sides and points irregularly like a human player.
*   **All spells:** Casts Lightning on Air Defenses and support spells (Rage, Freeze, Invisibility) until the spell card is empty.
*   **Loot chart:** Visualizes gold, elixir, and dark elixir gains from every attack within the app.
*   **In-game button:** An overlay button allows one-tap start/stop; long-press for screen test.
*   **Interface in 9 languages:** Supports English, Turkish, Spanish, Portuguese, Russian, Arabic, Indonesian, German, and French.

## How it works

1.  **Scan:** The bot reads the opponent's loot and checks bases individually to avoid wasting time.
2.  **Filter:** It skips any village that does not meet the minimum loot filter criteria and uses available troops from the bottom bar.
3.  **Spread:** The army is distributed around the village at 9 specific points.
4.  **Strike:** It finds Air Defenses and drops Lightning Spells on them; how many depends on the spell level, usually 3 to 5. It utilizes Clan Castle lightning, Siege Machines, and hero abilities at optimal moments.
5.  **Spend:** Full storages are spent on walls, building upgrades, hero upgrades, and Laboratory research, with verification of spending.


## Install

**Android (APK):** Download the APK from the [download page](https://getcocbot.com/indir/), allow installs from unknown sources, install, then enter your license key. No emulator needed.

**Windows PC:** Install LDPlayer, download the local panel from the [download page](https://getcocbot.com/indir/), enter your license key, and press Start — the bot opens the game itself.

A 1-day free trial code and step-by-step setup guide are on the download page.

## Pricing

1-day free trial with all features · monthly US$24.99 · yearly US$109.99 (Android and PC) · iOS Cloud Plan US$29.99 a month, US$209 a year. Current prices: [getcocbot.com/en/pricing](https://getcocbot.com/en/pricing/)

## Screenshots

Current version: **0.1-1231c**

| Home | Settings | Limits |
|---|---|---|
| ![cocbot home screen with one Start button](https://getcocbot.com/assets/current-panel-20261224/en-mobile.webp) | ![cocbot settings, limits and support](https://getcocbot.com/assets/current-panel-20261224/en-settings.webp) | ![cocbot attack settings](https://getcocbot.com/assets/current-panel-20261224/en-limits.webp) |

## Telegram control

Enter your bot token in the PC panel, then control cocbot remotely from Telegram:

*   `/durum` — status (running, mode, last attack)
*   `/baslat` — start
*   `/durdur` — stop

An hourly summary arrives automatically.

## Safety settings

*   **Gems only with your approval:** gem spending and speed-ups work only through a checkbox you tick yourself — it never spends real money.
*   **Caps:** set per-action and daily gem limits, plus a storage percentage that decides when it attacks.
*   **Settings stick:** a box is saved the moment you tick it and applies from the next session.
*   **Safe stop:** Stop halts the bot at a safe point.

## FAQ

### Does it run on a phone or a PC?

Both. On your phone it uses the Android APK with no emulator; on PC it uses LDPlayer and a local panel.

### How does the trial work?

The free trial lasts 1 day and all features are unlocked. Get your code from the download page.

### Does it spend real money?

No. Gem spending and speed-ups only work through a checkbox you tick yourself, and they never spend real money.

### I have more than one account.

Cycles through the accounts saved on the device, one after another.

### Is there support?

Message us on WhatsApp for support in Turkish. Updates ship quickly.

### Which game languages are supported?

22: the bot recognizes the game in English, Turkish, Spanish, Portuguese, Russian, Arabic, Persian, Indonesian, German, French, Italian, Polish and other languages the game offers.

### Does it need root?

No. It uses two Android permissions: accessibility (to tap) and screen sharing (to read the game).

### Which languages does the interface support?

English, Turkish, Spanish, Portuguese, Russian, Arabic, Indonesian, German, and French.

## Türkçe

**cocbot**, doğrudan Android telefonda çalışan bir Clash of Clans botudur; PC, emülatör ve root gerekmez. Oyun ekranını okur ve senin yerine dokunur: farm, saldırı, duvar ve bina yükseltme, laboratuvar araştırması. Son sürüm **0.1-1231c** (2 Ocak 2027).

*   Otomatik farm ve akıllı saldırı (9 çıkarma noktası, yıldırım + kahraman yetenekleri)
*   Duvar ve bina yükseltme, laboratuvar sırası
*   Telegram kontrolü: `/durum`, `/baslat`, `/durdur`
*   Mücevher yalnız senin işaretlediğin onay kutusuyla harcanır
*   Oyunu 22 dilde tanır; arayüz 9 dilde, telefonda APK, PC'de LDPlayer paneli

**İndir:** [https://getcocbot.com/indir/](https://getcocbot.com/indir/) · **Fiyat:** 1 gün ücretsiz deneme, Android ve PC için havaleyle aylık 399 TL (kartla 549 TL), yıllık 2.449 TL (kartla 3.009 TL) ([fiyatlar](https://getcocbot.com/fiyatlar/))

### Telefonda mı PC'de mi çalışır?

İkisinde de. Telefonda emülatörsüz Android APK, PC'de LDPlayer ve yerel panel kullanılır.

### Deneme nasıl çalışıyor?

Ücretsiz deneme 1 gündür, tüm özellikler açıktır. İndirme sayfasından kodunu al.

### Gerçek para harcar mı?

Hayır. Mücevher harcama ve hızlandırma yalnız senin işaretlediğin onay kutusuyla çalışır, gerçek para harcamaz.

## Disclaimer

cocbot is an independent tool and is not affiliated with, endorsed by or sponsored by Supercell. Clash of Clans is a trademark of Supercell.

## Links

- Website: [getcocbot.com](https://getcocbot.com/)
- English: [getcocbot.com/en](https://getcocbot.com/en/)
- Download / İndir: [getcocbot.com/indir](https://getcocbot.com/indir/)
