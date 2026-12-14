# Fluency Ledger: build log

Started 12.10.2026 · Status: comments of 03.11 live (version 60, id `1793698449-254e`); English Mastery card since 02.11; data in published files since 30.10

## Links
- **Ledger (the page):** https://claude.ai/artifact/5ELtvJLvcwMK8EpMW6StvK (private, capability `db`)
- **Chunk tracking plan (agreed 12.10):** https://claude.ai/artifact/Kmeozvrx9sSpppVH9cE7Gf
- **Prep quiz (sibling project):** `prep-quiz/` in this repo, https://claude.ai/artifact/TZebyGZWe6Mu6Xtmq4UpLy

## Files
| File | What it is |
|---|---|
| `data/meta_chunks.json` | The chunk list as written to `meta/chunks` (version 3, 12.10). Edit here, then write it back with `if_version`. |
| `ledger.html` | The page source, identical to live version `1792140980-ca44` (published 16.10; earlier the same day `1792140084-a3c6`; before that `1791808670-cc1f`, 12.10; the original was `1790860799-3eb9`). The publish wrapper (doctype, head, `</body></html>`) is stripped; the service adds it back on publish. |

## How to republish
1. Edit `ledger.html` in the repo, never a copy elsewhere.
2. Read the live artifact first (`Artifact action:"read"` with the URL). If its version is no longer `1792140980-ca44`, someone published in between: diff it against `ledger.html` and merge before going on.
3. Test against a **frozen** copy of the real db (the lesson from the prep quiz: the db returns frozen objects, so a page that mutates loaded data breaks).
4. Publish `ledger/ledger.html` with `url` = the Ledger URL. Don't pass `capabilities`; the stored `{db:{}}` carries over.

## Who writes to this page's data
Since 30.10.26 the data lives in **files published inside the artifact** (`data/index.json`,
`data/meta/<name>.json`, `data/sessions/<id>.json`, `data/reading/<id>.json`), not in its db. The db is a
frozen copy as of 29.10.26; the page falls back to it only if a version has no `data/index.json`.
The page only reads. Skills save by publishing just the changed files, checked first by `ledger.py stage`
(refuses any save that would drop a row, a date or a review), one approval each:
- **naturalness-check:** `sessions/<s_YYYYMMDD_chatid>` plus `meta/pv_tracker`, `meta/vocab_tracker`, `meta/interference`, `meta/phave`, `meta/registry`, `meta/lexicon`, `meta/overview`, `meta/prep_watch`.
- **reading-session:** `reading/<id>`. **vocab-session:** `meta/vocab_tracker`, `meta/pv_tracker`. **chunk-update:** `meta/chunks`.
- **mini-prompt-update** and **phrasal-verb-tracker** only read.

**Rule:** a page change must never require a schema change those skills don't know about. New data (for example `meta/chunks`) is added alongside, never by changing existing fields.

