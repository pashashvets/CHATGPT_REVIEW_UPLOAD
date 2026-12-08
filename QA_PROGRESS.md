# QA progress — Summertime Saga WIP 8648

## Source
- Source file: `CHATGPT_REVIEW_ALL.json`
- Repository: `pashashvets/CHATGPT_REVIEW_UPLOAD`
- Total records: **1683**
- The source JSON is being treated as read-only during QA. Proposed corrections belong in `QA_FIXES.json`.

## Progress snapshot
- Structural / placeholder precheck: **1683/1683** records were reported as passing the earlier automated checks. This is not a linguistic review and does not certify translation quality.
- Fully completed manual review: **0/1683**. We have not yet completed a sequential, record-by-record manual pass.
- Previously spot-discussed: approximately **30 records**. These were selected examples, not a contiguous batch, and must not be counted as fully audited.
- Remaining full manual review: **1683 records**.

## Review rules
1. Compare each Russian line with its English source and nearby dialogue/narration.
2. Check meaning, omissions/additions, natural Russian, spelling/punctuation, speaker voice, gender/number/case agreement, and consistency.
3. Preserve Ren'Py interpolation placeholders and markup/tags exactly (for example `[saga.cast.debbie]`, `{i}...{/i}`, `{nw=1.5}`).
4. Character facts established so far:
   - Anon is male.
   - Debbie is Anon's stepmother; in direct address, «мама» may be an intentional contextual adaptation.
   - Jenny and Anon are stepsiblings.
   - Kassy, Lily, and Judith are women.
   - Zana is male. Do not flag masculine forms for Zana as gender errors.
5. Do not change the source JSON during review. Log suggestions first. Ask the user only about genuinely ambiguous choices.
6. Work in sequential batches, record the exact IDs covered, and update this file after each batch.

## Previously spot-discussed IDs
These are a memory aid for earlier selective discussion, **not** a claim that the records have passed a complete audit:
- `kas02_shop_0d07a305`
- `kas02_kassy_cbe7ae72`
- `kas04_kassy1_e1c67359`
- `kas02_judith_adccf83f`
- `kas02_judith_4c60ca6f`
- `kas02_kassy_398722e8`
- `kas02_kassy_9b185bd7`
- `kas02_kassy_0d3a9e2a`
- `kas02_task1_80926489`
- `kas03_shop_a1c7bb85`
- `kas03_shop_merge_777569ca`
- `kas04_shop3_stall1b_eab753bd`
- `kas04_counter_53c7696d`
- `kas04_stall1_judith1_c8b530f7`
- `kas04_stall1_judith1_727e49ca`
- `kas04_stall1_judith1_e77ffe5b`
- `kas04_stall1_stall2a_ac10f259`
- `kas04_stall1_stall2a_e12ae4a9`
- `kas04_lily_2e6b3892`
- `kas04_rowan1_4b24ffd3`
- `kas05_kassy2_da184c5e`
- `kas05_stock_81d18d38`
- `kas05_kassy2_fbb339f4`
- `kas03_hall2_fc0d09fc`
- `kas03_hall2_6dba530c`
- `kas04_rowan1_fd131519`
- `kas04_rowan1_35c26de7`
- `kas04_shop2_05203b28`
- `kas04_counter_8d700225`
- `kas04_rowan1_a7b9ffc9`
- `kas02_judith_zana_4ecb3a18`
- `kas04_stall1_stall2b_bf52ad0a`
- `kas04_shop2_2b576649`
- `kas05_kassy2_9234fd23`
- `kas02_judith_lily1_6e9bce3b`
- `kas03_shop_merge_d317e976`
- `kas05_stock_64fe6105`

## Next actions
1. Resume from the beginning of the source JSON and review in ordered batches (target: 100–150 records per batch).
2. Keep an explicit list of every ID completed in each batch; only then increment the fully reviewed count.
3. Revisit the earlier spot-discussed records when their sequential batches are reached, so they receive the same standard of review.
4. At the end, report confirmed corrections, unresolved questions, and the final audited count.
