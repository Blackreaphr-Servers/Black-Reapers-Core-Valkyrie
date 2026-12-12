# Honkai Impact 3rd | Global 9.1 Americas

**Windows x64 · [r067 Fix 1](https://github.com/Blackreaphr/honkai-impact-3rd-private-server/releases/tag/r067-fix1)** · [Connection help](#connection-help) · [Test results](#test-results)

Fix 1 restores the data missing from the original r067 server. If you see **Connection Failure** after `200 GET /query_dispatch` and all three client files match, **repair the server and keep your client files**.

## Downloads

| Choose one server download | When to use it |
| --- | --- |
| **[Download the full server](https://github.com/Blackreaphr/honkai-impact-3rd-private-server/releases/download/r067-fix1/Honkai-r067-fix1-Windows-x64.zip)** · 215 MiB | First install, missing files or a modified server folder. |
| **[Repair the original r067 server](https://github.com/Blackreaphr/honkai-impact-3rd-private-server/releases/download/r067-fix1/Honkai-r067-repair.zip)** · 135 KiB | You still have the original r067 server folder. Allow 1.5 GB of free space. |

> **Keep your old folder for your saves.** Both options create a new database and local certificate. Neither imports existing progress. The source ZIPs above are developer archives.

### First install

Extract the **full server** ZIP to a new folder. Double-click **Start server.cmd** there.

### Repair an existing r067 installation

1. Close the game. Press Enter in the old server window and wait for it to close.
2. Extract the **repair** ZIP in the original server folder. You should see **Repair r067.cmd** beside **Start server.cmd**. If prompted to replace files, cancel and use the full server in a new folder.
3. Run **Repair r067.cmd**. Wait for the green confirmation, then open **r067-fixed** and double-click **Start server.cmd** inside it. Use this new folder for future launches.

### Connect

Wait until the server window says **r067 fix 1** is running on loopback. Leave it open and launch the compatible private client on the same PC. Press Enter in the server window when you want to shut it down.

## Client setup

[Download the client routing kit](https://github.com/Blackreaphr/honkai-impact-3rd-private-server/releases/download/r067-fix1/honkai-impact-3rd-global-9.1-r067-client-mods.zip) · 357 KiB · unchanged from r067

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

## Connection help

| What you see | What to check |
| --- | --- |
| `Wrong client version or modified resource` during routing | Check the selected folder and game source. A Steam copy failed the file check even though it displayed the same version number as HoYoPlay. |
| No request after startup | Confirm that the fixed server is running on the same PC and that you launched the intended private copy. |
| `200 GET /query_dispatch` only | Check that the window says **r067 fix 1**. The original r067 ZIP could return HTTP 200 with missing version data. |
| `200 GET /query_gateway` | The game reached the next step. Record the next failing path and status before changing anything else. |

When reporting a problem, include the game error, client version and last HTTP status and path. Leave out everything after `?`, account details and tokens. Share only the original download ZIPs. Extracted folders can contain private data.

## Test results

| Test | Result |
| --- | --- |
| Original r067 download | Reproduced the faulty dispatch reply and missing gateway data even though both requests returned HTTP 200. |
| Fix 1 full download and repaired copy | Both returned readable dispatch and gateway replies with the Americas region, all 19 expected extension fields and the PC resource manifests. Health, SDK and news requests passed. Both servers shut down cleanly. |
| Repaired copy after restart | Passed the same checks again. A second repair stopped safely when **r067-fixed** already existed. |
| Playing on another PC | **Sign-in with a fresh installation remains unverified.** The server checks do not establish a successful game login. Some resources require internet access. |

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
- Client sign-in against the fresh ZIP, a new PC, other regions, co-op and playing without any external networking remain unverified.

</details>

## Developer files and integrity

Fix 1 changes the server configuration and startup checks. The r067 source snapshot predates this packaging fix. Use the [release files](https://github.com/Blackreaphr/honkai-impact-3rd-private-server/releases/tag/r067-fix1) for installation.

<details>
<summary>Reviewed source and coverage</summary>

The [r067 reviewed source](honkai-impact-3rd-r067-reviewed-source.zip) covers 159 C# files, including a partial dispatch change. See [coverage and reconstruction](SOURCE-COVERAGE.md) for the pinned baseline and exclusions. The older [r040 snapshot](honkai-impact-3rd-r040-reviewed-source.zip) remains available. The [original r040 source notes](SOURCE.md) describe the earlier custom snapshot.

</details>

<details>
<summary>SHA-256 checksums for the three release files</summary>

```text
a52920ad9c8f0fba130a375053dd9fb9ea265c3d1c945f558d679f6be7e5e0bb  Honkai-r067-fix1-Windows-x64.zip
123fcc0b8f5969de15c7e58d28bbf3b42d156b45193249131d798a8896e88bf8  Honkai-r067-repair.zip
025fe5a0fb10cc9544e641cd4f0c35792b13920a06d25bbdd42b65853cb84438  honkai-impact-3rd-global-9.1-r067-client-mods.zip
```

</details>
