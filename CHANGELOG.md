# Changelog

Release notes for [cocbot](https://getcocbot.com/en/), the Clash of Clans bot for Android and PC. New versions are offered inside the app; the full history is on the [release notes page](https://getcocbot.com/en/release-notes/).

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

## 0.1-1218a (2026-12-18)

*   On tablets, if wall upgrades are skipped, the bot now reports the exact reason to us; we'll use these logs for the fix.
*   Attack and upgrade behavior is unchanged.

## 0.1-1217c (2026-12-17)

*   Fixed: on some maps the grass above a card was mistaken for a health bar, so a ready hero (e.g. Minion Prince) was skipped in attacks.
*   Ready heroes are now read correctly and deployed.

## 0.1-1217b (2026-12-17)

*   With the loot filter on, the bot no longer stops right away if it can't confirm leaving the scouting screen; it safely retries a few times.
*   Then it continues by itself, no restart needed.

## 0.1-1217a (2026-12-17)

*   If the phone closes cocbot in the background, the bot now resumes by itself within seconds (Android 11+).
*   If a hero doesn't land at the first point, the bot now tries another point (fixes the queen not being deployed).
*   On some phones walls weren't upgraded because the builder count couldn't be read; reading is improved.

## 0.1-1216a (2026-12-16)

*   After stopping the bot, the floating cocbot button stayed on screen (in the game and in settings). Now it disappears when you press Stop.
*   If the phone screen turns off or locks while the bot runs, the bot now says so clearly instead of "connection lost": unlock it, press Stop and Start. We recommend keeping the screen on while the bot runs.

## 0.1-1215a (2026-12-15)

*   In Ranked battles, when the game showed the "Your army has empty space" warning, the bot got stuck on that window and could not attack. Now it presses Cancel, doesn't waste an attack with an incomplete army, switches to normal battles for 30 minutes and tells you to fill your army.
