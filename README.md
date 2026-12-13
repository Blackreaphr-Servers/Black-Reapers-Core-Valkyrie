# Black-Reapers Core | Valkyrie

Unofficial local server for Honkai Impact 3rd · Global 9.1 Americas

**Choose one edition for Windows x64**  
[Regular with Elysian Realm](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/download/r067-fix1/Valkyrie-Regular-r067-Elysian-Realm-Windows-x64.zip) | [Progression Fix 2](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/download/r067-fix1/Valkyrie-Progression-r067-Fix2-Windows-x64.zip)

Regular includes weekly Deep Sequence rewards. Progression Fix 2 keeps level 1 story progression, the Chapter 1-2 fix and triple story rewards. Both include matching offline tools. **Keep the two saves separate.** [Client setup](#client-setup) | [All release files](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/tag/r067-fix1)

## Regular edition

**[Download Regular with Elysian Realm for Windows x64](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/download/r067-fix1/Valkyrie-Regular-r067-Elysian-Realm-Windows-x64.zip)** · 217 MiB · Global 9.1 Americas

**Deep Sequence now resets every Monday, including after December 28, 2026.** Claim your earned chests before 04:00 server time (09:00 UTC). The new week opens at 10:00 server time (15:00 UTC).

- All three Realm campaign chapters show as complete. Deep Sequence has seven difficulties, corrected signet portals and a 30-point buff selection.
- Eligible battlesuits you own start at Realm level 1, up to 68. Existing levels and the weekly key are preserved. Normal Captain requirements still apply. The package contains no player save.
- Nine weekly chests unlock from 3,000 to 20,000 points. Earn **500 Crystals total by 18,000**, plus materials and a final emblem at 20,000. Each chest pays once per week.
- The 9.1 client reuses three existing schedules. Older dates may appear inside the Realm after December 28. Scores and claims follow the actual week.

### Install or upgrade Regular

1. Finish any active run if possible. Close the game, stop the server and back up the entire old folder. Extract the ZIP into a **new folder**. Do not merge versions or install the old add-ons.
2. For a new save, skip this step. To keep a **regular r067 Fix 1** save, copy only the matching folder below into the same empty location **before first launch**. Keep your old folder untouched. A run in progress defers Realm setup until you finish it and sign in again.
3. Run one matching launcher and wait for the server to be ready. Open your compatible private client on the same PC. Use only local test credentials.

| Regular login | Folder to copy while stopped | Normal launcher | Offline launcher |
| --- | --- | --- | --- |
| Standard | `data/mongodb` | `Start server.cmd` | `Start offline.cmd` |
| Local profile | Entire `local-profile/data` including `profile.id` and `mongodb` | `Start local profile.cmd` | `Start local profile offline.cmd` |

**Offline tools are included.** Run `Prepare offline.cmd` first. Choose **L** to import a matching `glb_9.1.0` cache or **D** to download while online. Choose **V** to verify 934/934. See `OFFLINE.txt` and `LOCAL PROFILE.txt` inside the ZIP.

**Testing.** The local weekly update passed three game launches and exits on test, followed by three on stable. The test client paid 500 Crystals once and retained the claims after restart. The downloadable server adds per-profile setup. We verified its standard, offline and local-profile libraries with simulated 18-floor runs and checked resets for December 28, January 4 and January 11. Cache import and verification passed. A fresh-PC install and a complete in-game 18-floor clear remain untested.

Regular Elysian Realm ZIP SHA-256 `f765df0705c64e2c6b9401a0c2e47e26455a52fb74133dca73a8c70a7cb40507`

## Progression edition

**[Download Progression Fix 2 for Windows x64](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/download/r067-fix1/Valkyrie-Progression-r067-Fix2-Windows-x64.zip)** · 217 MiB · Global 9.1 Americas

**Stuck at “Requires Captain Lv.#1” after 1-1?** The old server missed a victory result from the tutorial. Fix 2 records the win, pays the rewards and opens 1-2. Replay **1-1 once** on the affected save. You can keep your progress.

**Offline setup is included.** The separate regular Fix 1 add-on causes the `server-package.json` error in Progression. Use only the tools inside the Fix 2 ZIP. The older Progression ZIP is kept for rollback.

### Install or recover a save

1. Close the game and stop the server. Back up the entire old folder. Extract Fix 2 into a **new folder**. Keep any edited files in the backup.
2. For a new save, skip to step 3. For a **Progression** upgrade, copy only the matching save below into the same empty location **before first launch**. Cancel if asked to replace files. Never mix in regular-edition saves, old launchers, edited configs or manifests.
3. Use the same login mode as before. Start one server, wait for it to be ready, then open your compatible private client. Use local test credentials only.

| Login mode | Save to copy while stopped | Normal launcher | Offline launcher |
| --- | --- | --- | --- |
| Standard | `data/progression-mongodb` | `Start server.cmd` | `Start offline.cmd` |
| Local profile | Entire `local-profile/data` including `profile.id` and `progression-mongodb` | `Start local profile.cmd` | `Start local profile offline.cmd` |

For offline play, run **Prepare offline.cmd** first. Choose **L** and select the old `glb_9.1.0` cache folder, or **D** for a fresh download while online. Use **V** to verify **934/934**. The cache holds game resources. It cannot recover a lost save. See **OFFLINE.txt** and **LOCAL PROFILE.txt** inside the ZIP.

**Verified on the affected test save.** Replaying 1-1 granted 300 Captain EXP, 2,250 Coins and three stars, reached Captain level 8 and loaded the 1-2 tutorial. The clear persisted after a database restart. Standard, local-profile and offline libraries each passed 1,478 server checks. Cache import and verification passed for all 934 files. Full offline gameplay, fresh-PC setup and optional profile sign-in remain unverified.

Progression Fix 2 SHA-256 `acbf763594c4192b46632f4ebab9f33c1ebc3f3b1d72f58533751894bf759b42`

### Progression rewards and story coverage

Start at **level 1 with Kiana** and earn your roster through play and Supply. The game client is separate.

| Crystal grant | Reset at 09:00 UTC | Character pulls at 280 each |
| --- | --- | ---: |
| 280 | Every day | 1 |
| 1,400 | Monday | 5 |
| 2,800 | First of the month | 10 |

Your first login credits **4,480 Crystals** for 16 pulls once Supply opens. Each grant pays once per current period. Missed periods do not accumulate. The featured banner follows the local schedule.

**Story wins pay 3×** Captain EXP (300 before the cap), configured Coins, eligible Valkyrie EXP and supported direct material drops. New challenge stars pay triple Crystals once. Replays still pay win rewards and any missed stars. Chests retain their listed amounts. Random drops, other modes and separate mission claims are outside the boost.

**Story coverage** · Simulated wins saved **34 distinct chapter finishes** for server IDs **1–30, 32, 34, 36 and 37**. Most tests started at the last stage with prerequisites met. IDs 31 and 33 share a stage owned by 30. IDs 40, 41 and 43 have partial data. Open-world and Part 2 progression remain incomplete. The included [chapter report](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/blob/main/chapter-coverage.csv) distinguishes menu entries, stage records and saved finishes. Server IDs can differ from chapter titles.

## Previous regular build and repair

Keep these downloads for rollback or an older installation. The repair restores original r067 to Fix 1. To use the new Realm features, choose the [Regular edition above](#regular-edition).

Fix 1 restores the data missing from the original r067 server. If you see **Connection Failure** after `200 GET /query_dispatch` and all three client files match, **repair the server and keep your client files**.

### Older downloads

| Choose one server download | When to use it |
| --- | --- |
| **[Download the earlier Fix 1 server](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/download/r067-fix1/Honkai-r067-fix1-Windows-x64.zip)** · 215 MiB | Rollback to the previous regular build. |
| **[Repair the original r067 server to Fix 1](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/download/r067-fix1/Honkai-r067-repair.zip)** · 135 KiB | You still have the original r067 server folder. Allow 1.5 GB of free space. |

> **Keep your old folder for your saves.** Both options create a new database and local certificate. Neither imports existing progress. The source ZIPs above are developer archives.

Already running Fix 1? For an RSA error during sign-in, try the [optional local profile](#optional-local-profile) with a separate save. See [optional offline mode](#optional-offline-mode) for **error 10030** during the settings update.

### First install

Extract the **full server** ZIP to a new folder. Double-click **Start server.cmd** there.

### Repair an existing r067 installation

1. Close the game. Press Enter in the old server window and wait for it to close.
2. Extract the **repair** ZIP in the original server folder. You should see **Repair r067.cmd** beside **Start server.cmd**. If prompted to replace files, cancel and use the full server in a new folder.
3. Run **Repair r067.cmd**. Wait for the green confirmation, then open **r067-fixed** and double-click **Start server.cmd** inside it. Use this new folder for future launches.

### Connect

Wait until the server window says **r067 fix 1** is running on loopback. Leave it open and launch the compatible private client on the same PC. Press Enter in the server window when you want to shut it down.

## Client setup

[Download the client routing kit](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/download/r067-fix1/honkai-impact-3rd-global-9.1-r067-client-mods.zip) · 357 KiB · unchanged from r067

Skip this download if all three routing files already match. The kit checks data from the **HoYoPlay Global 9.1** build. It requires Python 3.10 or newer with the Windows `py` launcher and a separate compatible private client. Steam compatibility is unverified. The downloads do not include the game, a private runtime or certificate trust setup. Routing files alone cannot convert a stock installation.

<details>
<summary>Prepare and verify the three routing files</summary>

1. Close the game. Back up the private client. Keep your regular online installation separate. Extract the entire client ZIP to a new writable folder outside both installations.
2. Open **Prepare routing.cmd** and enter the path to your private folder containing `BH3.exe`. The tool checks the three input versions and creates **Prepared files** beside the tool. It leaves your game untouched. If all three files already match, skip step 3. If a check fails, stop and check the version.
3. After the **Ready** message, merge **Prepared files\BH3_Data** into **BH3_Data** in your backed-up private copy. Replace only the corresponding files produced by the tool. They are `sharedassets0.assets`, `resources.assets` and `StreamingAssets/MiHoYoSDKRes/PC/mihoyo_sdk_res`. Run **Prepare routing.cmd** again against that copy to confirm all three match.
4. Run **Start server.cmd** from the fixed server folder on the same PC. Use your existing private launcher and isolated local profile once services are ready. Any local certificate trust required by your setup remains separate. Use local test data only. To roll back, close the game and put back the three files from your backup.

</details>

<details>
<summary>Optional character guides and videos</summary>

Open **Start guides.cmd** and wait for `ready`. In an isolated game profile that supports an HTTPS proxy, use the HTTP proxy `127.0.0.1:18081` for HTTPS connections. Exclude `localhost`, `127.0.0.1`, `[::1]` and local addresses. Save the previous values first. Leave your everyday Windows profile unchanged. If you cannot isolate these settings, skip this option.

The helper allows only specific public guide, team recommendation and video hosts. These features use the internet and the providers can see your connection. Other HTTPS sites through this proxy will fail. Close the game, restore the profile's previous proxy settings and press Ctrl+C in the helper window when done.

The optional Guide helper passed 18 offline checks. You can leave it closed when testing the server connection.

</details>

## Optional local profile

**Older regular Fix 1 only.** The current Regular and Progression downloads include their own matching tools.

**[Download the local profile add-on](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/download/r067-fix1/Honkai-r067-Fix1-Local-Profile.zip)** · 125 KiB · test build for r067 Fix 1

If sign-in stops at `RSA.Decrypt` in `AppLoginByPassword`, you can try a **new, separate save** on a trusted single-user PC. This mode leaves your regular save in place. It cannot import an existing account. Server tests passed, including a restart into offline mode. **In-game sign-in with this add-on is still unverified.**

1. Close the game, stop the regular server with Enter and back up the folder. Extract the ZIP beside **Start server.cmd**. After a repair, use **r067-fixed**. Cancel if asked to replace files.
2. Run **Start local profile.cmd**. Wait for “Local profile is ready on loopback.” Open your compatible private Global 9.1 Americas client on the same PC.
3. If prompted, use made-up text in both login fields. **Never enter real HoYoverse credentials.** Click **Start game**. Switch to the **server window**. If you just requested sign-in, type the six digits displayed there and press Enter within 18 seconds. If it expires, retry from the game. Keep the code private.
4. Close the game, then type **Q** in the server window and press Enter. Keep **local-profile/data** private and backed up.

For offline use, follow the preparation steps below. After **934/934**, run **Start local profile offline.cmd** to keep this new save. Both local profile launchers use **Q** then Enter to stop. Only run one server at a time.

## Optional offline mode

**Older regular Fix 1 only.** The current Regular and Progression downloads include their own matching tools.

**[Download the offline add-on](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/download/r067-fix1/Honkai-r067-Fix1-Offline-Addon.zip)** · 263 KiB · requires a working r067 Fix 1 server

The normal server still uses online resources. The add-on saves a checked copy locally and serves it on the same PC. First confirm that you can reach Home with your **local private account**. Never use your real HoYoverse login here.

1. Close the game and stop the server. Use Enter for regular mode or Q then Enter for a local profile. **Back up the stopped server folder.**
2. Extract the ZIP beside the working **Start server.cmd**. If you used the repair, extract inside **r067-fixed**. Cancel if asked to overwrite files.
3. Run **Prepare offline.cmd** once. Allow 1 GB of free space. Choose **D** while online to download about 508 MiB from the official Global resource host, or **L** to import a matching local `glb_9.1.0` folder. Wait for **934/934**. Use **V** to verify without downloading.
4. Disconnect if desired. Run **Start offline.cmd** for the regular save or **Start local profile offline.cmd** for the separate profile. Wait for the loopback message. Open the same private client. Keep the online Guide helper closed.
5. Close the game first. Stop the regular server with Enter or the local profile with Q then Enter. Reopen the matching launcher for your save. Run only one server at a time.

The add-on contains file checks and server code. It includes no cached game files, private settings or saves. Keep your prepared folder private. Future changes on the download host may require a newer index.

## Connection help

| What you see | What to check |
| --- | --- |
| `Wrong client version or modified resource` during routing | Check the selected folder and game source. A Steam copy failed the file check even though it displayed the same version number as HoYoPlay. |
| No request after startup | Confirm that the fixed server is running on the same PC and that you launched the intended private copy. |
| `200 GET /query_dispatch` only | Check that the window says **r067 fix 1**. The original r067 ZIP could return HTTP 200 with missing version data. |
| Error **10030** while offline after `/query_gateway` | Run the included **Prepare offline.cmd** and verify the cache. Only legacy regular Fix 1 needs the [offline add-on](#optional-offline-mode). The normal Fix 1 launcher still checks resources online. |
| `RSA.Decrypt` in `AppLoginByPassword` | Try the [local profile](#optional-local-profile) if you want a fresh save. Keep your original installation for existing progress. |
| Login fails after the resource check | Confirm the same private client can sign in with your original server configuration. A newly generated configuration failed with the test client. Replacing the three routing files again will not restore your login settings. |
| `404` under `/Cache/` | Run preparation again. If a file remains absent or differs, keep your backup and report only the failing path. Offline mode never downloads missing files during play. |
| `200 GET /query_gateway` | The game reached the next step. Record the next failing path and status before changing anything else. |

When reporting a problem, include the game error, client version and last HTTP status and path. Leave out everything after `?`, account details and tokens. Share only the original download ZIPs. Extracted folders can contain private data.

## Test results

| Test | Result |
| --- | --- |
| Original r067 download | Reproduced the faulty dispatch reply and missing gateway data even though both requests returned HTTP 200. |
| Fix 1 full download and repaired copy | Both returned readable dispatch and gateway replies with the Americas region, all 19 expected extension fields and the PC resource manifests. Health, SDK and news requests passed. Both servers shut down cleanly. |
| Repaired copy after restart | Passed the same checks again. A second repair stopped safely when **r067-fixed** already existed. |
| Offline add-on | One-time setup from an empty cache verified all 934 files. The packaged add-on served all 934 with matching hashes and passed a restart. Missing files returned 404 locally. |
| In-game offline check | With client internet access blocked, the offline server module reached Home and Memorial Arena training on a copied save with matching local login settings. Combat registered damage. The PC itself stayed connected. Stage completion and reward persistence were not tested. |
| Playing on another PC | **Sign-in with a fresh installation remains unverified.** The server checks do not establish a successful game login. Online guides and the initial download still require internet. |

### Earlier gameplay tests

An existing private profile reached Home, opened Toy House, and completed shop, Supply and reward checks. That profile and its roster are separate from the fresh downloads.

<details>
<summary>Gameplay results and earlier server checks</summary>

#### Original r067 gameplay checks

| Area | Verified result |
| --- | --- |
| Sign-in and Home | The regular r067 client reached Home. The server answered all 103 observed calls across 60 request types. The four SDK routes returned HTTP 200. The final check logged no unhandled requests or client exceptions. |
| Missions and Battle Pass | The BP Missions panel opened on first visit. Business Master opened Toy House and A Song for Every Dream Found opened the story recap. A Vanguard level 1 reward persisted exactly once across a copied-save restart. |
| Toy House | The regular game saved arcade entry, accepted movement and processed three board updates. Three separate copied starts reached the arcade without replaying the completed introduction. |
| Stores and Supply | Daily, Activity, Basic Currency and Event shops opened in the regular client. Memory Lane displayed all ten reward slots and the free first draw. Copied tests checked two outfit draws and an Armament ten-pull at 2,800 Crystals. |
| Stamina and rewards | The regular replenishment timer counted down. On a copy, consuming a potion refreshed the open panel. Isolated checks covered clock boundaries, stale-session rewards and duplicate claims. |

The r067 assembly passed 101 isolated checks and three copied-profile restarts. The original release tests covered database startup, SDK requests, notices and shutdown. They missed the dispatch and gateway bug. The Fix 1 tests above cover those replies. No external payment service or personal account is supplied.

#### Earlier versions and saved profiles

| Area | Verified behavior |
| --- | --- |
| Roster and loadouts | The saved profile includes 104 verified battlesuit loadouts and 367 supported outfits. The client read back the added characters and their signature gear. All seven AstralOps and 13 ELFs in the supported roster were unlocked and checked in their native menus. |
| Elysian Realm and tutorials | Elysian Realm opens, the Mei intro trial loads, a signet can be selected, and movement works. Two repaired battlesuit tutorials accept combat input in their first lesson. Their guides and embedded demonstrations also opened in-game. |
| Universal Mirage | All four themes are configured with seven floors, first-clear rewards, and the Monday refill to 10 Invites. A native Roaring Palace F1 clear awarded the free Hoard and unlocked F2. Repeat runs and the refill passed isolated checks. |
| Superstring and Memorial Arena | A native Superstring Fringe clear saved a 6,000 score and paid a mission reward. Trophy settlement and promotion passed isolated tests. Memorial Arena exposes reusable team presets, persists difficulty and attempt progression, and passed isolated reward and replay checks. |
| Shops and Foundry | A copied save completed a native stigmata craft and test purchases in the core shops. Mirage, Dorm, Elysian, War Treasury, Armada, Asterite, Exchange, Logistics, Honey-Sweet and free Reserve Works have specific supported stock or flows. Reserve Works opens from Activity Shop. |
| Supply | The four dated Global 9.1 panels show matching artwork, and Equipment B shows Sea-Cleansing Floret and Aristophanes. r040 passed 78 isolated checks covering local draws, guarantee-inclusive rate targets, pity and rotation behavior, and rejection of stale-banner requests without charging. The native client showed the countdown and guarantee rules. |

</details>

<details>
<summary>Known limits and untested features</summary>

- Toy House entry and movement leave ticket earnings, event completion and BP credit to verify. The full premium BP catalog and some shop selectors and coupons are still incomplete.
- Full Elysian Realm runs, normal story progression, tutorial progression, Mirage Quick LITE and complete native Arena and Superstring settlement still need testing.
- Local Supply uses published overall rates. Retail per-pull weights and soft pity remain unknown. The Memory Lane schedule is a local reconstruction.
- Fresh login on a new PC, other regions, co-op and complete offline coverage across stages and languages remain unverified.

</details>

## Developer files and integrity

Fix 1 changes the server configuration and startup checks. The r067 source snapshot predates this packaging fix. Use the [release files](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Valkyrie/releases/tag/r067-fix1) for installation.

<details>
<summary>Reviewed source and coverage</summary>

The [r067 reviewed source](honkai-impact-3rd-r067-reviewed-source.zip) covers 159 C# files, including a partial dispatch change. See [coverage and reconstruction](SOURCE-COVERAGE.md) for the pinned baseline and exclusions. The older [r040 snapshot](honkai-impact-3rd-r040-reviewed-source.zip) remains available. The [original r040 source notes](SOURCE.md) describe the earlier custom snapshot.

</details>

<details>
<summary>SHA-256 checksums for the five release files</summary>

```text
a52920ad9c8f0fba130a375053dd9fb9ea265c3d1c945f558d679f6be7e5e0bb  Honkai-r067-fix1-Windows-x64.zip
123fcc0b8f5969de15c7e58d28bbf3b42d156b45193249131d798a8896e88bf8  Honkai-r067-repair.zip
025fe5a0fb10cc9544e641cd4f0c35792b13920a06d25bbdd42b65853cb84438  honkai-impact-3rd-global-9.1-r067-client-mods.zip
a4378151ce037409f9e67f874e116bfdad3af983ef60b04e96c34ba4df33d989  Honkai-r067-Fix1-Offline-Addon.zip
190d33b0af46052ec70ff3e1165a7eb874f01b5e6dd265c50025922068a8d812  Honkai-r067-Fix1-Local-Profile.zip
```

</details>
