# Changelog

Release notes for [cocbot](https://getcocbot.com/en/), the Clash of Clans bot for Android and PC. New versions are offered inside the app; the full history is on the [release notes page](https://getcocbot.com/en/release-notes/).

## 0.1-1231e (2027-01-02)

*   With the game in English, the bot could miss the wall row in the upgrade list or give up at the upgrade confirmation. Fixed.

## 0.1-1231d (2027-01-02)

*   The bot could get stuck on the piggy bank rewards screen at the start of the month. It now recognizes the screen and taps Continue.
*   If a reward screen stops responding, the bot reopens the game by itself.

## 0.1-1231c (2027-01-02)

*   During the card event, the card pack shown after a battle now opens faster, so the bot gets back to the village and the next battle sooner.
*   If you start the bot while scouting an opponent, it no longer waits for a long time; it returns to the village and carries on.

## 0.1-1231b (2027-01-02)

*   On some phones the bot took the laboratory counter for the builder counter and skipped walls even with a free builder. Fixed.
*   After the card event, button positions were measured wrong on phones with a notch. Fixed.

## 0.1-1231a (2027-01-01)

*   The card event that arrived on January 1 was stopping the bot. The bot now gets past the card pack screens on its own.
*   The event changed the look of the Attack button, and the bot could not recognize the village. Fixed.
*   If the connection lost window stays open for a long time, the bot reloads the game.

## 0.1-1230d (2026-12-30)

*   If you can't afford a wall after the share kept in storage, the bot remembers its price for up to 30 minutes and goes straight to the next attack instead of scanning the wall list after every battle.

## 0.1-1230c (2026-12-30)

*   After picking the Revive spell, the bot now waits a little longer for the card to respond on slow phones instead of giving up right away.

## 0.1-1230b (2026-12-30)

*   The bot now tries the Revive spell on every fallen hero. Before, it did not recognize the grayed-out cards of the King, Queen and Warden, and the spells were left unused.
*   It no longer uses the Revive spell on heroes that are still alive with low health.
*   If a hero is down and a Revive spell is left, the bot doesn't leave the battle just because the screen is quiet.

## 0.1-1230a (2026-12-29)

*   After a single troop (e.g. an Ice Golem) lands, the bot moves on to the next troop instead of tapping the same card and waiting.
*   If no troop lands in a 4-side attack, the bot tries again from two corners in the same battle instead of letting it run out.
*   If the building list closes during a wall search, the bot no longer drags the map around. It also remembers a wall price you can't afford for up to 10 minutes after Stop/Start instead of scanning the list again right away.

## 0.1-1229c (2026-12-29)

*   With wall upgrades on, the bot gets to its first attack sooner after you start it: it no longer searches the list for new, unplaced walls first. That search now happens on a later round.

## 0.1-1229b (2026-12-29)

*   Fixed the bot often not leaving the battle when destruction reached the percentage you set. With the game in Turkish, it now also confirms the exit much faster.
*   Less waiting on slow phones: the bot recognizes screens faster, so returning to the village after a battle takes less time.

## 0.1-1229a (2026-12-29)

*   Fixed Totem Spells being dropped around and behind your own troops: the bot was mistaking the Totem card for Invisibility. It now recognizes Totems and places them ahead of your troops, toward the center of the village.

## 0.1-1228c (2026-12-28)

*   Fixed some hero upgrades never starting: the bot's own button was covering the title of the upgrade window. It is now hidden while the bot reads that window.
*   If a suggested upgrade fails twice, the bot skips it for the rest of the day and moves on to the next one instead of getting stuck.

## 0.1-1228b (2026-12-28)

*   Hero abilities are no longer used on landing: the bot waits until the hero loses health, or about 15 seconds at most (no wait if automatic exit is below 70%).
*   Fixed heroes on the field whose ability was never used.
*   When upgrading walls in a row, the bot first looks for the next one where it left off.

## 0.1-1228a (2026-12-28)

*   Fixed the bot scrolling on and on at the end of the list while choosing a wall.
*   Support spells such as Rage no longer mistake the heroes defending the village for your own troops.

## 0.1-1227c (2026-12-28)

*   Large armies whose card bar does not fit on the screen: troops and spells no longer stay unused; the bot scrolls the bar and finds the Lightning, Rage and Freeze spells.
*   Fixed walls not being upgraded while the village had unplaced decorations or buildings.

## 0.1-1227a (2026-12-27)

*   Fixed the bot getting stuck without attacking when a Treasure Hunt chest appeared on 16:9 screens such as LDPlayer and cloud phones.
*   The bot opens the chest with the free hammers or with Skip and goes on attacking.

## 0.1-1226c (2026-12-26)

*   Fixed walls not being upgraded while the storages were full: the bot's on-screen button covered the title of the wall window.
*   With the game in Turkish, upgrading several walls with one confirmation now also supports 1080p and 1440p screens.

## 0.1-1226b (2026-12-26)

*   On reward and tutorial screens the bot does not press a button that shows gems.
*   Before placing a new building or wall, the bot checks the list row again at the last moment and does not tap if it has changed.

## 0.1-1226a (2026-12-26)

*   The bot button on top of the game is twice as big; it is now much easier to tap and open the panel.
*   On OPPO, realme and OnePlus phones the bot uses less processor power during battles.
*   If the app restarts in the middle of a battle, the bot waits for the battle to end and carries on.

## 0.1-1225b (2026-12-25)

*   Multiple accounts: switching to accounts further down the list is fixed.
*   If the game gets stuck while starting or the screen image freezes, the bot restarts the game and renews the image by itself.
*   The goblin gem offer shown when the laboratory is busy is now closed; no gems are spent.
*   Walls: when the game language is Turkish, several walls are upgraded with one confirmation.

## 0.1-1224b (2026-12-24)

*   Walls: the bot no longer gives up at the confirmation window after selecting a wall; it continues one wall at a time.
*   Shorter wall search: the list is no longer scanned from the start after every wall.

## 0.1-1224a (2026-12-24)

*   The app has been redesigned: one big Start button, 3D buttons and four tabs.
*   New language picker and update screen; settings are now grouped.

## 0.1-1223k (2026-12-23)

*   Multiple accounts: the bot now scrolls the account list and also switches to accounts that did not fit on the screen.
*   The Telegram connection code is renewed after each connection.

## 0.1-1223j (2026-12-23)

*   One license now works on one device; a second device sees a notice in the app.
*   If you changed your phone, write to us with the Support button.

## 0.1-1223i (2026-12-23)

*   The long wall search on some phones is shorter; the bot now recognizes the end of the list.
*   The in-game guide window on the right side is now passed, so the bot no longer gets stuck.
*   License check strengthened; you need internet when entering a new code.

## 0.1-1223h (2026-12-23)

*   Fixed walls not being upgraded with full storages.
*   Walls and suggested upgrades are found even when the in-game list is sorted; the bot turns the sorting off.
*   Free new walls are now placed.
*   The list stays open while buying several walls, so the wall step is shorter.

## 0.1-1223g (2026-12-23)

*   Faster screen and card recognition on slow phones: the army lands sooner.
*   Air defenses are now found on high-level bases, so lightning is used.
*   Fixed confirmed ranked attacks sometimes being wasted.
*   Prices and buildings in the upgrade list no longer get mixed up.
*   No more skipped wall rounds.
*   The app uses less mobile data and storage.

## 0.1-1222b (2026-12-22)

*   Hero abilities: the card of a deployed hero is now recognized, and the ability is retried if it did not trigger.
*   Spells are no longer left unused when a reward window appears in battle.
*   A siege machine that did not land is deployed again.
*   The bot no longer gets stuck on the piggy bank reward screen.

## 0.1-1222a (2026-12-22)

*   Automatic upgrades are fixed: the bot no longer gives up at the final confirmation.
*   Troops deploy faster on slow phones.
*   Heroes with a pet equipped are recognized better.

## 0.1-1220d (2026-12-20)

*   When a battle started on its own, the bot kept pressing "Next" for 3 minutes. It now returns home without deploying troops and keeps searching.
*   After upgrading a wall, it no longer rescans the list when the remaining gold is not enough, so waits are shorter.

## 0.1-1220c (2026-12-20)

*   When gold ran out, the bot could not search for an opponent and got stuck. It now collects the gold in your village and tries to continue attacking.
*   It recognises the gold icons above your collectors better.

## 0.1-1220b (2026-12-20)

*   Walls: the bot did not recognise level 10 and level 13 walls, so it skipped upgrading them. Fixed.
*   Walls marked "New" in the list are now placed.

## 0.1-1219c (2026-12-19)

*   Multiple accounts: on some devices the bot opened the Supercell ID list and left without switching (blue profile pictures and wide screens). Fixed.

## 0.1-1219b (2026-12-19)

*   If you pause the bot with the small in-game ❚❚ button, the ▶ button now stays on screen for 15 minutes so you can resume with one tap without opening the app.
*   Stopping from the app still removes the button as before.

## 0.1-1219a (2026-12-19)

*   When the "Choose a reward!" window appears in battle, the bot now picks a reward right away; it skips cards marked "Full!" and takes one you can actually receive.
*   It's caught even while troops are being deployed, and the attack continues where it left off.

## 0.1-1218b (2026-12-18)

*   When the game shows the "New Content / Reload" window, the bot now taps Reload itself and keeps attacking.
*   Only this window is tapped; payment and gem windows are never touched.
