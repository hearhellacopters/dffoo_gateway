# DFFOO server release notes

What changed in each build of the server, newest first. The version a server runs is on its start up banner and on
the admin panel's Server page. Report issues to:
[https://github.com/hearhellacopters/dffoo_issues/issues](https://github.com/hearhellacopters/dffoo_issues/issues).

## 0.1.6 - 2026-12-31
- Queen of Charm event exchange: Dissidia Points gave 1 point per exchange. They now give 100, as in every other event exchange (#251).
- One-Horned King of Beasts event exchange: 100 Gems could be bought 600 times for 600 tokens each. It is now 6 times for 10 tokens each, as it was in the live game (#262).
- Rancor from the Woods event exchange: the Power Token and the Power Stone gave 100 for one exchange. They give 1 now, as in the other event exchanges.
- Belching Purple event exchange: 100 Gems could be bought 500 times and 100 Dissidia Points 600 times. It is 5 and 6 times now (#288).
- The Sorceress's Guard Dog and Crevasse β [Co-Op] event exchanges: 100 Gems could be bought 500 and 300 times. It is 5 and 3 times now.
- Clanging All the Way and Steel Predator event exchanges: the stock of Bloom Fragments was the same number as their price (up to 500). It is 8 and 14, and 6 and 6, as in the exchanges like them. Malodorous Night had the same slip on Dissidia Points: 8 now, not 50. So did Carol of the Osseous Chariot on Dissidia Points (3 now) and Guard Tokens (5 now).
- English ability text: Cait Sith's HP Attack after his burst is called Transform, as his burst says (#258). Several of Angeal's descriptions are corrected (#256, #260, #263, #264, #266, #293), and so are small mistakes on eight other abilities.
- English ability text: gear passives of Cait Sith (#268), Leon, Xezat, Garland and Eiko named the wrong FR or burst ability. They now use the name the ability itself has. Eiko's FR passive also gave its opening HP damage bonus as 110% where it is 120%. Only the text changed.
- Evil Gazes at Dusk, Ogres Parade the Night and Soul Caged by Dawn boost every character, but Amarant, Angeal, Rufus and Xezat were left out. They are boosted now (#267).
- New Year's Incursion: the two enemies of the first wave stood inside each other. They stand apart now (#270).
- Hell Wyrm, Kaiser Behemoth and Cerberus raids, and Finis est Initium VERY HARD: the big enemy fighting beside a single Manikin stood in the middle of your party. It stands across from the party now.
- Enemies stood inside each other in 22 more waves, most of them in the Abyss (A New Episode, Mist Memoria, A Lead to the Thick of It, Dateless Rendezvous) and Transcendence. They stand apart now. The Sweepers beside the Disaster Machine are out from under it too, which the earlier fix had not done (#128).
- Hall of Rivals: Gizamaluke died with the big boss animation that ends a fight, and then the next wave came. That animation now plays on the last wave only, there and in 49 more quests, Umbral Equinox NORMAL among them (#275, #287).
- English quest names: the RE-SHINRYU quests of The Icey Swordsman, Memories and Act 4 Ch. 7, Ch. 8 and the Final Chapter showed no difficulty. They show it now, and their missions say RE-SHINRYU too (#276).
- Six missions counted another quest than the one they name, so doing what they said gave nothing: Clear and Complete Conqueror's Duty Pt. 14 CHAOS, Clear Crumbling Sepulcher Pt. 1 CHAOS, Clear and Complete the CHAOS quest of Act 3 Ch. 4 Pt. 1 (4-16 Mechanical Impediment), and Complete Power & Magic's Deepest Chasm: Rising.
- Japanese mission texts: 241 missions named the wrong quest or event, most of them the token missions of three Token Challenges.
- English mission texts: 42 missions named the wrong quest or had a typo, such as Gentleman, Gentleman asking for Tornado, Tornado CHAOS (#290), Umbral Equinox and Deciduous Encounter: Engage.
- Memorial Battle rewards: ten missions said "with in" instead of "within" (#277).
- 3 Headed Storm and execute.neutralize_opposition: a locked quest opened an empty box. It now says which quest opens it (#279). LUFENIA and above ask you to complete the quest before them, as in the live game.
- 33 older events, such as Queen of Charm, Garden of Despair and Finis est Initium: a locked quest that opened an empty box now says which quest opens it.
- Cloudy with a Chance of Feathers: CHAOS opens once COSMOS is completed, as its text says. It also needed the co-op quest before.
- Single Challenge Act 4 Ch. 8 Pt. 2 and Memorial Battle Stage 5: CHAOS and LUFENIA were open from the start. They open one after another, as in the other Single Challenges.
- Tidus's Slash Extension passive: the text now says that Slash Combo ends with a second HP attack (#295). The attack itself has not changed.
- Xezat's Blizzard Vortex Power passive: its last line, the BRV damage boost for Blizzard Vortex, was missing from the text (#296).
- Xezat's enhancement board: the "Swordsman Xezat Boost Up" space showed boxes in place of its name (#294).
- Ally Costume exchange: the second costume of Gladiolus showed his name as Gladio (#271).
- Paladin Cecil's voice: most of his attacks played the wrong line, a sound effect or nothing, and his BRV attack could play his death cry. Each now has its own line, and the attack sounds that were off are right too (#281).
- Abyss list: scrolling down and back up could leave a Rewards button that did nothing on another entry (#272). Every Abyss now shows a Suggested Total Power, as Normalis and Perfectum did, and its rewards are opened from inside the Abyss.
- Server on an Apple Silicon Mac: "Restart to update" only started the old version again, because the Mac stopped the new program before it could run. It works from this version on. To get here from 0.1.3, 0.1.4 or 0.1.5, see "On an Apple Silicon Mac" in section 9 of the guide.
- If the server is closed before a patch or the game files have finished installing (a phone running the server can do that by itself), it finishes the job on its next start. Before, the game stopped at the same file every time with "Game data has been updated".
- If an update cannot start, the Server page and the server's window now say so.
- The game downloads its ability tables again after this update. It can stand still for several seconds while it does: wait and don't tap the screen.

<details markdown="1">
<summary>0.1.5 - 2026-12-29</summary>

- Enhancement Points: with your points at the maximum, quests kept counting toward an event's point limit although you received nothing. Quests now give only what you can still hold, and only that counts toward the limit, so you can spend some and come back for the rest (#223).
- Skipping a quest several times showed the Enhancement Points of one run on the result screen. It now shows all of them. The points you received were always right.
- Drawing with only a few free gear slots no longer sends you back to the title screen. As long as one slot is free the whole draw goes into your inventory, even past 900. At the limit, the game asks you to make room before the next draw (#224).
- Panel Missions: "Clear Radiant Artifacts: 1st Tier" has its help page again.
- Four quest names had the wrong part number: Pursuit of Black Crystals 5, 3-27 and 3-28 (Hard Mode) in Japanese, and 7-24 Open Highlands Pt. 2 in English.
- Locked event quests say what opens them again: the later quests of six Token Challenge co-op events showed an empty box (#228). One of them also named the wrong quest in English.
- Japanese version: event quests that open one after another are locked until the one before is cleared, and a tap says which one. The lock was missing before.
- Abyss Rewards list: after claiming most of a field's missions, the last one showed twice, the second with an empty reward box. Claimed missions now stay on the list as received (#229).
- Deleting a player on the admin panel left its opened quests on the device, so the next player there started with an open map (#244). On GL the game now asks to be reset the next time it starts: answer Yes and the new player starts clean. The JP game cannot ask, so the panel says to use Delete User Data (ユーザーデータ削除) in the game first.
- World of Illusions Ultimate: Shiva: the two Blue Dragons in Gates of Shiva Pt. 2 had 500,000 HP each. They now have about 48,000, as on the GL live server (#233).
- English ability text: about 150 corrections. Rufus's and Amarant's texts name the right abilities and hits (#230, #231, #232, #234), 21 passives show their value instead of "e11d%", and four FR passives no longer name another ability.
- Chasm events and others like them: boosted characters showed as Restricted after a quest was cleared to PERFECT, once you left the event and came back. They can be used again in every quest there, as the game says (#239, #240). What you already cleared is put right when you open the event.
- In the same events, clearing a quest to PERFECT with a Restricted character now resets the quest that held it, as the game tells you. Before, both read PERFECT the next time you opened the event.
- Skip-Quest Tickets: when a skip dropped a ticket, the game counted it twice until the next login. Your real number of tickets was always right (#242).
- Character voice lines bought in the Dissidia Point Exchange now unlock in the character guide. They were paid for but stayed locked. Lines you already bought unlock when the server starts (#243).
- Exchange shops: weapons and armor bought with a full inventory go to your Gift Box, but the game did not say so, and it looked like you got nothing. The purchase window now tells you (#248).
- Gift Box: claiming an artifact while your artifacts are full now leaves it in the box until you have room. Before, it was shown as claimed and came back as a new gift.
- Story chapters, Lost Chapters and events: a gate that asks for a quest from a quest list now opens as soon as that quest is cleared. Before, it stayed shut until the whole list was done, so Act 4 Ch. 1 Pt. 1 was stuck after 1-20 LUFENIA unless you beat SHINRYU too (#246). Open the map again and a gate you already earned opens.

</details>

<details markdown="1">
<summary>0.1.4 - 2026-12-27</summary>

- Soaring Phoenix: the Intermediate and Expert quests had each other's token drops. Expert now gives more gold and silver tokens than Intermediate (#188).
- Artifact Tokens in co-op raids: Charging Power: 128% (Expert, EX and COSMOS) and Devourer of Light EX now give the same amounts as similar raids. COSMOS of Charging Power gave no silver tokens at all.
- Seven more events gave too many Artifact Tokens. A bonus drop came every run instead of half the time (Despair Gathering from Afar, Ruler of Antiquity, Meet Me in Pandaemonium COSMOS, New Year's Incursion, Gigas Mania! and one Power & Magic's Deepest Chasm), or the amount was too high (Tornado, Tornado and Meet Me in Pandaemonium CHAOS).
- Queen of Charm: Catalyst: its last quest, Magic's Deepest Chasm, gave only 1 of each token. It now gives a proper amount of gold and silver tokens, and Higher Artifact Orbs.
- Centaurion's Reign – Tyrant Raid: Tyrant and its blade stood in the wrong places in every quest. They now stand as the Liquid Warrior and its sword do. One of the Mission Quests with Tyrant is fixed too.
- Enemies stood inside each other in Power & Magic's Chasm Theta: Rising: the two Heretic Sandworms (#198) and the two Heretic Skull Dragons (#200). They now stand apart. The same is fixed in Soaring Flames, Supplication for Catastrophe HARD, Recurring World HARD and Mission Quests 1.
- Heartless Gaze: Catalyst and Rising: the two Heretic Defender Z stood too close together. They now stand as they do in Heartless Gaze: Pitch (#212, #214).
- Heartless Gaze: Pitch: the two Heretic Abaddon in Power's Chasm stood inside each other (#216). They now stand apart. The same is fixed for large enemies in Cloudy with a Chance of Squall, Recurring World HARD, execute.neutralize_opposition HARD and Crimson Arms: Pitch.
- Return of the Queen: an enemy stood on top of your party, in every quest. All three now stand in front of it.
- The Abandoned Laboratory HARD: its enemies were split into the wrong waves, so a Count Steam fought beside the two Ancient Rulers. The waves now match Normal and Very Hard (#204).
- On GL, the four "Rivalry Between Light and Dark" raids said "no longer available" while locked. They now say which Act 3 Finale quest unlocks them (#189).
- On JP, the Act 4 Final Chapter could go missing from the Talk Theater with some events switched on. Fixed.
- Armor exchanges: an armor that needs the tier before it could be bought after buying one copy of that tier. It now opens only once that armor is maxed and its passive learned, as the requirement says, and stays open if you sell it afterwards (#192, #211).
- Galuf's Crystal Helm+ showed its passive and sphere slot as locked after being maxed, if his Diamond Mail was maxed before it. Both now unlock. If your helm is already maxed, it is put right when the server starts (#197).
- One weapon or armour a player owned could not be enhanced from a character's Weapon Passives or Armor Passives page: the game said they did not have it (#208).
- When a player's save file was read only, or open in another program such as an antivirus or a backup, the game carried on but that part of the save was lost at the next login. G Tokens could be spent and the Dissidia Points they paid for disappear. The server now saves it anyway. If it really cannot, the game says so and nothing is taken (#213).
- After "Delete User Data", a new player was shown the last player's crystals, crystal sparkles and enhancement points. With those, a character's crystal strength seemed to go up for free, but it was never saved. A new player now starts with the right numbers (#219, #195).
- Account page: switching to another player on a device that was already played on, without resetting it first, made that player's map look fully open. The page now stops and shows the reset steps before it switches (#205).
- Account page: after "Link to Account", the page still said the player was not on your account. It now shows it on the list.
- When crystal strength, a Force level or a summon board space cannot be paid for, the game now says why. Before, it showed the upgrade as done, and it was gone after a restart.
- Hard mode of the Lost Chapters, Intersecting Wills and Act 3 chapters with a LUFENIA list could stay just short of 100% with everything done, so they never read Complete and "Complete the Lost Chapter in Hard Mode" could not be met. Fixed. For one you already finished, open its map once (#194, #202).
- The "Complete" mission of 19 other Lost Chapters and Intersecting Wills could never be met. Fixed the same way.
- Guy's Lost Chapter: the Pt. 14 LUFENIA and LUFENIA+ missions in Hard Mode looked at the wrong battle, so most of them could not be met. The Act 3 Interlude mission "Complete 12-16 SHINRYU" was met by LUFENIA instead. Both fixed.
- The "Clear" mission of a chapter or event counted its cutscenes and chests too, so Ch. 3 read 32/33 on Normal and 21/33 on Hard with the same battles done. It now counts battles, as its goal does. One that reads too high is put right the next time you clear a quest there (#210).
- Token Exchange (Forgotten City): each High Shard purchase now gives 10 shards instead of 1.
- Removing a device's assets and installing them again also threw away the installed patch's files, so the game showed wrong weapons and blank names. The patch's files now stay. If yours are already gone, the server's log says so at start: uninstall the patch on the Patches page and install it again.
- Report a Problem on iPhone and iPad: the screenshot button did nothing inside the game. A button there now opens the report in your browser, where screenshots work, and what you already typed comes along. On Android what you typed comes along too (#199).

</details>

<details markdown="1">
<summary>0.1.3 - 2026-12-25</summary>

- Problem reports now include the details of your last requests: what the game asked and what the server answered. This is what most often settles a report. It shows the picked player's game data, with the session key and network addresses taken out. You can leave it out with "Request details" on the report page.
- Beta invite key: on a slow internet connection the key was refused with "fetch failed", and the lists and downloads could fail the same way. The server now waits longer for a connection, and says why when it cannot make one.
- An antivirus that scans secure connections no longer blocks the invite key, the lists and the downloads.
- When parental controls or a network filter block the invite key or a download, the message now says so and names what blocked it.
- Google Drive downloads: when Drive's download limit is reached, the server says so and goes straight to Mega. Before, it said "Unable to obtain token" and tried 5 times for every file.
- When Google Drive sends a page instead of a file, the log now shows what the page says and what the server looked for in it.
- A Google Drive download no longer hangs forever when the connection drops. It is tried again.
- The terminal no longer warns "Closing file descriptor on garbage collection" when a browser leaves a page before it loads.
- Quests now keep your best score and fewest turns. Before, they showed the numbers of your last run. A quest you already played shows its best score again after your next run of it (#173).
- An event's Rewards page now counts what you bought in its Token Exchange. It always showed 0. Items with no purchase limit are not part of the count (#176).
- The quest list in Ultima Missions only takes you into a quest you have reached. It let you into World of Illusions: Spiritus and other quests before they were unlocked (#179)
- Power & Magic's Chasm 4: Power's Chasm and Magic's Chasm showed each other's banner (#182)
- The daily mission "Clear a quest" and the mission "Clear a quest in Hard Mode" now need a battle. Watching a cutscene or opening a chest cleared them (#172)
- The "!" on the menu no longer lights up for panel missions you cannot see yet, such as during the tutorial. They still count, and you can collect them when their panel opens (#169).
- The "!" on Ultima Missions could stay on for good after a device was moved from a newer player to an older one. A player who has not opened Ultima Missions yet no longer leaves that mark behind. If you have it, collect any mission reward once to clear it (#178).
- Story chapters: a chapter finished on Hard could stay Cleared instead of Completed, because its quest lists were left open on Normal. They now close on both. For a chapter finished before this update, open its map once (#170).
- 11-40 All Will Become Nothing now reads Completed on Normal when you clear it on Hard, or clear its LUFENIA quest with every mission met. If yours still reads Cleared, do one of those once more (#170).
- The last battle of 11-40 (GL): the lines Warrior of Light and Onion Knight say in their joint attack are back. They showed as 0 (#170).
- Irvine's BURST+ description was still in Japanese and showed as boxes (GL). It is in English now, with every other character ability that had Japanese text left: moves of Ace, Alisaie, Beatrix, Fang, Noel, Squall, Xezat and Zell among them, moves that take another one's place in battle, and the names of some enemy moves and battle messages (#180).
- Some follow-up attacks showed a developer's note as their name (GL). They show the move's name now.
- Magic's Chasm, Power's Chasm and every event that ends on a boss opened by PERFECT quests: the event could miss its Complete tag with everything done, unless the boss was beaten with all its missions in one run. Beating the boss is enough now. The quests before it still need PERFECT. For an event you already finished, open it once and go back to the list (#177).
- Resetting a PERFECT no longer lowers an event's progress or takes its Complete tag off, as in the live game. For quests you already reset, open the event once.
- Dimensions' End: Entropy opened after a single PERFECT tier of Order. It now asks for all of Order's quests to be PERFECT at the same time, as its text says. If it is already open for you, it stays open.
- The guide now has a section on playing away from home with Tailscale.
- Report a Problem page on iPhone and iPad: the lists (player, where in the game, kind of problem, field, server log) did not open in the game. The page now shows its own list when one is tapped.
- Single Challenge events: when a clear or a skip reached a point goal, the Obtained Rewards window came up empty, though the rewards were given. It lists them now, and a claimed point mission stays on the event's mission list, as in the live game (#171).
- Raid Missions: the Individual and Everyone tabs were swapped. Damage missions are now under Individual, and "Help everyone defeat" missions under Everyone. What you did and collected stays as it was (#175).
- Five raids had no damage missions: The Emperor, Safer Sephiroth, Tattered Ghost, Guard Scorpion and Charge Bison. Each has 25 now. They count from your next run (#175).
- Hard Lost Chapters: the Behemoth had 900,000 HP in A Lion's Heart Pt. 8, The Power of Acceptance Pt. 10 and Legendary Guardian Pt. 3. It has 110,000 now, in line with the quests around them.
- The damage missions of the CPU, Marilith Tempest and Optimus raids named the wrong boss. In Japanese, so did those of the CPU, Sanctuary Keeper and Kaiser Behemoth raids.
- G Token Exchange: 10 Burst Power Tokens cost 100 G Tokens now, down from 400. A BT weapon takes 50 of them, so 500 G Tokens.
- Three score missions asked for the wrong score: Reminiscence: Escalate EX (now 130,000), Reminiscence: Advent EX (now 185,000) and Power & Magic's Chasm Theta: Rising (now 175,000), as their texts say. If your best score is already high enough, clear or skip any quest of the event once (#187).
- "Complete Act 2, Ch. 7 in Hard Mode" cleared when you completed the chapter on Normal. It needs Hard now. If you already have it, you keep it.
- 3 Headed Storm: a gold token mission said 11000 tokens, but needs 660.

</details>

<details markdown="1">
<summary>0.1.2 - 2026-12-24</summary>

- The Base Guardians: Music in the Intermediate quest had its tracks reversed. 
- Hard mode: stairs you have used no longer keep glowing as new, and the Floors list now works on hard maps. Stairs you already used on hard need to be walked once more (#163).
- Act 3 Finale: Part 2 can now be Completed when you play it on hard. Its four Crucible battles count once cleared, with or without PERFECT. If yours is stuck, use any stairs or clear any quest in the chapter to refresh it (#163).
- Trick or Treat 2: its Token Exchange refused every purchase with "Shop not Found". You can buy from it now (#164).
- Invaders from Distant Seas, Intermediate and COSMOS: Battle on the Big Bridge now plays only when Gilgamesh appears in wave 2. With the Killer Bees, wave 1's music carries on (#168).
- Token exchanges of 30 events: the High Blue Crystal took your tokens and gave nothing. It now gives 3, like the other colors.
- Encountering the Dark Dragon: the crystal shards, crystals and clusters in its Token Exchange were free. They now cost 20 silver or 4 gold tokens, like in similar events.
- Token exchanges: a few crystals cost far more, or less, than the other colors in the same shop. They now match (Clanging All the Way, Intercession of the Wicked, Deciduous Encounter and three more). Challenge from Old Foes now sells the Red Crystal x 10 for gold tokens instead of Red Shards.
- Power & Magic's Chasm [Co-op] on JP: its three Token Exchanges were missing, so its tokens could not be spent. They are open now.
- G Token Exchange on JP: it was named "Sphere Refinery" (スフィア精錬). It now reads ガチャメダル交換.
- Ally Costume Token Exchange: it now uses the live game's setting for sorting costumes.

</details>

<details markdown="1">
<summary>0.1.1 - 2026-12-23</summary>

- Draws: a pull that needs more free gear slots than you have is now refused with a message, and nothing is spent. Before, the weapons that did not fit went to the present box but still showed in your bag until a restart, and enhancing one sent the game back to the title (#137).
- Casting an Ultima weapon with a full bag now puts it in your bag, since Ultima weapons take no gear slot. It went to the present box before. One already waiting there can be received with a full bag.
- Rewards that go to the present box because you are full were counted twice in the window: a Spiritus Mission paying 3 Draw Tickets showed 6. Only 3 were ever paid, and the window now says 3. The same is fixed for daily and panel missions, summon boards and selling gear (#135, #136).
- Gem Shop: after buying Multi-Draw Tickets, the number held showed only what you just bought (10 or 1) until you used one or restarted. It now shows your real total. No tickets were lost (#138).
- Abyss: the Hard Mode rewards of A New Episode, and the rewards of the Perfectum Sub floors, stayed at 0 however often their quests were cleared. They now count. For quests cleared before this update, open that floor's map once and the rewards can be received (#151).
- Act 3 Ch. 5, 6, 10, the Finale and the Interlude, and 33 Lost Chapters and Intersecting Wills: a finished chapter stopped short of 100% on Normal, so it read Cleared and never Complete. Clearing its LUFENIA and SHINRYU quests on Hard now completes both. For a chapter finished before this update, open its map once (#153).
- Story chapters from Act 2 on: some gates stayed shut for a player on Hard until the chapter was also opened on Normal, such as Act 3 Finale's gate asking for 11-15 Approaching Storm. Clearing what a gate asks for on either difficulty now opens it (#152).
- Glittering City of Gold: the gate to the LUFENIA quests asked for one of the quests behind it, so it could never open. It now opens on PERFECT of the CHAOS (Red, Black, White) quest. If you already have that, open the map again (#150).
- Illusory Lighthouse and Glittering City of Gold: the bosses fought in pairs no longer stand inside each other or on top of the party (#141, #142, #143, #144, #145, #146, #149).
- Glittering City of Gold: Black Gates and White Gates had one of their two bosses a battle early. Both bosses are now fought together in the last battle (#147, #148).
- The same mistake is fixed in four quests of Crimson Arms: Pitch, Transcendence Tier 13's Reckoning and New Year Mission Quest II: their enemies now come in the right battles.
- Rubicante: the passive from the 2nd limit break of his EX weapon was blank and did nothing. It is now Inferno Buff Longer: Inferno gives Face me at full strength! and Rubicante, Autarch of Flame for 3 turns, and for 6 turns with the passive. With the weapon at 2 limit breaks or more, nothing changes in battle.
- Light of Hope: nothing gave this token, so the Light of Hope Exchange could not be used. A new mission, clearing 11-40 All Will Become Nothing in Act 3 Finale, Pt. 2 on Normal, now gives one. If you already cleared it, clear any quest in the Act 3 Finale once and the mission can be received (#155).
- Act 3 Finale, Pt. 2: the two missions for 11-40 All Will Become Nothing SHINRYU were met by the CHAOS quest. They now ask for the SHINRYU quest. Rewards already received are kept.
- Admin panel, Patches page: leaving the page during an install and coming back put the loading bar in a wide box above the list, without saying which patch it was. The bar now stays in its patch's own box, also after a reload and in a second tab.

</details>

<details markdown="1">
<summary>0.1.0 - 2026-12-21</summary>

- The beta begins. Every account gets a Beta Starter Package in its present box, once, the next time it reaches the home screen: 1,000,000 gems and gil, enhancement points, 500 Skip-Quest Tickets, Guard, Power, High Guard and Bloom Tokens, Power Stones, EX orbs, the Ultima weapon materials and Bloom Fragments. Accounts from the alpha get it too. An amount you could not hold all of is cut to what fits.
- The alpha's Add Items page and the alpha test board are gone, with their settings on the admin panel.
- A beta server always keeps a full log (the debug level), whatever its log setting says, so problem reports carry everything needed. Its folder of request traces is kept to the newest 1 GB.
- Harvest Madness Pt. 1: Lich and the Kraken no longer stand on top of the party in any of its quests (#114).
- Story chapters from Act 2 on (Act 2 Finale to the Final Chapter): a finished chapter stopped short of 100% complete on Normal and Hard, so its map never showed Complete. The quest lists on these maps now count once their battles are done. For a chapter finished before this update, open its map once (#115).
- Reminiscence: Conflict EX: the music of the last two battles was the wrong way round.
- Invaders from Distant Seas: with co-op off, the three [Co-op] quests had Begin greyed out. They now run solo as six-warrior quests, and the CHAOS mission "with a party of 3 boosted allies and without using friend support" can now be met in a six-warrior party with three of its allies boosted (#116).
- Event token exchanges: the Skip-Quest Tickets they sold are Reset Stones now, at the same prices. Skip-Quest Tickets are sold in the Dissidia Points exchange instead, right after the Ally Costume Token, for 500 Dissidia Points.
- Hallowed Depths [Co-op]: the two Deathgaze no longer stand inside each other (#118).
- Crevasse: Grace Descending (NORMAL and HARD): the two Guardians of Pt. 5 no longer stand on the same spot, and HARD Pt. 6 has both Sanctuary Keepers in its last battle, as NORMAL does (#120).
- Mission Quests: Spring Campaign and Crystal Room Support Campaign 2: their quests could only be cleared to COMPLETE, so the "cleared to PERFECT" missions could never be met. Clearing a quest with every mission met now gives PERFECT. A quest cleared before this update needs one more clear like that (#121).
- World of Illusions Spiritus: from the 11th Spiritus Mission claimed in a field, each now pays 3 Draw Tickets, as the line under the mission list says. They kept paying Affinity Spirits and a Spiritus Key, and the ten keys before them already open every chest (#123).
- Gear: fully enhancing an FR weapon (3 limit breaks and max level) now gives 2 Force Stones, as it did on live. Weapons maxed before this update do not get them (#122).
- G Token Exchange (Special Title Draw): now sells 20 High Guard Tokens for 200 G tokens.
- The admin panel now walks a new install through its setup: a Getting started list on Home ticks off each step (reading the guide, game files, Default patch, the game connecting, your account), and a new Guide page shows the user guide that comes with the build, with no internet needed.
- The guide now explains making an account and choosing limited-time events, and names the game's menus in English and Japanese. The Event Select page's login says where in the game an account is made.
- CREVASSE: its event description no longer promises a status badge, Ultima Nuggets and enhancement points, or a Hard mode, none of which it has. It now names Draw Tickets, Providence Cores and High Power Stones. Shows once the Default patches are updated.
- Dare to Defy: the two Cray Claws no longer stand on the same spot (#127), and the Lunatic Sweepers no longer hide under the Disaster Machine (#128). The same fix for the Cray Claw Raid's crab pairs and the Disaster Machine battle in Dimensions' End: Transcendence.
- World of Illusions Spiritus: six of the "Form a party with ... allies" missions (Spiritus: Shiva, Ifrit and Leviathan) checked the party against another colour, weapon or series than the one shown, so a party that fit them earned no points. They now count the goal the game shows (#130).
- World of Illusions Spiritus: Shiva's CHAOS and LUFENIA quests paid each other's points, and Diabolos' CHAOS paid less than the other fields. Both now pay what the rest do.
- Armour exchanges: a 70 CP armour or final tier piece can be bought once its base piece was maxed, even after selling it (#131).
- Completing a LUFENIA+ quest now also completes its LUFENIA quest and pays what that quest still owed, as the game says. The same goes for the other quests the game links this way, such as Dare to Defy's (#129).
- Some battles played no music, or kept the last battle's: Dimensions' End: Entropy Tier 20 and 36 other battle waves skipped the boss's run up to the party, which starts the music. The bosses run up again (#132).
- "The time on the device currently being used has been changed" no longer comes up when the device was asleep or the connection was slow for a moment (seen on iPad).

</details>

<details markdown="1">
<summary>0.0.8 - 2026-12-19</summary>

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

</details>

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
