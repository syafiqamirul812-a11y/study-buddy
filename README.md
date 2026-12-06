# Study Buddy

A RAG (retrieval-augmented generation) app that answers Database subject questions from my own lecture slides, with citations.

**Status:** work in progress. Text extraction, chunking, keyword and embedding retrieval, a hybrid search, and an evaluation set are done. Answer generation and the web app are next.

## 1. Problem

My Database course material is spread across 11 slide decks. When I revise, I often know the concept (for example, "when is denormalization justified?") but not which chapter or slide explains it. Study Buddy should take a question, find the relevant slides, and answer from them with a citation such as "ch07_normalization, slides 33 to 34".

## 2. Data

- **Source:** 11 lecture-slide PDFs (Chapters 1 to 10) for a Database Systems course, based on *Database Systems: Design, Implementation, & Management* (Coronel & Morris). The slides are copyrighted course material, so they are **not** included in this repo (`data/` is git-ignored).
- **Size:** 402 slides in total.
- **Processing pipeline** (`02_extract_text.ipynb`):
  1. Extract text per slide with PyMuPDF
  2. Remove the copyright footer and stray page numbers
  3. Detect each slide's title by font size (the biggest text on the page). Plain `pypdf` returned text in a different order for each file, so the last line was often a bullet, not the title
  4. Merge multi-slide topics such as "(1 of 3), (2 of 3)" into one chunk per topic, and split anything over about 1,200 characters at a slide boundary
  5. Prepend the topic title to each chunk and keep first and last slide numbers for citations
- **Result:** 213 chunks (224 before removing the generic "Learning Objectives" slides).
- **Known gap:** 109 of 402 slides (27%) are image-only (ER diagrams, tables, figures) and have almost no extractable text. They are excluded from the index.

## 3. Approach

Retrieval, compared on the same evaluation set:

- **TF-IDF baseline:** unigrams and bigrams, English stop words, sublinear term frequency, cosine similarity
- **Sentence embeddings (current default):** `all-MiniLM-L6-v2` (384-dimensional vectors), cosine similarity. Tied with the hybrid within noise on 50 questions, so I chose the simpler method
- **Hybrid:** TF-IDF and embedding scores each rescaled to 0-1 per query, then mixed 50/50. Best on the first test set, but its edge did not hold on the held-out set

Each search returns the top 3 chunks. Each result carries its file, topic, and slide range, which become the citation.

Planned: an LLM that answers only from the retrieved chunks, then a Streamlit app.

## 4. Evaluation

**Test set:** 38 questions in [`eval/questions.md`](eval/questions.md), each with a short reference answer and the source file(s). 35 are single-source and 3 need two files.

**Metrics:**
- **Hit@1:** the top result comes from an expected source file
- **Hit@3:** an expected source file appears in the top 3
- **Answer-term coverage:** share of the key words in the reference answer that appear in the top-3 chunks (a rough proxy, since my reference answers are paraphrased)

| Version | Chunks | Hit@1 | Hit@3 | Answer-term coverage |
|---|---|---|---|---|
| TF-IDF baseline | 224 | 33/38 (87%) | 38/38 (100%) | 80% |
| + remove "Learning Objectives" slides | 213 | 33/38 (87%) | 38/38 (100%) | 81% |
| Embeddings (all-MiniLM-L6-v2) | 213 | 34/38 (89%) | 37/38 (97%) | 84% |
| Hybrid, 25% TF-IDF | 213 | 34/38 (89%) | 38/38 (100%) | 85% |
| Hybrid, 50% TF-IDF | 213 | 34/38 (89%) | 38/38 (100%) | 86% |
| Hybrid, 75% TF-IDF | 213 | 33/38 (87%) | 38/38 (100%) | 86% |

**Limitations of this evaluation:** it checks the right *file*, not the right *slide*. The questions were written from the same slides, so they share vocabulary with the text, which favours keyword search. The hybrid weight was also looked at on the same 38 questions, so part of its gain may not generalise. Treat these numbers as optimistic. A held-out set of new questions is planned. With 38 questions, one question is worth about 2.6 points, so the file-level differences between methods are small; answer-term coverage is the clearer signal.

**Held-out test:** 12 new questions (`eval/heldout_questions.md`) written after the settings above were chosen, with slide-level answers. Many are plain-language or scenario questions that do not use the course's wording. Each question is worth about 8 points, so differences of one or two questions are noise.

