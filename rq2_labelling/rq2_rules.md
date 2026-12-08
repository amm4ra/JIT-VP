# RQ2 labelling rules

Version 2.6: v2 agreed 5 Dec 2026 after round 01; R9-R10 after round 02; R11-R12 before round 03; R13-R16 agreed 5 Dec 2026 after round 03 (used from round 04). Changes after each round are listed at the end. R17 agreed 5 Dec 2026 after round 04 (used from round 05). R18 agreed 5 Dec 2026 after round 05 (used from round 06). R19 agreed 5 Dec 2026 after round 07 (used from round 08).

Core principle: Corrective needs evidence of an earlier fault. Without it, a change is an improvement (Hindle: Corrective = failure).

Each RQ1 key point gets exactly one Extended Swanson category (Hindle et al., MSR 2008). A pair carries every
category its key points have. No dominant category, no precedence between categories. Label from the diff;
the changelog is context only and loses when the two conflict (Hindle et al. went with the diff). Labelling is
blind to the flag outcome. RQ1 key points are taken as given: no key points are added, split or merged.

## Categories

| Category | Hindle et al. (Table 2) | For skills |
|---|---|---|
| Corrective | processing, performance, implementation failure | Fixes a failure in the previous release: something that didn't work, worked wrongly or performed unacceptably. |
| Adaptive | change in data environment, change in processing environment | Keeps the skill working with the environment it runs in: agent host, runtime, dependencies, external services, configuration, and the data it consumes. |
| Perfective | processing inefficiency, performance enhancement, maintainability | Improves a skill that already worked, without adding new capability. |
| Implementation | new requirements | Adds something the skill couldn't do before. |
| Non-functional | legal, source-control management, code clean-up | Housekeeping not expected to alter what the skill does in any way. |

SKILL.md instructions are part of a skill's behaviour: changing what the agent is told to do is a functional change.

Guide for one key point (not a priority between categories):
1. Old release had something wrong that this fixes? -> Corrective
2. Adds something the skill couldn't do before? -> Implementation
3. About the environment (runtime, dependencies, external services, config, data)? -> Adaptive
4. Changes behaviour or how the skill is explained? yes -> Perfective, no -> Non-functional
Still unclear -> flag for negotiation.

## Edge cases

| Case | Rule | Source |
|---|---|---|
| Tests or evals added | Perfective | Levin & Yehudai (2017); departs from Hindle Table 4 |
| Broken test or build fixed | Corrective | Levin & Yehudai (2017) |
| Safeguard added | Corrective only if the diff or changelog shows an earlier problem; on an existing feature otherwise Perfective; shipped with a new feature Implementation | Hindle Table 2 |
| Security fix | Corrective only when the flaw is visible in the diff or changelog; the scanner verdict is never evidence | Hindle; RQ1 blinding |
| Docs | By purpose: corrected claim Corrective; new feature Implementation; rewording/cleanup Perfective; environment change Adaptive | Hindle ("might be adaptive or perfective"); Levin & Yehudai |
| Performance | Visible problem Corrective; otherwise Perfective | Hindle; Levin & Yehudai |
| Requirement used but never declared | Corrective; declaration that follows an environment change in the same release follows that change | Hindle "implementation failure"; Levin & Yehudai (broken build) |
| SKILL.md description | By purpose (Corrective / Implementation / Perfective); registry-only metadata (tags, category, display name) Non-functional | Hindle; Levin & Yehudai |
| Monetization | New paid capability Implementation; pricing, terms, promotion with no behaviour change Non-functional; paywalling an existing feature: negotiate | Hindle "new requirements", "Legal"; own rule |
| Removal | By purpose: broken/unsafe Corrective; unused/obsolete Perfective; stray housekeeping files Non-functional | Hindle Table 4 (rmod, rmmod) |
| Code comments | Non-functional; user-facing docs by purpose | Hindle definition of Non-functional |
| Changelog claim not in the diff | Ignored; label what the diff shows | Hindle (diff over log) |

