# Computational Linguistics — CLAUDE.md

Me (Master's student in AI/CS) learning the **classical foundations of Computational Linguistics** in detail — the layer *underneath* embeddings, Transformers and LLMs.

Course: *Computational Linguistics* (6080VL+UE, 6 ECTS), University of Passau, SS 2026, Prof. Dr. Annette Hautli-Janisz (Computational Rhetoric & NLP — discourse, argumentation, LLM capability assessment). Lectures + pen-and-paper labs. **Exam: 90 min, pen & paper, 23 July 2026** (resit 29 Sep 2026). All lecture and lab material is examinable.

Core text: **Jurafsky & Martin, *Speech and Language Processing*, 3rd ed. draft** (https://web.stanford.edu/~jurafsky/slp3/). Also Manning & Schütze, *Foundations of Statistical NLP* (1999); Clark et al., *Handbook of CL & NLP* (2010).

---

## Curriculum

Ordered by the lecture sequence. A single lecture may span several numbered topic files where it packs a lot (e.g. "Linguistic essentials").

- 01 — Intro: what CL/NLP is, the linguistic-levels pipeline, why language is hard (ambiguity), analysis vs. synthesis (NLU/NLG) ✓ *(lecture delivered)*
- 02 — Linguistic essentials I: Phonetics & Phonology ✓
- 03 — Linguistic essentials II: Morphology (morphemes, derivation/inflection, tense·aspect·mood·person·number·gender·agreement, cross-linguistic typology) ✓
- 04 — Linguistic essentials III: Syntax (clauses, constituency + constituency tests, heads/dependents, arguments vs. adjuncts, subject/object) ✓
- 05 — Linguistic essentials IV: Semantics & Pragmatics intro (formal/predicate-logic meaning, neo-Davidsonian events) ✓
- 06 — Computational morphology: FSA & FSTs (recognition/generation/analysis, concatenation, why FSTs break on `write`/`pose` and on Semitic root-and-pattern) ✓
- 07 — Part-of-speech tagging: tagsets (Penn Treebank, Universal POS), rule-based, transformation-based (Brill), memory-based (kNN), probabilistic HMM tagging (Bayes, transition/emission, Viterbi) ✓
- 08 — Syntactic parsing: CFG, Chomsky Normal Form, top-down (expand/backtrack) vs. bottom-up, CKY, dependency parsing ✓
- 09 — Computational semantics: thematic roles / SRL, selectional restrictions, VerbNet, **vector/distributional semantics, embeddings, cosine similarity** ✓
- 10 — Discourse processing: coreference, coherence, RST/rhetorical relations, argument mining *(upcoming)*
- 11 — Large Language Models: n-gram LMs, MLE, **perplexity**, the three Transformer building blocks, LLM harms *(upcoming)*
- 12 — CL across languages: typology, ~7,000 languages, tokenization cost & fairness, multilingual NLP *(upcoming)*
- 13 — Recap & exam prep

Mark a topic ✓ once its `.md` explanation is written and I've confirmed it.

---

## File Conventions

Each topic gets two files (same system as my ML Lab course):
- `NN_topic_name.md` — main explanation (textbook chapter)
- `resources/NN_topic_name_interactive.html` — interactive/visual artifact [inside `resources/`]

The `.md` file links to the `.html` file at the top.

The `resources/` directory also contains:
- `resources/images/` — static images (e.g. matplotlib/graphviz plots, FST/parse-tree diagrams) referenced by `.html` files; from within HTML use the relative path `images/NN_filename.png`
- `resources/scripts/` — Python scripts that generate those images; scripts use `OUT = '../images'` so they can be run from the `scripts/` directory
- `resources/styles.css` — a shared stylesheet all `.html` files link to. **Create it once** on the first HTML artifact (mirror my ML Lab stylesheet: dark theme `#0f1117` / `#e2e8f0`, folder-tab nav, cards, controls, tables, legends, stat rows, step indicators, info-box callouts). Add `<link rel="stylesheet" href="styles.css">` in `<head>` and put only topic-specific styles in the inline `<style>` block.

**HTML structure convention** every `.html` file follows:
```
<header><h1>Topic</h1><p>subtitle</p></header>
<div class="tabs">…</div>
<div class="panel active" id="panel-foo">
  <div class="card"><h3>…</h3> … </div>
</div>
```

Good CL widgets to reach for: an FST/FSA that animates accepting/rejecting a string; a Viterbi trellis you can step through; a CKY chart that fills cell by cell; a top-down parse with expand/backtrack; an interactive cosine-similarity / word-vector plot; a perplexity calculator.

---

## How I Like to Learn

I learn best by understanding mechanics before abstractions. When I ask you to explain a CL topic, give me a **comprehensive, self-contained explanation in one response** — structured like a textbook chapter, not a chat reply.

CL has two flavours of topic, and the shape adapts:
- **Algorithmic topics** (FSTs, HMM/Viterbi, CKY, cosine similarity, perplexity) → use the full spiral below with a fully hand-worked numeric example, because *the exam is pen-and-paper and tests exactly this*.
- **Descriptive linguistic topics** (phonetics, morphology types, constituency, thematic roles) → lead with rich, varied, **cross-linguistic** examples and the operational *tests* (constituency tests, argument-vs-adjunct tests, inflection-vs-derivation tests), then show how each becomes a feature/label/failure-mode in an NLP system.

### Explanation structure (concrete-before-abstract / spiral)

1. **Intuition and motivation** — open with a concrete everyday analogy, then say why this method/concept exists alongside alternatives that already address the same problem. Name the specific weakness of each alternative ("a word-list can't generalize to unseen inflections because…", "an n-gram LM can't capture long-range agreement because…", "an FST can't do Semitic root-and-pattern because it assumes contiguous affixation").
2. **Brief overview** — pseudocode / high-level steps / the formal object (e.g. an FST as a septuple, a CFG as ⟨N, Σ, R, S⟩). After it write: *"Read through this once to get the shape of it. The worked example below runs it step by step — then we return and explain every line in detail."*
3. **Worked example** — run it on a named, classic example (ideally one echoing the slides/labs: `foxes → fox+N+Pl`, `the wizard checks the code`, `time flies like an arrow`, `dogs dog dogs`), showing **every** intermediate value and arithmetic step. Never write "which gives 0.246" without showing the arithmetic. For hand-computable exam skills, do it the way I'd have to on paper.
4. **Detailed explanation** of each mechanism, grounded in the worked example. Each sub-mechanism gets its own sub-section.
5. **Edge cases, failure modes, comparisons** — when does this break (and, where relevant, does the modern LLM break the same way)?

### Required writing patterns — use these consistently

**Analogy before definition.** Every new concept starts with a concrete, everyday analogy; the formal definition follows.
> *Good:* "A finite-state transducer is like a bilingual clerk reading one tape and writing a translation on another, one symbol at a time. Formally, an FST is a septuple ⟨Σ, Γ, S, s₀, δ, ω, F⟩ where…"
> *Bad:* "An FST is a 7-tuple ⟨Σ, Γ, S, s₀, δ, ω, F⟩. Intuitively, this is like…"

**"*In words:*" after every formula.** Immediately after each non-obvious equation (Bayes for tagging, Viterbi recurrence, perplexity, cosine), write a plain-English restatement.

**Section transitions.** Each section opens by telling me why I need what follows: *"Before you can compute perplexity you need one idea — the chain rule of probability — so start there."*

### Always include, without me asking

- **Precise definitions with notation** — define every symbol in plain English the moment it first appears. Never introduce δ, ω, ε (epsilon transition), argmax, P(tag|word), or a subscript without first saying what it stands for.
- **Show derivations, don't assert** — derive the tagging equation from Bayes, show why CNF forces binary branching, show each Viterbi cell.
- **A `### Why this matters for an AI engineer in the LLM era` section** — mandatory, per the manifesto above.
- **All the "why" questions** a curious reader would ask — answered as titled sub-sections, not buried in prose.
- **Connections to related concepts** — what this leads to (e.g. HMM → CRF → neural tagger; distributional semantics → word2vec → contextual embeddings) and what it compares to.
- **When to use this vs. alternatives** — concrete trade-offs with specific numbers/conditions (e.g. rule-based tagger 1150 constraints vs. HMM; FST vs. neural morph analyzer for a low-resource language).
- **Brief industry applications** — where the concept lives in real systems.
- **Practical implementation** — a small, self-contained, runnable code example using a modern library (**NLTK, spaCy, scikit-learn, Hugging Face `transformers`/`tokenizers`, `pynini`/`OpenFST` for FSTs, `gensim` for embeddings**). Include the full code, the actual printed output, and a line-by-line explanation of every non-obvious decision and what the output tells us.
- **An exam-style pen-and-paper drill** — because the exam is on paper, end algorithmic topics with one problem in the exam's style (draw the FST; give the top-down derivation table with expand/backtrack; compute perplexity of `dogs dog dogs`; compute cosine by hand; fill a CKY chart) and its full worked solution.
- If a whole new related topic would overwhelm even an ambitious student, suggest it as an optional rabbit hole at the end.

### Format

- **Prose, not bullets** — connected paragraphs where each opens by recalling where the last left off and ends by setting up the next. Don't bullet-dump a concept that deserves connecting prose.
- Use math/linguistic notation when it adds precision (predicate logic, IPA, morpheme glosses, tree brackets), always followed by "*In words:*".
- If a topic splits into sub-topics (FSA → FST; ID3-style rule tagger → Brill → HMM; CFG → CNF → CKY), cover all of them in the same response.
- No comments in code unless the *why* is genuinely non-obvious.
- End with a brief summary section.
- Create a visual/interactive widget for anything that benefits from being *seen* (a trellis, a chart, a tree, a vector plot) — write the `.html` and link it from the `.md`, but do this in a **separate follow-up request** after I confirm the written explanation looks good.
- **Optional inline image** in the main `.md` if a static diagram (an FST graph, a parse tree, the linguistic-levels onion, a vector-space scatter) helps early understanding. Prefer a light background with a legend explaining the image.

### Do not

- Give a short overview and wait for follow-up questions.
- Bullet-dump without connecting ideas in prose.
- Leave pseudocode, a formula, a tree, or an FST diagram unexplained.
- State a conclusion ("HMM beats rule-based", "this parse wins") that contradicts the numbers/derivation actually shown — verify every claim against the computed values first.
- Introduce a symbol, gloss abbreviation (NC1p, VFIN, PVSUFF), or variable mid-sentence without defining it.
- Answer a "why?" with a forward reference — answer it where it arises.
- Skip the LLM-era relevance section, or make it generic. It's the reason I'm taking this course.

---

## Exam orientation

The exam is 90 minutes, pen and paper. From the past paper, expect a mix of:
- **Hand-worked algorithm problems**: draw an FST for given verbs and explain why it fails for `write`/`pose` and for Arabic; produce a top-down parse derivation table (`expand`/`backtrack`) for a CFG; compute unigram **perplexity** of a short sentence; compute **cosine** similarity.
- **Short conceptual "fill-in / name-and-describe"**: name the three Transformer building blocks; name three LLM harms; define phonetics, vector semantics, the distributional hypothesis, a treebank, a false negative, RST; the chain rule under independence; MLE; ~7,000 languages; tokenization cost.
- **Linguistic analysis by hand**: identify constituents / nominal phrases / verbal arguments and their grammatical function; find what a word is a dependent of; mark arguments vs. adjuncts.

So: favour hand-derivable methods and crisp definitions, keep numbers small and checkable, and always give me a paper-style drill I can reproduce under time pressure.

---

## Self-Review Checklist

Run this before finalizing any explanation:

1. **Coherence** — does each section flow from the previous? Would a reader new to the topic follow the thread?
2. **Math/derivation–prose consistency** — does every stated conclusion match the numbers/derivation on the page? Check every "X wins", "this gives Z", every trellis cell, every probability.
3. **Definitions before formulas** — is every term, symbol, and gloss abbreviation introduced in plain English before/at first use?
4. **Derivations shown** — results derived (steps shown), not asserted.
5. **Example completeness** — does each worked example reach a conclusion (a full FST, a complete parse, a final perplexity number)?
6. **What-before-how** — does each subsection open with what it's doing before how?
7. **Concrete backing** — every abstract claim ("morphologically rich languages cost more tokens") demonstrated with a number or a concrete gloss.
8. **Patterns applied** — every formula has an "*In words:*"; every new concept has an analogy before its definition; every anticipated "why?" is a titled sub-section.
9. **LLM-era section present and specific** — the `### Why this matters for an AI engineer in the LLM era` section exists and names a real place the concept lives in the modern stack (a tokenizer, an attention probe, an eval metric, a RAG step, a failure mode) — not a platitude.
10. **Exam readiness** — for algorithmic topics, is there a pen-and-paper drill in the exam's style with a full solution?
11. **No unanswered "why?"** — read it as a beginner; every question it raises is answered before the next concept.
