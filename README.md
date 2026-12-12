# Honkai Impact 3rd private server

**Global 9.1 Americas · Windows x64 · [r067 Fix 1](https://github.com/Blackreaphr/honkai-impact-3rd-private-server/releases/tag/r067-fix1)**

## Start here

Choose **one** server download. If your game already passed the three routing checks, keep those files.

| I need to… | Download | What to do |
| --- | --- | --- |
| Start from scratch | [Full Windows server](https://github.com/Blackreaphr/honkai-impact-3rd-private-server/releases/download/r067-fix1/Honkai-r067-fix1-Windows-x64.zip) · 215 MiB | Extract to a new folder. Run **Start server.cmd**. |
| Fix Connection Failure on the original r067 server | [Repair r067](https://github.com/Blackreaphr/honkai-impact-3rd-private-server/releases/download/r067-fix1/Honkai-r067-repair.zip) · 135 KiB | Close the game and stop the server with Enter. Extract the repair beside **Start server.cmd** and run **Repair r067.cmd**. Open **r067-fixed** and run **Start server.cmd** there. |

> **Keep your old folder for your saves.** Both options create a fresh database and a local certificate. The repair needs 1.5 GB free and leaves your old server intact. If files are missing, changed or would be replaced, use the full download in a new folder.

Wait for **r067 fix 1** to report ready on loopback. Leave that window open, then launch your compatible private client on the same PC. Press Enter in the server window to stop it.

## Client setup

[Download the client routing kit](https://github.com/Blackreaphr/honkai-impact-3rd-private-server/releases/download/r067-fix1/honkai-impact-3rd-global-9.1-r067-client-mods.zip) · 357 KiB · unchanged from r067

Use this only if you need to prepare the three routing files. The kit checks data from the **HoYoPlay Global 9.1** build. It requires Python 3.10 or newer with the Windows `py` launcher and a separate compatible private client. Steam compatibility is unverified. The downloads do not include the game, a private runtime or certificate trust setup. Routing files alone cannot convert a stock installation.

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

The three files were reconstructed and matched the tested private resources byte for byte. The Guide helper passed offline tests. End-to-end login on a new installation remains unverified. Share only the original ZIP.

</details>

## If the game shows Connection Failure

| Last line in the server window | What to check |
| --- | --- |
| No request after startup | Confirm that the fixed server is running on the same PC and that you launched the intended private copy. |
| `200 GET /query_dispatch` only | Check that the window says **r067 fix 1**. The original r067 ZIP could return HTTP 200 with missing version data. |
| `200 GET /query_gateway` | The game reached the next step. Record the next failing path and status before changing anything else. |

When reporting a problem, include the game error, client version and last HTTP status and path. Leave out everything after `?`, account details and tokens. Share only the original download ZIPs. Extracted folders can contain private data.

## What works

**Fix 1** restores Global 9.1 dispatch data, the Americas region and PC resource information. The fresh ZIP and repaired server returned readable dispatch and gateway replies in local tests. The repaired copy also passed a restart. **Login on a new PC is still unverified.** Some game resources require internet access.

Earlier tests on an existing private profile reached Home, opened Toy House, checked shops and Supply, and verified several reward and save flows. A fresh server starts without that test roster or progress.

<details>
<summary>Gameplay results and earlier server checks</summary>

## What changed since r040

| Area | Verified result |
| --- | --- |
| Sign-in and Home | The regular r067 client reached Home. The server answered all 103 observed calls across 60 request types. The four SDK routes returned HTTP 200. The final check logged no unhandled requests or client exceptions. |
| Missions and Battle Pass | The BP Missions panel opened on first visit. Business Master opened Toy House and A Song for Every Dream Found opened the story recap. A Vanguard level 1 reward persisted exactly once across a copied-save restart. |
| Toy House | The regular game saved arcade entry, accepted movement and processed three board updates. Three separate copied starts reached the arcade without replaying the completed introduction. |
| Stores and Supply | Daily, Activity, Basic Currency and Event shops opened in the regular client. Memory Lane displayed all ten reward slots and the free first draw. Copied tests checked two outfit draws and an Armament ten-pull at 2,800 Crystals. |
| Stamina and rewards | The regular replenishment timer counted down. On a copy, consuming a potion refreshed the open panel. Isolated checks covered clock boundaries, stale-session rewards and duplicate claims. |

The r067 assembly passed 101 isolated checks and three copied-profile restarts. The original server ZIP separately passed a fresh database startup, four SDK requests, the Home notice page, a banner request and a clean shutdown. No external payment service or personal account is supplied.

## Earlier gameplay checks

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

Use the downloads at the top for installation. The ZIPs in the file list and GitHub’s automatic **Source code** downloads are for development and archival use.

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
