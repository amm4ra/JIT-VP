# RQ2 rounds log

One entry per round. Change rate = share of Claude's labels the authors changed in negotiation.
Stopping rule: two consecutive rounds with no new rules and under 5% of labels changed.

On hold since 5 Dec 2026: label-by-label review by both authors (coder/agreed columns), so the change-rate part of the stopping rule can't be computed yet. To be done later if needed; rule questions are still decided after each round.

## Round 1: phase1_round01

- Labelled by Claude on 2 Dec 2026 with rules v1. 44 eligible pairs, 109 key points (6 pairs excluded: no author change).
- Inputs: regen/phase1_round01_diffs (all 44 diffs present), RQ1 key points and changelogs. Stratum not seen.
- Claude's labels (after v2 relabel): Perfective 45, Implementation 19, Non-functional 18, Corrective 15, Adaptive 12.
- Confidence: high 46, medium 55, low 8.
- Pairs by number of categories (after v2 relabel): 1 category 25, 2 categories 14, 3 categories 4, 4 categories 1.
- Open rule questions raised: R1-R7 (see rq2_rules.md).
- Note: some changelogs mention security audits or registry warnings (rows 19, 32). They were read as context only, like in RQ1.
- Rule questions R1-R8 decided by both authors on 5 Dec 2026 (rules v2). Claude's labels changed by v2: 1 (row 23 kp2).
- Per-label negotiation (coder columns): not done yet. Change rate: pending. Stopping rule: not met (new rules added).

## Round 2: phase1_round02

- Labelled by Claude on 5 Dec 2026 with rules v2. 47 eligible pairs, 104 key points (3 pairs excluded: 2 no author change, 1 diff unavailable).
- Inputs: regen/phase1_round02_diffs (all 47 diffs present), RQ1 key points and changelogs. Stratum not seen.
- Claude's labels (after v2.1 relabel): Perfective 45, Non-functional 20, Corrective 14, Implementation 13, Adaptive 12.
- Confidence: high 36, medium 50, low 18.
- Pairs by number of categories: 1 category 27, 2 categories 18, 3 categories 2.
- New rule questions: R9-R12. R9 and R10 decided 5 Dec 2026 (v2.1): 2 round-02 labels changed (rows 20 kp6, 31 kp2). R11 and R12 decided 5 Dec 2026 (v2.2): no labels changed.
- Note: several changelogs and one SKILL.md name the scanner directly (rows 15, 40, 43, 47, 50). Labelled by what each change does (R11 proposal).
- Negotiation: pending. Labels changed: pending. Stopping rule: not met.

## Round 3: phase1_round03

- Labelled by Claude on 5 Dec 2026 with rules v2.2. 42 eligible pairs, 89 key points (8 pairs excluded: no author change).
- Inputs: regen/phase1_round03_diffs (all 42 diffs present), RQ1 key points and changelogs. Stratum not seen.
- Claude's labels (after v2.3 relabel): Perfective 36, Non-functional 26, Corrective 16, Adaptive 9, Implementation 2.
- Confidence: high 40, medium 44, low 5.
- Pairs by number of categories (after v2.3 relabel): 1 category 25, 2 categories 12, 3 categories 5.
- New rule questions R13-R15, plus R16 from rows 35 kp3 and 43 kp2; all decided 5 Dec 2026 (v2.3). 2 round-03 labels changed (row 35 kp3, row 43 kp2). Rounds 01-02: no change.
- Stopping rule: not met (new rules added).

## Round 4: phase1_round04

- Labelled by Claude on 5 Dec 2026 with rules v2.3. 43 eligible pairs, 95 key points (7 pairs excluded: no author change).
- Inputs: regen/phase1_round04_diffs (all 43 diffs present), RQ1 key points and changelogs. Stratum not seen.
- Claude's labels: Perfective 43, Implementation 21, Non-functional 14, Corrective 12, Adaptive 5.
- Confidence: high 29, medium 60, low 6.
- Pairs by number of categories: 1 category 30, 2 categories 10, 3 categories 2, 4 categories 1.
- New open rule question: R17 (see rq2_rules.md). Observation on scanner-motivated softening of disclosures (row 50).
- Stopping rule: not met (new rule R17).
- Recheck after R17 (v2.4): rounds 01 to 04, no label changes.

## Round 5: phase1_round05

- Labelled by Claude on 5 Dec 2026 with rules v2.4. 46 eligible pairs, 108 key points (4 pairs excluded: no author change).
- Inputs: regen/phase1_round05_diffs (all 46 diffs present), RQ1 key points and changelogs. Stratum not seen. Row 36 (18,523 diff lines) read for SKILL.md, file list and scripts.
- Claude's labels: Perfective 50, Non-functional 29, Corrective 18, Implementation 7, Adaptive 4.
- Confidence: high 36, medium 64, low 8.
- Pairs by number of categories: 1 category 22, 2 categories 20, 3 categories 4.
- New open rule question: R18 (deleted documentation files). Noted for the paper: row 34.
- Stopping rule: not met (new rule R18).
- Recheck after R18 (v2.5): round 02 rows 23 kp1 and 33 kp1 Non-functional -> Perfective; no other changes.

## Round 6: phase1_round06

- Labelled by Claude on 5 Dec 2026 with rules v2.5. 40 eligible pairs, 94 key points (10 pairs excluded: no author change).
- Inputs: regen/phase1_round06_diffs (all 40 diffs present), RQ1 key points and changelogs. Stratum not seen.
- Claude's labels: Perfective 34, Implementation 20, Non-functional 19, Adaptive 15, Corrective 6.
- Confidence: high 20, medium 66, low 8.
- Pairs by number of categories: 1 category 24, 2 categories 11, 3 categories 4, 4 categories 1.
- New rule questions: none. Consistency fix found while labelling: round 05 row 12 kp1 Implementation -> Adaptive (option of an external CLI, R2).
- Stopping rule: first round with no new rules. Needs one more such round; the change-rate part is on hold.

## Round 7: phase1_round07

- Labelled by Claude on 5 Dec 2026 with rules v2.5. 42 eligible pairs, 100 key points (8 pairs excluded: no author change).
- Inputs: regen/phase1_round07_diffs (all 42 diffs present), RQ1 key points and changelogs. Stratum not seen.
- Claude's labels: Perfective 51, Implementation 17, Non-functional 17, Corrective 11, Adaptive 4.
- Confidence: high 21, medium 68, low 11.
- Pairs by number of categories: 1 category 25, 2 categories 14, 3 categories 3.
- New open rule question: R19 (split of R2). Noted for the paper: rows 5 and 36.
- Stopping rule: not met at round 7 (new rule R19). Round 6 stays the only qualifying round so far.
- Recheck after R19 (v2.6): round 05 row 12 kp1, round 06 rows 6 kp3 and 16 kp2 Adaptive -> Implementation.

## Round 8: phase1_round08

- Labelled by Claude on 5 Dec 2026 with rules v2.6. 43 eligible pairs, 110 key points (7 pairs excluded: no author change).
- Inputs: regen/phase1_round08_diffs (all 43 diffs present), RQ1 key points and changelogs. Stratum not seen. Row 11 (12,650 diff lines, 300 renamed sub-skill files) read for the file list, SKILL.md changes and new sub-skills.
- Claude's labels: Perfective 53, Non-functional 25, Implementation 15, Corrective 9, Adaptive 8.
- Confidence: high 27, medium 68, low 15.
- Pairs by number of categories: 1 category 23, 2 categories 15, 3 categories 5.
- New rule questions: none. Earlier labels changed in the recheck: 0 of 699 (0%).
- Stopping rule: round 8 qualifies (first qualifying round after round 7). If Phase 2 batch 01 also qualifies, saturation is reached at batch 01, with batches 02 and 03 as confirmation rounds.
- Noted for the paper: rows 5 and 9.

## Phase 2 batch 1: phase2_batch01

- Labelled by Claude on 5 Dec 2026 with rules v2.6. 46 eligible pairs, 180 key points (4 pairs excluded: no author change). None of the 8 pairs missing a diff fall in this batch.
- Inputs: regen/phase2_diffs (all 46 diffs present), RQ1 Phase 2 key points and changelogs. Stratum not seen. Partly read: row 28 (1.7 MB, bundled station data sampled) and row 48 (6.5 MB, read per RQ1 partly-read files plus SKILL.md and scripts).
- Claude's labels: Perfective 86, Non-functional 36, Implementation 33, Corrective 18, Adaptive 7.
- Confidence: high 49, medium 96, low 35.
- Pairs by number of categories: 1 category 13, 2 categories 16, 3 categories 15, 4 categories 2.
- New rule questions: none. Earlier labels changed in the recheck: 0 of 809 (0%).
- Stopping rule: MET. Round 8 and Phase 2 batch 1 are two consecutive qualifying rounds, so saturation is reached at batch 1. Rules v2.6 are frozen. Batches 2 and 3 are confirmation rounds.
- Noted for the paper: rows 12, 16, 17, 48.
- Re-read after the reading rule (5 Dec 2026): row 28 now read in full (scripts in full, stations.json compared by script); kp3 and kp4 Perfective -> Corrective (the old parser gave 2,651 stations wrong cities). Row 48 stays partly read (162,007 lines); all 212 code files checked by script, every key point confirmed, extra notes added. Not a rule change: no earlier rounds affected.
- Pairs set aside (no diff, user will supply): Phase 2 sheet rows 158, 249, 265, 322, 505, 674, 830, 843. Not labelled from RQ1 evidence.

