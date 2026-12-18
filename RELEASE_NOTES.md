# DFFOO server release notes

What changed in each build of the server, newest first. The version a server runs is on its start up banner and on
the admin panel's Server page. Report issues to:
[https://github.com/hearhellacopters/dffoo_issues/issues](https://github.com/hearhellacopters/dffoo_issues/issues).

## 0.0.6 - 2026-12-15
- Admin panel: the Server, Clients and Patches pages show notes in the same layout, with a server's earlier versions folded under Change history.
- Admin panel: the Players page lists every player, including one whose devices were all moved to other players. It shows with no device: Switch Device links one to it, and Delete works on it.
- The game's Delete User Data button (Options) now works and deletes nothing on the server: it resets the game on that device, and the player stays on the server and on your account. Use it before starting another player on a device that has already played; without it, the new player saw the old player's opened map nodes.
- Account page: Create New Player is now New Player How To, which shows the steps (Delete User Data in the game, start, Link to Account).
- Event descriptions (the text beside an event's quest list) were rewritten in English and Japanese where they were wrong: unlock conditions the event does not have, event periods and daily limits, Link Bell costs, a Details button most events no longer have, stickers now sold in the Dissidia Point exchange, monthly draw tickets, and where event tokens drop (#24). With the next default patches.
- New Year's Incursion: the gold token missions asked for totals meant for every player of the live game together. They now ask for 10 to 500, with the same rewards.
- The We're Hair to Kill and Fell Angel token shops show Providence Cores by name; the name was broken (#31).
- Destinies at Odds, Forgotten City, Rancor from the Woods and Soaring Phoenix: enemy layouts fixed.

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
