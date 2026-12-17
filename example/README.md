# Worked example from word to review sheet

[Project home](../README.md) · [Input columns](../docs/inputs.md) · [Output columns](../docs/outputs.md)

This walkthrough uses the constructed text `source.txt` and illustrative replies. It shows the file structure and the validation steps. The three `readme*.txt` files alongside it are the working transcriptions used in the Qwen runs. [Historical source guide](../docs/inputs.md#historical-sources) · [Historical results](../docs/results.md)

1. Open the [example source text](input/source.txt). The first line reads `Aline ka li liv la.`
2. Open the [pre-annotation table](input/pre_annotation.csv). The first `liv` is token `4` in span `DEMO001`. Its offsets are 12 through 15, with 15 excluded. The [target register](input/development_targets.json) selects it as `DEMO001:4`.
3. Open the [comparison](outputs/comparison.csv). Find `DEMO001:4` to see the example tag `NOUN`, the evidence `li liv la`, and the reason. The same table shows outcomes for the other three targets.
4. Open the [blind review sheet](outputs/blind_review.csv). It gives the same occurrence and exact context with blank columns for the reviewer’s own decision.

| Target | Illustrative outcome | What to notice |
| --- | --- | --- |
| `DEMO001:2` · `ka` | Valid abstention | The example records the TMA reading and leaves UPOS empty because the mapping is open. |
| `DEMO001:4` · `liv` | Valid `NOUN` suggestion | The structured reply supplies the exact target and a verbatim source quote. |
| `DEMO002:1` · `Yo` | Rejected reply | The invented evidence drops the digits from the source string. The raw record shows the failed attempt and retry. |
| `DEMO002:3` · `liv714` | Routed to boundary review | The digits stay in the source token, and the case goes to a reviewer before any request. |

The [prepared prompts](outputs/prompts.jsonl) show what a request looks like. The [raw reply records](outputs/predictions.jsonl) show how attempts, decisions, and failures are stored. The [example summary](outputs/summary.json) and [example manifest](outputs/manifest.json) are labeled as illustrative. [All output files](../docs/outputs.md#which-file-to-open)