| Method | File Hit@1 | File Hit@3 | Slide Hit@1 | Slide Hit@3 |
|---|---|---|---|---|
| TF-IDF | 6/12 (50%) | 8/12 (67%) | 5/12 (42%) | 7/12 (58%) |
| Embeddings | 9/12 (75%) | 11/12 (92%) | 7/12 (58%) | 8/12 (67%) |
| Hybrid, 50% TF-IDF | 8/12 (67%) | 9/12 (75%) | 6/12 (50%) | 7/12 (58%) |

Findings:
- Scores drop sharply from the first test set (hybrid file Hit@3: 100% to 75%), which confirms that the first set was optimistic.
- The hybrid's edge did not replicate. Embeddings were equal or better on all four metrics, though the gaps are small.
- On all 50 questions combined, embeddings and hybrid are within one question at Hit@1 (43 vs 42), so I chose the simpler method, embeddings, as the default.
- Because I looked at these results before choosing, this set is now a development set, not a clean test. A fresh set is needed for a final check.

## 5. Failure Analysis

- **Generic slides add noise.** "Learning Objectives" slides list keywords from a whole chapter, so they matched many questions without answering any (for example, top-down vs bottom-up design). Removing them gave only a small gain.
- **Overlapping topics across chapters.** Set operators, surrogate keys, and COMMIT/ROLLBACK are covered in more than one chapter, so the top hit can come from a neighbouring chapter (Q13, Q14, Q24). That is partly defensible, but it hurts Hit@1.
- **Vocabulary mismatch.** For Q14 (COMMIT/ROLLBACK command group) and Q30 (DA vs DBA), the relevant text exists in the index but ranks 5th or lower, because the question and the slide use different words. Embeddings fixed Q13, Q14, Q29 and Q37 at rank 1.
- **Embeddings lose on some terminology questions.** Q26 (transitive dependency) dropped out of the top 3 under embeddings, and Q20 and Q38 lost the top spot, while TF-IDF got all three right. The two methods fail on different questions (7 of 38 differ), which is why mixing them helps: every hybrid weight from 25% to 75% beat both pure methods on coverage (85 to 86% vs 81% and 84%).
- **Plain-language questions fail most.** Of the 5 held-out questions the hybrid missed at slide level (H1, H4, H7, H8, H12), most describe a situation without using the textbook term: "my invoice table repeats the customer's name" (the answer is normalization) and "hide certain columns from some users" (the answer is views). Other likely causes: a word like "vendor" matching example tables in the wrong slides (H4), and an overlapping-topic neighbour (H7's second result was a Chapter 7 surrogate-key slide that was not in my answer key and may be a valid source). The first 38 questions used slide vocabulary, which hid this problem.
- **Image-only slides.** 27% of slides are unsearchable. The most affected file is `ch05_er-modeling` (22 of 40 slides). Fixing this would need OCR or an image-reading step.
- **Hit@1 is harsh on multi-source questions.** For Q37, both expected files were in the top 3, but the top hit was a third file.
- **Reference answers can understate retrieval.** Some low coverage scores come from words in my reference answers that never appear in the slides.

## 6. Demo & Next Steps

- [x] Extract and clean slide text
- [x] Detect titles, merge multi-slide topics, build chunks
- [x] 38-question evaluation set
- [x] TF-IDF baseline with error analysis
- [x] Sentence embeddings and hybrid search, compared against the baseline
- [x] Held-out question set (results in section 4)
- [ ] Rewrite plain-language questions into course vocabulary before searching
- [ ] A fresh test set of new questions once the system is stable
- [ ] Evaluate at slide level, not just file level
- [ ] LLM answers grounded in the retrieved chunks, with slide citations
- [ ] Streamlit web app and live demo
- [ ] OCR or image reading for diagram-only slides

## Project structure

```
study-buddy/
├── data/              # git-ignored: raw PDFs and processed CSVs
├── eval/
│   └── questions.md   # evaluation questions and reference answers
├── 02_extract_text.ipynb   # extraction, cleaning, chunking, TF-IDF baseline
├── 03_embeddings.ipynb     # sentence embeddings, hybrid search, comparison
├── numpy_practice.ipynb    # learning notebook
└── README.md
```

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows PowerShell
pip install numpy pandas matplotlib jupyter pymupdf pypdf scikit-learn sentence-transformers
```

Put your own slide PDFs in `data/raw/` (named like `ch01_database-systems_slides.pdf`), then run `02_extract_text.ipynb` and then `03_embeddings.ipynb` from the top.