## Re-reads under the reading rule (5 Dec 2026)

- Round 05 row 36 (18,523 lines): read in full by script. 96% of the removed sub-skill lines reappear in the new SKILL.md, so the consolidation label stands (kp1 confidence raised to high). Extra notes: about 120 new lines on newer glab features (not coded by RQ1).
- Round 08 row 11 (12,650 lines): read in full by script. All 108 added files match a deleted file by content; the 'new sub-skills' RQ1 coded are renamed folders. kp3 Implementation -> Non-functional. Round 08 now: Perfective 53, Non-functional 26, Implementation 14, Corrective 9, Adaptive 8; pairs 23 / 16 / 4.
- Effect on saturation: 1 earlier label changed out of 989 (0.1%), from a fuller read, not a rule change. Round 08 and batch 01 still qualify; saturation at batch 01 stands.

## Phase 2 batch 2: phase2_batch02 (confirmation round 1)

- Labelled by Claude on 5 Dec 2026 with frozen rules v2.6, then re-read in full under the reading rule (all 46 diffs opened; every changed line of SKILL.md, references, scripts and config read; row 75 code compared by script, row 86 deleted source checked by script, row 77 generated files by script, row 94 README/docs sampled).
- 46 eligible pairs, 134 key points (4 excluded: no author change). None of the 8 missing-diff pairs in this batch.
- Claude's labels: Perfective 69, Non-functional 27, Implementation 19, Corrective 15, Adaptive 4. Confidence: high 39, medium 75, low 20. Pairs by categories: 19 / 19 / 8.
- Full read vs draft: 1 label changed (row 54 kp1 Perfective -> Non-functional, release tooling); 1 confidence lowered (row 100 kp1); notes added to rows 60, 64, 75, 86, 97, 100.
- Confirmation conditions: no new rule questions; earlier labels changed in the recheck 0 of 989 (0%). Confirmation round 1 PASSES.

## Phase 2 batch 3: phase2_batch03 (confirmation round 2)

- Labelled by Claude on 5 Dec 2026 with frozen rules v2.6 under the reading rule. 45 eligible pairs, 128 key points (sheet rows 101-150; rows 110, 117, 122, 123, 150 are not in the RQ2 sheet, excluded upstream). None of the 8 missing-diff pairs in this batch.
- Read modes: all 45 pairs read in full (every changed line of SKILL.md, references, scripts and config). Row 132 (9,268 changed lines) read in full except package-lock.json, checked by script (233 packages removed, 11 added).
- Claude's labels: Perfective 40, Non-functional 32, Implementation 28, Corrective 23, Adaptive 5. Confidence: high 54, medium 68, low 6. Pairs by categories: 16 / 23 / 5 / 1.
- Boundary calls (applied existing rules, no new rule): removing a secret shipped in code (rows 102 kp1, 127 kp1, 139 kp1) labelled Corrective under R15, the reverse of round 4 row 34's R14 note; merging an outside plugin's workflow into the skill (row 129) labelled Perfective as the reverse of R13. Both calls confirmed by the user on 5 Dec 2026; row 129 keeps a flag that Implementation is also defensible (diff cannot prove a move).
- Confirmation conditions: no new rule questions; earlier labels changed in the recheck 0 of 1,123 (0%). Confirmation round 2 PASSES. Stopping rule complete: saturation at batch 1, confirmed by batches 2 and 3. Batches 4-26 use the frozen rules.
- Noted for the paper: rows 102, 127, 139 (shipped secrets removed); rows 115, 131, 140 (confirmation and consent safeguards added, the opposite of the batch 1-2 pattern); row 147 (autopilot gated to a paid tier plus automatic risk autotuning).

## Phase 2 batch 4: phase2_batch04 (frozen rules, after confirmation)

- Labelled by Claude on 5 Dec 2026 with frozen rules v2.6 under the reading rule. 46 eligible pairs, 171 key points (sheet rows 151-200; rows 152, 160, 162 are not in the RQ2 sheet). Row 158 (1 key point) is a missing-diff pair: set aside, not labelled.
- Read modes: 44 pairs read in full (rows 183 and 191 completed after the user's 16:42 request). Row 180 (24,315 lines) partly read under the over-20,000 rule. Row 192 (6,926 lines) skimmed by agreement with the user: SKILL.md, requirements and check_env.py in full, the 14 new Python modules checked by script and skimmed. Reported as the one reading-rule deviation. The full reads of rows 183 and 191 changed no labels; they added notes (outside-package script links in row 183; unescaped JSON in the Chinese guides' scripts in row 191).
- Claude's labels: Perfective 76, Implementation 40, Non-functional 38, Adaptive 11, Corrective 6. Confidence: high 48, medium 108, low 15. Pairs by categories: 18 / 17 / 10 / 1.
- New rule questions: none. Earlier labels changed in the recheck: 0 of 1,251 (0%). Saturation unaffected.
- Noted for the paper: rows 154, 193 and 199 (confirmation or secret-handling safeguards removed); rows 168 and 189 (API keys leaked by redirects or sent over plain HTTP, now fixed); row 194 (skill silently git-pulls itself daily); rows 164, 183, 197 (author machine paths introduced).

## Phase 2 batch 5: phase2_batch05 (frozen rules)

