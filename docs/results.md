# Historical pilot results

[Project home](../README.md) · [Method](method.md) · [Per-occurrence results](../results/pos-decisions.csv) · [Column guide](outputs.md#historical-results-csv)

## Results across the three sources

All three runs used Qwen3-8B (`qwen3:8b-q4_K_M`) through Ollama 0.13.0 with the same model digest, response format, system prompt, and `creoles-pos-draft-v1` rule set. In L2, the model received applicable draft POS diagnostics alongside the target's context. Each run selected 14 occurrences. Twelve went to the model and two went straight to review.

| Source | L2 suggestions that passed validation | Rejected after retry | Sent directly to review | Accepted tags |
| --- | ---: | ---: | ---: | --- |
| *Mémoires d’un Vonvon* | 6 of 12 | 6 | 2 | 2 PRON, 2 VERB, 1 ADJ, 1 AUX |
| Poyen-Bellisle tale | 10 of 12 | 2 | 2 | 4 PRON, 3 AUX, 3 VERB |
| Dakoë letters | 8 of 12 | 4 | 2 | 3 PRON, 2 ADP, 2 VERB, 1 ADV |

`PRON` is pronoun, `VERB` verb, `ADJ` adjective, `AUX` auxiliary, `ADP` adposition, and `ADV` adverb. The runs used different selected words and passages. These counts measure technical validation, and each tag still needs linguistic review. [Sources and selection](inputs.md#historical-sources)

A diagnostic card matched 10 of 12 L2 targets in each of the *Vonvon* and Poyen-Bellisle samples and 7 of 12 in Dakoë. The same L2 selection rule was applied in each run, so the guidance available to the model varied with the target forms. [Rules supplied by occurrence](../results/pos-decisions.csv)

All accepted L2 suggestions passed on the first attempt. The model returned zero valid abstentions in these runs. Ten of the 12 final L2 rejections involved the evidence quote, including one Dakoë reply that quoted a different occurrence of the target form. Two replies had inconsistent status, tag, or reason fields.

## What changed when the prompt changed

*Vonvon* used L1, L2, and L3 on the same targets. L1 supplied the task, tag definitions, and source context. L2 added matching POS diagnostics. L3 added matching French–Creole form correspondences. The guideline version and model configuration were fixed across these conditions. [Detailed explanation of L1, L2, and L3](prompts-and-rules.md#the-three-prompt-conditions)

| *Vonvon* condition | Guidance added to the request | Suggestions that passed | Rejected after retry | Direct review |
| --- | --- | ---: | ---: | ---: |
| L1 | Base prompt and target context | 7 of 12 | 5 | 2 |
| L2 | A POS diagnostic reached 10 of 12 model targets | 6 of 12 | 6 | 2 |
| L3 | A spelling clue reached two targets, both `vini` | 5 of 12 | 7 | 2 |

- **L1 to L2.** On the ten changed prompts, three valid tags stayed the same, one valid tag changed, one rejected case became valid, two valid cases became rejected, and three stayed rejected. The two unchanged prompts produced identical first replies.
- **L2 to L3.** One `vini` reply went from an accepted `VERB` to a rejected `VERB` because the reply fields disagreed. The other stayed rejected, with a different validation issue. The ten unchanged prompts produced identical first replies.

A supplied card shows what guidance the model received. A cited card shows what the model referred to in its reply. The paired results show how a reply changed when the prompt changed. The linguist can assess whether that change improved the analysis. [Rule IDs and outcomes by occurrence](../results/pos-decisions.csv)

## Tagging cases for discussion

| Source and exact target | Guidance and model result | Linguistic or review question |
| --- | --- | --- |
| *Vonvon* · `ca` · `H002:3` | L1, L2, and L3 all produced `PRON` and passed validation. L2 and L3 supplied `POS-CA`. | The earlier review identifies a tense, mood, or aspect function. Its project UPOS assignment remains open. |
| *Vonvon* · `moins` · `H002:2` | The accepted tag moved from `ADV` in L1 to `ADJ` in L2, which supplied `POS-MOIN`. | The change illustrates sensitivity to the diagnostic. The intended UPOS is unresolved. |
| *Vonvon* · `ka` · `H003:6` | L1 proposed `ADV` in a rejected reply. L2 supplied `PILOT-TMA` and returned `AUX` in a valid reply. | The earlier review identifies a TMA function. Agreement on the UPOS mapping is still needed. |
| Poyen-Bellisle · `a` · `P006:1` and `P006:7` | Both L2 replies cited `POS-A` and returned `PRON` with the same explanation. | One occurrence is in an exclamation and the other is between nouns. Review each context on its own. |
| Poyen-Bellisle · `bini` · `P007:9` | L2 returned a valid `VERB` and interpreted the meaning as *be* or *exist*. | The source commentary links the form to *vini*, meaning *come*. The note needs review even when the broad tag looks plausible. |
| Dakoë · `ca` · `D001:21`, `D004:17`, and `D005:24` | All three received `POS-CA`. The first two passed as `ADV` and `PRON`, respectively. The third proposed `PRON` but quoted another occurrence. | The three cases let reviewers discuss grammatical function and check whether the evidence is anchored to the intended token. |

## Review status

Six *Vonvon* targets have explicit `PRON` or `VERB` decisions in the earlier @Caro's review. On those selected development occurrences, the saved model replies agreed on four in L1 and two each in L2 and L3. The other replies failed validation. The three run folders have blank independent review sheets. The next steps are to record the earlier worksheet decisions against exact occurrence IDs, agree on the open UPOS mappings, and blind-review fresh passages before reporting accuracy or per-tag scores. [Reviewer fields](outputs.md#blind-review-sheet)

## Saved run records

The summaries and manifests come from the original run folders. They record counts, settings, fingerprints, and target IDs.

| Run | Counts | Inputs and settings |
| --- | --- | --- |
| `20261122T175959Z-run-021b5f9c` · *Vonvon* · L1, L2, L3 | [Summary](../results/vonvon-summary.json) | [Manifest](../results/vonvon-manifest.json) |
| `20261217T075513Z-run-89413870` · Poyen-Bellisle · L2 | [Summary](../results/poyen-bellisle-summary.json) | [Manifest](../results/poyen-bellisle-manifest.json) |
| `20261217T125619Z-run-0d49a091` · Dakoë · L2 | [Summary](../results/dakoe-summary.json) | [Manifest](../results/dakoe-manifest.json) |

For a complete set of output files with example passage text, use the [constructed walkthrough](../example/README.md).
