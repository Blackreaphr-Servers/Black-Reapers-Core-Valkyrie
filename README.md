# Black-Reapers Core | Valkyrie

Unofficial local server for **Honkai Impact 3rd · Global 9.1 Americas · Windows x64**

**[r067 Campaign is available](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/tag/r067-campaign)** for Progression and Regular. Part 2 story series pay their configured rewards once. The chapter menu suggests the next unfinished section. Chapter V now returns control after Vita’s recap.

Both offline ZIPs passed three automated runs covering 14 Part 2 sections, 13 transitions and 193 payouts. Three in-game checks on Progression reached **Talk to companions**. The chapter coverage table below describes earlier tests. Individual battles and alternate routes still need gameplay checks.

**[r067 Expeditions is available](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/tag/r067-expeditions)** for both editions. Quick Dispatch now lets a different team run the same act while attempts remain. The Ongoing row shows your active team. Use the Ready row for another attempt or switch acts with the arrows.

**Empty Materials tab in Progression?** Go to **Attack > Start > Material Expedition > Expedition** and earn three stars on a Materials stage. BEFALL Weapons Act 1 unlocks Alloy Weapon Option in Dorm > Expeditions > Materials. That clear spends the daily attempt, which resets at 09:00 UTC. White Comet unlocks Fragments only.