## Plan (from the chunk tracking plan)
1. ✅ Source into the repo (this commit).
2. ✅ Store the chunk list (`meta/chunks`, now version 3, 12.10). All nine open (tracked); focus c1 + s1.
3. ✅ Naturalness check counts correct uses of open chunks. Upload files in `skill-upload/` (Murat installed them 12.10). `skill/chunks.py` (find / apply / rolling, finders for all nine), `skill/tests/` (109 cases + rolling rule), wired into SKILL.md steps 3–8 (a `chunks` block in the session doc, same single save); Mini Prompt nudge added. **First real run 12.10** (`s_20261012_95aebda7`): chunks block and report section saved as designed; c1 0/1, c2 1/1, c3 7/10, c4 1/1, c5 0/3, s3 2/3, s1/s2/s4 none.
4. ✅ Chunks tab in the Ledger (published 12.10). Tiles (open, settled, schedule, uses in the last session), one card per open chunk (pooled last-12 accuracy against the 80% line, the 12 uses as squares split by session, last session's uses, latest slip), "Coming up" with draft dates, "Settled" with a slip-back flag. Reads `meta/chunks` and each session's `chunks` block; writes nothing. Tested with a frozen copy of the real db: no errors, the other six tabs render identical text to the old page, synthetic data gives the right pooled figures (10 of 12 = 83%, ready to settle), no sideways scroll at 390px in dark mode.
5. ✅ New quiz items for chunks 3–5 and grammar slices 1–4 (65 items, `prep-quiz/src/bank_chunks.js`, approved 12.10).
6. ✅ Chunk mode in the prep quiz (version 14, 12.10). It reads `chunks/state` from the quiz's own db; built-in default until step 7.
7. ✅ New skill `chunk-update` (`skill-upload/chunk-update/`, 12.10): shows status and evidence (`scripts/status.py`), changes `meta/chunks` only on Murat's word, and writes the quiz's `chunks/state` (`{open, focus, settled, as_of, source:"ledger"}`) in the same run (two approvals: two pages). The quiz's `chunks/state` was seeded on 12.10 with c1 + s1 open.
   Also 12.10: `chunks.py find` no longer stops when an open item has no finder; it counts the others and prints `NOT COUNTED`. Finders for all nine were added later on 12.10 (see below); all three skills re-uploaded by Murat on 12.10 and confirmed with "chunk status".

## `meta/chunks` schema
`{as_of, version, plan_url, rule:{target, window_uses, min_sessions, mode, caught_counts_as, text, changed}, practice_nudge, shared_rules[], statuses[], pauses[{from,to,label}], later[], items[]}`

**Settled rule (v2, 12.10):** the last 12 voice uses at 80%+, spread over at least 4 sessions. It replaced "80% in 4 sessions in a row with 3+ uses each" because one full session had only 1 chunk-1 use and no "yet".

Each item: `{id ("c1".."c5", "s1".."s4"), layer ("chunk" | "slice"), n, title, status ("open" | "settled"), focus (true | false), planned[{from,to}], difficulty, counts, correct[], wrong[], left_out[], examples[{wrong,right,yours}], words[]?, note?}`.
Murat changes statuses and adds items by hand ("let's update the chunks"); no skill changes statuses on its own.

## 12.10 (later): all nine tracked, focus first (Murat's decisions)
Murat pointed out that he wanted **all** chunks monitored from the start, because any of them can improve before its date; only c1 and s1 had been set up. Decisions:
1. Track all 9 from 12.10 (`status: "open"` for every item; `meta/chunks` version 3).
2. Quiz Chunk mode: focus about 70%, other tracked about 20%, settled about 10% (version 15; with nothing settled, focus is about 80%).
3. Mini Prompt nudges towards all tracked chunks, focus items first.
4. Any item settles under the same rule (12 uses, 80%, 4 sessions), whatever its dates; dates change only when Murat changes them.
5. Ledger: full cards for focus items, one compact row for each other tracked item ("Also tracked"), Settled list.
6. Chunk 3 is tracked as a rough count.
7. Token cost accepted (about +3,000–5,000 per wrap-up).
8. Built all at once on 12.10 so the skills are installed once.

Finders for c2–c5, s2–s4 added to `skill/chunks.py`; `skill/tests/cases.json` now has 109 cases (all pass). On the 10.10 session all nine finders gave 24 candidates; after 3 hand verdicts ("use X for -ing" set correct) the counts were c1 0/1, c2 1/1, c3 4/8 (rough), c4 0/1, c5 0/1, s1 none, s2 6/9, s3 1/1, s4 none. Fixed during that test: "sorry for…" was stripped as a filler; "as you just said" is now left out of s2; `(?-i:[A-Z])` for proper names under `re.I`; "when it comes to" isn't purpose.

## 16.10: Murat's comments on the page (published as `1792140084-a3c6`)
1. **Chunks tab:** every tracked item now gets a full card, like the focus ones ("Also tracked" and "Settled" are card grids; this replaces decision 5 of 12.10). Cards show the latest slip, then "Show N more examples" with the earlier slips (newest first) and the plan's examples. Long slips are cut to 3 lines; the full sentence is on hover. "Rough count" moved onto the card for c3.
2. **Stage = the matrix.** The Stage column in both trackers shows the stage from days used (Activated / In progress / Emerging / Not yet observed). The imported "Mastered" label (from Murat's Word file, `mastered` in `meta/vocab_tracker` and `list.mastered` in `meta/pv_tracker`) is no longer shown or used for sorting. The data is unchanged, so nothing the skills write had to change.
3. **Vocab list summary:** "140 mastered" became "N solid & active (x%)" from the signal (12, 4% on 16.10).
4. **Interference chart** (Naturalness): drawn at 960×240 like the MTLD chart, so it is no longer very tall at full width.
5. **Density chart** (Phrasal verbs): no value labels on the line (`noVals` option in `lineChart`); values show on hover.
6. Answered only (no change): the faded rows at the bottom of the Overview grid are mistakes whose main impact is "slip" (`tr.slip`, opacity .6), sorted last on purpose.
- **Tests (frozen copy of the real db, 23 sessions, 16.10):** no console errors on any tab at 1100px light and 390px dark; no sideways scroll; Overview, Grammar, Naturalness and Reading render the same text as before; the only text changes are the ones above. Density hover shows "1 Oct · 1 per 47".
- **Seen in the data, not changed:** several chunk uses store the whole turn as `sentence` (c2, c3, s2, s3), so a slip can be a 60-word passage. The naturalness check could store a short excerpt around the chunk instead.

## 16.10 (later, published as `1792140980-ca44`)
- **Mastered label: gone for good** (Murat: "we've started from scratch and keep it that way"). Don't bring it back; stages come only from the matrix.
- **Two accuracies on each chunk card:** the big number is the last 12 voice uses (the settle rule); under it "All uses since <first use>: x% · n uses in m sessions" (Murat asked for a year-to-date figure; counting only started 12.10, so for now it is "since the start"). `ckPool` returns `allAcc`, `allSess`, `since`.
- **Chunks left, slices right** in Focus, Also tracked and Settled (`.cksplit` with two `.ckcol` columns; one column under 820px, chunks first).
- Tests: frozen real db, no errors at 1100px and 390px, no sideways scroll.

## 16.10: Prepositions tab, agreed design (mockup https://claude.ai/artifact/8GoFrdXp9rJerSDqeMirVh, `mockups/prepositions-tab.html`)
Nothing built yet; build starts on Murat's go.
- **True accuracy in speech**, voice only. A new spaCy script in the naturalness check lists every word + preposition pair; a pair is wrong if the check flagged it, right otherwise. Dropped prepositions come from the flags. Infinitive "to" never counts. No new installs (spaCy already runs).
- **Watch list** (live): one row per word + preposition pair Murat has slipped on; every later use of that word counts, right or wrong. New slips add rows automatically. Seeded from the Ledger's past slips (353 pairs from 753 slips on 16.10).
- **Row key = the word he said**, not the word in the fix (Murat, 16.10). "bridge the holiday towards the weekend" → row *bridge*, the fix ("link it to the weekend") shown as an example.
- **Story by Turkish source**, 9 fixed groups: -e, için, time words, -de, ∅ no preposition, ile, hakkında, -den, unsorted. A row's group comes from the Turkish source the check records. New groups only on Murat's word.
- **Heatmap:** the quiz's 41 chips, true speaking accuracy, grey under 5 uses.
- Also: 2×2 "how each word is going", session dropdowns, "Show more" examples with fixes per row.
- Estimated cost: about 4,000–8,000 tokens per wrap-up (to be measured). The step fails softly: if it errors, the check says so and carries on.
- The tab reads only the Ledger; the quiz stays separate.

### 16.10.26 — Watch list seed and the second-slip rule
- Seed rebuilt from all 23 saved sessions (18.09–15.10): 245 words after hand merges and drops; 107 with 2+ slips go on the list, 138 one-slip words wait.
- Rule (Murat, 16.10.26): a word joins the list on its second slip. After one slip it waits (`status: "waiting"`), and its uses count only in the overall figure. Replaces the earlier "new word joins on first slip".
- preps.py: phrasal-verb keys (look back, look up), one `dates` row, count diff for the right preposition, no pronoun/filler keys; `score` returns `joined_list`, `new_waiting` and `watch_changes`.
- Review page: https://claude.ai/artifact/Muww9cTWwVvhv1Cy41R5N7 — approved by Murat 16.10.26 and saved as `meta/prep_watch` (version 1; 107 on the list, 138 waiting).

### 16.10.26 — Prepositions tab (version 54, id `1792154156-ea16`)
- New tab between Chunks and Reading. One session picker (Last 5 / All / each session) and one mode switch (Voice + typed / Voice / Typed) for the whole tab.
- Sections: four tiles (all prepositions, watch list, words on the list, weakest group with 10+ uses), two trend charts with voice and typed lines, the story by Turkish source (9 groups, watch-list accuracy, 80% line), the 41-chip heatmap (plus "also counted" chips outside the quiz list), the 2x2 grid (5+ uses, mockup rule), the watch list table with group filter and examples, the waiting words, how it is counted.
- Data: reads `meta/prep_watch` and `sessions/*.preps` only. `preps` = raw [right, uses] per mode for all, watch, groups, chips and each watch word, plus `seq` (R/W voice, r/w typed) per word.
- 15.10 backfilled from the full pasted chat with the check's own saved slips: 93% of 525 (voice 93% of 425, typed 94% of 100); watch list 82% of 131. Watch list not changed (those slips were already in the seed).
- Typed turns count too (Murat, 16.10.26), everywhere. preps.py: conjunctions and stray tags dropped from the pairs; unmatched slips still count as one wrong use.
- Known limit: a row is one word, so unrelated uses of the same word count too (e.g. "book" the noun under "book" the verb).
- Next: wire preps.py into the naturalness-check SKILL.md (fail softly, one save) and give Murat a zip.

### 16.10.26 — Naturalness check counts prepositions (zip given to Murat, not yet installed)
- `skill-upload/naturalness-check/`: `scripts/preps.py` added (twelve scripts); SKILL.md: intro paragraph, Step 1 reads `meta/prep_watch` and notes its version, Step 5 runs `preps.py run murat_turns.txt session_doc.json meta/prep_watch.json prep_watch_out.json <doc_id>` after `intf.py apply`, report gets `### Prepositions` under `## Turkish interference` (two lines), Step 7 adds `meta/prep_watch` to the single batch, Step 8 and voice mode mention it, Limits note.
- `preps.py run` reads the check's own slips from `session_doc.json` (interference `preposition_case` + `err_preposition`, same slip once), writes the `preps` block and `prep_watch_out.json`. Fails softly: prints `PREPS SKIPPED`, changes nothing, the check goes on. A second run in the same chat changes nothing twice (`log` per doc id in `meta/prep_watch`). Tested on the 15.10 doc: rerun identical; a broken watch file skips cleanly.
- `SKIP_KEYS` / `ALIAS` keep the hand-cleaning of the seed for new slips (no rows for "one", "year", "expensive"…; "rooted" → root).
- Next: Murat uploads the zip; review after the first real wrap-up (figures and real token cost).

### 30.10.26 — Data moved from the db into files (chats lost `ArtifactData`)
- **Why:** from 30.10 new chats have no `ArtifactData`, only `db_get`/`db_list`/`db_query`/`db_write`, which pass every document through the conversation. A wrap-up reads ~0.5 MB of meta docs plus ~3.4 MB of session docs: about a million tokens that way, so it could not work. Murat's test in a new chat showed the artifacts toolset's `read_file` saves a file straight into the workspace and `publish_files` publishes from it, so neither direction passes through the chat (checksums matched both ways).
- **Choice:** keep every doc exactly as it was, but as a published file inside the Ledger artifact. No reshaping, no trimming of history, no extra token cost beyond a few hundred tokens of tool summaries per file read. Rejected: splitting trackers into row docs with `db_*` merges (+80–110k tokens per wrap-up, needs a schema change and still retypes the session doc); running the check in Claude Code only (Murat wants it in the practice chat).
- **Backup** before any change: full db dump (`meta` 10 docs, `sessions` 28, `reading` 5) as `ledger_backup.json` in the Project (30.10), page version `1792154156-ea16`. Counts: pv_tracker 451, vocab_tracker 335, prep_watch 294, lexicon 3,234, interference 142, chunks 12.
- **Page:** the loader reads `data/index.json` and the files (same `doc().onSnapshot` / `collection().onSnapshot` shape, so nothing else changed); db fallback when no index. Test copy https://claude.ai/artifact/35xN1jsCinfhTYfCLwbdhz: all 8 tabs identical to the live page (Murat checked with Claude in Chrome: all 43 records, every number), no console errors.
- **Skills** (`skill-upload/`, all six that touch the ledger): a shared "The ledger's files" section (read with `read_file` / `Artifact read`, save with `publish_files` / `Artifact publish`, never `publish_version`), and `ledger.py` (`snapshot` after reading, `stage` before saving; in `scripts/` for naturalness-check and chunk-update, embedded for reading-session and vocab-session). chunk-update still writes the quiz's own small `chunks/state` db doc (`db_write` in chats). vocab-session publishes its quiz page with `publish_files` in chats. reading-session can no longer delete a reading log from a chat (Claude Code only).
- `reading-session` and `phrasal-verb-tracker` added to `skill-upload/` (copies of the installed skills, then edited).
- **Tested** on the copy: `ledger.py` refuses a lost row, a lost date and an unread existing session; a pretend 30.10 session through `pv_apply.py` + `vt_apply.py` staged and published 4 files (sizes match), page shows "29 sessions · last check 30 Oct". The `read_file`/`publish_files` route itself was tested only on a small file in a chat; the first real wrap-up is the full test.
- **Limit:** one version holds at most 511 files; with one session file a day that is about 15 months. Before then, fold old sessions into fewer files.
- Murat backed up the 8 installed skills (`skills_backup_29_10_2026.zip`, in the Project) and uploaded the six new ones (30.10).
- **Live switch, 30.10:** fresh db read identical to the backup (byte for byte, all 43 docs); published `ledger.html` + 44 data files as version 55 (`1793380526-31f6`); every file at its db size; capability `db` kept for the fallback.
- **First real run, 30.10** (wrap-up in the practice chat itself, `s_20261030_0aa5b852`, 6,321 words): read all 28 sessions in two batch `read_file` calls, `ledger.py` snapshot and stage passed, 8 files published as version `1793381739-1800`. Checked from Claude Code against the backup: pv_tracker 451 → 456, vocab_tracker 335 → 335, prep_watch 294 → 303, interference 142 → 144, lexicon 3,234 → 3,282; nothing lost, no row lost a date or a review (+42 pv dates, +7 vocab dates); page renders "29 sessions · last check 30 Oct" with no errors.
- Cost of reading + saving the ledger (the chat's estimate): about 15,000 tokens, mostly two full file listings (~4,000 each). Before 30.10 with `ArtifactData` it was a few thousand.
- **Fix after the first run:** `publish_files` refused `/tmp/nc/publish` (it only takes files from the chat's working folder `/home/claude` or uploads); the chat copied the staged folder to `/home/claude/publish` and the publish went through. "The ledger's files" now says so, and checks the version with `get_artifact` instead of a full listing (saves ~4,000 tokens). Re-upload: naturalness-check, chunk-update, vocab-session, reading-session.
- Note: on the first attempt the practice chat used the Project's `ledger_backup.json` as data and planned a db save before Murat stopped it; the second attempt followed the skill. The skills never mention the backup.

### 02.11.26 — English Mastery scores (Grammar, Vocabulary, Speaking)
- **Design:** `MASTERY_DESIGN_NOTE.md` (agreed with Murat 02.11; mockup https://claude.ai/artifact/91uJNJ36rrYKQ34LwuWAA6). Built by Claude Code end to end, steps 1–8 of the note.
- **Step 1:** repo `skill-upload/` matched the installed skills exactly (synced 30.10 17:50; nothing changed since).
- **Step 2:** `naturalness-check/scripts/mastery.py` (`type`: ERRANT types on every error, R:OTHER review list; `build`: the `mastery` block — speaking counts from voice turns, grammar concepts split voice/typed with grammar-clean sentences, vocab B2+ words and word-choice problems; `backfill`; `calibrate`) and `scores.py` (the page's arithmetic in Python; 360 of 360 scores identical to the page on all 30 sessions × 3 modes × daily/cumulative × 2 areas). SKILL.md: Step 1 installs `errant` and reads `meta/scoring`; Step 5 runs type → build → calibrate → scores; the report gets an English Mastery line; `meta/scoring=scoring_out.json?` in the single save. Tested on a transcript rebuilt from the 30.10 quotes (43 turns): slot target uses left out, Depth check recorded, MASTERY line printed.
- **Reference check (note §4–5):** 30.10 Grammar 71 (mastery 94.5, clean 91.7, range 49.1) ✓; cumulative 10.10–30.10 Grammar 74 ✓, Vocabulary 43 ✓. 30.10 Vocabulary: reuse 62 ✓ with the mockup's lookback from 10.10 (76 with the note's lookback to 18.09, which the build uses); accuracy 60 vs 62.
- **Change 1 (Vocabulary accuracy):** "meaning-changing" comes from the error list's impact only, as in the mockup that produced the agreed reference; the interference passes label far more items `m` (16 vs 3 on 30.10) and would have given 34 instead of 62.
- **Change 2 (Speaking calibration, step 3):** no transcripts of past sessions are reachable from Claude Code (session docs keep counts and quotes only; nothing in the repo or Drive), so the note's "calibrate on the last 5 sessions" can't run. Closest option: `mastery.py calibrate` sets the scale automatically on the **first 5 sessions with speaking counts**, by the same rule (median day = 50, second-best = 75, at least 15% of the median apart so near-identical days don't make the scale jumpy). Until then the card shows "calibrating, k of 5". The Depth rule is validated on the first 2 such sessions (Claude marks disagreements in a DEPTH REVIEW LIST): kept at 85%+ agreement, otherwise `depth_method: judged` and Claude judges Depth in the check (no new subagent pass).
- **Step 4:** `meta/scoring` (version "v1 02.11.26"): every setting of the note, plus `speaking.calibrated: false` and the calibration and Depth-validation state.
- **Step 5:** Overview card after the impact trend and key-number tiles, replacing the "Accuracy and Turkish patterns, voice" and "Range: B2+" graphs (their data and tabs stay). Area rings, Daily / Cumulative, Voice / Typed / Combined (word-weighted), concept mastery list, range-by-level table, advanced words came back / first time / list come-ups, accuracy step by step, trend charts, "how it's calculated". Checked: desktop 1280 and phone 390, light and dark, no sideways scroll, no console errors; the 7 other tabs render text identical to the old page.
- **Step 6:** all 30 session docs backfilled (`mastery.backfilled: "02.11.2026"`): grammar and vocab only; every old field unchanged (checked field by field), errors gain `errant`. Old docs pool correct concept uses across modes, so they were split by voice/typed word share (`approx_mode_split`); old vocab counts are pooled, so typed vocab is blank before 02.11; sentence counts exist only from 28.10. Published with `ledger.py` checks as version 58; every file at its staged size. Backup before the change: `ledger_backup_02_11_2026.json` (all 46 data files, version `1793459570-b17d`).
- **Step 7:** mini-prompt-update Section 4: two English Mastery lines (daily, cumulative) from `scripts/scores.py`.
- **Step 8:** zips for naturalness-check and mini-prompt-update given to Murat.
- **Cost:** counting scripts and ERRANT run in the sandbox (~20 s); extra tokens per wrap-up roughly 2–4k (R:OTHER review, MASTERY lines), plus ~3–5k in the first 2 speaking sessions for the Depth review.
- Next: first wrap-up with speaking counts; check the MASTERY line and the card; after 5 such sessions the Speaking score appears.


### 03.11.26 — Murat's comments on the page (version 60, id `1793698449-254e`)
Built on live version `1793634565-28c7` (page identical to the repo; that version only added data files). Only `index.html` changed; all 48 data files kept as they were.
- **Overview heatmap, "Growing" on might / could / should have:** the logic was right (the "What you do well" rows count correct uses: 1 in 2,488 words on 31.10, 5 in 7,211 on 02.11, no errors), but nothing said so. The group headings now say "correct uses per 1,000 words, so 'Growing' is good" and "mistakes per 1,000 words, so 'Fading' is good".
- **Prepositions watch list:** every column but "Last 6 uses" sorts (first click = most useful direction, second reverses, third = default order). Status sorts Top priority → Getting there → Slipping back → Fixed in speech → Too few uses → Not used yet.
- **English Mastery, Grammar:** the trend chart moved up under the Accuracy and Range boxes; "Range by level" and "Concept mastery" sit behind "Show more ▾ · range by level and concept mastery" (closed by default; MX.gdet).
- **Tests (copy of the live data files, 31 sessions):** the 7 other tabs and the Prepositions tab render text identical to version `1793634565-28c7`; Overview differs only by the two heading lines and the hidden blocks; status sort keeps its order over all 138 rows; Show more opens and closes, and "Show all 47" still works inside it; no console errors; no sideways scroll at 390 (dark) and 1100 (light).
- The three comment threads were not sent to Claude, so they could not be answered or resolved from here.

### 04.11.26 — `ledger.py place`: downloads placed by content
- **Why:** in a chat, `read_file` can save the ledger's files under random names. On 04.11 the wrap-up spent about 4 minutes and a few thousand tokens working out which download was which (first by listing order, which proved unreliable and was stopped by its own check, then by sha256). Nothing was saved wrongly.
- **Fix:** `naturalness-check/scripts/ledger.py place <work> <downloads...>` recognises each file by its content (index by its lists; each meta doc by fields only it has; a session by its date against `index.json`; a reading by date and chat) and copies it to its ledger path. Files that already carry their ledger name are placed by name. Two sessions on the same date need `--sha "data/sessions/<id>.json <sha256>"` from the read tool's reply; otherwise it prints `PLACE STOP` and moves nothing. SKILL.md ("The ledger's files" and Step 1) now says to run it right after the downloads, before `snapshot`.
- **Tested:** all 48 live files (version `1793698449-254e` plus `meta/scoring`) under random names → every file at the right path, byte-identical; same-date sessions stop without `--sha` and place correctly with it; real names placed by name; a missing `index.json` stops.
- Only naturalness-check changes (the other skills read 1–3 files and keep their `ledger.py`). Zip in `skill-zips/`.

### 16.11.26 — Chunk c6 gets its finder (get + something + preposition)
- **Why:** Murat added c6 to the Ledger on 16.11; the check printed `NOT COUNTED (no finder yet)`. A chat had put a temporary add-on (`chunks_c6.py`, written out of SKILL.md at run time) into the installed skill the same day.
- **Built:** `find_c6` inside `naturalness-check/scripts/chunks.py` (and `skill/chunks.py`), in `FINDERS`. `correct` = get + a short object + a movement / place preposition; `WRONG` = "out the car" (dropped "of"), "get the lid out" (things that come off), preposition before the object ("get into the bag the bottle"), "off of"; `decide` = unclear ("get it back", "get your shoes on", "I've got the boxes into the van"). No candidate for get + adjective, no object, get someone to do, "have got" + a place, time phrases ("got it on Monday") and idioms (message across, on the same page, off my chest, a lot out of).
- **Also:** `chunk-update/scripts/status.py` COUNTABLE has c6; `mastery.py` CHUNK_CONCEPTS maps c6 to `err_preposition` (same as c1 and c2); both SKILL.md files say "c6 since 16.11.26"; the add-on block is removed from the naturalness-check SKILL.md and Step 3 runs `chunks.py find` again.
- **Tested:** `skill/tests/cases.json` 156 of 156 (47 for c6); rolling rule 6 of 6; the real `find` command on a sample turns file with the live `meta/chunks` (version 7): c6 counted, slot uses kept out. Over the sentences stored in 8 session files (30.10 to 11.11; these are the sentences the check kept, not full transcripts): 206 with get / got, 9 candidates, all real c6 uses or fair `decide`s after two idioms were added to the skip list.
- **Synced first:** `skill-upload/naturalness-check` and `chunk-update` were brought to the installed versions (SKILL.md text). NOTE: the installed naturalness-check has no `ledger.py place` text from 04.11 (that zip was apparently never installed). `ledger.py` in the repo keeps the `place` command (a pure superset), but SKILL.md here follows the installed text, so `place` is not used until Murat says so.
- **Not changed:** `meta/chunks` (its c6 note still says "No finder or quiz items yet": chunk-update changes it on Murat's word); quiz items for c6 (`prep-quiz/src/bank_chunks.js`).
- Zips in `skill-zips/` (naturalness-check, chunk-update) for Murat to upload.


### 17.11.26 — c6 add-on folded into `chunks.py` (replaces the 16.11 Claude Code finder)
- **Synced first:** `skill-upload/naturalness-check` and `chunk-update` replaced by the installed versions (read from the synced copies; separate commit). The installed naturalness-check had the chat's `chunks_c6.py` add-on and no `ledger.py place` (so `place` is out of the repo copy now too). The 16.11 Claude Code `find_c6` (and its `mastery.py` c6 line) had never been installed.
- **Built:** the add-on's `find_c6` and patterns moved word for word into `naturalness-check/scripts/chunks.py` (names prefixed `C6_`: `DET` already existed), `"c6": find_c6` in `FINDERS`; the add-on block is gone from SKILL.md and Step 3 runs `python3 chunks.py find ...`; its one judging sentence (how to decide c6 `decide`s) kept under the review-list paragraph. `chunk-update`: `status.py` COUNTABLE has c6; the "ignore that label for c6" note is gone. `skill/chunks.py` = the upload copy.
- **Tested:** Murat's 12 sentences: same as the add-on, 12/12. Full output identical to the add-on on all 208 test sentences in the repo (32 with a c6 match). `skill/tests/cases.json` 153/153 (his 12 added). The 15 sentences written on 16.11 for the never-installed finder that the add-on answers differently moved to `skill/tests/c6_known_gaps.json` (ideal answer next to what the finder gives; e.g. "get the bags out the boot" comes out correct, "They've got the furniture into the van" isn't found). Rolling rule 6/6. Real `chunks.py find` with c6 open: counted, no NOT COUNTED. `status.py`: no "can't count" on c6. `run_prep_cases.py` not run (needs spaCy; `preps.py` unchanged).
- **Not changed:** `mastery.py` (installed version: no c6 in CHUNK_CONCEPTS); `meta/chunks`; quiz items for c6.
- Zips in `skill-zips/` (naturalness-check, chunk-update) for Murat to upload.

### 14.12.26 — Finders for chunks c7 and c8
- **Why:** Murat added c7 ("questions inside a sentence keep normal word order") and c8 ("who / what / which / how many as the subject: no do/did") to the Ledger on 14.12 (`meta/chunks` version 9, both open and focus). The check would have printed `NOT COUNTED`.
- **Started from:** the 17.11 work (`claude/eloquent-noether-6uv3nd`); the installed naturalness-check and chunk-update matched the repo exactly (synced copies read 14.12).
- **Built:** `find_c7` and `find_c8` in `naturalness-check/scripts/chunks.py` (= `skill/chunks.py`), in `FINDERS`.
  - c7: an opener (do you know, can you tell me, I wonder, I don't know, never know, not sure, curious (about), no matter, I asked / asked him, don't understand / remember, figure / find out, let me know, see, explain, remind me, choose, decide, "about", and "or" after an earlier c7 clause) + how / what / when / where / why / who / which / whether / if. `WRONG` = do/does/did + subject, a modal or be + a pronoun ("how should I", "what would it"), a modal + a noun phrase, "no matter how it's good". `decide` = what / who / which + be + "the..." ("remind me what was the topics"), cut-off clauses. Not counted: "how to say", "which one to go with" (no subject), "if not / if so", quoted questions.
  - c8: sentence-initial who / what / which (+ noun) / how many (+ noun) + a past or -s verb = `correct` (with "?"; otherwise `decide`); + did / do + a verb = `WRONG` (`decide` after "So..."). Not counted: object questions, be / modals, DID in capitals, "what ... was" statements, "what a...", "What 4 stands for?".
- **Tested:** `skill/tests/cases.json` 193/193 (40 new for c7 / c8, from the definitions and Murat's own sentences); rolling rule 6/6. Over 13,374 of Murat's sentences stored in the 46 session files (18.09–11.12; stored sentences, not full transcripts): c7 20 wrong, 84 right, 4 decide over 40 sessions; every embedded-question order slip in the error lists that follows an opener is caught. c8: 1 right, 5 decide, no wrong (too rare in the stored data to judge; tested on the definitions). Murat checked the list and approved it 14.12. Real `chunks.py find` with the live `meta/chunks`: c7 and c8 counted, slot turns kept out. `status.py`: no "can't count" on c7 / c8.
- **Also:** `chunk-update/scripts/status.py` COUNTABLE has c7, c8; chunk-update SKILL.md "Counting" line and naturalness-check SKILL.md say "c7 and c8 since 14.12.26"; naturalness-check SKILL.md says how to judge c7 / c8 `decide`s.
- **Not changed:** `meta/chunks` (its c7 / c8 notes still say "No finder or quiz items yet": chunk-update changes it on Murat's word); `mastery.py` (no grammar concept for c7 / c8, like c6); `CHUNK_DEFAULT` in the quiz still lists s1 as focus (a fallback used only until the quiz reads `chunks/state`; Murat told, not changed).
- Zips in `skill-zips/` (naturalness-check, chunk-update) for Murat to upload.
