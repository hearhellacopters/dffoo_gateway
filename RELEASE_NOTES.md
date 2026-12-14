# DFFOO server release notes

What changed in each build of the server, newest first. The version a server runs is on its start up banner and on
the admin panel's Server page. Report issues to:
[https://github.com/hearhellacopters/dffoo_issues/issues](https://github.com/hearhellacopters/dffoo_issues/issues).

## 0.0.4 - 2026-12-13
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
