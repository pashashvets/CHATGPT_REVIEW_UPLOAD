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

## Sequential QA — batch 1 (source positions 1–120)
- Source records inspected: **120**.
- Previously spot-discussed IDs skipped from the new audit count: **4** (kas02_shop_0d07a305, kas02_kassy_cbe7ae72, kas04_kassy1_e1c67359, kas02_judith_lily1_6e9bce3b).
- Newly audited records: **116**.
- New QA observations: 8 entries added to `QA_FIXES.json` (proposals/context questions only; none applied to the source JSON).
- Confirmed clear issue: `kas05_stock_65e820b1` adds profanity absent from the English source; proposed neutral interrupted opening pending scene context.
- The 4 previously discussed records in this slice remain excluded from the new-audit count and were not re-evaluated.

### Batch 1 — newly audited IDs
- `ivy_toy_shop_intro1_c4919328`
- `ivy_toy_shop_intro1_cfbc71c8`
- `ivy_toy_shop_intro1_c4b14834`
- `ivy_toy_shop_intro1_67ba7ac1`
- `ivy_toy_shop_outro_45af5b04`
- `ivy_toy_shop_outro_038109bb`
- `jen26_intro_4a8d4939`
- `jen26_intro_b4db612b`
- `jen26_intro_56073ee1`
- `jen26_intro_5cfba1d5`
- `jen26_intro_b47d962e`
- `jez01_setup_kassy_44faad1a`
- `jez01_setup_kassy_b7aff86f`
- `jez01_setup_kassy_d72e1b78`
- `jez01_setup_kassy_d3961297`
- `jez01_setup_kassy_b536a735`
- `jos04_josie_198ac403`
- `jos_lounge_merge_9f367c7d`
- `kas01_intro_f7f1d04a`
- `kas01_intro_82309b92`
- `kas01_intro_ca2c80f0`
- `kas01_intro_960c0702`
- `kas01_intro_20780e67`
- `kas01_intro_ab06cdde`
- `kas01_intro_0f271638`
- `kas01_intro_086d256f`
- `kas01_intro_2034b38d`
- `kas01_intro_a121a3ed`
- `kas01_intro_6247817b`
- `kas01_intro_2723ee77`
- `kas01_intro_0d42ce9b`
- `kas01_intro_5260f4be`
- `kas01_intro_eb325196`
- `kas01_stall1_f5e14022`
- `kas01_stall1_c720c0a8`
- `kas01_stall1_35a5c760`
- `kas01_stall1_525a2040`
- `kas01_stall1_32c143c1`
- `kas01_stall1_c706b69b`
- `kas01_stall1_525a2040_1`
- `kas01_stall1_a99fa7fa`
- `kas01_stall1_24090d88`
- `kas01_stall1_71a347ef`
- `kas01_shop2_5c453ddb`
- `kas01_shop2_7df14d52`
- `kas01_shop2_8bfe61c6`
- `kas01_shop2_judith_52f4bdc6`
- `kas02_intro_kassy1_c7aca62f`
- `kas02_intro_kassy1_eb325196`
- `kas02_intro_kassy1_dcfd2f55`
- `kas02_shop_88d8aff8`
- `kas02_judith_57ebafd2`
- `kas02_judith_9442b5b2`
- `kas02_judith_merge_001b1e2e`
- `kas02_judith_merge_1c0c19fd`
- `kas02_judith_lily2_1b3d9f75`
- `kas02_judith_titomi_684c502c`
- `kas02_judith_vee_9588f34b`
- `kas02_kassy_cb73b6ed`
- `kas02_kassy_af0f138f`
- `kas02_kassy_ad572f8e`
- `kas02_kassy_2c5e7926`
- `kas02_broom_b584fe30`
- `kas02_task1_ae4e57a8`
- `kas02_task1_9cf94620`
- `kas02_task3_eb325196`
- `kas02_task3_a611a287`
- `kas02_task3_eb325196_1`
- `kas02_task3_e4cf5f8d`
- `kas03_setup_kassy_b24caf95`
- `kas03_hall1_a14340eb`
- `kas03_shop_c201fab1`
- `kas03_shop_b8370b78`
- `kas03_shop_21fb6e53`
- `kas03_shop_d9a1f753`
- `kas03_shop_bdf9ca45`
- `kas03_shop_f0dcf461`
- `kas04_intro_44ac0797`
- `kas04_shop1_0d04352c`
- `kas04_stall1_judith1_b2ef5898`
- `kas04_stall1_judith1_9b2630d4`
- `kas04_stall1_judith1_c706b69b`
- `kas04_stall1_judith1_fede5a25`
- `kas04_stall1_judith1_bd82b1a4`
- `kas04_shop2_ebad1b4e`
- `kas04_shop2_6a59d820`
- `kas04_shop2_26cfe0af`
- `kas04_shop2_fa58ee2e`
- `kas04_shop3_stall1a_de808e3c`
- `kas04_counter_3f6a84c6`
- `kas04_counter_dbce7856`
- `kas04_counter_67996e57`
- `kas04_judith_57ebafd2`
- `kas04_kassy1_ada629e7`
- `kas04_kassy1_58458961`
- `kas04_rowan1_f40c9948`
- `kas04_rowan1_f693bfc0`
- `kas05_setup_kassy1a_da68ab2b`
- `kas05_setup_kassy2_4df20238`
- `kas05_kassy1_075f3be4`
- `kas05_stock_65e820b1`
- `kas05_stock_457463a7`
- `kas05_vent1_judith1_a7f4348c`
- `kas05_kassy2_fc0dbaae`
- `kas05_kassy2_759a2138`
- `kas05_kassy2_d7cb5706`
- `store_aisle_lock_78dda840`
- `titomi_sushi_shop_intro1_1bff55a5`
- `titomi_sushi_shop_intro1_a841fe2e`
- `titomi_sushi_shop_intro1_4e091aa0`
- `zana_cinema_lobby_intro1_96a14321`
- `kas01_intro_c9724c39`
- `kas01_intro_76cca9cc`
- `kas01_intro_8c2598cc`
- `kas01_intro_36b38d35`
- `kas01_intro_118479d2`
