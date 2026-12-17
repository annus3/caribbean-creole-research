# Prompts, rule cards, and versions

[Project home](../README.md) · [Inputs](inputs.md) · [Worked example](../example/README.md) · [Results](results.md)

## What the model receives

Each request asks for the part of speech of **one occurrence**. The system prompt defines the task and how to reply. The target-specific message gives the model the passage, the exact spelling and character positions of the target, and definitions for the Universal POS tags, such as `PRON` for pronoun and `VERB` for verb. It also identifies the draft guideline version and includes any guidance selected for that prompt condition. The `reviewed_examples` list was empty in every run. [System prompt](../reference/system_prompt.txt) · [Example prepared messages](../example/outputs/prompts.jsonl)

## The three prompt conditions

L1, L2, and L3 describe three ways of prompting the **same Qwen3 model**. The historical comparison keeps the model, settings, response format, validation checks, and guideline version fixed. On *Vonvon*, all three conditions were applied to the same occurrences so readers can see what changed when the prompt included additional guidance. [Comparison in the results](results.md#what-changed-when-the-prompt-changed)

| Condition | Information supplied | What it lets us examine |
| --- | --- | --- |
| **L1 · Base prompt** | Task instructions, tag definitions, and the target in its source context. | How the model responds using the passage and general tag definitions. |
| **L2 · POS diagnostics** | L1 plus any matching draft diagnostic cards about grammatical function. | How the reply changes when the model gets a targeted linguistic question about the form. |
| **L3 · Form correspondences** | L2 plus any matching French–Creole correspondence cards. | How the reply changes when the model also gets a clue about how to recognise the historical form. |

### L1. Read the passage with the base instructions

The model sees which word to tag, where it occurs, and what the available categories mean. It can suggest one tag supported by a verbatim quote or abstain when the evidence is insufficient. The prompt contains no target-specific rule cards. This gives us a baseline for adding the project’s linguistic guidance.

### L2. Add a diagnostic question about the target form

A diagnostic card points to **what to look for in context**. For `ka`, `PILOT-TMA` asks the model to examine whether the form contributes to tense, mood, or aspect and to distinguish that function from a lexical predicate. The project’s choice of UPOS tag for preverbal TMA markers remains open. For `ca`, `POS-CA` asks the model to consider progressive and demonstrative uses. These cards pose questions and state the limits of the guidance. [Draft POS diagnostics](../reference/rules_v1.json)

### L3. Add a clue about the historical form

A correspondence card can help the model **recognise a form**. For `vini`, `COR-FINAL-R` gives the example `venir → vini` to illustrate loss of final /r/. The model still has to support a proposed POS tag from the occurrence’s role in the passage. L3 keeps any L2 card that matched and adds only the applicable correspondences. [French–Creole correspondence cards](../reference/rules_v1.json)

### How the cards and results relate

The rule snapshot contains eight POS diagnostics and 14 correspondence clues. The runner looks up cards against the selected word's spelling, ignoring case while keeping accents. It uses the forms listed on each card. If adding a condition supplies no new card for a target, its prompt stays the same. In the exported results, `cards_supplied` records what the model received and `cards_cited` records what it referred to in its reply. A citation records the model's stated use of the card. [Results columns](outputs.md#historical-results-csv)

| Historical occurrence | L1 | L2 | L3 |
| --- | --- | --- | --- |
| *Vonvon* `ka` · `H003:6` | Proposed `ADV` (adverb) in a rejected reply. | Received `PILOT-TMA` and proposed `AUX` (auxiliary) in a reply that passed validation. | Received the same diagnostic and returned the same reply as L2. |
| *Vonvon* `vini` · `H002:19` | Proposed `VERB` in a reply that passed validation. | No diagnostic matched. The reply was identical to L1. | Received `COR-FINAL-R` and still proposed `VERB`. The validator rejected the reply because the suggestion conflicted with its reason code. |

The Poyen-Bellisle tale and the Dakoë letters ran under L2. Only *Vonvon* has a same-target comparison of all three conditions. In that run, L2 changed the prompt for 10 of 12 model targets. L3 added a clue for two, both `vini`. Passing validation means the reply met the response and source-evidence checks. A linguist can assess the proposed category and explanation separately. [Historical outcomes](../results/pos-decisions.csv)

## How replies are checked

The [response schema](../reference/schema.json) lists the required fields, permitted output values, and response shape. The validator also checks that a proposed tag has a literal quote containing the specified occurrence and that status, UPOS, and reason agree. In this draft the response contract reserves `null` for abstention. The UD category `X` awaits a project policy. [Universal POS tags](https://universaldependencies.org/u/pos/)

## What changes a rule version

The current rule label is `creoles-pos-draft-v1`. We assign that label in the rule file. The file hash records the exact bytes that a run used. Every run manifest records both, along with the source, other inputs, and model identity. [Historical run manifests](results.md#saved-run-records)

| Change | Effect |
| --- | --- |
| Edit these GitHub documentation pages | The run records and rule version stay tied to the inputs used for inference. |
| Add a document to the working folder | The pilot reads its configured inputs. A new file becomes a tracked reference when it is listed among the rule sources with its fingerprint. |
| Re-save a pinned Word document | If its bytes change, the pilot stops at the source check. After review, updating its pinned fingerprint also changes the hash of the rule snapshot. A metadata or formatting edit can leave the applicable guidance at the same draft version. |
| Revise a diagnostic or adopt a new annotation decision | Update the affected card, verify where it is retrieved, and assign a new guideline label such as `creoles-pos-draft-v2`. A new run records the revised guidance and file hash. |
| Add a historical passage or switch to another text | Prepare the corresponding source-linked CSV and target register. The rule version follows the guidance used for that run. |

The same Qwen model can be used to compare two rule revisions on the same source, boundaries, and targets. This is a change to the instructions supplied at inference time. [Results](results.md)
