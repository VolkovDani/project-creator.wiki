# Process graph grounding evaluation

[Русская версия](https://github.com/VolkovDani/project-creator/wiki/Process-Graph-Grounding-RU) · [Verification](https://github.com/VolkovDani/project-creator/wiki/Verification)

## What we measured

The evaluation used the local Qwen2.5-7B-Instruct OpenVINO NPU profile with 4,096 input tokens and 512 output tokens. Project Creator used revision `9b3066d`. The comparison replayed both batch handling paths against the same read-only snapshot of 69 requirements. It reused the same upstream replies for common requests in memory and quantified the relation candidates and final draft.

| Batch handling | Finished batches | Failed batches | Usable information in the draft |
| --- | ---: | ---: | --- |
| Before splitting on an exhausted response | 4 | 2 | Seven explicit relations from the literal extractor |
| After splitting on an exhausted response | 6 | 0 | One unsupported placeholder transition |

The second path retained a candidate whose citations existed. They did not establish the transition between its two generic labels. A surviving model edge disabled the literal extractor for the entire draft.

## Shorter input experiment

A focused set of four reviewed requirements included three explicit action–outcome examples and one case with an ambiguous actor. The prompt requested source wording, a specific actor, an action, and an explicit outcome. It identified the requirement for each candidate. Each batch had a 512-token output limit.

| Requirements per call | Calls | Actual input tokens | Truncated or invalid responses | Candidates passing literal label checks and content review |
| ---: | ---: | --- | ---: | ---: |
| 1 | 4 | 433–498 | 0 | 0 of 4 |
| 2 | 2 | 531–623 | 0 | 0 of 4 |
| 4 | 1 | 806 | 0 | 0 of 4 |

The outputs included invented actors, changed wording, source purposes presented as outcomes, and a copied sample outcome. This is a diagnostic sample for one local profile. It cannot establish a model ranking. The source texts and raw responses remained local.

## Selected design

Keep the current profile limits and the existing bounded split when a response is truncated. Prefer source-grounded extraction for explicit clauses and use model proposals to supplement it. Keep separate rules, actions, states, conditions, and alternative branches. An actor–action–outcome chain is one example of a supported structure.

Check both endpoint labels against the cited source. Match words with case folding and conservative grammatical equivalence. For example, `требуется` and `требует` can share an explicitly recognized form. Reject vocabulary absent from the source, generic placeholders, and ordering without explicit sequence evidence. Keep literal clauses when model candidates are rejected or cover other sources. Preserve the original quote and version when rendering or exporting the result.

[Synthetic regression work item](https://github.com/VolkovDani/project-creator/issues/381)

## Verification after implementation

On Project Creator revision `f35ba2b`, a run for the same project term inspected 69 requirements. All eight batches completed successfully. The partial draft contained 12 nodes and eight cited edges. The existing diagram layout placed the nodes on three levels, with three confirmed paths of three nodes. The earlier placeholder transition and the link based on a shortened role were absent.

The local model profile and token budgets stayed the same. The graph preserves the complete actor label in a user-story request and keeps the exact source wording in its citations. [Implementation and tests](https://github.com/VolkovDani/project-creator/pull/384)