## Decided after round 01 (v2)

| # | Case | Rule | Source |
|---|---|---|---|
| R1 | Documenting a capability that already existed | Perfective; Implementation only if the diff adds something the skill couldn't do before | Hindle (Implementation = new requirements; docs may be perfective); Levin & Yehudai |
| R2 | Docs follow a tool change not in the diff | Adaptive if the tool is outside the skill; Corrective if the script is in the skill and unchanged (old docs wrong) | Hindle (processing environment); diff wins |
| R3 | Removing a risky practice with no reported problem | Perfective | Same logic as the safeguard rule |
| R4 | Reference updated because a related skill or service was renamed | Adaptive; renaming the skill's own identifiers stays Non-functional | Hindle (rename = Non-functional; following a rename elsewhere keeps the skill working) |
| R5 | Main function replaced or removed with no stated reason | Label by stated purpose (e.g. 'Clean package' = Perfective), low confidence, note unclear purpose; no sixth category | Hindle removal mapping (rmod, rmmod) |
| R6 | A file swap also carries changes RQ1 didn't code | Label the RQ1 key point as described; note it; report the count as a threat to validity | RQ1 frozen; unit = RQ1 key point |
| R7 | Removing a notice whose inaccuracy the diff can't show | Perfective | Core principle |
| R8 | Changelog as evidence of an earlier problem | Only author-written changelogs count; auto-generated ones are summaries, not intent | RQ1 changelog_source |

## Decided after round 02 (v2.1, v2.2)

| # | Case | Rule | Source |
|---|---|---|---|
| R9 | Translating or localizing existing docs | Perfective | Authors' decision; Hindle's Table 4 maps internationalization to Adaptive and Implementation, so state this deviation in the paper |
| R10 | Adding steps to an existing workflow | Perfective if it refines the same task; Implementation if it adds new tasks, outputs or rules | Hindle (Implementation = new requirements; Perfective = maintainability, enhancement) |

| R11 | Changes the author makes to answer scanner warnings | Label by what the change does; Corrective only if the old behaviour is visibly faulty (a used but undeclared requirement, a doc claim the code contradicts), never because the author calls it a fix for a warning | Hindle (Corrective = failure); keeps RQ2 labels independent of the scanner flags they are compared with |
| R12 | Adding YAML frontmatter the skill format requires but the old file lacked | Corrective | Rule A; round 02 row 21 |

## Decided after round 03 (v2.3)

| # | Case | Rule | Source |
|---|---|---|---|
| R13 | A feature moved to a separate (paid) skill | Perfective | Hindle Table 4: module move (mmod) = Perfective; settles open question C's first paywall case |
| R14 | A change that introduces a fault (e.g. removing required frontmatter as cleanup) | Label by stated purpose; note the defect in the reason | Hindle's categories describe the purpose of a change, not its outcome |
| R15 | Security changes (refines R11) | Code that actively disabled a protection, now fixed, is Corrective (e.g. ssl.CERT_NONE removed); a missing check now added is a safeguard, Perfective unless a failure is reported (e.g. zip-slip validation) | Hindle (Corrective = failure); safeguard rule |
| R16 | One key point mixes a substantive change with bookkeeping | Label by the substantive part | Hindle labels by what the change does; RQ1 key points are fixed |
| R17 | Link or path format changes | Adaptive when the old link points outside the package (sibling skill via '../', host variable like ${CLAUDE_PLUGIN_ROOT}) and can't resolve when installed alone; Perfective for format-only changes inside the package. Paths to the author's own machine stay Corrective | Hindle Table 2: Adaptive = change in the processing environment; consistent with round 01 row 14, round 02 row 2, round 04 row 4 |
| R18 | Deleted documentation files | Perfective for usage docs (README, guides, references, tutorials): doc cleanup. Non-functional for repository or process files (PR descriptions, changelogs, plans, release notes, FUNDING files, stale version copies): SCM bookkeeping | Hindle Table 2: Non-functional includes SCM; Perfective includes maintainability |
| R19 | Outside tool or service changes (refines R2) | Adaptive when existing documented usage changes because the outside tool or service changed (renamed, removed or changed behaviour, version sync); Implementation when the skill newly documents a new feature of it (command, option, endpoint, payment method, chain) | Hindle Table 2: Adaptive = change in the processing environment; Implementation = new requirements |

