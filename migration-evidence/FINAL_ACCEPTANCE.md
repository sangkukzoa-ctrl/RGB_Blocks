# Final legacy-port acceptance — 2026-12-17 archive

## Target environments

| Minecraft | Loader | Java | Chisels & Bits | Renderer | Shader loader |
|---|---|---|---|---|---|
| 1.21.1 | NeoForge 21.1.265 | 21 | 21.1.32 | Sodium 0.6.13 | Iris 1.8.12 |
| 1.20.1 | Forge 47.4.28 | 17 | 20.1.20 | Embeddium 0.3.31 | Oculus 1.8.0 |

Complementary Unbound and Reimagined r5.9.3; genuine dedicated multiplayer, integrated singleplayer and independent LAN guest; standalone without optional mods.

## Acceptance policy

Require functional parity to original RGB Blocks 1.3.1: 16,687 colors, 50,061 Normal/Glow/Glass blocks, original creative variants and two tools, AUTO/MANUAL/dirty Bake, radius 4–256 and ALL scope, per-dimension source/persistence, Chisels & Bits mixed 16×16×16 microbits, real colored lighting, occlusion and transparent geometry. Actual clients and real server processes, not synthetic stubs or just startup. Test oracle checks light values and real baked-model quads, block bits, negative ghost light and fatal errors. Distinguish CI failure, cancellation and skip from real game failure or success.

## 22 distinct real-game gates

| Gate | Old run ID(s) | Verified result |
|---|---|---|
| Live after-login C&B edits and distant repeated Bake stress, two players, both loaders | 45427869887 | 4/4 jobs success |
| Seeded chaos, two independent seeds per loader, true peer JVM restart | 45427869736 | 4/4 jobs success |
| Standalone dedicated without optional mods | 45435834958 | 2/2 |
| Standalone GUI without optional mods | 45435835132 | 2/2 |
| Real integrated singleplayer | 45435835204, 45435835438 | 2/2 |
| Same-world dedicated server restart and reconnect | 45435835349, 45435835205 | 2/2 |
| Nether/Overworld separate RGB state | 45435835165, 45435835341 | 2/2 |
| Reimagined mixed C&B actual rendering | 45435835262, 45435835184 | 2/2 |
| Genuine integrated host + independent LAN guest | 45450046102, 45450046213 | 2/2 |

The 8 core gates ran at 48e776a1014004bca77b68a5e5e38feb133d5594. The 12 later gameplay gates ran at 58255e85bb6bc2ee375296807718cbbb742b6e9c. The LAN gates passed before final packaging. These are staged acceptance results, not a claim each test was rerun on the packaging SHA. See recovery checkpoint for exact chain and regressions.

### Chaos and distance details

The test contract requires four rounds of 64 hostile operations, plus 96 rapid Bake requests per loader, two independent seeds, real clients, material/color ABA churn, peer restart and ghost-light negative checks. Code provides far-separated sites; server view distance 3/client render distance 2, near/far teleports around 133 blocks, rapid distant bake sites 131 blocks apart, explicit unload/return excursion 255 blocks. Client-side chunk unload/reload deliberately exercised; far chunks may be force-loaded server-side, so do not characterize every teleport as physical server-side chunk unloading. Preserve actual geometry oracle independently of light oracle. See cnb_chaos_choreography.py and test_mc12*_*_two_clients.py for exact implementation.

### LAN actual positive evidence (prior engineering ledger)

Neo both host/guest: 4095 bits, 32 actual baked quads, C&B RGB 15,7,9; Forge both host/guest: 4095 bits, 36 actual baked quads, C&B RGB 15,7,9. Both report direct RGB 1,6,15 and neighboring RGB 170,85,238; matching world IDs, screenshots, zero missing models/fatal errors. 8 manual bakes each.

### Production and packaging

45439961168: both native production audit jobs success; ledger records 33,379 original PNG/language/palette files byte-identical and 16,687 palette colors / 50,061 models. Historical first draft handoff 45452523522 failed during upload; two Windows jobs skipped, not interpreted as failed game validation. Final handoff 45454156944 at e46e5fe1a6a30ff7a75670511f4650830a71a8f6: both native build/packaging jobs and both actual Windows server jobs completed success. Original drafts included Windows verification JSON for both loaders. Release-asset names, exact sizes and SHA-256 digests are in draft-release-inventory.json. Owner later confirmed release and directly published via Modrinth and CurseForge.

## Historical CI inventory (at migration)

1363 runs: 711 success, 266 failure, 33 cancelled, 353 skipped. These counts are workflow-level history, **not** a quality score or total actual gameplay tests. 419 visible artifact records include size, digest where available, and original run IDs. Artifact ZIPs and complete raw logs are deliberately not duplicated into the public archive. The detailed historical markdown documents retain original diagnostic facts, and key-run-jobs.json retains live GitHub job/step results retrieved before cleanup. No claim of byte-exact raw log retention or actual final full native source ZIP retention in this public repo.

## Reproduction requirements

Keep source archives strictly private. For new changes rerun affected tests and dependent matrix; do not rely on previous green outcomes after material runtime change. Do not publish artifacts from this archive automatically.
