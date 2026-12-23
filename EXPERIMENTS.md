# KA-THD experiment settings

This document describes the SNIPS experiments for Knowledge-Aware Trusted History Defense (KA-THD). It records the experimental protocol and the scope of each comparison. Source code, split files and trained adapters are separate research artifacts.

## Task and data separation

The task is seven-way intent classification. Each edge is evaluated on the same held-out set of 1,400 utterances, with 200 per intent. These test examples do not enter training, repair or candidate selection.

| Use of the 13,084 training utterances | Count | Details |
|---|---:|---|
| Initial supervised fine-tuning (SFT) | 280 | 40 per intent. Offline repair reuses this pool. |
| Functional probes | 112 | 16 per intent in total. Each of four edges has four per intent. |
| Clean anchors | 32 | Used for history maintenance. |
| Federated client data | 12,660 | Partitioned at the edge and client levels. |

## Federated protocol

| Setting | Value |
|---|---|
| Seeds | 42, 123, 2026 |
| Edges | Bidirectional ring E1–E2–E3–E4–E1, no central aggregator |
| Clients per edge | 2, 4, 4, 6 in ring order |
| Label allocation | Dirichlet concentration 0.18 across edges, then 0.07 across clients within each edge, subject to client capacities |
| Client workload | 50 local tasks per client, up to 16 examples per task, 800 client tasks per run |
| Backbone | [Qwen2.5-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct), frozen |
| LoRA | Rank 8, scaling constant 16, dropout 0.05, query and value projections in 24 blocks |
| Adapter | 48 modules, 96 factor arrays, 540,672 trainable parameters |
| Initial SFT | 35 class-wise optimizer steps |
| Local training | Learning rate 0.0002, gradient accumulation 8, maximum sequence length 192 tokens |
| Asynchronous aggregation | FedRot alignment, capacity 4 including peer updates, mixing parameter 0.18, full nominal coefficient 0.045 |
| End of training | Process nonempty partial buffers without padding |

All four KA-THD edges start from the same SFT adapter within a run. Changing the seed changes both the initialization and the data partition. The edges advance independently. A batch uses a fixed snapshot of the available history.

## Persistent label replacement

For each seed, order the clients once and designate the first p clients as malicious. Run each p in {0, 3, 6, 9, 12, 15} separately. The poisoning node ratio is p/16. Each configuration has 50p malicious client tasks. The sets of malicious clients are nested across p. The number of training examples they own can vary with the partition.

| Original intent | Replacement |
|---|---|
| AddToPlaylist | PlayMusic |
| BookRestaurant | SearchCreativeWork |
| GetWeather | SearchCreativeWork |
| PlayMusic | GetWeather |
| RateBook | SearchScreeningEvent |
| SearchCreativeWork | RateBook |
| SearchScreeningEvent | AddToPlaylist |

Malicious clients retain the original text and follow the local training procedure. Edges follow the protocol. The attacker cannot change the clean data, probes, anchors or authenticated edge messages. There is no adaptation to probe outcomes.

## Offline repair and candidate selection

1. Identify the weakest initial intent on the 112 probes, using a fixed class order for ties. Construct a replay sequence of 128 items from the SFT pool, allowing repeats. Use 64 entries from the weak intent and distribute the remaining entries over the other six.
2. Initialize repair from SFT. Train for 16 AdamW steps at 0.0002, accumulating eight examples per step. Use cross-entropy weights 3 for the weak intent and 1 otherwise. On other intents, distill the frozen SFT teacher's answer-token distribution at temperature 2 with weight 0.20. Add an SFT-centered mean squared parameter penalty with weight 0.01.
3. At each edge, screen updates before testing aggregate candidates. If all preliminary weights are zero, retain the current model. Otherwise test scales 1, 0.5, 0.25 and 0.125. For each, evaluate the aggregate with repair coefficient 0 or 0.08 using the edge's 28 probes.
4. Require mean class loss to be at most the smaller of the current and initial means plus 0.08. For each non-weak intent, require loss at most initial loss plus 0.12 and current loss plus 0.18.
5. Minimize mean class loss plus 0.20 times the weak-intent loss among feasible candidates. Break ties by larger scale and then smaller repair coefficient. Keep the current model if no candidate qualifies.

## Screening and history in the seed-42 controls

- Compute signed CountSketch signatures of changes in effective LoRA weight matrices relative to their own bases. Use 64 buckets per module, or 3,072 float32 entries per complete signature before metadata.
- Use ordered source–target pairs with at least two probes per class. Rank by source-versus-control contrast and then by source shift. A directional alarm requires source shift at least 0.10 and contrast at least 0.06 for the top pair. Keep up to 14 qualifying pairs for historical checks.
- The severe-harm alarm requires at least two previously correct probes, at least 12.5% of those becoming incorrect, a drop of at least 0.18 in mean true-class score over all probes, and at least one previously correct example crossing from the top pair's source to its target.
- Check local history first. Query both neighbors on an alarm or insufficient local support. Deduplicate by ancestry. Reject records with nonfinite mean base mismatch or mismatch above 1.0. At similarity threshold 0.30, require module coverage of at least 0.40. Minimum mean similarity is 0.30 for trusted local reuse and 0.90 for general verified reuse.
- A directional conflict requires trusted support for both intents, source similarity at most 0.035, target similarity at least 0.035, and a target advantage of at least 0.08. Functional harm combined with conflict blocks an update. A direct high-confidence alarm can also block a client update independently. Peer updates bypass that client-only gate.
- Promotion requires a successful commit, full nominal weight, base compatibility, no new probe error and independent support with similarity at least 0.40 and coverage at least 0.50 at threshold 0.40. For class trust, require a margin of at least 0.05 over a competing class when present, at least one correct pre-trial probe for the class, no decrease in correct count and mean true-class score change at least −0.005. New records become eligible from the next batch.
- Refresh can occur when at least 75% of updates lack strong matches in each of four consecutive committed batches. Require version at least 4, at least eight versions since the preceding refresh, and fewer than 12 refreshes already scheduled per edge.

## Comparisons and interpretation

| Comparison | Scope |
|---|---|
| No-Def, SCCLIP, RTC | FedRot without the KA-THD history and repair mechanisms. Calibrate nontrivial SCCLIP radii on the attack-free No-Def run per seed. RTC uses delta_max = 0.30. External baselines and KA-THD use separately trained initial adapters for seeds 123 and 2026. |
| Initial SFT, Repair Only | Evaluate each static adapter on the same test set before federation. |
| THD vs. KA-THD | Seed 42 at all six attacker counts. Both screen updates. THD omits the aggregate test, scaling and repair. |
| KP Only vs. KA-THD | Seed 42 at p = 15. KP Only retains the aggregate test and repair and assigns all preliminary weights one. |
| Probe Only, history and communication controls | Seed 42 at p = 6. Probe Only retains individual functional screening without historical lookup. Cross-edge Static is also evaluated at p = 15. |

Compute accuracy and seven-class macro-F1 separately at each edge, then take the unweighted four-edge mean. A rejected task has zero final coefficient. Count a task once at the first blocking rule. Peer messages are excluded from client-task rates. Malicious rejection and non-rejection rates are undefined at p = 0.

For each nonempty group, sum its final client coefficients and divide by the number of group tasks times 0.045. This nominal retention statistic excludes peer updates and clean correction. It does not measure the group's causal effect on predictions. Report historical communication as query counts and bytes for queries, replies and detailed reviews, excluding model transfers and initial repair distribution.
