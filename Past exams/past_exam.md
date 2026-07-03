# Past Exam — Computational Linguistics (CL, Summer term 2025)

Prof. Dr. Annette Hautli-Janisz · University of Passau · 90 min, pen & paper.

> **Source & status.** Reconstructed from the four scanned photos (`1.jpeg`–`4.jpeg`) in this folder. The question wording is faithful; the **answers below are my model solutions, not an official key** — treat them as study answers and double-check against the lectures. Where the paper has obvious label typos (e.g. two "b)"s in T3) I keep the original and flag it.

---

## Overall structure

Four tasks, **50 points** total. The paper mixes hand-worked algorithm problems (parsing, FST, perplexity) with short "name-and-describe" and fill-in-the-blank items — exactly the split the course warns about.

| Task | Title | Points | Maps to lecture topic |
|---|---|---:|---|
| **T1** | Syntactic parsing (top-down, expand/backtrack) | 8 | 08 — Syntactic parsing |
| **T2** | Quiz (short analysis + fill-in-the-blank) | 20 | mixed: 02, 04, 07, 08, 09, 10, 11, 12 |
| **T3** | Computational morphology (FST) | 9 | 06 — Computational morphology |
| **T4** | Language models (Transformers, harms, perplexity) | 13 | 11 — Large Language Models |

**Point breakdown inside each task**