Both editions include the Pulse sign-in rewards, BP Shops and Captain milestone fixes. See [the 3-1 workaround](#battle-pass-and-story-replay) if a movie prompt stays on screen. Choose the edition that matches your save.

## Pick one server

| Edition | Choose it for | Standard save |
| --- | --- | --- |
| **[Download Progression](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/latest/download/Valkyrie-Progression-r067-Windows-x64.zip)** | Start at Captain Lv.1 and play the story with 3× supported story rewards | `data/progression-mongodb` |
| **[Download Regular](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/latest/download/Valkyrie-Regular-r067-Windows-x64.zip)** | Continue a Regular save with its existing stage progression | `data/mongodb` |

Each ZIP includes the matching server, Activities, offline tools and optional local profile. **One ZIP is enough.** Skip older base files, updates, repair kits, add-ons and GitHub's automatic source downloads. You still need a compatible private client with game assets on the same PC. Use local test credentials only.

[Latest release and checksums](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/latest) · [Client setup](#client-setup) · [Troubleshooting](#connection-help) · [Chapter coverage](chapter-coverage.csv)

## Start or upgrade

1. Finish any active run, close the game and stop the server. Back up the whole stopped folder. Extract the complete ZIP into a **new, short local path**. Keep the old folder for rollback.
2. **New save** players can skip to step 3. To keep an r067 save, stay on the same edition and login type. Before first launch, copy only the stopped standard folder in the table above, or the **entire** `local-profile/data` folder including `profile.id` for a local profile. Use the same empty relative path. Cancel if asked to replace files.
3. Run one launcher below, wait for the server to be ready and open the private client. If you see a new Captain unexpectedly, close both and check your edition, login type, username and save path before playing.
4. Close the game first. In the server window press Enter for standard mode or Q then Enter for a local profile. Keep stopped backups private. To roll back, return to the untouched old folder.

| Login type | Normal | Cached resources |
| --- | --- | --- |
| Standard | `Start server.cmd` | `Start offline.cmd` |
| Separate local profile | `Start local profile.cmd` | `Start local profile offline.cmd` |

### Offline play

Run **Prepare offline.cmd** in the new folder once. Use **L** to import your local 9.1 cache or **D** for a one-time online download. Allow 1 GB. Use **V** to verify **942/942**. If Supply artwork stays on Loading, use **D** once while online to retrieve the eight additional image files, then verify again. See `OFFLINE.txt`. Switching to the corresponding offline launcher keeps your save. Missing resources can block stages. Guides and videos still need internet.

### Optional local profile

A local profile starts separately from standard login. If prompted, use dummy text in both fields. Confirm only your own request in the server console within 18 seconds. See `LOCAL PROFILE.txt` for the approval steps. This mode does not recover an existing standard account. The full client sign-in flow on a new PC is unverified.

## Optional Valkyrie purchases

**Still in testing.** This optional feature passed a live unlock and three restarts on the Test profile. It’s ready to try if you’re comfortable with occasional recognition issues. Normal launchers keep it off.

Run **Valkyrie Get - Experimental.cmd**, select your usual login and resource mode, then open the private game. In **Valkyries**, choose an eligible locked battlesuit and press **Get**. When the source panel is empty, check the name and Crystal cost before confirming. **Back** or **Esc** cancels. Gear is preview only. Existing sources and active featured banners are protected.

The helper uses English Windows text recognition on the connected game window. Tested in English at 16:9. Other layouts may show no offer. Screenshots are processed in memory.

B, A and S ranks cost 500, 1,500 and 2,800 local Crystals respectively. The helper recognizes 27 labels. The number of offers depends on your save and current banners.

## Foundry and Weekly Quiz

**Equip > Foundry** now supports 161 weapon and 427 stigmata recipes, including 115 restored classic recipes. There are 552 distinct outputs. Level, material, prerequisite and crafting limits still apply. Some gear has no native recipe.

**Weekly Quiz** has one rewarded round of ten questions. Eligible Quiz and Memorial Arena payouts give 2.5× Ancient Willpower. Eligible Memorial Arena and Superstring Abyss payouts give 2.5× Ancient Legacy.

## Equipment upgrades and Dorm expeditions

Open **Equip** and select a weapon or stigma. Use **Enhance Now** with EXP materials to reach its current level cap. Choose **Upgrade Now** with the listed materials and Coins to unlock the next tier. The same item keeps its level, lock, affixes and equipment slot. **Quick Upgrade** combines enhancement and evolution for the selected tier. Check the material and Coin totals before confirming.

**Dorm > Expeditions** shows Possible Drops for all 125 listed stages. In Progression, clear a stage with three stars first. Choose **Start > Quick Dispatch > Confirm** to assign an eligible team. Confirming spends Stamina and one attempt shared with manual play. You can close the game during the timer. Return to Expeditions to collect the rewards once the timer ends.

White Comet Act 1 takes 40 minutes and 12 Stamina. Its possible rewards include Fluid Alloy, Basic Enhancement Cubes and a White Comet fragment. Jobs started on Dispatch keep their original rewards. New jobs save their rolls when you send the team.

**How drops work here**. The Expedition lists use Global 9.1 data and in-game comparisons. A first clear of a fragment stage guarantees its fragment. Repeat runs have a one-in-three base fragment roll. A battlesuit fragment is guaranteed by the second or third run, depending on that act's attempt limit. Misses carry over to the next day for the same act. ELF fragments have no such guarantee on repeats. These are local estimates. Exact live-server probabilities, some secondary items and quantities remain unconfirmed.

## Material farming

Go to **Attack > Start > Material Expedition**. In Progression, earn three stars on a stage to use Quick LITE. It spends the listed Stamina and an entry for each clear. Eligible stages refresh at 09:00 UTC daily.

| Activity | Captain level | What to expect |
| --- | --- | --- |
| Weekday Materials | 15 | One daily entry for upgrade materials and Coins. Higher stages unlock at 30, 45 and 60. |
| Training | 15 | Equipment EXP on Mon, Wed, Fri and Sat. Battlesuit EXP on Tue, Thu and Sun. Higher stages unlock at 40 and 70. |
| Time Works | 40 | Asterite. 20 entries per week, up to three Quick LITE clears each day. Resets Monday at 09:00 UTC. |
| Drift World | 50 | Simple through Lv.79 and Hard from Lv.80. One entry per day with one Advanced Skill Material in this version. |

Other series allow one Quick LITE clear per day. A supported Planeroid refill adds an entry after you use the last one. It does not restore Quick LITE. A separate Booster clear consumes a Booster, an entry and Stamina.

## Battle Pass and story replay

Open **Missions > Rewards > Upgrade** from Captain Lv. 20 during the active local season. Knight costs 600 B-Chips. Paladin costs 1,280 directly or 680 after Knight, includes Knight and adds 30 BP levels up to the cap. Level one and catch-up rewards for previously claimed levels come with the upgrade. Use Quick Claim for newly reached levels. The server rejects duplicate purchases and downgrades.

**Missions > BP Shops > Reserve Works** now opens during the season at Captain Lv.20, including on the free track. The empty page and broken countdown are gone. The rank-up stamp costs 3 Crystallum, each of 10 weapons costs 10, and each of 21 stigmata costs 8. Existing purchase limits still apply. The server uses the previous shop route outside the season.

**Captain level achievements** appear at 100% once you reach the level and claim the previous tier. This removes the negative previews. The visible total can grow as you collect rewards.

Seven **Stamina achievements** count the listed cost of new story and supported farming wins, even on free runs. Quick LITE and Dorm expedition dispatches count the amount charged. From zero, one successful 3-1 run adds 8 points. Open Captain → Achievements → Captain to see Nothing Great at 8% and Going Deeper at 4%. Claim rewards in order. Recorded totals and claimed tiers carry forward. Unrecorded runs cannot be reconstructed.

**Story replay** remembers completed dialogue guides per profile. Clearing 3-1 enables Skip on Himeko’s and Theresa’s opening calls on the first replay after login. Opening chapters in Regular does not mark their dialogue as watched.

**3-1, Gem of Desire** still has a keyboard issue. Click **Skip** and **Confirm** with the mouse on the opening movie or let it finish. You can then use U and I on the first two calls during replay. If an extra question appears over gameplay, choose **Cancel**. Later conversations may still lack Skip.

## Sign-in rewards, solo Armada and Supply Archive

**Both editions** now grant the same allowances. Regular previously missed the sign-in Crystals.

| Period | Crystals | B-Chips |
| --- | ---: | ---: |
| Daily | 280 | 50 |
| Weekly | 1,400 | 330 |
| Monthly | 2,800 | 600 |

All Crystals go straight to your wallet, along with the daily and monthly B-Chips. Claim **Mailbox > Weekly supplies** for the 330 B-Chips and 400 Ranger Creds. Check both balances in LTO. Resets occur at 09:00 UTC each day, on Monday and on the first of the month. Missed periods do not stack. Previous claims carry over.

If all three periods are due, an empty wallet gets **4,480 Crystals and 650 B-Chips** on login, then **980 B-Chips** after Mail. Knight leaves 380. Six more daily credits cover the 680-chip upgrade to Paladin. Paid Top Up stays disabled.

**Hyperion** is a free, solo Armada from Captain Lv.17. Open Armada > Contributions for the starting 20,000 Coins. Supported Expedition and Weekday Materials wins in both editions and supported story wins in Progression earn 500 contribution each, up to 5,000 per week. Claim 25, 30 and 35 Ranger Creds at 1,200, 2,500 and 3,700 points, then 25 Crystals at 5,000. The week resets Monday 09:00 UTC. The roster and Armada Shop are available. Online members, commissions, donations, construction and management are unavailable.

**Supply Archive** is optional. Open Mailbox > Supply Archive, tap **Save**, then leave and reopen Mailbox. Browse 36 dated panel records from the client and 41 classic S-rank choices. Records with unknown rewards are for reference. These playable reruns use local pools and odds. They do not reproduce the original events.

- At Lv.15 or above, save one suit's letter to feature it in Ascension Supply. Check the suit name in Mailbox before spending. The client still shows standard event text about prices and resets. Paid checkout stays off. Renewing an archived banner keeps your counter. A pull costs 280 Crystals or one Ascension ticket. Each suit keeps its own progress toward the 90-pull guarantee. No event milestones. Tap **Saved** on that suit to return to the schedule.
- Save **Keep December Supply** to keep the four December banners after December 24, 2026 at 09:00 UTC. A classic selection takes priority over the scheduled character. The archive timer renews each Monday without clearing progress. The regular schedule stays active until you opt in.
- Tap **Saved** on the archive guide to hide the list. Reopen Mailbox to refresh it. Your active selections stay available.

## What you can play

**Valkyrie training in both editions** saves the level and EXP from each accepted chip upgrade. You keep the gain after a first clear, a repeat clear or another sign-in. Upgrade before spending more chips. Older saves lack the history needed to restore lost EXP. Opening LTO now loads the shop without the empty catalog warning. Paid checkout stays disabled.

**Progression** begins at level 1. If 1-2 is locked on an older save, replay 1-1 once. Supported direct story rewards pay 3×, including new star Crystals once per star. Chests and separate missions keep their own values.

- Server simulations recorded 34 distinct chapter finishes. Most started with prerequisites met. See [chapter coverage](chapter-coverage.csv) for the gaps. Open world, Part 2 and full playthroughs remain incomplete.

**Earned progress in both editions**

- **Phone → Achievements** tracks supported levels, affection, upgrades, equipment, mission claims, clears and combos. Claim the visible step to open the next. The starter stigma set can qualify immediately. Stage event counters begin with Earned. Some legacy events and online goals remain incomplete.
- **Affection** has 12 goals. Reach two, three or four hearts with 1, 5, 10 and 15 different owned battlesuits. After a bridge conversation, tap the white bubble to see the bar. The active suit earns 25 points per connected minute at levels 1 and 2, then 30 at level 3. A recorded participant earns 10 per supported story, Expedition, Weekday Materials or Universal Mirage win. The local limit is 1,000 points per suit per day across both sources. It resets at 09:00 UTC. Existing recorded affection counts. The cooldown and battle rules are local approximations.
- **Phone → Collection** remembers acquired weapons, stigmata and furniture. Some older totals can fall because the previous server assumed full catalogs. Existing inventory, balances and recorded claims stay with the save. Previously sold gear cannot be reconstructed. A few rating thresholds may differ from the client.

**Elysian Realm in both editions** prepares all three Elysian Realm story chapters and starts eligible owned battlesuits at Realm level 1, up to 68. Existing levels and the weekly key carry over. Finish any active run and sign in again if setup is deferred. Captain requirements still apply. Deep Sequence has seven difficulties and a 30-point buff selection.

- Earn nine weekly chests, including **500 Crystals total by 18,000 points** and the final emblem at 20,000. Claim before Monday 04:00 server time (09:00 UTC). The next week opens at 10:00 (15:00 UTC).
- Older dates may appear after December 28, 2026. The server tracks the actual week using three rotating schedules.

**Story rewards.** Both editions use the same lookup for Possible Drops and win payouts. Some stages have only Coins confirmed. Progression pays 3× on supported Coins and stackable materials. Regular pays 1× and keeps chapters open. Equipment drops award one piece. Highlighted items use a local rule where the original odds are missing. Stages without configured rewards can still show an empty panel.

**Dorm.** Completed errands stay claimable across login. Quick Dispatch uses separate available workers for simultaneous jobs. Level 1 recovers 11 Onigiri per hour, including partial hours. Rooms, resident assignments, furniture quantities and refunds now persist immediately. Older unlocks and custom names are retained. Memoir progress uses local rank and collection rules. Some errand names and traits differ from the client. Higher tiers, ELF dispatch and online visits or likes remain unsupported.

**Both editions** include the Expedition level check fix, estimated fragment rolls on repeat runs, Weekday Materials attempts, the 1,000-point weekly BP Chest during the configured pass, starter Dorm Errands from Lv.20 and a local play guide in Mail. See the packaged README for limits and reset details. The default Supply calendar has four banners that expire December 24, 2026 at 09:00 UTC and two longer-running entries. You can keep the four expiring banners through the optional archive above.

## What has been verified

**Pulse** passed three full restarts on the same Progression Test installation. The shop kept one stamp, the 1/5 purchase count and the correct Crystallum balance. The claimed weekly mail, both wallets, level 32 BP and Captain rewards persisted. Both ZIPs passed offline and local-profile server tests, including Knight and Paladin activation from earned chips, shop purchases, duplicate checks and simulated day, week and month boundaries. Clean-PC installation remains untested.

**Recall** restored the first two 3-1 calls and verified Going Deeper at 4% after eight Stamina. The opening movie workaround and remaining limits are described above.

**Replay** previously passed three full Progression restarts. The test save kept Knight and Paladin, BP level 32, the next reward at level 33 and the same balances.

**Restore** passed three full Progression client and server restarts on one isolated save. An overnight job paid once. Two simultaneous Quick Dispatch jobs kept their teams and countdowns, and Onigiri regenerated. Both ZIPs passed server checks for story settlement, Dorm, expeditions, materials and weekly Realm. Regular was tested through server checks. Both offline launch paths served all eight additional Supply images with verified hashes.

**Forge** passed three full client restarts on the same Progression Test profile using the packaged offline server and 934 verified resources. Wings of Panacea unlocked immediately and retained its starter weapon and a single 2,800-Crystal charge. The helper also showed an insufficient balance for a second suit and cancelled with Escape. Both ZIPs passed server checks with standard, offline and local-profile libraries. The weekly reset and reward checks used simulated scores and dates. Fresh-PC setup, every Get label and a full disconnected campaign remain unverified.

**Harvest** passed three full client restarts on the same Progression build. A 40-minute White Comet Act 1 expedition started on the previous release reached its original deadline without changing the clock or timer. The game enabled Claim automatically. The player kept all three items after restarting. On the test save, we added a prior three-star record for Battlesuit Training 1 to check Quick LITE. The in-game sweep spent 10 Stamina, paid 1,452 Coins and saved both stacks of EXP chips. Checks at Captain levels 14 through 88 used separate test profiles. We tested daily and weekly boundaries with simulated dates. Both ZIPs passed farming, dispatch and EXP checks with standard, offline and local-profile libraries. In 12,000 simulated runs per act using the Regular offline package, the local guarantee raised overall fragment rates to about 48% on White Comet Act 1 and 60% on Act 4. These numbers describe the local model.

**Dispatch** passed three full client restarts on the same Progression build. The equipped two-star item stayed at Lv.10/15. A second item reached Lv.10/10 with Quick Upgrade. White Comet Act 1 retained its team and timer. We simulated the remaining wait on the test save, then claimed all three listed drops in the game. The next restart kept the rewards and the second dispatch in progress.

**Fleet** passed three complete Progression client restarts. The test Captain kept the 20,000-Coin claim and the selected suit with 89 pulls left. Three simulated story replays produced 1,500 contribution and unlocked a 25-Cred reward claimed in-game. Both ZIPs passed server checks using standard, offline and local-profile libraries, including reward recovery, all 41 selections and the original calendar. Argent Knight was checked visually. Other artwork can vary, and four entries use a general Supply image.

For the Training release we spent two 1,500 EXP chips through the Progression client. We simulated a first clear and a replay on that save between sessions. White Comet reached Lv.17 with 441 EXP after the first clear and Lv.20 with 201 EXP after the replay. The third reopen still showed 201/850 EXP. The shop opened without the reported warning before and after the three restarts. Both packaged servers passed request tests with standard, offline and local-profile libraries, including recovery after an interrupted upgrade.

The isolated Progression client passed three full close-and-reopen cycles with saved rewards. We saw the level 2 to level 3 heart transition in the client using a test save prepared near the threshold. All 12 affection claims and duplicate checks used server requests with standard, offline and local-profile libraries. Regular weekly rewards were checked on a test profile. Future resets and long routes used simulations. A full disconnected campaign, every achievement, Steam and a new-PC sign-in are unverified.

## Client setup

[Download the client routing kit](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/download/r067-fix1/honkai-impact-3rd-global-9.1-r067-client-mods.zip) · 357 KiB · unchanged from r067

Skip this download if all three routing files already match. The kit checks data from the **HoYoPlay Global 9.1** build. It requires Python 3.10 or newer with the Windows `py` launcher and a separate compatible private client. Steam compatibility is unverified. The downloads do not include the game, a private runtime or certificate trust setup. Routing files alone cannot convert a stock installation.

<details>
<summary>Prepare and verify the three routing files</summary>

1. Close the game. Back up the private client. Keep your regular online installation separate. Extract the entire client ZIP to a new writable folder outside both installations.
2. Open **Prepare routing.cmd** and enter the path to your private folder containing `BH3.exe`. The tool checks the three input versions and creates **Prepared files** beside the tool. It leaves your game untouched. If all three files already match, skip step 3. If a check fails, stop and check the version.
3. After the **Ready** message, merge **Prepared files\BH3_Data** into **BH3_Data** in your backed-up private copy. Replace only the corresponding files produced by the tool. They are `sharedassets0.assets`, `resources.assets` and `StreamingAssets/MiHoYoSDKRes/PC/mihoyo_sdk_res`. Run **Prepare routing.cmd** again against that copy to confirm all three match.
4. Run **Start server.cmd** from the extracted server folder on the same PC. Use your existing private launcher and isolated local profile once services are ready. Any local certificate trust required by your setup remains separate. Use local test data only. To roll back, close the game and put back the three files from your backup.

</details>

<details>
<summary>Optional character guides and videos</summary>

Open **Start guides.cmd** and wait for `ready`. In an isolated game profile that supports an HTTPS proxy, use the HTTP proxy `127.0.0.1:18081` for HTTPS connections. Exclude `localhost`, `127.0.0.1`, `[::1]` and local addresses. Save the previous values first. Leave your everyday Windows profile unchanged. If you cannot isolate these settings, skip this option.

The helper allows only specific public guide, team recommendation and video hosts. These features use the internet and the providers can see your connection. Other HTTPS sites through this proxy will fail. Close the game, restore the profile's previous proxy settings and press Ctrl+C in the helper window when done.

The optional Guide helper passed 18 offline checks. You can leave it closed when testing the server connection.

</details>

## Connection help

| What you see | What to check |
| --- | --- |
| `Wrong client version or modified resource` during routing | Check the selected folder and game source. A Steam copy failed the file check even though it displayed the same version number as HoYoPlay. |
| No request after startup | Confirm that the matching server is running on the same PC and that you launched the intended private copy. |
| `200 GET /query_dispatch` only | Use the complete package for your edition. The original r067 ZIP could return HTTP 200 with missing version data. |
| Error **10030** while offline after `/query_gateway` | Run the included **Prepare offline.cmd** and verify the cache. Then choose the corresponding offline launcher. |
| `RSA.Decrypt` in `AppLoginByPassword` | Try the [local profile](#optional-local-profile) if you want a fresh save. Keep your original installation for existing progress. |
| Login fails after the resource check | Confirm the same private client can sign in with your original server configuration. A newly generated configuration failed with the test client. Replacing the three routing files again will not restore your login settings. |
| `404` under `/Cache/` | Run preparation again. If a file remains absent or differs, keep your backup and report only the failing path. Offline mode never downloads missing files during play. |
| `200 GET /query_gateway` | The game reached the next step. Record the next failing path and status before changing anything else. |

When reporting a problem, include the game error, client version and last HTTP status and path. Leave out everything after `?`, account details and tokens. Use the private release link for downloads. Extracted folders can contain private data.

## Previous versions and developer files

- [Earlier releases and rollback packages](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/tag/r067-fix1) · [Historical installation notes and test results](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/blob/a5183d35d08aa9f92c5a84bbafe6f2f6995d7a28/README.md#previous-regular-build-and-repair). Use these only for older installations.
- [Source snapshots](source/) · [r067 coverage and baseline](SOURCE-COVERAGE.md) · [r040 notes](SOURCE.md). The snapshots are partial and predate the latest gameplay updates. Players can skip them.
