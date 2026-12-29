# Caissa nets history

Every net in this repository is also published as a GitHub release asset, with the net name as the tag. Caissa
downloads its default net, set by `NET_VERSION` in `CMakeLists.txt` and `src/makefile`, from these releases at build
time. Until 2026-05-16 the nets were stored in the Caissa repository itself.

Names format: usually `eval-<run>-<positions>B`, where the number is the training position count of the checkpoint;
`-permuted` means the accumulator was reordered for sparse inference with `utils permuteNet` (bit-exact outputs);
`-spsa` / `-spsa-transplant` mean an SPSA-tuned last layer.

## Architectures

| Nets | Architecture | Net format |
|---|---|---|
| eval-71, eval-75 | `(32x768 -> 1024)x2 -> 1`, CReLU, 32 king buckets, 8 output buckets by piece count | 12 |
| eval-82-383B, eval-84-144B | same, SCReLU | 12 |
| eval-ml-5-200B-permuted, eval-ml-6-160B | `(32x768 -> 1024)x2 -> pairwise CReLU -> 16 -> 32 -> 1`, 8 output buckets at every head layer | 14 |
| eval-ml-8-152B-*, eval-ml-11a-100B-spsa-transplant | `(32x768 -> 1536)x2 -> pairwise CReLU -> 16 -> 32 -> 1` | 15 |
| eval-ml-14-q16-80B-spsa-transplant | same, 16 output buckets: 8 by piece count x any queen on the board | 17 |
| eval-ti-2-120B-permuted, eval-ti-3-100B-permuted | `(32x768 -> 768)x2` piece accumulators + `(60144 threats -> 768)x2` int8 threat accumulators, summed `-> pairwise CReLU -> 16 -> 32 -> 1`, 16 output buckets as above | 18 |
| eval-tipp-1-95B-permuted | same, 59808 threats + 4560 pawn pairs in the int8 threat accumulators | 19 |

## Summary

Elo is against the previous master net, from the SPRTs quoted in the Caissa commit that switched to the net.

| Net | Default in Caissa since | Release | How it was made | STC | LTC |
|---|---|---|---|---|---|
| eval-71 | 2026-02-10 (`45f1ee7`) | 1.25 | first net with 32 king buckets, 348B positions | +2.07 ± 1.45 | +2.78 ± 1.98 |
| eval-75 | 2026-05-16 (`d8e94e1`) | | 4 sessions, 884B positions, endgame and fortress data added | +2.62 ± 1.68 | +2.79 ± 1.98 |
| eval-82-383B | 2026-06-19 (`d0fdf16`) | 1.26 | SCReLU, 383B positions in 4 LR phases | +7.17 ± 3.01 | +3.93 ± 2.78 |
| eval-84-144B | 2026-08-24 (`7aa469b`) | | fine-tune of eval-82-383B | +1.35 ± 1.06 | |
| eval-ml-5-200B-permuted | 2026-09-12 (`7d820a9`) | | first multilayer net, 2 stages | +18.21 ± 4.88 | +20.58 ± 6.13 |
| eval-ml-6-160B | 2026-09-13 (`590bb44`) | | head-only fine-tune of eval-ml-5, FT frozen | +3.30 ± 1.92 | |
| eval-ml-8-152B-permuted | 2026-09-16 (`0117173`) | | first 1536-wide net, 2 stages | +1.58 ± 1.19 | +7.32 ± 3.54 |
| eval-ml-8-152B-spsa | 2026-09-19 (`34082cc`) | 2.0 | last layer SPSA-tuned (231 params, 108K games) | +5.97 ± 2.73 | +6.09 ± 3.21 |
| eval-ml-11a-100B-spsa-transplant | 2026-10-17 (`8d2454c`) | | stage-3 fine-tune of eval-ml-8 + the SPSA tune "transplanted" | +3.47 ± 2.00 | +0.98 ± 1.25 |
| eval-ml-14-q16-80B-spsa-transplant | 2026-11-13 (`3125ca7`) | | output buckets split by queens, head-only fine-tune of eval-ml-11a + the SPSA transplant | +1.40 ± 1.08 | +1.35 ± 1.28 |
| eval-ti-2-120B-permuted | 2026-11-21 (`6443f60`) | | first threat-input net, from scratch in 2 stages, no SPSA | +2.65 ± 1.71 | +14.68 ± 5.22 |
| eval-ti-3-100B-permuted | 2026-12-19 (`db54070`) | | stage-3 continuation of eval-ti-2, 100B at low LR with slightly more data | +2.04 ± 1.43 | |
| eval-tipp-1-95B-permuted | 2026-12-29 (`c8641b3`) | | first net with pawn-pair inputs, eval-ti-3 converted + 95B at low LR, same data | +5.01 ± 2.47 | +9.85 ± 3.81 |