- **T1** — 8P: one integrated top-down parse.
- **T2** — 20P: `a/b)` "provide the solutions" 8P (4 × 2P) + `c)` "complete with the correct information" 12P (12 × 1P).
- **T3** — 9P: `a)` draw the FST 6P + `b)` why it fails for *write*/*pose* 2P + `c)` [printed as a second "b)"] why it fails for Arabic 1P.
- **T4** — 13P: `a)` three Transformer building blocks 6P + `b)` three LLM harms 3P + `c)` perplexity of *dogs dog dogs* 4P.

**Coverage note for exam prep.** This paper has *no* standalone Viterbi/HMM trellis and *no* standalone cosine-by-hand computation — but both hide inside T2's fill-ins (decision-tree tagger; cosine similarity). Don't over-index on this one paper: the syllabus says *all* lecture/lab material is examinable.

---

## T1 (8P) — Syntactic parsing

> *In top-down parsing, we build the tree from the top down. Perform the necessary derivations for the input **the wizard checks the code** using the two actions **expand** and **backtrack**. Which rule sequence yields the correct parse?*

**Grammar**

```
1. S  → NP VP        6. DET → the
2. NP → DET N         7. N  → wizard
3. VP → V NP NP       8. N  → code
4. VP → V NP          9. V  → checks
5. VP → V
```

### Possible answer

Top-down = start from `S`, always expand the **leftmost** non-terminal; when a terminal is predicted, **match** it against the next input word; on a mismatch (or a dead end) **backtrack** to the last untried alternative. Rules with several right-hand sides (VP has 3, 4, 5) are tried in listed order, so the parser will try `VP → V NP NP` *first* and only reach `VP → V NP` after backtracking.

**Derivation table** (frontier = the part of the tree still to be processed; `·` marks the input position):

| # | Frontier (leftmost non-terminal first) | Input consumed | Action |
|---:|---|---|---|
| 1 | `S` | · the wizard checks the code | expand **1**: S → NP VP |
| 2 | `NP VP` | · … | expand **2**: NP → DET N |
| 3 | `DET N VP` | · … | expand **6**: DET → the |
| 4 | `the N VP` | · … | **match** "the" |
| 5 | `N VP` | the · wizard … | expand **7**: N → wizard |
| 6 | `wizard VP` | the · … | **match** "wizard" |
| 7 | `VP` | the wizard · checks … | expand **3**: VP → V NP NP |
| 8 | `V NP NP` | … | expand **9**: V → checks |
| 9 | `checks NP NP` | … | **match** "checks" |
| 10 | `NP NP` | the wizard checks · the code | expand **2**: NP → DET N |
| 11 | `DET N NP` | … | expand **6**: DET → the |
| 12 | `the N NP` | … | **match** "the" |
| 13 | `N NP` | … the · code | expand **7**: N → wizard → **match** "wizard" vs "code" ✗ → **backtrack** |
| 14 | `N NP` | … | expand **8**: N → code |
| 15 | `code NP` | … | **match** "code" |
| 16 | `NP` | … the code · (end) | expand **2** → **6**: predict "the" vs end-of-input ✗ → **backtrack**; no NP alternative left → **backtrack VP → V NP NP fails** |
| 17 | `VP` | the wizard · checks the code | **backtrack to step 7**, try expand **4**: VP → V NP |
| 18 | `V NP` | … | expand **9**: V → checks → **match** "checks" |
| 19 | `NP` | … checks · the code | expand **2**: NP → DET N |
| 20 | `DET N` | … | expand **6**: DET → the → **match** "the" |
| 21 | `N` | … the · code | expand **7**: N → wizard → **match** "wizard" vs "code" ✗ → **backtrack** |
| 22 | `N` | … | expand **8**: N → code → **match** "code" |
| 23 | `ε` | the wizard checks the code · (end) | **frontier empty + input fully consumed → SUCCESS** |

**Correct (successful) rule sequence:** **1, 2, 6, 7, 4, 9, 2, 6, 8**

The key exam point: the parser *must* try `VP → V NP NP` (rule 3), run into the end of input with an unfilled second `NP`, and **backtrack** to `VP → V NP` (rule 4). Resulting parse tree:

```
              S
        ┌─────┴─────┐
       NP           VP
    ┌───┴───┐    ┌───┴────┐
   DET      N   V         NP
   the   wizard checks ┌───┴───┐
                      DET      N
                      the    code
```

---

## T2 (20P) — Quiz

### a/b) Provide the solutions (8P — 4 × 2P)

**1. In the sentence *There is a nice warm breeze out on the balcony*, which word is *nice* a dependent of?**

*nice* is an attributive adjective modifying the noun **breeze**. → **`nice` is a dependent of `breeze`** (its head). (*warm* is likewise a dependent of *breeze*.)

**2. Write down two constituents of *Even though Amanda was one of the best soccer players in the US, she resigned from the national team*.**

Any two well-formed sub-units count, e.g.:

- **`the national team`** (NP)
- **`from the national team`** (PP)
- **`she resigned from the national team`** (the main clause / S)
- **`Even though Amanda was one of the best soccer players in the US`** (subordinate/adverbial clause)
- **`one of the best soccer players in the US`** (NP), **`in the US`** (PP), **`Amanda`** / **`she`** (NP)

Give two — e.g. *the national team* and *in the US*. (You can justify with a constituency test: both can be replaced by a pronoun / moved as a unit.)

**3. Write down the nominal phrases in *Chicago missed two goals in the season's finals in Washington*.**

- **`Chicago`**
- **`two goals`**
- **`the season's finals`** (contains the possessive NP *the season's*) — or the larger **`the season's finals in Washington`**
- **`Washington`**

**4. Name the verbal arguments and their grammatical function in *To leave now would be a bad idea*.**

The main predicate is the copula **`would be`**. Its two arguments:

- **`To leave now`** — an infinitival clause functioning as the **subject**.
- **`a bad idea`** — the **subject/predicative complement** (predicate nominal of *be*).

(*now* inside the subject clause is an **adjunct**, not an argument, of the embedded verb *leave*.)

### c) Complete with the correct information (12P — 12 × 1P)

| # | Item | Answer |
|---:|---|---|
| 1 | Phonetics is the study of ______ in human language. | **(speech) sound** — its production, transmission, perception |
| 2 | In vector semantics we represent a word as a point in a ______ semantic space. | **multi-dimensional / high-dimensional (vector)** |
| 3 | A standard way to compute semantic similarity between embeddings is ______. | **cosine similarity** |
| 4 | A ______ is a corpus in which each sentence has been paired with a syntactic parse tree. | **treebank** |
| 5 | The fundamental relationship between joint and conditional probability is given by the ______ rule, under the assumption that two events are independent. | **chain** (rule) — `P(A,B)=P(A)P(B∣A)`, which under independence is `P(A)P(B)` |
| 6 | A ______ is the best prediction of an expected relative frequency of an event within a trial. | **maximum likelihood estimate (MLE)** |
| 7 | A decision tree is a representation of a series of one or more ______ which lead to one of a set of predefined outcomes. | **decisions / tests (on features)** |
| 8 | One of the core assumptions of the ______ is that two words are similar if they co-occur with similar words. | **distributional hypothesis** |
| 9 | ______ is a theory of coherence relations, in which coherence is referred to as rhetorical relations. | **Rhetorical Structure Theory (RST)** |
| 10 | A ______ is a negative prediction that belongs to the ground truth. | **false negative** (predicted negative, actually positive) |
| 11 | There are about ______ languages in the world. | **~7,000** |
| 12 | Languages that are more heavily segmented in LLMs have predictably ______ costs of usage. | **higher** |

---

## T3 (9P) — Computational morphology

### a) Draw one FST (6P)

> *Draw one finite-state transducer (FST) that handles the verbs **jump, play, lower** and their third-person-singular-present, past-tense, and progressive inflection. Construct it so that lookup of a verb provides the root, the info that it is a verb, and the inflectional info (e.g. `jumped` yields `jump+V+Past`). Choose your own morphological tags for 3sg-present and progressive.*

**Chosen tags:** `+V` (verb), `+3Sg` (3rd-person singular present), `+Past`, `+Prog` (progressive).

All three are **regular** verbs → pure concatenation of stem + suffix. Target mappings (lexical `:` surface):

```
jump+V+3Sg : jumps      jump+V+Past : jumped      jump+V+Prog : jumping
play+V+3Sg : plays      play+V+Past : played      play+V+Prog : playing
lower+V+3Sg : lowers    lower+V+Past : lowered    lower+V+Prog : lowering
```

**FST** (morpheme-level arcs; label = `input : output`, reading in the *analysis* direction surface→lexical — it also runs backwards for generation):

```
                jump : jump+V
        ┌────────────────────────────┐
        │        play : play+V       │
 (q0)───┼────────────────────────────┼──▶(q1)
        │       lower : lower+V      │        │   s   : +3Sg
        └────────────────────────────┘        ├──────────────▶(q2) ⟳ final
                                               │   ed  : +Past
                                               ├──────────────▶(q2)
                                               │   ing : +Prog
                                               └──────────────▶(q2)
```

- **q0 → q1:** read a stem (`jump`/`play`/`lower`), output `stem+V`.
- **q1 → q2:** read the suffix and output the matching tag (`s`→`+3Sg`, `ed`→`+Past`, `ing`→`+Prog`).
- **q2:** accepting state.

Trace: `jumped` → q0 reads `jump`, emits `jump+V` → q1 reads `ed`, emits `+Past` → q2 ✓ ⇒ **`jump+V+Past`**. (Drawing letter-by-letter arcs is also acceptable; morpheme-level arcs are cleaner and get full marks.)

### b) Why does this FST fail for *write* and *pose*? How to solve? (2P)

The FST assumes **simple concatenation with a fixed spelling**, which breaks in two ways:

- ***write*** is **irregular**: past is `wrote` (stem-internal vowel change / ablaut), not `*writed`; past participle `written`. A concatenative FST would generate the wrong `*writed`.
- ***pose*** needs **orthographic spelling rules**: it ends in silent *e*, so progressive is `posing` (drop *e*, not `*poseing`) and past is `posed` (not `*poseed`). Plain concatenation produces the wrong surface form. (`write` also drops the *e*: `writing`.)

**Fix:** (1) add an **exception/irregular lexicon** with dedicated arcs for irregular stems (e.g. `write+V+Past : wrote`); and (2) **compose** the morphotactic FST with **orthographic-rule transducers** (e-deletion, consonant doubling, etc.) — i.e. two-level (Koskenniemi) morphology, where spelling rules are separate FSTs cascaded/composed with the lexicon.

### c) [printed as a second "b)"] Why does an FST for regular English verbs not work for Arabic? (1P)

Arabic uses **root-and-pattern (templatic, non-concatenative) morphology**: a consonantal root (e.g. *k-t-b* 'write') is **interleaved** with a vowel template (*kataba* 'he wrote', *kutiba* 'it was written', *kitāb* 'book', *kātib* 'writer'). The morphemes are **discontinuous / interdigitated**, not appended in a line. An FST built for English assumes **contiguous prefix/suffix concatenation**, so it cannot represent morphemes woven through a root (you'd need multi-tape/templatic FST machinery).

---

## T4 (13P) — Language models

### a) Name the three core building blocks of Transformers; describe each in ≤2 sentences (6P)

1. **(Multi-head) self-attention.** Each token computes a weighted combination of all other tokens' representations, where the weights say how relevant every other token is to it; this is how the model mixes context and captures long-range dependencies.
2. **Position-wise feed-forward network (FFN/MLP).** A small fully-connected network applied independently to each token's vector, adding non-linear transformation capacity after attention has mixed information across positions.
3. **Positional encoding.** Since self-attention is order-agnostic (permutation-invariant), position information is injected into the token embeddings so the model knows word order.

*(Surrounding machinery some lectures also count: token **embeddings**, and **residual connections + layer normalization**. If the lecture's slide names a specific trio, use exactly that trio.)*

### b) Name three harms of LLMs; one sentence each (3P)

1. **Bias & discrimination.** Models reproduce and can amplify social biases (gender, race, religion, …) present in their web-scale training data.
2. **Misinformation / hallucination.** They produce fluent, confident text that can be factually false or fabricated, misleading users.
3. **Environmental cost.** Training and serving large models consumes large amounts of energy/water and emits substantial CO₂.

*(Other fully valid answers: **labor exploitation** — underpaid annotators exposed to toxic content, e.g. the Kenyan workers who trained ChatGPT; **privacy** — memorization/leakage of personal data; **toxic-content generation**; **copyright/IP**; **over-reliance / deskilling**.)*

### c) Perplexity of *dogs dog dogs* (4P)

> *`dogs` appears 8 times in a 10-word text; `dog` appears twice. What is the perplexity of a **unigram** language model trained on this text seeing the sentence **`dogs dog dogs`**?*

**Step 1 — MLE unigram probabilities** (relative frequency over the 10-word training text):

$$P(\text{dogs}) = \tfrac{8}{10} = 0.8, \qquad P(\text{dog}) = \tfrac{2}{10} = 0.2$$

**Step 2 — probability of the test sentence** (unigram = independent factors, `N = 3` words):

$$P(\text{dogs dog dogs}) = P(\text{dogs})\cdot P(\text{dog})\cdot P(\text{dogs}) = 0.8 \times 0.2 \times 0.8 = 0.128$$

**Step 3 — perplexity** (the inverse `N`-th root of the sentence probability):

$$PP = P(W)^{-\frac{1}{N}} = 0.128^{-\frac{1}{3}} = \frac{1}{\sqrt[3]{0.128}}$$

Compute the cube root: `0.504³ = 0.504 × 0.504 × 0.504 = 0.12802…`, so `∛0.128 ≈ 0.5040`.

$$PP = \frac{1}{0.5040} \approx \boxed{1.98}$$

*In words:* the model is, on average, choosing among **~2** equally-likely words at each step — sensible, since the training vocabulary is essentially just two words (`dogs`, `dog`) with `dogs` the more likely. (Equivalent form: `PP = (1/0.128)^{1/3} = 7.8125^{1/3} ≈ 1.98`.)

---

## Quick self-test checklist (redo under time pressure)

- [ ] **T1:** reproduce the derivation table *including the backtrack* from `VP→V NP NP` to `VP→V NP`; final sequence **1 2 6 7 4 9 2 6 8**.
- [ ] **T2a/b:** dependency head of an adjective; two constituents; list the NPs; subject vs. predicative complement of a copula.
- [ ] **T2c:** the 12 one-word definitions (phonetics, cosine, treebank, chain rule, MLE, distributional hypothesis, RST, false negative, ~7000, higher).
- [ ] **T3:** draw the 3-state FST with your own tags; explain *write*/*pose* (irregular + e-deletion → exception lexicon + spelling-rule composition) and Arabic (root-and-pattern, non-concatenative).
- [ ] **T4:** three Transformer blocks; three LLM harms; **perplexity = 0.128^(−1/3) ≈ 1.98** with every arithmetic step shown.