## Reading rule (agreed 5 Dec 2026, replaces the earlier size rule)

1. Every pair's diff is opened; no label rests on the RQ1 evidence alone.
2. Read uncapped (every changed line): everything the agent reads (SKILL.md, reference docs, prompts, templates) and everything that runs or configures (scripts, code, config, manifests).
3. Data, generated, lock and vendor files get a scripted check instead: old vs new compared by script (counts, keys, changed values), renamed or moved files matched by content.
4. Pairs over 20,000 changed lines: RQ1 partly-read rule plus a scripted check of all code files against each RQ1 key point.
5. Validation: a random 10% of pairs (seed 20261205) is read fully uncapped, data files included, and compared with the labels from steps 1-4. Under 5% of labels changed validates the rule; 5% or more means switching to full uncapped reading for all pairs.
6. The read mode is recorded in each reason.
7. Phase 1 rounds and batch 1 are rechecked under this rule; any label change and its effect on saturation is reported straight away.

## Stopping rule (agreed 5 Dec 2026, mirrors RQ1)

Saturation is reached at the second of two consecutive rounds that each have no new rules and under 5% of earlier labels changed in that round's recheck (Guest et al. 2020, as in RQ1). The next two rounds are confirmation rounds (RQ1: saturation at round 6, confirmation rounds 7 and 8). While the human review is on hold, the 5% check uses the share of earlier labels Claude changed in rechecks.

## Change log

- v1 (before round 01): initial rules from the proposed methodology.
- v2 (5 Dec 2026, after round 01): added core principle and R1-R8. Round 01 relabelled: row 23 kp2 Corrective -> Perfective (R7, R8); row 42 kp1-2 kept Adaptive, confidence raised (R2: fourmeme is an external CLI).
- v2.1 (5 Dec 2026, after round 02): R9 and R10 decided. Round 02 relabelled: row 20 kp6 and row 31 kp2 Adaptive -> Perfective (R9). Round 01 unchanged (row 49 kp1 stays Implementation under R10).
- v2.2 (5 Dec 2026, before round 03): R11 and R12 decided. Rounds 01-02 rechecked: no labels changed.
- v2.3 (5 Dec 2026, after round 03): R13-R16 decided. Round 03 relabelled: row 35 kp3 Implementation -> Adaptive; row 43 kp2 Non-functional -> Corrective (R16); rows 7 kp1 and 30 kp3 confidence raised (R13, R14). Rounds 01-02 rechecked: no labels changed.
- v2.4 (5 Dec 2026): R17 decided after round 04. Rounds 01 to 04 rechecked: no label changes (round 01 row 14 kp4, round 02 row 2 kp1, round 04 row 4 kp1 already matched; reasons now cite R17).
- v2.5 (5 Dec 2026): R18 decided after round 05. Rounds 01 to 05 rechecked: round 02 row 23 kp1 and row 33 kp1 (README deleted) Non-functional -> Perfective. Round 03 row 23 kp2 (stale SKILL-v1.0.3.md copy) stays Non-functional. Round 05 already matched.
- v2.6 (5 Dec 2026): R19 decided after round 07. Rounds 01 to 06 rechecked: round 05 row 12 kp1, round 06 row 6 kp3 and row 16 kp2 Adaptive -> Implementation. Other R2 rows (renames, removals, behaviour changes, version syncs) stay Adaptive.
- Saturation reached at Phase 2 batch 01 (5 Dec 2026): rounds 08 and batch 01 had no new rules and 0% earlier labels changed. v2.6 is frozen; batches 02 and 03 are confirmation rounds.