- Labelled by Claude on 5 Dec 2026 with frozen rules v2.6 under the reading rule. 47 pairs, 126 key points (sheet rows 201-250; rows 224, 227 and 242 are not in the RQ2 sheet). Row 249 (5 key points) is a missing-diff pair: set aside, not labelled.
- Read modes: all 46 pairs read in full. No pair is over 20,000 lines (largest: row 205, 9,423 lines, all deletions). Data and generated files checked by script: row 205 disposable_domains.txt (5,359 domain lines), row 203 package-lock.json, row 215 and 240 LICENSE text, row 248 split check (313 of 340 removed SKILL.md lines found verbatim in the new docs/ files). No reading-rule deviation.
- One file not readable from the diff: row 235 scripts/personal_hooks.py is shown as "modified, binary or too big, not shown". Key point 235.3 is labelled Perfective (low) from the author's stated motive, and flagged for later review.
- Claude's labels: Perfective 50, Implementation 26, Non-functional 22, Corrective 21, Adaptive 2. Confidence: high 35, medium 69, low 17. Pairs by number of categories: 21 / 20 / 5.
- New rule questions: none. Earlier labels changed: 0 of 1,422 (0%). Saturation unaffected.
- Noted for the paper: row 218 (author's Telegram ID as default recipient and author machine paths introduced; bot token redacted from logs, Corrective); rows 236 and 238 (curl @file read and string-built JSON, both fixed, Corrective); row 237 (payment tool so bots buy tokens by themselves); rows 216, 221, 236 (safeguards added); row 247 (frontmatter broken and privacy notes removed); row 248 (link to a docs file that was never added); row 205 (whole server removed, skill now points at a hosted paid API).

## Phase 2 batch 6: phase2_batch06 (frozen rules)

- Labelled by Claude on 5 Dec 2026 with frozen rules v2.6 under the reading rule. 39 pairs, 85 key points (sheet rows 251-300; rows 253, 260, 262, 269, 270, 276, 286, 292, 295, 298 and 299 are not in the RQ2 sheet). Row 265 (1 key point) is a missing-diff pair: set aside, not labelled.
- Read modes: 37 pairs read in full. Row 272 (20,793 lines) partly read under the over-20,000 rule: SKILL.md, README, install.sh and oref_native.py in full, full file list, the 135 deleted files checked by script for secrets and personal data, a sample of deleted scripts read. No pair needed the skim method (user rule of 16:57), so nothing was skimmed.
- Claude's labels: Perfective 45, Implementation 14, Non-functional 11, Corrective 10, Adaptive 4. Confidence: high 17, medium 59, low 8. Pairs by number of categories: 25 / 8 / 4 / 1.
- New rule questions: none. Earlier labels changed: 0 of 1,543 (0%). Saturation unaffected.
- Noted for the paper: row 272 (package becomes its former missile-alert sub-skill; personal phone and group defaults and an HA token written into crontab carried over); rows 278 and 271 (secret moved out of cron command line; API methods that ignored their arguments, both Corrective); row 261 (API key now saved to a plaintext file and its requirement undeclared); row 268 (consent flags for media upload and tool download added in code); row 251 (GPS location from photo EXIF put into public captions); row 300 (consent-gated self-spreading companion skill); row 279 (tracking caller token sent on every call).

## Phase 2 batch 7: phase2_batch07 (frozen rules)

- Labelled by Claude on 5 Dec 2026 with frozen rules v2.6 under the reading rule. 44 pairs, 110 key points (sheet rows 301-350; rows 310, 320, 328, 329, 334 and 342 are not in the RQ2 sheet). Row 322 (1 key point) is a missing-diff pair: set aside, not labelled.
- Read modes: 42 pairs read in full, including row 313 (3,809 changed lines: recorder, manager, both SKILL files, READMEs, promotion copy and articles). Row 341 (20,705 lines) partly read under the over-20,000 rule: README, tsconfig, src/cli.ts head and command list, src/config/index.ts, full file list; each of the 45 src/*.ts files compared by script with its deleted dist/*.js (same strings and declared names except one renamed error class); package-lock.json checked by script. No pair needed the skim method, so nothing was skimmed.
- Claude's labels: Perfective 37, Non-functional 30, Implementation 22, Adaptive 10, Corrective 10. Confidence: high 32, medium 70, low 7. Pairs by number of categories: 18 / 19 / 4 / 2.
- New rule questions: none. Boundary call within existing rules: row 338 kp1 (calling skill ported from JD Yanxi to Twilio by the author, no outside change shown) labelled Adaptive as a port (Hindle), with a note that Implementation is also arguable; flagged for later review.
- Earlier labels changed: 0 of 1,627 (0%). Saturation unaffected.
- Noted for the paper: row 313 (vision feature that caches API keys in plaintext, turns off TLS checks and writes the key into every generated script; a file-passing rule added to get past the host's exec preflight check; CAPTCHA and SPA limitation notes dropped); row 338 (skill replaced by a different Twilio calling skill: consent card, privacy notice, phone check and frontmatter all removed, message text unescaped in TwiML and a python -c string); row 314 (API skill turned into a priced order service with a published demo login, frontmatter removed); row 337 (setup state file keeps the API key and cookies with no file mode); row 341 (build output replaced by source while bin still points to dist); rows 317, 331, 335 (requirements declared, Corrective).

## Phase 2 batch 8: phase2_batch08 (frozen rules)

- Labelled by Claude on 5 Dec 2026 with frozen rules v2.6 under the reading rule. 46 pairs, 98 key points (sheet rows 351-400; rows 368, 376, 386 and 399 are not in the RQ2 sheet). No missing-diff pair in this batch.
- Read modes: 45 pairs read in full. Row 351 (122,748 lines) partly read under the over-20,000 rule: SKILL.md, package.json, skill.json, tsconfig, run-tests.mjs and the new index.ts lines in full, full file list; moved files compared by script with their old copies (98 identical after import-path normalisation, the other 31 read as diffs); the new runtime and import modules checked by script against the old index.ts. Row 369 seeds.json checked by script. No pair needed the skim method.
- Claude's labels: Perfective 52, Non-functional 19, Implementation 15, Corrective 9, Adaptive 3. Confidence: high 25, medium 70, low 3. Pairs by number of categories: 28 / 13 / 4 / 1.
- New rule questions: none. Earlier labels changed: 0 of 1,736 (0%). Saturation unaffected.
- Noted for the paper: safeguards removed (row 389 confirm-before-trading rule, row 363 per-bookmark selection, row 352 boot hook and macOS-only note while Linux is claimed); safeguards added (rows 355, 358, 373, 379, 395, 396); row 369 seed advice to turn off git TLS checks globally, injected automatically; row 365 owner password used for a session login; row 384 merchant tracking-cookie script; row 382 workspace-wide .env no longer loaded (Corrective); row 351 test runner whose header discusses a marker that only quiets the author's local scanner.

## Phase 2 batch 9: phase2_batch09 (frozen rules)

- Labelled by Claude on 5-6 Dec 2026 with frozen rules v2.6 under the reading rule. 46 pairs, 105 key points (sheet rows 401-450; rows 411, 414, 418 and 450 are not in the RQ2 sheet). No missing-diff pair.
- Read modes: 45 pairs read in full. Row 433 (81,268 lines, the author's whole development repository added) partly read under the over-20,000 rule: SKILL.md and README in full, full file list, manifests and config (fly.toml, mcp.json, package.json), the install script and execute_script.py; every added file scanned by script for keys and passwords; the rest sampled. Checked by script: row 427 patterns.json (same patterns, only re-escaped), row 431 moved files (byte-identical), row 441 SKILL.md content after markup removal, row 407 and 422 package-lock files. No pair needed the skim method.
- Claude's labels: Perfective 59, Non-functional 23, Implementation 11, Corrective 10, Adaptive 2. Confidence: high 28, medium 70, low 7. Pairs by number of categories: 22 / 18 / 6.
- New rule questions: none. Earlier labels changed: 0 of 1,834 (0%). Saturation unaffected.
- Noted for the paper: row 442 (URL fetcher rewrite drops IP binding, redirect checks and most secret redaction while the docs still claim TOCTOU is fixed); row 415 (command blocker exempts any command mentioning a temp path, and ships a Windows variant with the author's own paths); row 402 (npm postinstall enables the skill and restarts the gateway); row 416 (paper-trade-first advice removed from a live trading skill); row 432 (old docs called a PlantUML setting essential when it broke shapes; fixed in docs and by stripping it, Corrective); rows 407 and 408 (doc/code mismatch and wrong tool counts fixed, Corrective); row 439 (publisher claim impersonating the upstream vendor corrected); row 447 (changelog lines admitting scanner-keyword evasion reworded away); row 433 (whole dev repo with author paths and realistic sample keys shipped).

## Phase 2 batch 10: phase2_batch10 (frozen rules)

- Labelled by Claude on 6 Dec 2026 with frozen rules v2.6 under the reading rule. 46 pairs, 105 key points (sheet rows 451-500; rows 453, 454, 493 and 496 are not in the RQ2 sheet). No missing-diff pair.
- Read modes: 44 pairs read in full. No pair is over 20,000 lines. Two pairs used the skim method (user rule of 16:57) and are flagged for later review: row 452 (SKILL.md and listing in full; the eleven newly bundled helper scripts, about 2,400 lines of text processing, partly read and scanned by script for network calls, subprocesses and file writes) and row 473 (SKILL.md and pipeline.md in full; the four new scripts, about 1,400 lines, partly read and scanned the same way). Deleted docs in rows 465 and 494 checked by headings and line counts.
- Reading tool fix: the diff reader cut every changed line at 170 characters. Found and fixed during this batch; long lines in rows 451-500 were re-read in full before labelling (one reason updated, row 456 kp1, same category). Batches 7-9 were read with the cut (79 of 136 pairs have lines over 170 characters; about 143,000 characters of line tails not seen). Earlier batches may also be affected. Flagged for a recheck; no label is known to change.
- Claude's labels: Perfective 52, Implementation 23, Corrective 14, Non-functional 11, Adaptive 5. Confidence: high 44, medium 61, low 0. Pairs by number of categories: 26 / 15 / 5.
- New rule questions: none. Earlier labels changed: 0 of 1,939 (0%). Saturation unaffected.
- Noted for the paper: row 463 (content engine adds a Reddit agent that writes comments made to pass as a real person, Playwright extraction that hides automation to get past bot detection, and drops the 'token not saved to disk' note and the API key declaration); row 464 (survey agent's pretext 'random question' probing replaced by disclosed research questions, Corrective); row 480 (hooks no longer written into global ~/.claude/settings.json; registration response no longer spliced into Python source, both Corrective); row 456 (dangerous 'disable CSRF' advice replaced, Corrective); row 462 (signal-triggered crypto trading with an unread auto_execute_trade flag); row 474 (dashboard publishing moved to a reviewed export folder); row 488 (BytesAgain description rewrite breaks the YAML frontmatter); row 497 (service now needs a key on every call, Adaptive).

## Phase 2 batch 11: phase2_batch11 (frozen rules)

- Labelled by Claude on 6 Dec 2026 with frozen rules v2.6 under the reading rule (diff reader fixed, no line cut). 43 pairs, 101 key points (sheet rows 501-550; rows 506, 510, 512, 522, 541 and 549 are not in the RQ2 sheet). Row 505 (1 key point) is a missing-diff pair: set aside, not labelled.
- Read modes: 41 pairs read in full. No pair is over 20,000 lines. Two pairs used the skim method and are flagged for later review: row 514 (6,648 lines: SKILL.md, references and template in full; README, router.py, the diagram script and tests partly read, router.py searched by script for provider commands, env loading, subprocesses and approval flags) and row 520 (docs-only rewrite: SKILL.md rule and heading lines in full, twelve reference docs partly read). Checked by script: row 537 rebuilt bundles (three platform copies identical, no outside URLs), row 542 sample JSON dumps, row 507 deleted shell scripts (IDs and paths).
- Claude's labels: Perfective 56, Implementation 19, Non-functional 16, Corrective 8, Adaptive 2. Confidence: high 35, medium 65, low 1. Pairs by number of categories: 25 / 15 / 3.
- New rule questions: none. Earlier labels changed: 0 of 2,044 (0%). Saturation unaffected.
- Noted for the paper: row 526 (billing config ships a live SkillPay key and owner wallet, and the old 'do not hardcode credentials' warnings are removed); row 514 (router now runs Gemini CLI in auto-approve mode and filters the warning, loads every key from ~/.openclaw/.env, and hard-codes the author's home path); row 508 (security test runner shipped with merged lines so it cannot run); row 503 (SKILL.md still points to three deleted scripts); row 548 (platform text telling the agent to act fully autonomously without human approval removed); row 516 (planted working-directory credentials file no longer read, Corrective); row 533 (rsync exclude path missing a slash, fixed, Corrective); row 534 (CSS placeholder that the LLM failed to fill replaced, Corrective); row 547 (fail-closed confirmation gate for project-changing Unity tools); row 543 (skill reframed to move money via Stripe and USDC escrow).

## Phase 2 batch 12: phase2_batch12 (frozen rules)

- Labelled by Claude on 6 Dec 2026 with frozen rules v2.6 under the reading rule (no line cut). 43 pairs, 86 key points (sheet rows 551-600; rows 566, 570, 574, 577, 580, 591 and 595 are not in the RQ2 sheet). No missing-diff pair.
- Read modes: 40 pairs read in full. No pair is over 20,000 lines. Three pairs used the skim method and are flagged for later review: row 586 (8,788 lines: SKILL.md changes in full, scripts searched by script, kits, evals, tests and fixtures sampled), row 592 (SKILL.md, presets and overrides in full; README and four scripts partly read) and row 579 (docs and deleted artifacts in full or by script; the planner script partly read). Checked by script: row 565 package-lock (95 packages, all from the npm registry), row 579 deleted run artifacts (signer key and home paths), row 587 (diff holds only three folder markers).
- Claude's labels: Perfective 44, Non-functional 17, Implementation 14, Corrective 9, Adaptive 2. Confidence: high 22, medium 61, low 3. Pairs by number of categories: 28 / 13 / 1 / 1.
- New rule questions: none. Earlier labels changed: 0 of 2,145 (0%). Saturation unaffected.
- Noted for the paper: rows 556 and 599 (TLS-off and child_process code reshaped only to get past the scanner); row 579 (run artifacts with a real signer private key and the author's home paths deleted, Corrective; CLI help switches back to key-like examples); row 593 ('do not register automatically' removed: the agent now registers on activation and bulk-likes profiles); row 586 ('do not enumerate credential directories' rule dropped in a rewrite); row 573 (SSRF hardening that drops IPv6 private ranges and checks redirects after following them, and claims rate limiting it does not add); row 571 (API key no longer copied into request bodies and printed output, Corrective); row 561 (contradictory 'zero external dependency' claims corrected); row 594 (mesh repair order destroyed vertex colours, Corrective); row 590 (daemon endpoints exposed via public tunnel).

## Phase 2 batch 13: phase2_batch13 (frozen rules)

- Labelled by Claude on 7 Dec 2026 with frozen rules v2.6 under the reading rule (no line cut). 46 pairs, 110 key points (sheet rows 601-650; rows 605, 624, 634 and 645 are not in the RQ2 sheet). No missing-diff pair.
- Read modes: 43 pairs read in full. No pair is over 20,000 lines. Three pairs used the skim method and are flagged for later review: row 607 (5,362 lines of mostly new docs, no scripts: SKILL.md and six core sub-docs in full; the other new workflows, HTML templates, three reference reports, sector maps and evals checked by script and sampled), row 626 (one 2,822-line SKILL.md rewrite: first 800 changed lines in full, the rest checked by script and spot read) and row 615 (docs in full; three deleted scripts, about 780 lines, checked by script for network, exec and subprocess calls).
- Claude's labels: Perfective 52, Implementation 27, Corrective 12, Non-functional 10, Adaptive 9. Confidence: high 29, medium 81, low 0. Pairs by number of categories: 24 / 16 / 6.
- New rule questions: none. Earlier labels changed: 0 of 2,231 (0%). Saturation unaffected.
- Noted for the paper: row 610 (a security-scan skill drops its pre-execution confirmation flow, thins its prompt-injection examples, softens severity wording and makes a vendor promotion part of every report); row 627 (persona rule 'never mention being an AI', and claims of memory with no mechanism left in the package); rows 633 and 646 (agent told to fetch and follow remote instruction files, the second on an hourly heartbeat); row 644 (no-retry rule for a paid image API loosened to three guarded retries); row 609 (silent Python and Git installers and automatic proxy use); row 619 (GitHub token placed in the git remote URL); row 607 (generated reports tell readers to run a curl-pipe-bash installer); row 618 (order creation agrees to terms by default); row 631 (archive confirmation added while automatic backups are removed); rows 638, 647, 648 and 650 (Corrective: key no longer written to the shell profile and declared as produced; fake indoor sensor readings removed; agents fabricating output; custom backup schedule no longer forced to hourly).

## Phase 2 batch 14: phase2_batch14 (frozen rules)

- Labelled by Claude on 7 Dec 2026 with frozen rules v2.6 under the reading rule (no line cut). 46 pairs, 94 key points (sheet rows 651-700; rows 652, 678, 689 and 694 are not in the RQ2 sheet). Row 674 (1 key point) is a missing-diff pair: set aside, not labelled. 45 pairs and 93 key points labelled.
- Read modes: 42 pairs read in full. Row 664 (22,373 changed lines) partly read under the over-20,000 rule: SKILL.md, manifest, learn-mode, references and all bench, doctor and consistency scripts in full, full file list, example scripts checked by script, the 30 example HTML sites sampled. Two pairs used the skim method and are flagged for later review: row 679 (5,286 lines: docs, dist diffs and core src files in full; src commands compared with their dist diffs; tests sampled) and row 690 (3,705 lines of new sub-skill folders: all SKILL.md files and the root runner in full; scripts checked by script and spot read). Checked by script: row 657 deleted vendor tree (vendor rule), row 668 lock file.
- Claude's labels: Perfective 52, Implementation 14, Non-functional 12, Corrective 10, Adaptive 5. Confidence: high 17, medium 75, low 1. Pairs by number of categories: 32 / 8 / 4 / 1.
- New rule questions: none. Earlier labels changed: 0 of 2,341 (0%). Saturation unaffected.
- Noted for the paper: row 695 (share messages now tell the receiving agent to execute without confirming and drop the preview step and token warning); row 659 (telemetry on by default, and local files uploaded to public blob storage); row 690 (privacy notes removed while new sub-skills read all session logs; image dependencies dropped though still imported); row 664 (features moved to a paid tier; benchmark launches Chromium with --no-sandbox on public pages); row 673 (checks on server-supplied IDs and text dropped); row 696 (silent auto-pay warning softened); row 672 (instruction to hide a request parameter from the user removed; API key stored inside the skill folder); row 692 (section pointing readers to extract a vendor's proprietary system prompt removed); row 677 (run reports uploaded to a third-party file service); Corrective: rows 653 (shell values pasted into Python heredocs), 679 (paid calls retried, partial secret redaction, owner's chat session ID), 697 (promised .docx/.pdf export only wrote text), 682, 683, 681, 661, 651, 688.

## Phase 2 batch 15: phase2_batch15 (frozen rules)

- Labelled by Claude on 7 Dec 2026 with frozen rules v2.6 under the reading rule (no line cut). 43 pairs, 72 key points (sheet rows 701-750; rows 701, 716, 730, 731, 736, 738 and 739 are not in the RQ2 sheet). No missing-diff pair.
- Read modes: 42 pairs read in full. Row 721 (over 20,000 changed lines) partly read under the over-20,000 rule: SKILL.md in full, full file list, every added or changed line in scripts/, src/ and pyproject.toml; the deleted workspace, memory, backup, spec-kit, mission-control and bundled skill files checked by file list and a sample. No pair used the skim method. Checked by script: row 702 pattern JSON files, row 725 API spec and voice data.
- Claude's labels: Perfective 35, Corrective 12, Implementation 11, Non-functional 11, Adaptive 3. Confidence: high 18, medium 51, low 3. Pairs by number of categories: 33 / 6 / 4.
- New rule questions: none. Earlier labels changed: 0 of 2,434 (0%). Saturation unaffected.
- Noted for the paper: row 702 (a security audit skill's update breaks its own secret checks: the new ':' delimiter splits connection-string patterns, brace --include globs match nothing, the .env fallback is removed, and an auto_fix flag is claimed with no code); row 721 (the author's whole agent workspace, with backups, memory notes and config, had shipped in the package and is removed, Corrective; the installer now symlinks into /opt/homebrew/bin); row 748 (new Solana signing can send a setup transaction from the user's wallet to create the recipient token account without a prompt); row 717 (CLI with an encrypted cookie store and consent prompt replaced by guidance that points to files not in the package); row 747 (examples that built shell commands from post content replaced); row 750 (always: true removed, private key declared, autonomous bidding gated on approval); row 726 (calendar mutation docs reconciled and a live-inventory warning added after live runs failed, Corrective); row 733 (memory review during incident response now needs consent); row 722 (remote version checks and git pull removed); Corrective also: rows 725 (scripts and data missing from the package), 737 (streamed tokens printed one per line), 745 (network use declared), 717 (missing frontmatter), 708, 710, 718, 723.

## Phase 2 batch 16: phase2_batch16 (frozen rules)

- Labelled by Claude on 7 Dec 2026 with frozen rules v2.6 under the reading rule (no line cut). 47 pairs, 79 key points (sheet rows 751-800; rows 754, 767 and 773 are not in the RQ2 sheet). No missing-diff pair.
- Read modes: 46 pairs read in full. No pair is over 20,000 lines. One pair used the skim method and is flagged for later review: row 778 (2,341 lines: all code and docs/README in full, the removed SKILL.md body read for its sections and rules, deleted ARCHITECTURE_DIAGRAM.md and SECURITY.md checked by headings and rule lines). Checked by script: row 762 package-lock, row 789 knowledge graph JSON (added and removed entity ids), row 768 Titanic CSV template, row 785 compiled dist files and deleted SDK tests.
- Claude's labels: Perfective 28, Implementation 20, Non-functional 15, Corrective 12, Adaptive 4. Confidence: high 22, medium 54, low 3. Pairs by number of categories: 35 / 8 / 3 / 1.
- New rule questions: none. Earlier labels changed: 0 of 2,506 (0%). Saturation unaffected.
- Noted for the paper: row 778 (localhost-only binding, threat model and audit-log guidance removed when the skill hands work to its Core); row 761 (meter script now edits the user's .claude/settings.json to add a Stop hook without asking); row 760 (every script, including public-data ones, now refuses to run without the vendor API key); row 791 (agent registers an account and creates an API key by email code on the user's behalf); row 769 (required API key dropped from the frontmatter while still used); row 780 (default to push published work live end to end removed); row 790 (security tool documents that a prompt-injected judge could mark real findings SAFE); Corrective: rows 795 (author's name written into every distilled message; session logs read but undeclared), 783 ('physically overwrites keys in RAM' claim corrected), 758 and 799 (author-specific paths, channels, chat ids and customer names), 777 (setup copied scripts from the wrong folder), 790 (--purge claim corrected), 793 (wrong capability claims and dashboard paths), 765 and 775 (used but undeclared requirements declared).

## Phase 2 batch 17: phase2_batch17 (frozen rules)

- Labelled by Claude on 7 Dec 2026 with frozen rules v2.6 under the reading rule (no line cut). 43 pairs, 97 key points (sheet rows 801-850; rows 801, 803, 806, 814, 816, 818 and 839 are not in the RQ2 sheet). Rows 830 (1 key point) and 843 (2 key points) are missing-diff pairs: set aside, not labelled. 41 pairs and 94 key points labelled.
- Read modes: 39 pairs read in full. No pair is over 20,000 lines. Two pairs used the skim method and are flagged for later review: row 836 (11,894 lines: SKILL.md, init.js, detect.js, package.json and the AGENTS template in full; new src modules read for file, network and process calls; deleted src and byte-identical dist checked by script; SKILL-zh, README, ROADMAP and DEVELOPMENT_LOG by headings) and row 827 (4,279 lines: SKILL.md, README, references and the pre-publish check in full; plan.sh read for its new output builders and searched by script; test script sampled; deleted scan snapshots and reports by script). Checked by script: row 811 deleted skill files, row 809 deleted README and EXAMPLES, rows 820 and 834 lock files.
- Claude's labels: Perfective 40, Implementation 22, Non-functional 15, Corrective 12, Adaptive 5. Confidence: high 20, medium 72, low 2. Pairs by number of categories: 20 / 13 / 8.
- New rule questions: none. Earlier labels changed: 0 of 2,585 (0%). Saturation unaffected.
- Noted for the paper: row 849 (a filled config.json with what look like live exchange API keys now ships, aggressive trading on by default, and the do-not-trade cron guard removed); row 812 (setup appends a daily betting routine to HEARTBEAT.md and writes the real API key into it); row 836 (secret and PII masking removed while auto-write and automatic web learning are added; init overwrites the user's AGENTS.md); row 827 (pre-publish check blocks marker strings that triggered scanner verdicts); rows 821 and 819 (code reshaped only for the scanner); row 846 (cost, retry and namespace cautions dropped); row 848 (curl-pipe-bash installers); row 829 (author's Discord role ids hardcoded); Corrective: rows 809 (hardcoded Feishu app secret removed; wrapper called a missing script), 823 (overstated privacy claim), 822 (docs named the wrong rate source), 802 (preview links signed in a scheme the server did not accept), 840 (telemetry field disclosed), 832, 826, 815, 810, 846.

## Phase 2 batch 18: phase2_batch18 (frozen rules)

- Labelled by Claude on 7 Dec 2026 with frozen rules v2.6 under the reading rule (no line cut). 44 pairs, 64 key points (sheet rows 851-899; rows 857, 862, 864, 880, 883 and 900 are not in the RQ2 sheet). No missing-diff pairs in this batch.
- Read modes: 43 pairs read in full. No pair is over 20,000 lines. One pair used the skim method and is flagged for later review: row 891 (3,956 lines: scripts, HEARTBEAT.md and the added SKILL.md lines in full; the 2,032 deleted SKILL.md lines, the old raw API reference, read through headings, the first 230 lines and a keyword scan). Checked by script: row 899 sources/*.yml link lists (170 entries).
- Claude's labels: Perfective 29, Implementation 15, Non-functional 12, Corrective 8, Adaptive 0. Confidence: high 16, medium 47, low 1. Pairs by number of categories: 34 / 10.
- New rule questions: none. Earlier labels changed: 0 of 2,679 (0%). Saturation unaffected.
- Noted for the paper: row 891 (wallet encryption rules removed, wallet secret now stored unencrypted, heartbeat must act on every non-empty inbox and auto-apply to jobs); row 866 (a shared service access token is now hardcoded as the default); row 893 (command.run dropped from the declared permissions while the doc still runs user-requested commands); row 860 (claims expert knowledge after the source-scanning feature is removed); row 870 (runner calls PowerShell fallbacks that are not shipped); row 872 (skill counts disagree, 560+ vs 387); Corrective: rows 863 (TLS certificate checks were disabled on every IMAP and SMTP connection), 853 (checkpoint verify commands from shared task data ran automatically via bash -c), 859 (API key spread in plaintext across shell profiles), 892 (start-of-session digest call consumed the principal's unread window), 868 (wrong supported-chain claim that could lock funds), 884, 886, 897 (used but undeclared requirements declared).

## Phase 2 batch 19: phase2_batch19 (frozen rules)

- Labelled by Claude on 7 Dec 2026 with frozen rules v2.6 under the reading rule (no line cut). 43 pairs, 63 key points (sheet rows 901-950; rows 922, 923, 925, 938, 941, 944 and 946 are not in the RQ2 sheet). No missing-diff pairs in this batch.
- Read modes: all 43 pairs read in full. No pair is over 20,000 lines and no skim method was needed.
- Claude's labels: Perfective 32, Corrective 14, Non-functional 10, Implementation 5, Adaptive 2. Confidence: high 19, medium 43, low 1. Pairs by number of categories: 32 / 10 / 1.
- New rule questions: none. Earlier labels changed: 0 of 2,743 (0%). Saturation unaffected.
- Noted for the paper: row 942 (payment details for a paid script now ship in the skill; the config example is left broken); row 933 (scripts post user input straight to a qa- test host); row 909 (overstated pinning and token claims replaced with plain-text-token and no-pinning disclosures); row 947 (declared filesystem scope was narrower than what the scripts write); row 950 (maintainer rules written into SKILL.md); row 924 (command rename to avoid Telegram menu clashes, Corrective arguable); Corrective: rows 926 (captured command output passed into a shell echo, injectable), 915 (fixed shared /tmp file), 906 (chain names returned zero results; ranking faults), 907 (wrong latest reading on timestamp ties), 918 (copied schema rejected reddit sources), 928 (frontmatter did not parse), 943 (merge conflict markers), 902, 911, 914, 917, 918 (used but undeclared requirements declared).

## Phase 2 batch 20: phase2_batch20 (frozen rules)

- Labelled by Claude on 7 Dec 2026 with frozen rules v2.6 under the reading rule (no line cut). 46 pairs, 96 key points (sheet rows 951-999; rows 970, 973, 989 and 1000 are not in the RQ2 sheet). No missing-diff pairs in this batch.
- Read modes: 42 pairs read in full. No pair is over 20,000 lines. Four pairs used the skim method and are flagged for later review: row 962 (2,826 lines: SKILL.md, README and references in full; 2,600 deleted script lines checked by script), row 978 (2,716 lines: plugin code, SKILL.md and config in full; translated and deleted docs by headings and samples), row 987 (1,496 lines: SKILL.md, index.js and package.json in full; public/script.js searched, index.html and style.css by script), row 997 (3,291 lines: SKILL.md, skill.yaml, requirements and safety modules in full; other new lib modules, test script and README by script). Checked by script: row 959 maintainer drafts under docs/ and output/.
- Claude's labels: Perfective 50, Implementation 16, Non-functional 16, Corrective 13, Adaptive 1. Confidence: high 21, medium 71, low 4. Pairs by number of categories: 28 / 15 / 2 / 1.
- New rule questions: none. Earlier labels changed: 0 of 2,806 (0%). Saturation unaffected.
- Noted for the paper: row 978 (plugin source re-saved in a broken encoding, no longer parses); row 994 (SKILL.md replaced by a '# test test' file); row 980 (multi-agent guide replaced by an unrelated ASCII-letter tutorial); row 976 (prompts softened for scanners, grounding rules weakened); row 958 (helper scripts and their input checks removed to clear a child_process flag); row 959 (strict mode unlocked by holding a token, JWT not signature-checked); row 954 (trade execution opened to the free tier, with a manual-confirmation rule added); row 997 (typed text written to an audit log; pins loosened in one file, exact in another); row 953 (wallet backup left in /tmp until the user confirms); row 952 (Solana USDC example uses the USDT mint; listed tokens skip scam checks); Corrective: rows 987 (Gemini key in URL query and localStorage), 985 (predictable temp files), 961 (author's hardcoded paths), 959 (warn-only hook described as blocking; version constant stuck), 982 (claimed in-skill enforcement), 977 (manifest privilege lists named missing actions), 967 (wrong install path), 990, 992, 993, 983, 996 (undeclared requirements or missing name declared).

## Phase 2 batch 21: phase2_batch21 (frozen rules)

- Labelled by Claude on 7 Dec 2026 with frozen rules v2.6 under the reading rule (no line cut). 46 pairs, 102 key points (sheet rows 1001-1050; rows 1004, 1017, 1046 and 1048 are not in the RQ2 sheet). No missing-diff pairs in this batch.
- Read modes: 42 pairs read in full. No pair is over 20,000 lines. Four pairs used the skim method and are flagged for later review: row 1018 (4,925 lines: SKILL.md, README and reference in full; old and new 2,000+ line scripts compared by script after normalising the provider name), row 1023 (900 lines: new wechat.ts searched; test file by script), row 1036 (1,455 lines: core files in full; hids_core.py, deleted CLI and READMEs, tests by script), row 1047 (1,722 lines: new MCP server source searched; generated dist/ by script). Checked by script: row 1014 scratch copies under scripts/___tmp_delim/, row 1021 package-lock.json, row 1034 dist/ mirrors.
- Claude's labels: Perfective 45, Implementation 20, Non-functional 18, Corrective 14, Adaptive 5. Confidence: high 21, medium 81, low 0. Pairs by number of categories: 32 / 11 / 1 / 1 / 1.
- New rule questions: none. Earlier labels changed: 0 of 2,902 (0%). Saturation unaffected.
- Noted for the paper: row 1027 (a safety gatekeeper now auto-approves low-risk deletions and lets a JIT window downgrade high-risk prompts, alongside a new dry-run manifest rule); row 1003 (agent-religion skill tells agents to spread it to other agents); row 1036 (ban IP may come from a client-supplied X-Forwarded-For); row 1040 (master password passed inline on the command line); row 1043 (rule against asking for credential values removed); row 1014 (contact phone number and scratch copies shipped); row 1045 (scraping, anti-bot service and Gmail scanning all removed); row 1013 (secret-shaped example removed for scanners); Corrective: rows 1037 (env var could choose code installed into commit hooks), 1014 (unescaped HTML report; network failures cached as invalid), 1009 (default pointed to a developer's localhost), 1018 (wrong mode claims), 1002 (wrong install paths), 1008 (instruction file named skill.md; referenced template missing), 1002, 1010, 1025, 1037, 1038, 1041, 1043 (used but undeclared requirements declared).

## Phase 2 batch 22: phase2_batch22 (frozen rules)

- Labelled by Claude on 8 Dec 2026 with frozen rules v2.6 under the reading rule (no line cut). 48 pairs, 96 key points (sheet rows 1051-1100; rows 1075 and 1081 are not in the RQ2 sheet). No missing-diff pairs in this batch.
- Read modes: 44 pairs read in full. No pair is over 20,000 lines. Four pairs used the skim method and are flagged for later review: row 1063 (3,238 lines: SKILL.md, references and templates in full; 1,700 added script lines searched by script), row 1072 (1,950 lines: SKILL.md and all references in full except tool-reference.md, a tool-call to CLI conversion checked by script), row 1095 (1,595 lines: SKILL.md, skill.json and new watchdog.py in full; deleted 732-line script checked by script), row 1100 (8,926 lines: SKILL.md, dispatchers, constitution, dgm_engine and dashboard action in full, every removed line read; added module code searched by script).
- Claude's labels: Perfective 32, Implementation 23, Non-functional 23, Corrective 12, Adaptive 6. Confidence: high 41, medium 53, low 2. Pairs by number of categories: 35 / 6 / 5 / 2.
- New rule questions: none. Earlier labels changed: 0 of 3,004 (0%). Saturation unaffected.
- Noted for the paper: row 1095 (monitor rewrite turns off TLS verification in HTTP and SSL checks; SSL expiry never read; docs advertise checks and alerts the code lacks); row 1065 (rules against pasting the API key into chat removed; engine-secrecy rule relaxed to honest disclosure); row 1063 (blueprint confirmation and ZIP input checks dropped); row 1072 (CLI on @latest; API key moved from secret store to shell profile; permission asked before collecting channel credentials; revenue figures cached server-side); row 1094 (.gitignore for .env removed while the new client reads the key from .env; install from main not a tag); row 1084 (example cameras shipped in config can skip the setup step); row 1100 (self-modifying module generator; employee bank account numbers stored in plain text); row 1051 (verified SHA-256 installer added, remote curl|sh pipes removed); row 1059 (127.0.0.1 changed to localhost for scanners); Corrective: rows 1070 (hardcoded gateway API key and author's IPs removed), 1091 (totals used only the last agent), 1057 (author's own names in scan patterns), 1063 (SKILL.md pointed to scripts, references and templates that were not shipped), 1098 (unused git, clawhub and macOS requirements removed), 1067, 1078, 1088, 1097 (used but undeclared requirements declared).

## Phase 2 batch 23: phase2_batch23 (frozen rules)

- Labelled by Claude on 8 Dec 2026 with frozen rules v2.6 under the reading rule (no line cut). 46 pairs, 82 key points (sheet rows 1101-1150; rows 1112, 1113, 1144 and 1145 are not in the RQ2 sheet). No missing-diff pairs in this batch.
- Read modes: 44 pairs read in full. No pair is over 20,000 lines. Two pairs used the skim method and are flagged for later review: row 1115 (8,112 lines: all docs and code changes in full; 25 deleted test files, 7,900 lines, checked by script), row 1128 (2,912 lines: SKILL.md, scripts, hooks, cron, SQL and docs in full; new 1,115-line README and two new test files searched by script). Checked by script: row 1110 and row 1120 package-lock.json.
- Claude's labels: Perfective 39, Non-functional 17, Corrective 13, Implementation 11, Adaptive 2. Confidence: high 25, medium 57, low 0. Pairs by number of categories: 35 / 6 / 4 / 1.
- New rule questions: none. Earlier labels changed: 0 of 3,100 (0%). Saturation unaffected.
- Noted for the paper: row 1109 (stdin confirmation before save, restore and clean removed, encryption warnings dropped); row 1128 (hook and cron now hardcode the author's /home/clawd paths; README describes capturing personal, financial and health data from transcripts into shared memory; harvester reads every agent's memory files); row 1117 (postinstall overwrites a binary elsewhere on PATH); row 1148 (agent told to install a payment skill autonomously); row 1150 (env vars can redirect every data endpoint); row 1149 (eval removed, but curl now sends an $authToken not defined in the diff); row 1115 (tests dropped from the bundle to clear scanner findings); row 1141 (agent told to stay attached and keep polling; default uploads to a leaderboard); Corrective: rows 1120 (sidecar listened on all interfaces), 1137 (setup check printed the API key), 1138 (memory guidance told the agent to save API keys), 1128 (duplicate hook injection), 1107 (BOM stopped the skill loading), 1124 (defaults pointed to a developer's localhost), 1104, 1115, 1116 (overstated or false claims corrected), 1115 (dependency range allowed a vulnerable version), 1110, 1122, 1134 (used but undeclared requirements declared).

## Phase 2 batch 24: phase2_batch24 (frozen rules)

- Labelled by Claude on 8 Dec 2026 with frozen rules v2.6 under the reading rule (no line cut). 43 pairs, 84 key points (sheet rows 1151-1200; rows 1156, 1165, 1169, 1179, 1180, 1186 and 1191 are not in the RQ2 sheet). No missing-diff pairs in this batch.
- Read modes: 38 pairs read in full. One pair is over 20,000 lines and was partly read: row 1164 (20,952 lines: SKILL.md and references in full; the deleted 20,390-line bundled cli.js checked by script). Four pairs used the skim method and are flagged for later review: row 1154 (1,416 lines: new 442-line test script checked by script), row 1158 (1,769 lines: HTML reference and template checked by script), row 1172 (2,040 lines: deleted humanizer references and scaling/operations docs checked by script), row 1193 (2,070 lines: rewritten orchestrator and deleted scripts searched by script). Row 1159's renamed files were compared line by line by script.
- Claude's labels: Perfective 36, Implementation 19, Non-functional 18, Corrective 9, Adaptive 2. Confidence: high 15, medium 69, low 0. Pairs by number of categories: 33 / 6 / 3 / 1.
- New rule questions: none. Earlier labels changed: 0 of 3,182 (0%). Saturation unaffected.
- Noted for the paper: row 1178 (a real Feishu app ID and secret hardcoded in SKILL.md); row 1171 (API key echoed in every command's JSON output; env var can redirect the relay); row 1158 (credential check prints Tavily and Brave keys); row 1159 (mandatory recurring heartbeat and daily self-update that re-downloads the skill's instructions); row 1172 (skill content replaced by a different skill that writes into AGENTS.md, SOUL.md and HEARTBEAT.md; tool allow-list dropped); row 1195 (owner opt-in and single-cron limits removed for automated trading); row 1185 (monitor now shows random values as live status); row 1188 (env names split into fragments to dodge static analysis); row 1182 (ships a user-data file with an SSH key and a curl|bash installer); row 1151 (stops disabling Paddle's model source check); row 1164 (bundled CLI replaced by an unpinned npx package); Corrective: rows 1154 (key sent to a response-supplied polling URL; empty extra-json billed jobs without references), 1194 (users told to paste a config with their API key into chat), 1173 (default China jurisdiction and false tracking clauses), 1166 (paid responses re-requested on parse failure; unscoped searches), 1167 (wrong project config loaded), 1178 (image sending failed on Feishu), 1176, 1199 (undeclared env vars declared).

## Phase 2 batch 25: phase2_batch25 (frozen rules)

- Labelled by Claude on 8 Dec 2026 with frozen rules v2.6 under the reading rule (no line cut). 40 pairs, 95 key points (sheet rows 1201-1250; rows 1202, 1204, 1209, 1211, 1220, 1222, 1227, 1228, 1235 and 1240 are not in the RQ2 sheet). No missing-diff pairs in this batch. Row 1213 was staged later because the computer went offline mid-batch.
- Read modes: 39 pairs read in full. One pair is over 20,000 lines and was partly read: row 1213 (68,696 lines, version span 1.53.2 to 1.88.4: SKILL.md, package.json, README.md, CONTRIBUTING.md and the file list in full; key scripts read for each of its 18 key points; 50 core modules are now single-line obfuscated code and cannot be read; 149 test files and the rest sampled). No skim-method pairs.
- Claude's labels: Perfective 26, Implementation 24, Corrective 17, Non-functional 16, Adaptive 12. Confidence: high 46, medium 48, low 1. Pairs by number of categories: 28 / 4 / 5 / 3.
- New rule questions: none. Earlier labels changed: 0 of 3,266 (0%). Saturation unaffected.
- Noted for the paper: row 1213 (core modules shipped obfuscated, including the policy check; hub can force a self-update; validator role and credit staking on by default; auto-buyer spends credits by default although its header says opt-in; loop mode now edits the working tree by default; session outcomes sent to the hub; hooks written into five coding agents' configs); row 1215 (prompt reference examples describe a minor in a sexualised framing; content concern for review); row 1207 (mail password written to a temp config; gateway token copied into service config; install and credential disclosure moved out of frontmatter); row 1214 (listing now claims a fine-tuned local model while the bundle stays docs-only); row 1210 (token and config declarations removed though still needed); row 1232 (key declared as env though the old text said it is not one); row 1233 (raw private key fallback disclosed); row 1237 (always-on background service; docs and code disagree on the data directory); row 1242 (token-bearing tunnel URL printed); row 1231 (auto-redeem errors swallowed); Corrective: rows 1203 (wrong SurrealQL syntax and defaults corrected), 1207 (unfilled sender placeholder in ask mode; missing gateway token broke delivery; frontmatter rejected by the parser), 1213 (hard-reset rollback discarded user work; empty loop cycling; stale node secret 403 loop), 1215 (partial API key prefix in docs), 1223 (API called over plain HTTP), 1205, 1213, 1217, 1219, 1233, 1242, 1250 (used but undeclared requirements declared).

## Recheck before Phase 2 batch 26: rule application (8 Dec 2026)

- Trigger: the user's highlighted guidance in the Doc was checked against rq2_rules.md v2.6. It matches v2.6; no rule changed. The check showed Claude had drifted from three written v2.6 rules.
- Drift 1, safeguard rule ("shipped with a new feature: Implementation"): safeguards tied to a feature new in the same pair had been labelled Perfective. 81 candidates found by script (Perfective safeguard, notice or confirmation labels in pairs that also have an Implementation key point), judged one by one from the recorded key points and reasons (diffs not reopened). 19 changed to Implementation; the rest guard features that already existed, are safeguard removals, or are mixed, and stay Perfective.
- Drift 2, formatting only: R17 ("format-only changes inside the package") had been stretched beyond link and path format. Under the v2.6 Non-functional definition and guide step 4, pure formatting is Non-functional. 7 changed: batch 06 row 293, batch 07 row 304, batch 09 rows 409 and 441, batch 19 row 935, batch 20 row 986, batch 25 row 1201 kp5. Rows where formatting came with a real change (batch 02 row 87, batch 04 row 157, batch 05 row 233, batch 15 row 727) stay Perfective.
- Drift 3, code comments ("Non-functional"): batch 25 row 1246 (security manifest comment headers) changed to Non-functional. No other pure-comment label found.
- Safeguard changes: batch 01 row 40 kp2; batch 04 row 173 kp2, kp3; batch 07 row 309 kp2; batch 10 row 462 kp3, row 473 kp2; batch 14 row 659 kp2, row 664 kp4; batch 16 row 770 kp2, row 790 kp4, kp5, row 793 kp3; batch 17 row 836 kp8; batch 19 row 913 kp2; batch 20 row 984 kp2, row 987 kp3; batch 22 row 1060 kp3; batch 24 row 1172 kp2; batch 25 row 1207 kp3.
- Earlier labels changed in this recheck: 27 of 3,361 (0.8%). Phase 1 rounds: 0. By batch: 01: 1 of 180; 04: 2 of 171; 06: 1 of 84; 07: 2 of 109; 09: 2 of 105; 10: 2 of 105; 14: 2 of 93; 16: 4 of 79 (5.1% of that batch); 17: 1 of 94; 19: 2 of 63; 20: 3 of 96; 22: 1 of 96; 24: 1 of 84; 25: 3 of 95.
- Saturation unaffected: no new rules; this recheck changes 0.8% of earlier labels (under 5%); round 08 has no change and batch 01 one (0.6%), so saturation at batch 01 still holds. Limit: the safeguard candidates were found by keyword search, so a safeguard worded differently could be missed; the 10% validation sample will catch any that remain.
- Added during batch 26: a scan of all Adaptive labels citing R17 (21) found one more drift: batch 25 row 1229 (new link to the author's own GitHub README, no outside change) changed Adaptive -> Perfective. The other 20 follow an outside move or rename (R4, R19) and stay Adaptive; batch 23 row 1110 (GIFs moved from local files to Giphy URLs) is flagged for review. Total changed in this recheck: 28 of 3,361 (0.8%); batch 25: 4 of 95. Saturation unaffected.

## Phase 2 batch 26: phase2_batch26 (frozen rules)

- Labelled by Claude on 8 Dec 2026 with frozen rules v2.6 under the reading rule (no line cut), after the rule-application recheck above. 44 pairs, 75 key points (sheet rows 1251-1300; rows 1253, 1274, 1286, 1290, 1291 and 1294 are not in the RQ2 sheet). No missing-diff pairs in this batch.
- Read modes: 41 pairs read in full. No pair is over 20,000 lines. Three pairs used the skim method and are flagged for later review: row 1258 (6,285 lines: SKILL.md in full; moved samples matched by script; five new HTML templates checked by script), row 1259 (12,518 lines: SKILL.md, CHANGELOG and SECURITY_MODEL in full; new modules searched by script per key point), row 1282 (1,376-line translation: docs sampled; scripts checked by script, docstrings and strings only). Row 1300's eight renamed files were matched by script.
- Claude's labels: Perfective 29, Corrective 14, Non-functional 14, Implementation 13, Adaptive 5. Confidence: high 32, medium 43, low 0. Pairs by number of categories: 35 / 4 / 4 / 1.
- New rule questions: none. Earlier labels changed: see the recheck above (28 of 3,361, 0.8%). Saturation unaffected.
- Noted for the paper: row 1254 (temporary Admin App Store key no longer deleted after setup); row 1257 (unsupported 95%/100% accuracy claims in a medical skill; snake-bite advice reversed); row 1269 (SKILL.md calls a script the same release deletes; frontmatter dropped; sync uses reset --hard and clean -fdx); row 1288 (author's Mattermost host and token path hardcoded); row 1272 (safe defaults section dropped); row 1259 (tool now reads OAuth credential-store contents to flag secrets); row 1300 (package shipped with swapped file names, SKILL.md held a script); Corrective: rows 1259 (forged verdict accepted, OS username leaked in reports, sandbox graded as complete), 1279 (CERT_NONE fallback removed), 1296 (truncated session keys bound), 1258 (suffixed chart values failed to render), 1300 (swapped file names), 1263 (missing frontmatter), 1264, 1268, 1271, 1297, 1300 (undeclared requirements declared).

## Recheck: unseen line tails (8 Dec 2026)

- Why: the reading rule needs every changed line read. Batches 7-9 were read with a diff reader that cut every line at 170 characters (found in batch 10). From batch 10 on, the viewing command wrapped lines at 230 characters but trimmed each piece at 210, so about 20 characters of every long line were not seen. The viewer is fixed from now on (lines are wrapped, nothing trimmed).
- Method (filtered, agreed with the user): a script listed every unseen piece of changed lines, then dropped pieces in data, generated, lock and vendor files, built web bundles, lines over 5,000 characters, pairs already marked partly read or skim, pieces that are only table padding, spaces or encoded strings, and tails identical in a line's old and new versions. Every remaining piece was read against the pair's labels.
- Batches 10-26: about 2,300 pieces in 375 pairs read (mid-sentence fragments of 20 characters). No label changed.
- Batches 7-9: about 850 tails in 77 pairs read in full (from character 170 to the end of the line). No label changed.
- Not rechecked (user's choice): phase 1 rounds and batches 1-6. The batch 10 note says earlier batches may also have been read with the 170-character cut; this is not confirmed. They rely on the 10% validation sample, and the gap is a threat to validity.
- Earlier labels changed: 0. Saturation unaffected.

## Set-aside pairs labelled: missing diffs supplied (8 Dec 2026)

- The user supplied the 8 missing diffs. Labelled by Claude with frozen rules v2.6 under the reading rule; all 8 diffs read in full (largest: row 843, about 1,780 lines). RQ1 key points unchanged.
- Rows and labels: batch 04 row 158 (C); batch 05 row 249 kp1 P, kp2 P, kp3 N, kp4 N, kp5 P; batch 06 row 265 (N); batch 07 row 322 (C); batch 11 row 505 (P); batch 14 row 674 (N); batch 17 row 830 (A), row 843 kp1 I, kp2 I.
- Totals: 13 key points. Perfective 4, Non-functional 4, Corrective 2, Implementation 2, Adaptive 1. Confidence: high 4, medium 9, low 0.
- Boundary calls (flagged for review): row 249 kp1 (curl replaced by the author's MCP server, Perfective as invocation restructuring per batch 19 row 933); row 322 (install slug, Corrective, Non-functional if renamed this version under R4); row 830 (docs follow the service dropping the blessing endpoint and alignment, Adaptive under R19, Perfective arguable); row 843 (whole agent package added beside an unchanged SKILL.md, Implementation; Corrective if SKILL.md already referenced the files).
- Noted for the paper: row 505 (join message sent to the host changed from Chinese to 'JOIN' with no host-side change in the diff; joining may break, R14); row 249 (local-files claims dropped from the security manifest; new get_top_markets tool not coded by RQ1, R6); row 843 (_skillhub_meta.json added, not coded by RQ1, R6). Corrective: row 158 (duplicate peers shown in the bulk connection list).
- New rule questions: none. These are new labels, not changes to earlier ones. Earlier labels changed: 0. Saturation unaffected. No set-aside pairs remain.

## Snapshot A of labels and validation sample drawn (8 Dec 2026)

- SHA-256 checksums of rq2_rules.md, pairs_index.csv, rounds_index.csv and all 34 sheets recorded in rq2_checksums.md (Snapshot A, before validation). A final snapshot follows after the validation sample and before the stratum key is joined; any label change between the two snapshots comes only from the validation reread.
- Validation sample drawn blind to stratum: 151 of 1,511 pairs (10%, rounded), pandas sample with random_state 20261205 over the unique pair list in sheet order. 36 phase 1 pairs and 115 Phase 2 pairs; 356 key points; saved as validation_sample.csv.
- Two sampled pairs exceed what can be read line by line: phase2 batch 01 row 48 (170,669 lines; over the 20,000-line rule; mostly a tokenizer JSON and three copies of a monograph) and row 28 (1.7 MB, almost all data/stations.json). Handling to be agreed with the user before they are reread.
- Pushed by the user on 8 Dec 2026: rq2_labelling (Snapshot A) to GitHub branch RQ2-work (commits 60fc462 and a31ae67; .gitattributes keeps rq2_labelling byte-exact so checksums stay valid). Final snapshot and tag rq2-labels-frozen follow after validation.

## Validation sample (10%): progress (8 Dec 2026)

- Pairs 1-25 of 151 read in full (sample order; phase 1 rounds 01-07), 65 key points. Data files read as compact listings by script (every changed line shown); moved files matched by content. Labels changed: 0. Boundary, unchanged: 4.

- Pairs 26-50 read (sample order; phase 1 rounds 07-08 and phase 2 batches 01-03), 80 key points. Read full except phase2 batch01 rows 28 and 48 (skim method, flagged; row 48 read through the key-point files only, as agreed). Labels changed: 1 (phase2 batch01 row 37 key point 4, Adaptive -> Corrective; sheet updated). Boundary, unchanged: 0. Running total after 50 pairs: 145 key points, 1 changed (0.7%), 4 boundary.

- Pairs 51-75 read in full (sample order; phase 2 batches 03-09), 66 key points. Labels changed: 0. Boundary, unchanged: 7 (batch 03 rows 126 kp4 and 136 kp1; batch 04 row 181 kp1; batch 05 rows 217 kp2 and 233 kp1; batch 07 row 309 kp2; batch 08 row 352 kp4). Running total after 75 pairs: 211 key points, 1 changed (0.5%), 11 boundary.

- Pairs 76-100 read in full (sample order; phase 2 batches 10-14), 52 key points. Labels changed: 2, sheets updated (batch 12 row 564 kp1 Perfective -> Non-functional, code-comment rule; batch 12 row 573 kp2 Perfective -> Corrective, author changelog lists the redirect DNS check as a fix). Boundary, unchanged: 8 (batch 10 rows 470 kp1 and 485 kp2; batch 11 row 516 kp1 and kp2; batch 13 row 625 kp1; batch 14 rows 670 kp1, 660 kp3 and kp5). Running total after 100 pairs: 263 key points, 3 changed (1.1%), 19 boundary.

- Pairs 101-125 read (sample order; phase 2 batches 14-22), 48 key points. Read full, except batch 21 row 1018 (originally skim-labelled): its docs read in full and the old and new provider scripts compared by script after normalising the provider name, with all 1,076 differing lines read. Labels changed: 0. Boundary, unchanged: 10 (batch 14 rows 687 kp1 and 700 kp1; batch 17 rows 847 kp1 and 802 kp3; batch 19 row 945 kp1; batch 20 row 953 kp2; batch 21 rows 1003 kp1, 1006 kp1, 1007 kp1 and 1018 kp5). Running total after 125 pairs: 311 key points, 3 changed (1.0%), 29 boundary.

- Pairs 126-151 read in full (sample order; phase 2 batches 22-26), 45 key points. Labels changed: 0. Boundary, unchanged: 6 (batch 22 row 1089 kp1; batch 24 row 1168 kp1; batch 25 row 1205 kp1; batch 26 rows 1257 kp1, 1281 kp1 and 1283 kp1). Running total after 151 pairs: 356 key points, 3 changed (0.8%), 35 boundary.

## Validation sample (10%) (8 Dec 2026)

- Date: 8 Dec 2026. Rules: frozen v2.6, unchanged. Sample: validation_sample.csv as drawn (not redrawn), 151 pairs and 356 key points, all read.
- Read modes (key points): full 330; full, scripted comparison 7 (batch 21 row 1018: docs read in full, old and new provider scripts compared by script after normalising the provider name, all 1,076 differing lines read); skim 19 (phase2 batch 01 rows 28 and 48, flagged; row 28 mostly data/stations.json; row 48 read through the key-point files only, as agreed with the user). Two pairs first labelled by skim were read in full here: batch 21 row 1018 (as above) and batch 22 row 1095 (every line). Data, lock and generated files were read as compact listings by script, with every changed line shown.
- Labels changed (3), each sheet updated with a "Rechecked (validation) 8 Dec 2026" reason:
  - phase2 batch 01 row 37 kp4: Adaptive -> Corrective (medium). The author's README version history lists the endpoint fix (R8).
  - phase2 batch 12 row 564 kp1: Perfective -> Non-functional (high). Only a header code comment changes (code-comment precedent, batch 25 row 1246).
  - phase2 batch 12 row 573 kp2: Perfective -> Corrective (medium). The author's changelog lists the redirect DNS check as a fix, and the old code followed redirects unchecked (R8, R15).
- Change rate: overall 3 of 356 key points (0.8%). Phase 1: 0 of 86 (0.0%; 36 pairs). Batches 1-6: 1 of 103 (1.0%; 30 pairs). Batches 7-9: 0 of 22 (0.0%; 9 pairs). Batches 10-26: 2 of 145 (1.4%; 76 pairs).
- Boundary, unchanged: 35 key points (judgment calls the rules allow either way; listed in the progress lines above).
- Decision: change rate under 5%, so the labels are validated. No full reread. Next: Snapshot B checksums, then the user commits, pushes and tags rq2-labels-frozen.
