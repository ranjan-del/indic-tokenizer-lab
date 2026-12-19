# Datasets

No dataset is included in or selected for this repository yet. Every candidate must be verified for availability, version, licence, consent, redistribution rights and suitability before use. Public availability does not grant redistribution rights.

## Governance Rules

- Start with small, legally usable, documented samples.
- Prefer publishing manifests, scripts, checksums and aggregate results over redistributing source text where terms are unclear.
- Do not scrape unlicensed corpora.
- Do not commit large datasets to Git.

## Manifest Fields

Each corpus manifest records:

- Source URL and version or commit.
- Licence and access date.
- Language and script labels, with label confidence.
- Domain and collection method.
- Filtering, deduplication and normalisation steps.
- Sample counts and exclusion reasons.
- Whether text may be redistributed or only referenced by identifier.
- File checksums.

## Candidate Sources

| Candidate | Use | What is verified | What is pending |
|---|---|---|---|
| FLORES-200 / FLORES+ | Parallel sentences for English, Hindi, Kannada | Original repository archived 21 November 2023; 3,001 sentences across dev, devtest and hidden test; successor is FLORES+ (R4, R5) | Licence, language codes, access conditions, current version |
| IN22 (IN22-Gen, IN22-Conv) | Parallel sentences across 22 Indian languages | IN22-Gen 1,024 sentences, IN22-Conv 1,503 sentences (R8) | Licence and redistribution terms |
| Other AI4Bharat resources | Monolingual and parallel Indian-language text | None | Specific datasets, licences, versions |
| Common Voice text and transcripts | Informal sentences | None | Licence, suitability for text analysis |
| Hinglish and romanised code-mixed corpora | Code-mixed slice | None | No candidate identified |
| Candidate set of about 1,012 parallel sentences | Parallel slice | Not present in this repository | Existence, provenance, licence ([decision 0005](decisions/0005-unverified-parallel-sentence-dataset.md)) |

## Initial Language Categories

| Category | Script | Data status |
|---|---|---|
| English | Latin | Candidate: FLORES+ or IN22 |
| Hindi | Devanagari | Candidate: FLORES+ or IN22 |
| Kannada | Kannada | Candidate: FLORES+ or IN22 |
| Hinglish | Latin and Devanagari, code-mixed | No candidate yet (blocker) |

## Text Types to Cover

Native script, romanised, code-mixed conversation, formal, informal, technical, parallel translations, numerals, punctuation and named entities.
