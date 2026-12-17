# Outputs and column guide

[Project home](../README.md) · [Worked example](../example/README.md) · [Historical results](results.md)

## Which file to open

| File in a completed run | What it records |
| --- | --- |
| [summary.json](../example/outputs/summary.json) | Counts per condition. `valid` counts replies that passed, `suggest` and `abstain` describe those replies, and `first_pass_valid` counts replies that passed without a retry. `failed` counts rejected cases after attempts. `routed` counts cases handled by direct review. Counters appear when recorded. |
| [comparison.csv](../example/outputs/comparison.csv) | One readable row per target, with outcome, proposed tag, reason, evidence, and note for each prompt condition. Open this to discuss a result. |
| [blind_review.csv](../example/outputs/blind_review.csv) | Source context and blank review fields for an independent reviewer. |
| [predictions.jsonl](../example/outputs/predictions.jsonl) | One record per target and condition. It preserves the outcome, structured decision when available, and attempts with reply text, errors, timing, and any token counts reported by the backend. A directly routed case has an empty attempt list. |
| [prompts.jsonl](../example/outputs/prompts.jsonl) | One planned request per target and condition, with target ID, supplied card IDs, and the system and user messages. The file also records planned jobs that go straight to review. |
| [targets.json](../example/outputs/targets.json) | The selected occurrences, exact passage text, boundaries and offsets, and any review route. |
| [legacy_baseline.jsonl](../example/outputs/legacy_baseline.jsonl) | Earlier rule-based candidates and their provenance when supplied. A provisional single candidate can act as a top choice. The Poyen-Bellisle and Dakoë input tables left these candidates blank. |
| [schema.json](../example/outputs/schema.json) | The required response fields and allowed values for a model reply. |
| [manifest.json](../example/outputs/manifest.json) | The run record, including date and time, model identity and settings, input fingerprints, guideline version, and target register version. |

JSON stores structured values. JSONL stores one JSON record per line. CSV stores rows and columns. A quoted CSV cell may contain line breaks from the historical passage.

## Historical results CSV

Open [pos-decisions.csv](../results/pos-decisions.csv) for the actual historical runs. Each row describes one occurrence under one prompt condition. Filter by `source`, `condition`, or `form` to compare results. Match on `source` and `target_id` for a comparison of the same occurrence. If Excel opens all fields in one column, import the file as UTF-8 with a comma separator.

| Column | Meaning |
| --- | --- |
| `source`, `run_id` | Source label and run directory name recorded in the [results guide](results.md#saved-run-records). |
| `target_id`, `form` | Occurrence identifier within that source and its exact spelling. |
| `condition` | Prompt condition, L1, L2, or L3. See [what each condition gives the model](prompts-and-rules.md#the-three-prompt-conditions). |
| `cards_supplied`, `cards_cited` | Rule IDs included in the model request and rule IDs the model cited in its final reply. Blank cells mean no applicable IDs were recorded for that field. |
| `reply_upos`, `accepted_upos` | Tag in the final reply and tag that passed validation, respectively. A rejected reply can have a tag in the first field. Acceptance refers to technical validation. |
| `outcome`, `attempts` | `suggested`, `abstained`, `rejected`, or `routed`, with the number of model calls. Routed cases have zero attempts. |
| `reason_code`, `validation_issue` | Final reply or routing reason code, and the validator’s last reported issue for rejected replies. A model can return `SUPPORTED` in a reply that the validator rejects. Use `outcome` to identify what passed. |

## Comparison CSV

The example uses `L2_` columns. Other conditions use their own prefix, such as `L1_` or `L3_`.

| Column | Meaning |
| --- | --- |
| `target_id` | Span and token ID for the occurrence. |
| `form` | Exact spelling in the transcription. |
| `char_start`, `char_end` | Start-inclusive and end-exclusive character positions in the full source. |
| `context` | Original working passage around the target. |
| `legacy_candidates` | Earlier candidate tags, if available. |
| `legacy_top_choice` | An earlier single provisional tag when the baseline supplies one. |
| `L2_outcome` | `valid` means the reply met the technical contract. `failed` means validation or inference failed. `routed` means the case went straight to review. `missing` can appear in the report when a planned job has no saved result. |
| `L2_upos` | The proposed Universal Dependencies part-of-speech tag. A blank can reflect model abstention, direct routing, a failed reply, or a missing result. Read the outcome and reason together. |
| `L2_reason_code` | Why a structured decision was recorded, such as `SUPPORTED`, `OPEN_TAG_MAPPING`, or `BOUNDARY_REVIEW`. Errors from failed model attempts are in `predictions.jsonl`. |
| `L2_evidence` | Verbatim passage excerpt supplied as evidence by the model. |
| `L2_note` | The model’s explanation. Reviewers assess the reasoning and the proposed category. |
| `reference_upos`, `review_reason` | Added when a comparison is produced with an independent review file. |

## Blind review sheet

Give reviewers a copy of the blind sheet before sharing the comparison or the model’s replies.

The walkthrough contains an illustrative sheet. A historical blind sheet contains authentic passage text and is kept with the working run. Use the run’s manifest and the `target_id` to connect an approved review to the historical results table.

| Column | What it records |
| --- | --- |
| `source_sha256`, `source_id` | The exact source fingerprint and its readable identifier. |
| `span_id`, `target_id` | Which passage and token to review. |
| `form`, `char_start`, `char_end`, `context` | Exact form, source offsets, and original context. Preserve these values, including line breaks. |
| `guideline_version` | The guideline label under which the review is recorded. |
| `boundary_decision` | Enter `accept` if the boundary is accepted or `review` if it needs further examination. |
| `reference_upos` | Enter a supported tag only after accepting the boundary. Leave the field blank for an open category. |
| `reviewer`, `review_reason` | Record the reviewer and the linguistic reason, including the source evidence or remaining uncertainty. |

Technical validity measures whether an output conforms to the response and source-evidence checks. A linguistic evaluation compares proposed tags with independently reviewed reference labels and reports coverage alongside agreement. [Historical results](results.md)
