# DFFOO server release notes

What changed in each build of the server, newest first. The version a server runs is on its start up banner and on
the admin panel's Server page. Report issues to:
[https://github.com/hearhellacopters/dffoo_issues/issues](https://github.com/hearhellacopters/dffoo_issues/issues).

## 0.0.6 - 2026-12-15
- Admin panel: the Server, Clients and Patches pages show notes the same way, as the Patches page does: a version or section heading over a compact list, with a server's earlier versions folded under Change history.
- Admin panel: the Players page lists every player, including one whose devices were all moved to other players (it was missing from the page). It shows with no device: Switch Device links one to it, and Delete works on it.
- The game's own Delete User Data button (Options) now works, and deletes nothing on the server: it resets the game on that device, so the next player starts clean, and the player you were on stays on the server and on your account. Use it before starting another player on a device that has already played: without it the new player saw the old one's opened map nodes (a new player's Chapter 1 came up fully open). Its questions are reworded to say so, with the next version of the default patches.
- Account page: Create New Player is now New Player How To. It shows the steps (Delete User Data in the game, start, Link to Account) instead of making a player the device could not show correctly.
- Event descriptions (the text beside an event's quest list) were rewritten in English and Japanese where they no longer held: unlock conditions the event does not have (Destined for Battle said it opened after Chapter 11), event periods and once a day limits, Link Bell costs, the Details / How to Play button most events no longer have, stickers now sold in the Dissidia Point exchange, the monthly draw tickets, and three wrong lines on where the event tokens drop (#24 of dffoo_issues). With the next version of the default patches.
- New Year's Incursion: the gold token missions were set for every player of the live game together (the last asked for 3,000 tokens, about 130 clears alone). The goals are a sixth of that now, 10 to 500, with the same rewards; a total already past a goal completes it.
- The We're Hair to Kill and Fell Angel token shops named their Providence Cores "undefined id 19 in type 14"; they read Providence Core now (#31 of dffoo_issues).
- Destinies at Odds, Forgotten City, Rancor from the Woods and Soaring Phoenix events had their enemy layout fixed.

<details markdown="1">
<summary>0.0.5 - 2026-12-14</summary>

- A build that is handed out, with no download, updates from the admin panel too: put the zip you were given in the server's `update` folder and the Server page offers "Install". The zip is checked against the release list before anything is unpacked. Updating from 0.0.4, put it in a folder named after the new version inside `update` (for example `update/0.0.5`) and choose "Download".
- The server's folder has an `update` folder from the start, with a note in it: it is where the zip of a new build goes.
- An update's zip is kept after the install, in the `update` folder, so it can be used for another copy of the server. Tick "Delete the zip file after install" on the Server page to have it removed, as on the Patches page.
- Admin panel: the Server, Clients and Patches pages share the same Refresh button (Patches had none), and their General Info is shorter.
- Artifacts: enhancing several artifacts at once for a character with free passive slots acquires as many new passives as fit (up to 7) and only asks which to replace for the rest. Before, nothing was acquired when they did not all fit, the replace screen had nothing to overwrite and could only be quit, losing them (#15 of dffoo_issues). Passives a 0.0.4 server left unacquired with slots free are acquired on the first start.
- Costumes: a bought costume is held as a costume, for its own character only. Before, every character was drawn wearing it, and a character with no such costume sent the game back to the title with "Game data has been updated" (#17 of dffoo_issues). Costumes a 0.0.4 server saved are moved on the first start.
- When the connection drops while an action is being saved (enhancing a weapon, a purchase), the game's retry now gets the original result instead of an error saying a material is not on the account. The action was saved the first time and is never done twice.
- Gem Exchange shops: buying 5 or more of a piece of gear at once (the screen lets you pick up to 99) no longer fails with an error (#22 of dffoo_issues).
- Bosses of the events and Abyss floors only GL ran have their own HP and stats back; they had a common enemy's (the Flan of Flan Mania! had 4,550 HP where it should have 550,000). Their score missions can be met again, 366 enemy levels over 111 events and floors (#20 and #21 of dffoo_issues). The game downloads the corrected enemy table on its next start.
- Chocobo Token Exchange: Pandemonium's Wild Points can be bought, as every other summon's (1,000 for 3 or for 1 token); they were missing from the shop.

</details>

<details markdown="1">
<summary>0.0.4 - 2026-12-13</summary>

### Server
- The server updates itself: the admin panel's new Server page shows this server's version, the newest release with
  its notes and the downloads for each system. "Download" fetches the build for this machine and checks its release
  signature and every file; "Restart to update" swaps the changed files and starts the new server. Settings, saves,
  assets, patches and logs are never touched, and the old files are put back if the new server does not start.
- Saves an older build wrote are upgraded once, on the first start of a new version, after the `db` folder is copied
  aside.
- The server runs with no internet connection. Only installing assets or patches, the download links and the check
  for a newer server need one, and without it they warn instead of failing.
- A file the server does not have answers a real 404, and failed connections and cut-off answers are logged.
- A problem report can carry the server's log, cleaned of addresses, paths and secrets.
- Event Select notice page stays logged in now for 30 days.

### Game
- World of Illusions Ultimate: "Gates of (summon) 2" drops the summon's Anima (5, with a 50% and a 25% chance of 5
  more each). Nothing dropped it before the level 20 gate, so every summon stopped at level 13.
- Enhancement boards: a weapon gate stays open once its weapon was maxed, whether the weapon is still held or was
  sold (#5).
- Enhancement boards: the four level gates follow the character's crystal level, as on the live game. They compared
  the character's own level, so a crystal at 75 could leave them shut (#14).
- Mog's Gym: Advanced Weakness opens on a pact with Ifrit, and the conditions after it moved down one.
- Fixed large score requirements on missions in "Of Smoke and Mirrors".

</details>

<details markdown="1">
<summary>0.0.3 - 2026-12-12</summary>

- The first alpha / beta build. Each tester's install is opened with an invite key, and the problem report page in the
  game's notices sends a report with the server's details and the last requests.
- Builds for Linux and Mac beside Windows.
- Player saves are sealed: a save opens only on the install that wrote it, and a damaged one is put back from the
  backup copy instead of being read as empty.
- A first start writes its own `.env` settings file, and the server works from its own folder wherever it is
  started from.
- A new build copied over an old folder rebuilds its game tables on the next start.

</details>
<a href="javascript:history.back()">Go Back</a>
