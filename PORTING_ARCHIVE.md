# RGB Blocks 1.3.1 — Legacy port engineering archive

Migrated on 2026-12-17 from the public development branch `rgb-blocks-legacy-compat-audit` in `sangkukzoa-ctrl/assets-human-only` at exact source tip `e46e5fe1a6a30ff7a75670511f4650830a71a8f6`. This is an engineering and testing archive, **not an open-source license grant or distribution release**. Rights remain with the original owner. Original private author archives and native production source ZIPs have not been exposed as public Git blobs. The owner manages actual distribution on Modrinth and CurseForge.

## What to read first

- [Exact functional port contract](rgb-blocks-compat/EXACT_131_PORT_CONTRACT.md)
- [Bounded military-grade pre-release gates](rgb-blocks-compat/MILSPEC_PRE_RELEASE_GATE_2026-11-18.md)
- [Long-form development and verification ledger](rgb-blocks-compat/PORT_STATUS.md)
- [Detailed source-first recovery checkpoint and acceptance history](rgb-blocks-compat/SESSION_RECOVERY_CHECKPOINT_2026-11-18.md)
- [Chisels & Bits live and remote bake issue](rgb-blocks-compat/BUGFIX_CNB_LIVE_AND_REMOTE_BAKE_2026-11-17.md)
- [Final acceptance evidence summary](migration-evidence/FINAL_ACCEPTANCE.md)
- [Source and workflow file manifest](migration-evidence/source-file-manifest.json)
- [Key job and step conclusions](migration-evidence/key-run-jobs.json)
- [Complete run index](migration-evidence/runs/) and [artifact index](migration-evidence/artifacts.json)
- [Historical unpublished handoff inventory](migration-evidence/draft-release-inventory.json)

## Source / reproducibility

190 files were imported with original Git blob hashes and file modes intact. This includes 64 recovered Java reference files, all native builders and test scripts, version locks and original test documentation. The recovered Java tree is a reference/history, not a substitute for the complete original author archives. The authoritative build procedure stages original private Fabric and NeoForge 26.1.2 source archives and ports using build_mc1211_fabric.py, build_mc1211_neoforge.py and build_mc1201_forge.py. Original 26.1.2 archives and final native source ZIPs remain owner's non-public materials; do not commit them, substitute public mod binaries, or grant a new license.

44 workflow YAML files are kept byte-for-byte in rgb-blocks-compat/archived-workflows/ rather than active .github/workflows, so archival import does not trigger builds or private releases. To resume development, intentionally restore appropriate workflows and privately provision owner inputs; review repository-specific URLs and draft tags in the code. Historical links can stop resolving when the old repository is cleaned. Retained machine-readable records preserve old IDs and conclusions locally.

## Project boundary

Use this repository for RGB Blocks engineering only. Do not place unrelated information, binaries or personal assets here. Do not use assets-human-only for automated builds. Avoid rerunning acceptance just to reproduce a release already independently published by the owner.
