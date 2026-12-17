# Inputs and data dictionary

[Project home](../README.md) · [Worked example](../example/README.md) · [Outputs](outputs.md)

## Historical sources

The three `readme*.txt` files in `example/input/` are the working transcriptions used in the pilot. The same directory contains `source.txt`, the constructed text for the worked example.

| Source in this repository | Pages in Hazaël-Massieux (2008) | How the pilot used it |
| --- | --- | --- |
| [readme.txt](../example/input/readme.txt) · *Mémoires d’un Vonvon* | **330–333** | The historical notebook prepared 195 preliminary tokens across seven working passages. The first model run selected 14 occurrences. |
| [readme2.txt](../example/input/readme2.txt) · Poyen-Bellisle’s *Konpè lapen é konpè zanba* | **327–329** for the introductory note and tale, with commentary continuing onto **330** | The tale is presented as an 1894 text in a modern-spelling retranscription. The run used 186 preliminary tokens across eight working passages and selected 14 occurrences. A French commentary example was routed to language review. |
| [readme3.txt](../example/input/readme3.txt) · Dakoë letters from Basse-Terre, 1849 | **301–302** for the first letter and its French introduction, **304–305** for the third letter | The L2 run used 211 preliminary tokens across seven working passages and selected 14 occurrences from both letters and a French editorial control. An attached note number went to boundary review. The French control went to language review. |

### Source provenance

All three working transcriptions were taken from **`HazaelMassieux_Textesanciens.pdf`**, available in **FAUbox → Sources**. Cite the source as Marie-Christine Hazaël-Massieux (2008).

- ***Mémoires d’un Vonvon*.** The dialogues are from the work attributed to Tonton Dumoco. Hazaël-Massieux identifies the 1905 Fort-de-France edition (Imprimerie de « La Martinique ») in footnote 713 on p. 330. Her internal references such as pp. 138–140 refer to that earlier edition.
- **Poyen-Bellisle.** The tale originally appears in René de Poyen-Bellisle’s *Les sons et les formes du créole dans les Antilles* (1894). The model input uses Hazaël-Massieux’s modern-spelling retranscription and her surrounding editorial text. [1894 scan](https://beta-omk.manioc.org/files/original/16089/TLS17047.pdf#page=61)
- **Dakoë.** The input includes the first and third letters signed Dakoë as reproduced from *L’Avenir*. The headings give 7 and 18 July 1849, and the letters are dated in Basse-Terre on 4 and 11 July 1849, respectively. Hazaël-Massieux gives the newspaper and archival references on p. 300, including footnote 644.

The three repository copies match the SHA-256 fingerprints of the working transcriptions listed in the run manifests. The repository preserves the original line endings so the recorded character offsets still identify the same text. A bibliographic reference identifies the historical work or edition. Both references matter when citing an occurrence. [Saved run records](results.md#saved-run-records)

## Pre-annotation CSV

Each source has its own preliminary annotation table. The original *Vonvon* table uses all the columns below. The Poyen-Bellisle and Dakoë tables use the source locator, earlier POS candidates, status, and evidence fields. Repeat a run with the same table when comparing different prompt or rule versions on the same tokens. Change the table when the source transcription, working passages, token boundaries, or earlier candidates change.

The runner uses this table to locate the target and its passage. It exports earlier annotation candidates to a separate comparison baseline. Poyen-Bellisle and Dakoë have empty candidate fields. The model prompt receives the source passage, target identifier and offsets, tag definitions, and the applicable rule cards. [Prepared example prompt](../example/outputs/prompts.jsonl)

| Column | Meaning |
| --- | --- |
| `SPAN_ID` | Identifier for the working passage. |
| `TOKEN_ID` | Preliminary token number within that span. Combine it with `SPAN_ID` to identify a target, for example `DEMO001:4`. |
| `FORM` | Exact text at the selected offsets. |
| `CHAR_START`, `CHAR_END` | Character positions in the complete decoded text. Start is zero-based and included. End is excluded. They count Unicode characters. |
| `LEMMA_CANDIDATE`, `UPOS_CANDIDATES`, `LANG_CANDIDATE` | Earlier suggestions for lemma, POS, or language. Multiple POS candidates can be separated by the pipe character. Blank fields carry no prior proposal. |
| `CANDIDATE_PROVENANCE` | Where the earlier candidate came from, such as a notebook rule or source observation. |
| `LEMMA`, `UPOS`, `LANG` | Reserved fields for final decisions in the historical notebook export. The pilot export left these blank. |
| `STATUS` | The state of the earlier annotation, such as `provisional` or `unresolved`. |
| `EVIDENCE`, `NOTE` | Earlier observations or notes that may help a model/reviewer. |

[Example pre-annotation CSV](../example/input/pre_annotation.csv)

## Target register

The target register holds a `version`, `source_id`, and `source_sha256` for the transcription, with `split` and `sharing` describing the experiment. Its `targets` list gives each selected occurrence an `id` and an optional `route` for boundary or language review. A new selection within passages already covered by the CSV can reuse the token table. [Example target register](../example/input/development_targets.json)

## Linguistic references in FAUbox

Team members can find these working documents and spreadsheets in **FAUbox → Sources**. The GitHub package includes the [prompt and rule snapshot](prompts-and-rules.md) used in the runs. Use FAUbox to consult the underlying linguistic notes and review material.

| Working reference | Its role |
| --- | --- |
| `HazaelMassieux_Textesanciens.pdf` | Immediate source of all three transcriptions. See the [source page references](#historical-sources) above. |
| `Probleme Kodierung.docx` | Documents research questions including progressive versus demonstrative uses, participant forms, and interpretation of French material. The pilot translates selected questions into draft POS diagnostics. |
| `Correspondences Relevant for POS Tagging.docx` | Contains French–Creole historical form correspondences. The L3 prompt can retrieve a relevant correspondence as evidence for recognising a form. |
| `POS_Lexicon_Review.xlsx` | @Caro’s review prepared before the pilot. Its columns record span, context, form or construction, French etymon, linguistic analysis, and status. A confirmed function such as TMA can coexist with an open UPOS decision. Occurrence-level alignment is needed before scoring. |
| `LemmalistVonvon.xlsx` | MAXQDA coded-segment export. It records document, code hierarchy, beginning and ending positions, segment text, and other assigned codes. The positions identify paragraphs. Occurrence matching needs source context and character offsets. |

[Prompt material and versioning](prompts-and-rules.md) · [Review sheet columns](outputs.md#blind-review-sheet)
