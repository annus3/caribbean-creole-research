# CREOLES historical part-of-speech pilot

CREOLES studies speech in and discourse on French-based Caribbean Creoles from the 17th to the 19th centuries. This pilot tests whether a local language model can suggest a grammatical category for a particular word in a historical passage. A linguist can trace each proposal back to the original spelling, inspect the evidence, and record a decision.

## Start here

| If you want to… | Open this page |
| --- | --- |
| See what we built and what the pilot found | [Pilot results](docs/results.md) |
| See how we propose to compare versions and choose one for linguistic review | [Evaluation benchmarks and version selection](docs/evaluation-benchmarks.md) |
| Follow one word from source text to a review sheet | [Worked example](example/README.md) |
| Open the three transcriptions, find the references in FAUbox, or look up input columns | [Inputs and data dictionary](docs/inputs.md) |
| Understand what L1, L2, and L3 give the model | [Prompt conditions and rule cards](docs/prompts-and-rules.md#the-three-prompt-conditions) |
| Interpret a results file or prepare a blind review | [Outputs and column guide](docs/outputs.md) |
| Understand the workflow and project context | [Method and terminology](docs/method.md) |

## Current results at a glance

I ran Qwen3-8B locally on selected words from *Mémoires d’un Vonvon*, the Poyen-Bellisle tale, and the Dakoë letters. With **L2**, the prompt that adds relevant POS guidance for the target word, **6 of 12**, **10 of 12**, and **8 of 12** model replies passed validation, respectively. These counts measure technical checks. Linguistic accuracy on held-out historical text remains unmeasured. [Three-source results and tagging cases](docs/results.md)

The [historical decision table](results/pos-decisions.csv) contains 70 records across 42 distinct occurrences. Each record links a target and prompt condition to the rules supplied, the proposed tag, and the validation outcome. The worked example uses a constructed passage and illustrative replies to explain the full file structure. [Guide to the files and columns](docs/outputs.md)

## License

The original documentation is available under CC BY 4.0. The historical transcriptions and research data have separate provenance and are outside the documentation license. [License and scope](LICENSE.md) · [Source provenance](docs/inputs.md#source-provenance)
