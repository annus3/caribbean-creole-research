# Method and terminology

[Project home](../README.md) · [Worked example](../example/README.md) · [Results](results.md)

## Research context

CREOLES concerns French-based Caribbean Creoles in historical sources. The wider project design connects archival material and Zotero metadata to text preparation, MAXQDA annotation, TEI exchange, and a digital atlas. Within that workflow, the pilot prepares grammatical suggestions for individual occurrences and gives linguists a way to review them. [CREOLES project description](https://anr.fr/Projet-ANR-25-FRAL-0004)

Earlier project notebooks cover corpus exploration, human annotation, and tokenization. They include examples from Haitian Autogramm and supervised POS classification for Naija. This historical pilot uses an existing Qwen3 model with task-specific prompts and selected historical occurrences. A separate study of modern Martinican Creole provides broader context for the POS ambiguity discussed here. [Mompelat’s Martinican Creole benchmark](https://aclanthology.org/2025.clasp-main.1/)

## How one word moves through the pilot

1. **Keep the transcription.** Preserve spelling, punctuation, and line breaks in the supplied text.
2. **Mark a working passage.** Give it a span ID and record preliminary token boundaries. A passage can include more than one sentence.
3. **Choose a target.** Give the model the particular word, its position in the text, the surrounding passage, and any relevant project guidance. A target flagged for boundary or language review goes straight to a reviewer.
4. **Check the response.** Verify the target ID, exact spelling, allowed tag, status, and evidence. A proposed tag requires a literal source quote that includes that occurrence.
5. **Record the human decision.** A reviewer can accept the boundary, propose a reference part of speech, or leave the category open with a reason. The source and model proposal stay available for comparison.

## Experiment design

Each source contributes 14 selected occurrences. Twelve were queried individually with their surrounding passage, and two followed review routes set during preparation. The selection includes ambiguous forms and routing examples. The runs measure behavior on this development sample. They provide no estimate of corpus-wide accuracy.

All three runs used temperature 0, seed 42, a 4,096-token context limit, up to 512 output tokens, and thinking disabled. The runner requests structured JSON and checks the reply against both its response contract and the source. It allows up to two attempts per model target. [Saved run records](results.md#saved-run-records)

L1, L2, and L3 vary the guidance the same model receives for a target. All three sources ran under L2. The *Vonvon* sample also ran under L1 and L3 so we could compare replies for the same occurrences. [The three prompt conditions](prompts-and-rules.md#the-three-prompt-conditions)

## Terms used throughout the package

| Term | Meaning in this pilot |
| --- | --- |
| **Occurrence** | One instance of a word in one place. Two identical spellings can have different functions. |
| **FORM** | The exact spelling of the selected occurrence in the supplied transcription. |
| **Lemma** | A lexical headword used to group forms. |
| **Etymon** | A historical source form. The colleague’s review workbook records a French etymon where established. |
| **POS and UPOS** | POS is part of speech. UPOS is the coarse-grained tag inventory from Universal Dependencies, with tags such as `PRON` for pronoun, `VERB` for verb, and `AUX` for auxiliary. |
| **TMA** | Tense, mood, and aspect. A reviewer can identify this function and leave the project’s UPOS assignment unresolved. |
| **Abstention** | The model returns an uncertainty or review reason and leaves the tag empty. |
| **Direct review** | A preparation decision sends the occurrence to a reviewer before any model request. |

The tag inventory, the model’s response format, and the interpretive guidance are documented together. [Prompts and rules](prompts-and-rules.md) · [Universal Dependencies part-of-speech inventory](https://universaldependencies.org/u/pos/)
