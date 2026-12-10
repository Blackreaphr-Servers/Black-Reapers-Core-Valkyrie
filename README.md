# Honkai Impact 3rd private server

Status as of **December 9, 2026**. The installed setup pairs the **Global 9.1 Americas Windows client** with local runtime **r040**, based on PemukulPaku, and a local MongoDB save. The normal Windows shortcut starts the stack and reuses the local login. The December 9 shortcut check reached the local login handshake.

## What works

| Area | Verified behavior |
| --- | --- |
| Roster and loadouts | The saved profile includes 104 verified battlesuit loadouts and 367 supported outfits. The client read back the added characters and their signature gear. All seven AstralOps and 13 ELFs in the supported roster were unlocked and checked in their native menus. |
| Elysian Realm and tutorials | Elysian Realm opens, the Mei intro trial loads, a signet can be selected, and movement works. Two repaired battlesuit tutorials accept combat input in their first lesson. Their guides and embedded demonstrations also opened in-game. |
| Universal Mirage | All four themes are configured with seven floors, first-clear rewards, and the Monday refill to 10 Invites. A native Roaring Palace F1 clear awarded the free Hoard and unlocked F2. Repeat runs and the refill passed isolated checks. |
| Superstring and Memorial Arena | A native Superstring Fringe clear saved a 6,000 score and paid a mission reward. Trophy settlement and promotion passed isolated tests. Memorial Arena exposes reusable team presets, persists difficulty and attempt progression, and passed isolated reward and replay checks. |
| Shops and Foundry | A copied save completed a native stigmata craft and test purchases in the core shops. Mirage, Dorm, Elysian, War Treasury, Armada, Asterite, Exchange, Logistics, Honey-Sweet and free Reserve Works have specific supported stock or flows. Reserve Works opens from Activity Shop. |
| Supply | The four dated Global 9.1 panels show matching artwork, and Equipment B shows Sea-Cleansing Floret and Aristophanes. r040 passed 78 isolated checks covering local draws, guarantee-inclusive rate targets, pity and rotation behavior, and rejection of stale-banner requests without charging. The native client showed the countdown and guarantee rules. |

## Gaps and unverified behavior

- Elysian Realm testing stopped at the intro trial. Full randomized runs, later-floor combat, results, and resuming a run remain unverified. The baseline pre-marks story stages, so ordinary story progression has no end-to-end verification.
- Supply weights are calibrated to published guarantee-inclusive rates. Retail per-pull odds and soft pity remain unknown. No live r040 pulls were made. The December 24 Americas cutoff is an estimate, and future banners need version-matched catalog entries.
- Native end-to-end confirmation remains open for Superstring trophy settlement, Memorial Arena payouts, tutorial lesson progression, and Mirage Quick LITE. Some event shop selectors and coupons, the native Battle Pass season, and the premium Battle Pass catalog remain outside current coverage.
- Other versions and regions, co-op, and playing with all external networking disabled remain unverified.

## Repository contents

The [custom server source archive](honkai-impact-3rd-r040-custom-source.zip) contains 39 C# files from r040 covering Supply, shops, Foundry, Mirage, Memorial Arena, Superstring, and team presets. [Source notes](SOURCE.md) document the baseline and verification. The full upstream server tree, game client, game assets, runtime binaries, saves, and credentials are separate from this archive.
