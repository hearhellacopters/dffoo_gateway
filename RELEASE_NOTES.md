# DFFOO server release notes

What changed in each build of the server, newest first. The version a server runs is on its start up banner and on
the admin panel's Server page. Report issues to:
[https://github.com/hearhellacopters/dffoo_issues/issues](https://github.com/hearhellacopters/dffoo_issues/issues).

## 0.0.8 - 2026-12-19
- Despair Gathering Nearby – Planesgorger Raid: tapping the locked CHAOS quest opened an empty box. It now says the quest opens once the "Despair Gathering from Afar" boss has been defeated 25 times.
- Token Challenge events with Crucibles (Black Wings Bringing Death and the others built like Dimensions' End): the final Reckoning quest no longer restricts characters. Its party no longer resets a Crucible or shows as restricted there. Each Crucible still needs its own party, as the event says (#77).
- Events page: an event with a dungeon map read "cleared 29 / 162" with nothing left to do, because the map's paths, walls and gates were counted as quests. The total now counts only what you clear (battles, talk points and treasure chests), so a finished event shows as complete (#87).
- A finished chapter or event with gates on its map stopped short of 100% complete, and World of Illusions Ultimate, Ancient Relic of Prosperity and Storming the Citadel were never counted as cleared. A gate now counts as cleared once it opens. For one finished before this update, open its map once (#86).
- Enemy placement: 43 more event waves no longer have large enemies standing inside each other, including From the Forest's Depths, Ancient Relic of Prosperity HARD, Storming the Citadel and Black Wings Bringing Death HARD. In Burrow of the Phoenix HARD, a CHAOS quest's moth is back in the first wave (#78, #79, #80, #81, #82, #83, #84, #85, #88, #90, #91, #92, #93, #94, #106, #107).
- Enemy placement: the Argent Officiant and Greatest Malboro pairs of Storming the Citadel (NORMAL and HARD) and The Mage in the Castle no longer stand bunched together or on top of the party, so attacks no longer clip into the party (#96, #97, #98, #99, #100, #102, #103, #104, #105).
- Gear: new weapons and armor went to the present box while the game still showed room ("Gear 632 / 900"). The server counted every piece; it now counts as the game does, where realized weapons and armor (EX+, BT+ and both realized armors) and Ultima weapons take no slot. Gear waiting in the present box can be received (#101).
- Dimensions' End: Order and Pathos: after a tier was cleared to PERFECT, the bridge to the next tier only appeared after restarting the game. It is now built as soon as you return to the map (#109).
- Summon boards: a summon passive was refused when the character's own weapon or armor passive was mistaken for it. Ultimecia could not learn Ramuh Base Guard Up, and Cor could not learn Odin Base Attack Up. The same mix-up kept a few maxed weapons and armor from teaching their passive, Rem's and Vaan's EX weapons among them; those passives are added when the server updates (#111, #18).
- GL: the fully upgraded FR abilities of Irvine (Thunder Shot) and the ability Unwavering Trust showed their name as boxes. The names are in English now, and Thunder Shot's last force time effect lists the HP damage boost it was missing.

<details markdown="1">
<summary>0.0.7 - 2026-12-18</summary>

- Summer's Chasm 1 and 2: Rising: the gold token missions asked for totals meant for every player of the live game together (up to 3,000). They now ask for 24 to 1,200, with the same rewards. Summer's Chasm 2's missions count gold tokens instead of silver, and its Rising quest now drops them (#35).
- Events tab: event series are listed in the same order as the Events page, and each series' parts in order (Beach Bash 1, 2, Extra). Mog's Gym stays first.
- Events page: the Abyss filter is gone (every Abyss is permanent now), and the event numbers no longer skip.
- Enemy placement: 79 event waves now place their enemies as the same enemies stand in the permanent quests, so large enemies no longer stand inside each other or on top of the party, and lone bosses stand in the centre (#46, #48, #50, #51, #53, #55, #56, #58, #64, #65, #66, #67, #72, #73, #74).
- Burrow of the Phoenix HARD: the first quest's boss wave has its Cray Claw back.
- Burrow of the Phoenix, Ancient Relic of Prosperity, Storming the Citadel (NORMAL and HARD), Illusory Lighthouse and Glittering City of Gold: the gates that never opened now open once the quests before them are cleared to PERFECT, so the boss quests and treasure can be reached (#54, #59).
- JP: the Special Series Draw 10+1 button showed "x0" gems and could not be used. It costs 5,000 gems again, and the ticket draw uses the Multi-Draw Tickets the JP gem shop sells. Tickets already bought are converted on the first start.
- Calamity Unleashed – Blackened Will Raid shows on the Events tab with its boss gauge, like the other raids. It was only listed under Dimensions' End.
- GL: the Crystal Quests change list shows its odds as percentages, and its top line is no longer shown twice. Three other percentages that ran into the next line are fixed too, including the Crystal Passive effect. Needs the updated default GL patch.
- World of Illusions Spiritus: the "unique weapon allies" point missions now count characters who have a weapon of their own (they stayed at 0), and so do the missions that ask for unique weapons (#61).
- World of Illusions Spiritus: graded quests (SPIRITUS difficulty) track grades again. The pause menu can stop and keep the grade reached, and the result screen shows it.
- Report a Problem: a screenshot that comes out blank or all black is caught and read again a second way; if it is still blank, the page tells you instead of sending it. Reports now name the browser used. The black pictures seem to come from the browser's hardware acceleration.
- Raids: the missions asked for about twice as many clears as intended, and four times as many with no boosted characters. Each raid's mission lists now stop at 25, with the rewards of the old 50 merged in, and a party with no boosted characters deals half the best damage instead of a quarter: about 50 clears with three boosted characters, 100 with none. Claimed missions stay claimed (#45).
- Raids: the game froze on the Raid Results screen after a LUFENIA or SHINRYU raid quest, because the damage was too long for the screen. Every raid number is now a tenth of what it was (damage, boss HP, damage missions), so a boss takes as many clears as before and the rewards are the same. Progress already made is divided the same way on the first start (#68).
- Despair Gathering Nearby – Planesgorger Raid: its quests are locked until the "Despair Gathering from Afar" boss has been defeated 25 times, as on the live game (which asked for 30). Tapping a locked quest says so, and the event description says it too with the next default patches (#63).
- A Golden New Year – Golden Gigantuar Raid: the boss had ten times too much HP, and no party could get the Boosts Bonus. It now has 200,000 HP (two full Expert clears) and every character counts as boosted. A boss already past that much damage starts again at full HP (#45).
- Event screen: Strahl in the Woods and eleven other events showed only some of their tokens (or none) beside the event, though the exchange took them all. Every token an event pays and spends is now shown with its count (#70).
- Operation Airborne Interception: Pitch and Distorted Providence HARD: the gold token missions named another event. They now name their own.
- Enhance Allies, Weapon Passives: the exchange button of EX and Burst weapons opened an old event's token shop. It now opens the EX and Burst Power Token Exchanges. With the updated clients, LD and FR weapons get a button too, and the panel shows your LD and FR Power Tokens.
- New shop: Gem Exchange (★4 Weapons), every ★4 weapon for 10 gems, up to 4 of each, like the ★4 armor one. Its button on the Weapon Passives panel needs the updated clients and default patches.
- Power & Magic's Chasm Theta: Rising: the 175,000 score mission asked for 1,750,000.

</details>

<details markdown="1">
<summary>0.0.6 - 2026-12-15</summary>

- Admin panel: the Server, Clients and Patches pages show notes in the same layout, with a server's earlier versions folded under Change history.
- Admin panel: the Players page lists every player, including one whose devices were all moved to other players. It shows with no device: Switch Device links one to it, and Delete works on it.
- The game's Delete User Data button (Options) now works and deletes nothing on the server: it resets the game on that device, and the player stays on the server and on your account. Use it before starting another player on a device that has already played; without it, the new player saw the old player's opened map nodes.
- Account page: Create New Player is now New Player How To, which shows the steps (Delete User Data in the game, start, Link to Account).
- Event descriptions (the text beside an event's quest list) were rewritten in English and Japanese where they were wrong: unlock conditions the event does not have, event periods and daily limits, Link Bell costs, a Details button most events no longer have, stickers now sold in the Dissidia Point exchange, monthly draw tickets, and where event tokens drop (#24). With the next default patches.
- New Year's Incursion: the gold token missions asked for totals meant for every player of the live game together. They now ask for 10 to 500, with the same rewards.
- The We're Hair to Kill and Fell Angel token shops show Providence Cores by name; the name was broken (#31).
- Destinies at Odds, Forgotten City, Rancor from the Woods and Soaring Phoenix: enemy layouts fixed.

</details>

<details markdown="1">
<summary>0.0.5 - 2026-12-14</summary>

- A build handed out to you (with no download link) installs from the admin panel too: put its zip in the server's `update` folder and the Server page offers "Install". The zip is checked before anything is unpacked. Updating from 0.0.4, put it in a folder named after the new version inside `update` (for example `update/0.0.5`) and choose "Download".
- The server's folder has an `update` folder from the start, with a note saying what it is for.
- An update's zip is kept after the install, so it can be used for another copy of the server. Tick "Delete the zip file after install" on the Server page to remove it, as on the Patches page.
- Admin panel: the Server, Clients and Patches pages share the same Refresh button, and their General Info is shorter.
- Artifacts: enhancing several artifacts at once acquires as many new passives as there are free slots (up to 7) and only asks which to replace for the rest. Before, nothing was acquired when they did not all fit, and they could be lost (#15). Passives left unacquired by 0.0.4 are acquired on the first start.
- Costumes: a costume is worn only by its own character. Before, every character was drawn wearing it, and some sent the game back to the title (#17). Costumes saved by 0.0.4 are fixed on the first start.
- When the connection drops while an action is being saved (enhancing a weapon, a purchase), the game's retry gets the original result instead of an error. The action is never done twice.
- Gem Exchange shops: buying 5 or more of a piece of gear at once no longer fails (#22).
- Bosses of the events and Abyss floors that only GL ran have their own HP and stats back; they had a common enemy's (Flan Mania!'s Flan had 4,550 HP instead of 550,000). Their score missions can be met again (#20, #21). The game downloads the corrected enemy data on its next start.
- Chocobo Token Exchange: Pandemonium's Wild Points can be bought, like every other summon's.

</details>

<details markdown="1">
<summary>0.0.4 - 2026-12-13</summary>

### Server
- The server updates itself: the admin panel's new Server page shows this server's version, the newest release with
  its notes, and the downloads for each system. "Download" fetches the build for this machine and checks it;
  "Restart to update" swaps the changed files and starts the new server. Settings, saves, assets, patches and logs
  are never touched, and the old files are put back if the new server does not start.
- Saves written by an older build are upgraded once, on the first start of a new version, after a copy of the `db`
  folder is set aside.
- The server runs with no internet connection. Only installing assets or patches, the download links and the check
  for a newer server need one, and without it they warn instead of failing.
- Missing files are answered properly, and dropped connections are logged.
- A problem report can include the server's log, cleaned of addresses, paths and secrets.
- The Event Select notice page keeps you logged in for 30 days.

### Game
- World of Illusions Ultimate: "Gates of (summon) 2" drops the summon's Anima. Nothing dropped it before the level 20
  gate, so every summon stopped at level 13.
- Enhancement boards: a weapon gate stays open once its weapon was maxed, whether the weapon is still held or was
  sold (#5).
- Enhancement boards: the four level gates follow the character's crystal level, as on the live game (#14).
- Mog's Gym: Advanced Weakness opens on a pact with Ifrit.
- Of Smoke and Mirrors: score missions asked for scores that could not be reached.

</details>

<details markdown="1">
<summary>0.0.3 - 2026-12-12</summary>

- The first alpha / beta build. Each tester's install is opened with an invite key, and the problem report page in the
  game's notices sends a report with the server's details and recent activity.
- Builds for Linux and Mac beside Windows.
- Player saves are protected: a save opens only on the install that wrote it, and a damaged one is restored from the
  backup copy instead of being read as empty.
- A first start writes its own settings file, and the server works from its own folder wherever it is started from.
- A new build copied over an old folder rebuilds its game data on the next start.

</details>
<a href="javascript:history.back()">Go Back</a>