## Details

### eval-71
- New neural net with 32 king buckets, trained for 348B positions.
- STC +2.07 ± 1.45 (https://furybench.com/test/5025/), LTC +2.78 ± 1.98 (https://furybench.com/test/5029/).
- Caissa 1.25 net; added to this repository on 2026-06-28.

### eval-75
- Dataset 20.4B positions, trained in four sessions of 193B, 254B, 202B and 235B positions; LR 1e-5 -> 1.25e-6.
- Data changes: +32M positions from selfplay on the `endgames_cdb95105.epd` book (endgame positions, ~50% draws),
  + positions from selfplay on fortress positions, - queens-only games (7 queens + 8 pawns start position).
- STC +2.62 ± 1.68 (https://furybench.com/test/6277/), LTC +2.79 ± 1.98 (https://furybench.com/test/6282/),
  endgames +47.77 ± 1.77 (https://furybench.com/test/6285/).
- First net downloaded from this repository (Caissa `fc60c19`).

### eval-82-383B
- SCReLU activation. 383B positions on a 20.5B-position dataset in four LR phases: 138B at 1e-4 (validation error
  0.12860), 250B at 3e-5 (0.12795), 278B at 1e-5 (0.12770), 383B at 2.5e-6 (0.12768).
- STC +7.17 ± 3.01, LTC +3.93 ± 2.78, endgames +22.52 ± 5.18.
- Caissa 1.26 net.

### eval-84-144B
- Fine-tune of eval-82-383B with a cosine LR from 2e-5 to 2e-6 over 120B positions; dataset 20.5B positions.
- UHO STC +1.35 ± 1.06 (https://furybench.com/test/7208/), endgames +8.26 ± 3.10
  (https://furybench.com/test/7209/).
- Last single-layer net.

### eval-ml-5-200B-permuted
- First multilayer net. Trainer commit `d48750f`.
- Stage 1 (eval-ml-3): `trainCudaNetwork --lr 1e-3 --lambda 0.9 --seed 12345 --iterations 71600 --name eval-ml-3`;
  FT weight decay 0.01, subnet decay 0.01, FT clamp 4.0, factorizer on.
- Stage 2 (eval-ml-5): `trainCudaNetwork --net eval-ml-3-150B.pnn --lr 1e-4 --lambda 0.1 --seed 12345
  --trainingLength 200000000000 --iterations 95400 --name eval-ml-5`; FT weight decay 0.005, subnet decay 0,
  factorizer off (the stage-1 factorizer is folded into the king buckets of the packed net).
- Permuted with `permuteNet --net eval-ml-5-200B.pnn sprt10.epd.bin sprt15.bin sprt16.bin --maxPositions 500000`.
- UHO STC +18.21 ± 4.88 (https://furybench.com/test/7401/), UHO LTC +20.58 ± 6.13
  (https://furybench.com/test/7403/), DFRC STC +4.95 ± 3.02 (https://furybench.com/test/7404/), endgames
  +53.67 ± 7.28 (https://furybench.com/test/7405/), UHO 10k nodes +29.93 ± 7.14 (https://furybench.com/test/7402/).

### eval-ml-6-160B
- Head-only fine-tune of eval-ml-5-200B-permuted with the feature transformer frozen:
  `trainCudaNetwork --net eval-ml-5-200B-permuted.pnn --lr 5e-5 --lambda 0.05 --trainingLength 200000000000
  --freezeFeatureTransformer --reviveDeadNeurons --bucketLeak 0.5 --name eval-ml-6`; FT range 8.0, end LR 2.5e-6.
- STC +3.30 ± 1.92 (https://furybench.com/test/7408/), 25k nodes +1.91 ± 1.46.

### eval-ml-8-152B-permuted
- First 1536-wide net, 75.7 MB. Trainer commit `6dcd9d7`.
- Stage 1 (eval-ml-7): `trainCudaNetwork --LR 1e-3 --endLR 2.5e-6 --startLambda 0.9 --endLambda 0.5 --seed 12345
  --trainingLength 160 --bucketLeak 0.5 --name eval-ml-7`; FT weight decay 0.005, subnet decay 0, FT clamp 4.0,
  factorizer on; data without the adversarial0/1 sets.
- Stage 2 (eval-ml-8): `trainCudaNetwork --net eval-ml-7-160B.pnn --LR 1e-4 --endLR 2.5e-6 --startLambda 0.0
  --endLambda 0.0 --seed 12345 --trainingLength 150 --bucketLeak 0.5 --name eval-ml-8`; FT weight decay 0.0025,
  FT clamp 6.0, factorizer on, subnet decay 0.
- STC +1.58 ± 1.19 (https://furybench.com/test/7427/), LTC +7.32 ± 3.54 (https://furybench.com/test/7428/),
  25k nodes +22.73 ± 5.65.

### eval-ml-8-152B-spsa
- eval-ml-8-152B-permuted with the last layer (32 weights + bias per output bucket, buckets 1-7, 231 parameters)
  tuned with SPSA for 6769 iterations, 108,304 games at 6+0.06 (https://furybench.com/tune/7435/), written with
  Caissa's `scripts/patchNetLastLayer.py`.
- STC (8+0.08) +5.97 ± 2.73 (https://furybench.com/test/7436/), LTC (40+0.4) +6.09 ± 3.21
  (https://furybench.com/test/7437/).
- Caissa 2.0 net.

### eval-ml-11a-100B-spsa-transplant
- Stage 3 (eval-ml-11a), a fine-tune of eval-ml-8-152B-permuted (the net before the SPSA tune):
  `trainCudaNetwork --net eval-ml-8-152B-permuted.pnn --LR 5e-5 --endLR 2e-6 --startLambda 0.0 --endLambda 0.0
  --trainingLength 40 --bucketLeak 0.5 --name eval-ml-11a`. Fresh Adam moments, 50-iteration warmup, cosine LR
  over 40B then constant 2e-6, stopped at 100B; seed 12345, batch 32768, AdamW 0.9 / 0.999, FT weight decay
  0.0025, subnet decay 0, FT clamp 6.0, factorizer on. Trainer `feaa5ff` plus the loader filters later committed
  in `71f4344`, all off.
- Data: 2849 files, 21.0B positions. Since eval-ml-8: +16 files (0.73B positions: DFRC_UHO_15kn x4,
  UHO_Lichess_4852_v1_15kn x3, DFRC_16kn, sprt17, 7queens / 7bishops / 7knights / 7rooks missing-pawn books,
  fortresses_torch, weird_100k, 8moves_v3), -10 old 2023 selfplay files.
- Validation RMSE 0.12251 (0-10B) -> 0.12190 at 40B -> 0.12189 at 100B. Permuted with `utils permuteNet`.
- eval-ml-11a-100B-permuted vs eval-ml-8-152B-permuted: UHO STC +4.97 ± 2.44, DFRC STC +2.34 ± 1.58,
  UHO 25k nodes +2.04 ± 2.35.
- SPSA transplant: eval-ml-8-152B-spsa differs from its base only in the last layer, and eval-ml-11a's last two
  layers correlate 0.995-0.9999 with that base per bucket, so the hidden neurons still correspond. The
  per-weight difference was added: L3(eval-ml-11a) + L3(eval-ml-8-152B-spsa) - L3(eval-ml-8-152B-permuted),
  buckets 1-7, with `scripts/patchNetLastLayer.py`. No re-tuning.
- vs eval-ml-8-152B-spsa: STC +3.47 ± 2.00 (https://furybench.com/test/7644/), LTC +0.98 ± 1.25 with
  non-regression bounds, stopped at 70K games (https://furybench.com/test/7645/).

### eval-ml-14-q16-80B-spsa-transplant
- First net with 16 output buckets: bucket = `min(non-king pieces / 4, 7) * 2 + (any queen on the board)`. Net
  format 17. Caissa commit `c74b73c` (branch `queen-output-buckets`), which also adds the trainer option
  `--frozenVariants`.
- Start net: eval-ml-11a-100B-permuted (eval-ml-11a before the SPSA transplant) converted to format 17 by copying
  each of its 8 heads twice, so it evaluates exactly like the 8-bucket net (same bench).
- Stage 4 (eval-ml-14-q16), head-only fine-tune: `trainCudaNetwork --net eval-ml-11a-100B-permuted-q16.pnn --LR 5e-5
  --endLR 1e-6 --name eval-ml-14-q16 --startLambda 0 --endLambda 0 --trainingLength 80 --bucketLeak 0.5
  --freezeFeatureTransformer --frozenVariants 0,1,14,15`. Feature transformer frozen; heads 0, 1, 14 and 15 frozen
  (piece-count buckets 0 and 7, which have few positions) and byte-identical to the start net. Fresh Adam moments,
  50-iteration warmup, cosine LR over 80B then constant 1e-6, stopped at 102B; seed 12345, batch 32768, AdamW
  0.9 / 0.999, subnet decay 0, factorizer on, no neuron revival. Same data as eval-ml-11a (2849 files, 21.0B
  positions). RTX 5070, 3.22M positions/s.
- Validation RMSE 0.12333 at the start -> 0.12319, flat after 70B. The 80B checkpoint was used.
- SPSA transplant: the per-weight last-layer difference of eval-ml-11a-100B-spsa-transplant minus
  eval-ml-11a-100B-permuted (the eval-ml-8 SPSA tune) for old bucket b was added to new buckets 2b and 2b+1.
  No re-tuning.
- vs eval-ml-11a-100B-spsa-transplant: STC +1.40 ± 1.08 (https://furybench.com/test/8043/), LTC +1.35 ± 1.28 with
  non-regression bounds (https://furybench.com/test/8045/).

### eval-ti-2-120B-permuted
- First net with threat inputs: 60,144 features (attacker piece and square, victim piece and square, seen from the
  perspective; kings are neither attackers nor victims, pawns attack only pawns, knights and rooks, bishops and
  rooks do not attack queens, a pair of same-type pieces is counted once). Their int8 weights fill a separate
  threat accumulator per perspective, added to the piece accumulator before the pairwise activation. Accumulator
  width 768 (eval-ml-14: 1536), net format 18, 84.2 MB. Caissa branch `threat-inputs` (from `4ea280e`), merged into master.
- Trained from scratch, data as eval-ml-11a (2849 files, 21.0B positions). Threat weights clipped to ±127/255
  with quantization-aware training, no weight decay, initialised N(0, 0.005).
- Stage 1 (eval-ti-1): `trainCudaNetwork --LR 1e-3 --endLR 5e-6 --startLambda 0.9 --endLambda 0.5
  --trainingLength 100 --iterations 47700 --bucketLeak 0.5 --name eval-ti-1`; seed 12345, batch 32768, AdamW
  0.9 / 0.999, FT weight decay 0.0025, FT weight range 5, factorizer on. Trainer built 2026-11-15 17:34 from the
  branch at `b0131e6` ("Trainer: Simplify repeated code", committed 17:42; unverified whether the build already
  had that commit's non-functional change, the earlier commit is `d5a8a7e`). Validation RMSE 0.1155 at 100B.
- Stage 2 (eval-ti-2): `trainCudaNetwork --resume eval-ti-1/eval-ti-1-100B.ckpt --restartSchedule --LR 1e-4
  --endLR 2.5e-6 --startLambda 0 --endLambda 0 --trainingLength 120 --bucketLeak 0.5 --name eval-ti-2`. Float
  weights, factorizer and Adam moments carried over, position count reset, 50-iteration warmup, cosine LR over
  120B; no `--iterations`, stopped at 121.5B. Trainer built 2026-11-16 09:58 from `9199c96`. Validation targets
  use lambda 1, so validation RMSE rose with lambda 0 (0.1155 -> 0.1196 in the first 0.15B) and was 0.1199 at 120B.
  RTX 5070, about 2.3M positions/s. The 120B checkpoint was used.
- Permuted with `utils permuteNet --net eval-ti-2-120B.pnn --maxPositions 1000000` on 15 selfplay files and
  Fishtest1.epd.bin (`aa3da4e`, the first version that permutes the threat block): live 4-input L1 groups
  100 -> 77 of 192 per evaluation, 0 mismatches on 100,000 positions. Bench 6386874 with or without permutation.
- SHA-256 `41da7d5a07a7b8c5af8ac472a1ca5784b2a5a257df582f10c1d13d5cfc8e51f9`, identical to the trainer output.
- Before release testing: the stage-2 80B checkpoint (before the anneal) scored +43.61 ± 12.37 against master
  2.0.21 (`8563a46`) at 10k nodes in a local fastchess match (1682 games, UHO_Lichess_4852_v1). With this net
  the branch at `ab62cfd` was 22.0% slower than master (MinGW `make bmi2`, bench depth 12, 1,683,433 vs
  2,160,059 nps); `7e27d18` (+1.49%) and `c5d8d77` (+1.17%) sped it up since.
- Branch `threat-inputs` with this net vs master with eval-ml-14-q16-80B-spsa-transplant: UHO STC +2.65 ± 1.71
  (https://furybench.com/test/8077/), UHO LTC +14.68 ± 5.22 (https://furybench.com/test/8078/), endgames STC
  +5.18 ± 2.40 (https://furybench.com/test/8080/), DFRC STC +1.23 ± 0.99 (https://furybench.com/test/8079/).
- Default net since Caissa `6443f60` (2026-11-21, version 2.0.22).

### eval-ti-3-100B-permuted
- Same architecture and net format (18) as eval-ti-2-120B-permuted, 84.2 MB.
- Stage 3 (eval-ti-3): `trainCudaNetwork --resume eval-ti-2/eval-ti-2-120B.ckpt --restartSchedule --LR 2.5e-5
  --endLR 2.5e-6 --startLambda 0 --endLambda 0 --trainingLength 100 --iterations 47700 --bucketLeak 0.5 --name
  eval-ti-3`. Float weights, factorizer and Adam moments carried over from the eval-ti-2 120B checkpoint, position
  count reset, 50-iteration warmup, cosine LR over 100B; seed 12345, batch 32768, AdamW 0.9 / 0.999, FT weight
  decay 0.0025, FT weight range 5. Trainer build 2.0.22 of 2026-11-22 00:37 (master was at `f5b4b27`, whose
  trainer code is the same as `6443f60`'s; the exact build commit is unverified). RTX 5070, 2.34M positions/s,
  11.9 h. The 100B checkpoint was used.
- Data: 2860 files, 21.27B positions: eval-ti-2's 2849 files plus 11 selfplay files from 2026-12-04 (0.26B
  positions; randomBalanced, DFRC, DFRC_UHO, UHO_Lichess_4852_v1 and unbalanced-material openings).
- Validation RMSE 0.11935 at the start -> 0.11913 (the validation set changed with the data, so the numbers do not
  compare with eval-ti-2's); training RMSE 0.21711 -> 0.21689; the quantized-net validation subset did not move
  (0.12491 -> 0.12490).
- Permuted with `utils permuteNet` (command not recorded). Bench 5911420 with or without permutation.
- SHA-256 `9938c01334a68a500293337f0f789799e019a5a7e9521c03b665d584bb558428` (the permuted file the SPRTs used;
  unpermuted trainer output `c687103f7a408adb0453107216a75792ed0812e8a46274244ac85f0336eb053c`).
- Caissa master `f5b4b27` with this net vs the same commit with eval-ti-2-120B-permuted: UHO STC +2.04 ± 1.43
  (https://furybench.com/test/8142/), endgames STC +3.02 ± 1.76 (https://furybench.com/test/8192/), DFRC STC
  +2.40 ± 1.59 (https://furybench.com/test/8148/). No LTC test.
- Default net since Caissa `db54070` (2026-12-19, version 2.0.23).

### eval-tipp-1-95B-permuted
- First net with pawn-pair inputs: one feature per pair of pawns of any colors on the same or adjacent files (4,560
  rows, 1,488 of them reachable). They replace the pawn-attacks-pawn threats (60,144 -> 59,808 threat rows) and share
  the int8 threat weight block and the threat accumulators. Net format 19, 87.4 MB. Caissa branch
  `pawn-pair-inputs` (from `db54070`).
- Start: `eval-ti-3-100B.ckpt` converted from format 18 to 19 without loss (scratch script): each pawn-attacks-pawn
  row and its Adam moments copied to its pawn pair, all other pairs zero. The converted net gives the same bench as
  the original (5911420).
- Stage 4 (eval-tipp-1): `trainCudaNetwork --resume eval-ti-3-100B-v19.ckpt --restartSchedule --LR 2.5e-5 --endLR
  2.5e-6 --startLambda 0 --endLambda 0 --trainingLength 120 --iterations 57240 --bucketLeak 0.5 --name eval-tipp-1`.
  Position count reset, 50-iteration warmup, cosine LR over 120B; stopped after 95B at LR 4.8e-6, the 95B checkpoint
  was used. Seed 12345, batch 32768, AdamW 0.9 / 0.999, FT weight decay 0.0025, FT weight range 5, factorizer on.
  Trainer build 2.0.23 of 2026-12-28 01:36, from the working tree later committed as `231d50c`, with a checkpoint
  every 5B positions instead of 10B. RTX 5070, 2.16M positions/s, 12.2 h.
- Data: the same 2860 files as eval-ti-3.
- Validation RMSE 0.11926 (mean of the first 1B) -> 0.11850 (mean of 90-95B); eval-ti-3 had 0.11915 at the same
  position count, on the same validation set.
- Permuted with `utils permuteNet --net eval-tipp-1-95B.pnn --maxPositions 2500000` on sprt10.epd.bin, sprt15.bin,
  sprt17.bin, sprt14.epd.bin and selfplay_2f966e8c_DFRC_UHO_15kn_003.dat: live 4-input L1 groups 53.8% -> 41.4% per
  evaluation, 0 mismatches on 100,000 positions. Bench 6049890 with or without permutation.
- SHA-256 `22d919d93bf23d77dee053f7e2cf688ea05fa0fe7d29da291741f3001dd711ca` (the permuted file uploaded for the SPRTs;
  unpermuted trainer output `31b74a0c34f97b9399987991104093b9fb099f49639606d0f446e9a4e57641e5`).
- Pawn pairs made Caissa slower than `db54070` by 4.6% ± 2.6 on game positions and 5.7% in bench (MinGW `make bmi2`,
  converted eval-ti-3 net, identical searches).
- Caissa `231d50c` with this net vs master `db54070` with eval-ti-3-100B-permuted: UHO STC +5.01 ± 2.47
  (https://furybench.com/test/8328/), UHO LTC +9.85 ± 3.81 (https://furybench.com/test/8333/). The gain includes the
  95B positions of extra training. Not tested on the endgame and DFRC books.
- Default net since Caissa `c8641b3` (2026-12-29, version 2.0.24).
