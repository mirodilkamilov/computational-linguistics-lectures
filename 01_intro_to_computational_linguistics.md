# 01 — Introduction to Computational Linguistics

> **Interactive companion:** [`resources/01_intro_to_computational_linguistics_interactive.html`](resources/01_intro_to_computational_linguistics_interactive.html) — a clickable version of the linguistic-levels pipeline and an ambiguity explorer. *(Built in the follow-up step, once you confirm this chapter reads well.)*

This is the map of the whole course. Everything after this — phonetics, morphology, FSTs, POS tagging, parsing, semantics, discourse, LLMs — is a zoom-in on one box of a single pipeline that we set up here. So the goal of this chapter is not to teach an algorithm; it is to give you the coordinate system you will use to *locate* every later topic, and to answer the one question the whole field is organised around: **why is getting a machine to understand and produce language so hard, when a four-year-old does it effortlessly?**

---

## 1. Intuition and motivation: what problem are we even solving?

Imagine you hire a brilliant clerk who has never heard a human language, and you sit them behind a slot in a wall. Through the slot come slips of paper with marks on them; their job is to push back slips that a human would judge as a sensible, correct, appropriate reply. The clerk has no ears, no childhood, no body, no shared afternoon in a kitchen where someone said "pass the salt" and a hand moved. They have only the marks. **Computational Linguistics is the discipline of writing the instruction manual for that clerk** — the rules, statistics, and representations that turn marks-in into marks-out without anyone ever "understanding" in the human sense.

The reason this is a *science* and not just engineering is that the marks are not arbitrary. Human language is a system with deep, discoverable structure at several levels at once, and the same message is simultaneously a pattern of sounds, a sequence of word-parts, a grammatical tree, a logical proposition, and a move in a social game. The clerk who ignores any one of those levels will fail on some slips. The whole first lecture is a tour of those levels and of the specific, nasty ways language defeats a naïve clerk.

Before defining the field formally, notice why we can't sidestep it. The obvious "just look it up" approaches all break:

- A **dictionary/word-list** clerk fails because the same string means different things (*bank* = riverside or financial institution) and different strings mean the same thing (*car* / *automobile*), so no lookup table maps words to meanings.
- A **fixed phrasebook** clerk fails because language is *productive*: you can always build a sentence never uttered before ("the purple wizard audited my quarterly refactor"), so no finite list of sentences suffices.
- A **grammar-checker-only** clerk fails because grammaticality is not the goal — *meaning in context* is. "Have you emptied the dishwasher?" is grammatical whether it is a question or a reproach; the marks alone underdetermine which.

Computational Linguistics exists precisely because each easy answer leaves a residue, and the residue is where all the interesting failures — and all the money — live.

### What Computational Linguistics *is* (the definition, now that you feel the need for it)

The lecture's guiding question is the cleanest one-liner in the field:

> *"How can we get machines to understand and generate language?"*

Formally, **Computational Linguistics (CL)** explores how human language might be *automatically processed and interpreted*, and it does so along two joined tracks:

1. **Consider the mathematical and logical characteristics of natural language** — treat language as a formal object with structure you can describe with automata, grammars, logic, and probability.
2. **Develop algorithms to identify, extract, and make sense of linguistic data** — turn that structure into running systems.

*In words:* CL is half **linguistics as a formal science** (what *is* the structure of language?) and half **algorithms** (how do we compute over that structure at scale?). One hand describes the object; the other hand builds the machine.

### CL vs. NLP — are they the same thing?

You will see "Computational Linguistics" and "Natural Language Processing" used almost interchangeably, and in this course they effectively are. The traditional, soft distinction: **CL** leans toward the *scientific* goal — using computation to understand *how language works* (a computational model as a theory of the phenomenon). **NLP** leans toward the *engineering* goal — building systems that *do useful things* with language (spell-check, search, translation, dialogue). The prof's own subfield, *Computational Rhetoric*, is a good illustration that the two are inseparable: you build an argument-mining system (NLP) *in order to* test a theory of how arguments cohere (CL). For exam purposes, treat CL ⊇ NLP as overlapping labels for the same enterprise, and don't lose sleep over the boundary.

### Where it already lives in your day

CL is "at the center of a large bunch of technology we use in everyday life." The lecture's application list runs from simple to complex, and it's worth seeing the spread because different levels of the pipeline power different apps:

- **Spell checking, keyword search, finding synonyms** — mostly morphology + lexical semantics.
- **Information extraction** (pull "who did what to whom, when" out of prose) — syntax + semantics.
- **Machine translation** — the whole stack, twice (understand source, generate target).
- **Spoken dialogue systems** (Siri, Alexa) — phonetics on the way in, everything else, then generation on the way out.
- **Complex question answering** — the hard end: semantics + discourse + world knowledge.

Keep this spread in mind: it previews that the pipeline we build next is not academic bookkeeping — each box is load-bearing for real products.

---

## 2. What is special about human language?

Before the pipeline, the lecture pauses on a deceptively deep question: *what kind of thing is a human language, formally?* The answer shapes everything, so we take it slowly.

**Analogy first.** A thermostat "reacts" to temperature, and a sunflower "tracks" the sun, but neither is *communicating* — they are just coupled to an environmental signal. Contrast that with you writing `avocado` on a shopping list. Nothing about the world forced those seven letters; you *chose* a symbol to convey a meaning to another mind. That deliberate, meaning-carrying choice is the essence of language.

Formally, the lecture makes two claims:

**(1) A human language is a system specifically constructed to convey the speaker/writer's meaning.** It is *not just an environmental signal* — it is deliberate communication, using an encoding that (amazingly) small children acquire quickly and without instruction. That last point is a genuine scientific puzzle: no one drills a two-year-old on relative clauses, yet they get them.

**(2) A human language is a discrete / symbolic / categorical signalling system.** *In words:* the basic units are **categories**, not continuous shades. The word *airplane* is the symbol ✈; the word *avocado* is the symbol 🥑; there is no "60% airplane" word halfway between them the way there is a temperature halfway between 20°C and 21°C. Language quantises meaning into discrete symbols.

There are **minor exceptions for expressive signalling** — "I looooove it" or "Whooompppaaaa" stretch a symbol to leak affect — but these are marginal. The system is *presumably* discrete because of **signal reliability**: discrete categories survive noise (a crackly phone line, messy handwriting) far better than a continuous signal would, because the receiver only has to snap each unit to the nearest category. And crucially: **symbols are not just an invention of logic or classical AI.** Human language was symbolic long before anyone wrote a Prolog program; the symbol/continuous split is a fact about *us*, which is exactly why a purely continuous neural network has to work to *recover* discreteness we take for granted.

### One symbol, many encodings — the invariance that justifies the whole pipeline

Here is the payoff, and it is the hinge of the lecture. The categorical symbols of a language can be **encoded as a physical signal in several different ways**:

- **sound** (speech),
- **gesture** (sign languages — full natural languages, not pantomime),
- **images** (writing).

And the key line: **the symbol is invariant across different encodings.** The word *cat* is "the same word" whether spoken aloud, fingerspelled, or typed. The meaning and the grammatical behaviour live at the level of the *symbol*, above any particular physical channel.

This is *why* Computational Linguistics can factor the problem into levels. Because the symbol is invariant across encodings, we can peel off the channel-specific front-end (turn sound or pixels into symbols) and then run the *same* symbolic machinery — morphology, syntax, semantics — regardless of whether the input arrived as audio or text. That factorisation is exactly the pipeline in the next section. Hold onto the phrase "the symbol is invariant across encodings"; it is both an exam-ready sentence and the philosophical license for everything we do.

---

## 3. The linguistic-levels pipeline (the spine of the whole course)

This is the single most important diagram in the lecture, because the entire syllabus is a walk down it. The idea: language understanding is decomposed into a stack of levels, each taking the output of the one below and adding a richer layer of structure. Two different front doors (speech vs. text) feed into a shared symbolic core.

```
        speech                                text
          │                                     │
          ▼                                     ▼
 ┌──────────────────────┐          ┌──────────────────────────┐
 │ Phonetic /           │          │  OCR / Tokenization       │
 │ Phonological Analysis│          │  (marks  →  symbols)      │
 └──────────┬───────────┘          └────────────┬─────────────┘
            └──────────────┬────────────────────┘
                           ▼
                ┌────────────────────────┐
                │  Morphological analysis │   words  →  morphemes + features
                └───────────┬────────────┘
                            ▼
                ┌────────────────────────┐
                │  Syntactic analysis     │   words   →  grammatical structure
                └───────────┬────────────┘
                            ▼
                ┌────────────────────────┐
                │  Semantic Interpretation│   structure  →  meaning
                └───────────┬────────────┘
                            ▼
                ┌────────────────────────┐
                │  Discourse Processing   │   sentence  →  meaning-in-context
                └────────────────────────┘
```

*Read through this once to get the shape of it. The worked example below runs a single sentence down the whole stack, showing what each box actually produces — then we return and explain every level in detail.*

Notice two things about the shape. First, the two entry points (`speech` and `text`) **converge** at morphology: once you have symbols, it no longer matters how they arrived — that is the invariance principle from §2, drawn as a diagram. Second, the flow is **bottom-up**: each level assumes the one below has done its job. (We'll see in §3.7 why real understanding also needs *top-down* feedback, which is where ambiguity forces the levels to talk back to each other.)

### 3.0 Worked example — one sentence down the entire pipeline

Let's push the course's own running sentence, **"The wizard checks the code."**, through every box. This is the descriptive analogue of a "hand-worked numeric example": we show what each level literally outputs.

**Entry — text branch (Tokenization).** Raw input is a character stream: `The wizard checks the code.` Tokenization splits it into linguistic units:

```
["The", "wizard", "checks", "the", "code", "."]
```

Six tokens (the period is its own token). Trivial here — but §5 will show that this "trivial" step is a minefield in the wild.

*(Entry — speech branch, for contrast.)* Had this been spoken, the front-end would instead do **phonetic/phonological analysis**: map the acoustic wave to a sequence of sounds, e.g. the final sound of *checks* is the voiceless /s/ (not /z/), because it follows the voiceless /k/ — the exact "brakes vs. waves" phenomenon from §3.1. Either way, we arrive at the same six symbols.

**Morphological analysis.** Break each word into morphemes and read off its features:

- `The` → determiner, definite.
- `wizard` → `wizard` (a single free morpheme), Noun, Singular.
- `checks` → `check` + `-s`, i.e. **check + Verb + 3rd-person + Singular + Present**. (Notice `checks` is *also* analysable as `check + Noun + Plural` — a fork we'll return to under ambiguity.)
- `code` → `code`, Noun, Singular.

**Syntactic analysis.** Assemble the words into a grammatical tree. Using the course's toy grammar (`S → NP VP`, `NP → Det N`, `VP → V NP`):

```
              S
        ┌─────┴─────┐
       NP           VP
    ┌───┴───┐    ┌───┴────┐
   Det      N   V         NP
    │       │   │      ┌───┴───┐
   The   wizard checks Det     N
                        │      │
                       the    code
```

*In words:* the sentence is a subject noun phrase *the wizard* combined with a verb phrase *checks the code*; inside the VP, *checks* is the verb and *the code* is its object.

**Semantic interpretation.** Map that structure to a meaning representation. In the neo-Davidsonian style you'll meet in topic 05:

$$\exists e.\ \textit{check}(e)\ \wedge\ \textit{Agent}(e, \textit{wizard})\ \wedge\ \textit{Theme}(e, \textit{code})$$

*In words:* "there exists an event `e` that is a *checking*; the doer (**Agent**) of `e` is the wizard, and the thing checked (**Theme**) is the code." (Symbols: `∃e` = "there exists an event e"; `∧` = logical "and"; `check`, `Agent`, `Theme` are predicates.) The point of this layer is that *the wizard* and *the code* are no longer just tree nodes — they now play *roles* in an event.

**Discourse processing.** Look *beyond* the single sentence. The determiner *the* in *the code* signals that the code is **given/known** — it presupposes a specific code already salient in the conversation (which code? the discourse must supply it). And pragmatically, the very same sentence uttered by a team lead in a stand-up ("The wizard checks the code.") can function not as a neutral report but as an *assignment* or a *mild reassurance*. Same symbols; the *situation* fixes the force.

That single trace is the course in miniature. Now we unpack each level.

### 3.1 Phonetics and Phonology — the sound front-end (topic 02)

**Phonetics is the study of human sound**, across three faces: **production** (articulatory — how the vocal tract makes the sound), **transmission** (acoustic — the sound as a physical wave), and **perception** (auditive — how the ear/brain recover it). **Phonology is the study of the sound *system*** within a language and across languages — the rules governing how sounds pattern and change.

The lecture's tiny, perfect example: the letter **'s' in *brakes* versus *waves***. Spelled the same, but *brakes* ends in a voiceless /s/ and *waves* ends in a voiced /z/. Why? Because English phonology assimilates the plural/3rd-person ending to the *voicing* of the preceding sound: after voiceless /k/ you get /s/; after voiced /v/ you get /z/. Nobody taught you this rule, yet you obey it flawlessly. So phonology is about **how speech sounds transform depending on their situation and their position in syllables, words, and sentences.** For CL, this is the layer that turns a messy acoustic wave into clean discrete symbols — and it's where ASR (speech recognition) lives.

### 3.2 Morphology — the study of words (topics 03, 06)

**Morphology is the study of words** and, more precisely, of **morphemes: the minimal units of words that carry meaning and cannot be subdivided further.** *Foxes* is not atomic — it is `fox` (a meaning-bearing chunk) + `-es` (plural). Chop `fox` in half and you get *fo-* and *-x*, which mean nothing; so `fox` is a morpheme, and so is `-es`.

**Morphological parsing** is the process of determining the morphemes a given word is built from — for instance with **Finite State Transducers** (the machinery of topic 06). The lecture's canonical notation:

```
foxes  :  fox+Noun+Pl
```

*In words:* the surface word *foxes* analyses into the lemma *fox*, tagged as a Noun, marked Plural. This is the exact skill the exam tests when it asks you to "draw an FST for these verbs." Morphology is also where languages diverge wildly: English glues on a handful of endings, Turkish stacks a dozen, and Arabic weaves morphemes *through* a root — a fact that will come back to bite tokenizers (§9).

### 3.3 Syntax — grammatical structure (topics 04, 08)

**Syntax is the grammatical structure of words and phrases used to create coherent sentences** — the rules that say *the wizard checks the code* is well-formed but *checks wizard the the code* is not. **Syntactic parsing** (recovering that structure, as in the tree above) "has attracted huge attention in the last 20 years of NLP research," and it's the heart of topics 04 and 08 (constituency, dependency, CFGs, CKY). The exam's top-down-parsing question ("*the wizard checks the code*", expand/backtrack) is pure syntax.

### 3.4 Semantics — the study of meaning (topics 05, 09)

**Semantics is the study of the meaning of individual words and phrases**, in a language or in a particular context. The lecture draws a useful two-way split:

- **Semantic *representation*** — the *format* in which we express meaning (e.g. the predicate-logic formula above).
- **Semantic *interpretation*** — the *process* of deriving meaning from a word stream, e.g. mapping a syntactic structure onto a semantic structure.

The lecture also flags where the field went: **"latest developments in NLP use distributed word representations to approximate word meaning."** That single sentence is the seed of topic 09 (vector/distributional semantics, embeddings, cosine similarity) and, through it, of the entire embedding stack under modern LLMs.

### 3.5 Pragmatics / Discourse — meaning in situation (topic 10)

**Pragmatics deals with the meanings and effects that come from the *use* of language in particular situations.** It is explicitly called **one of the hard areas of NLP**, because it means *looking beyond the sentence*: determining the meaning **and the function** of a sentence within a context. "It's cold in here" can *be* a request to close the window; nothing in the words says so — the situation does. The prof's own research example is **argument mining** (finding claims, premises, and their relations in text), which sits squarely here. This is topic 10 (coreference, coherence, RST, argument mining).

### 3.6 Why decompose into levels at all?

Because it makes an impossible problem *modular and debuggable*. If the clerk of §1 returns a wrong slip, a level-structured system lets you ask a diagnostic sequence: *Did we mis-hear the sound? Mis-split the morphemes? Build the wrong tree? Assign the wrong roles? Miss the context?* Each level is a place to insert a test, a dataset, and a metric. The alternative — one monolithic black box mapping marks to marks — gives you a wrong answer and no handle on *why*. (This "levels as a diagnostic map" idea is exactly how the levels stay useful in the LLM era; see §8.)

### 3.7 Why is the pipeline drawn bottom-up if understanding needs the top?

Good instinct — and the honest answer is that the clean bottom-up arrow is an *idealisation*. Real interpretation has feedback: you often can't finish a lower level without a guess from a higher one. "I saw a man with a telescope" cannot be syntactically resolved without semantic/world knowledge about who plausibly holds telescopes. This mutual dependence between levels is not a bug in the diagram; it is the *source of ambiguity*, which is the subject of the next section — and the reason language is hard.

---

## 4. What makes CL hard? Ambiguity

If you remember one answer to "why is language hard," make it this: **ambiguity.** A single surface form is compatible with multiple analyses, and the number of analyses can explode combinatorially as a sentence grows. The beautiful structural insight of the lecture is that **ambiguity occurs at every level of the pipeline** — so the pipeline doubles as a *taxonomy of ways to be misunderstood.* Let's take the lecture's examples one level at a time.

### 4.1 The lecture's six ambiguity types, mapped to levels

**Phonetic ambiguity — "wreck a nice beach."** Said aloud at speed, this is acoustically almost identical to **"recognize speech."** The sound stream doesn't cleanly mark word boundaries (there are no little silences between spoken words), so the phonetic front-end must guess the segmentation. (Classic cousin: "I scream" vs. "ice cream.") *Level: phonetics/phonology.*

**Word-sense ambiguity — "I went to the bank."** *Bank* = the side of a river, or a financial institution. One spelling, two meanings (a *homonym*). Choosing correctly is **Word Sense Disambiguation**. *Level: lexical semantics.*

**Part-of-speech ambiguity — "I made her duck."** A masterpiece, because it forks at *three* words at once. *make* can mean cook / create / cause / (magically) transform; *her* can be a possessive ("her duck") or an object pronoun ("made *her*"); *duck* can be a noun (the bird) or a verb (to lower your head). Multiplying these out yields at least five readings: (1) I cooked duck *for* her; (2) I cooked the duck *belonging to* her; (3) I made (created) the toy duck she owns; (4) I *caused her* to lower her head; (5) I magically *turned her into* a duck. Resolving it starts with getting each word's **part of speech** right. *Level: morphology/syntax boundary.*

**Attachment ambiguity — "I saw a man with a telescope."** Who has the telescope? Either the prepositional phrase *with a telescope* attaches to *saw* (I used a telescope to see him) or to *a man* (I saw a man who had a telescope). Same words, two different *trees*. *Level: syntax.*

**Coordination ambiguity — "If you love money problems show up."** Where does the clause break? Reading A: "If you love money, problems show up." Reading B: "If you love, money problems show up." The scope of the coordination/clause boundary is undetermined. (Cousin: "old men and women" — are the women old too?) *Level: syntax.*

**Speech-act ambiguity — "Have you emptied the dishwasher?"** Literally a yes/no question about a past event. But in a shared household it is very likely a *request* ("please empty it") or a *reproach* ("you still haven't!"). The **illocutionary force** — what the utterance *does* — is undetermined by the words. *Level: pragmatics.*

Line these up and the taxonomy is undeniable: **one ambiguity type per level.** That is why the exam's fill-in-the-blank quiz and its "which reading?" items are really testing whether you can *locate* a difficulty on the pipeline.

| Ambiguity type | Example | Pipeline level | What's underdetermined |
|---|---|---|---|
| Phonetic | *wreck a nice beach* | phonetics/phonology | word segmentation of the sound stream |
| Word sense | *I went to the bank* | lexical semantics | which meaning of a word |
| Part of speech | *I made her duck* | morphology/syntax | the category of each word |
| Attachment | *I saw a man with a telescope* | syntax | where a phrase attaches in the tree |
| Coordination | *If you love money problems show up* | syntax | scope of a clause/coordination boundary |
| Speech act | *Have you emptied the dishwasher?* | pragmatics | the function/force of the utterance |

### 4.2 Crash blossoms — ambiguity in the wild

A **crash blossom** is a headline whose compression makes it accidentally double-meaning. (The name comes from a real headline, "Violinist Linked to JAL Crash Blossoms.") The lecture's specimens:

- **"Teacher Strikes Idle Kids."** Either *a teacher hits lazy kids* (Strikes = verb "hits", Idle = adjective) or *teachers' strikes make kids idle* (Strikes = noun, Idle = verb).
- **"Hospitals Are Sued by 7 Foot Doctors."** Either *seven-foot-tall doctors* ([7-foot] [doctors]) or *seven foot-doctors*, i.e. podiatrists ([7] [foot-doctors]).
- **"Local High School Dropouts Cut in Half."** Either *the dropout rate fell by 50%* or the gruesome literal reading.
- **"St John Ambulance to teach teens to help stab victims."** Either *teach teens to assist people who were stabbed* (help [stab victims]) or the alarming *teach teens to assist in stabbing* ([help-stab] victims).

Crash blossoms are pedagogically gold because a single example is simultaneously a POS ambiguity, an attachment ambiguity, and a bracketing ambiguity — you feel the levels colliding.

### 4.3 Text-only: the ambiguity that writing *creates*

Speech carries **prosody** — stress, pitch, rhythm — that text throws away. So some sentences are unambiguous when spoken and *seven-ways* ambiguous when written. The lecture's example is the famous:

> **I never said she stole my money.**

Put the stress on each successive word and the meaning flips:

1. **I** never said she stole my money — *someone else* said it.
2. I **never** said she stole my money — I *deny* ever saying it.
3. I never **said** she stole my money — I *implied* it, didn't *say* it.
4. I never said **she** stole my money — someone *else* stole it.
5. I never said she **stole** my money — she *borrowed* it, maybe.
6. I never said she stole **my** money — she stole *someone else's*.
7. I never said she stole my **money** — she stole something else of mine.

Seven meanings, one string. This is the counter-intuitive lesson: text is not simply "speech minus sound." Removing the acoustic channel *deletes* the disambiguating cues that prosody provided, so a text-only system is in some ways handed a *harder* problem than a speech system. (It's easier in other ways — no segmentation of a noisy wave — which is why §3's two front-doors are genuinely different.)

### 4.4 Why is ambiguity *the* hard problem, rather than vocabulary size or speed?

Because vocabulary and speed are *quantitative* problems — throw memory and CPU at them. Ambiguity is *qualitative*: the correct analysis is often not recoverable from the sentence at all; it requires world knowledge, context, or the speaker's intent, none of which is in the marks. The clerk behind the wall literally cannot know whether *the bank* is riverside or financial without information the slip doesn't contain. Every later algorithm in this course — the HMM's transition probabilities for tagging, the parser's disambiguation, cosine similarity for word sense — is at bottom a *machine for choosing among ambiguous analyses.* Ambiguity is not one topic among many; it is the through-line.

---

## 5. Other things that make CL hard

Ambiguity is the deep problem, but the lecture is honest that even *shallow* text fights back.

### 5.1 Non-standard language

Real text is not the tidy prose of a grammar textbook.

- **Colloquial / non-standard writing.** A tweet like *"@justinbieber Were SOO PROUD of what youve accomplished! U taught us 2 #neversaynever"* breaks spelling, capitalisation, and apostrophes all at once. And **informal use** can *invert* meaning: "This is sh\*t" (bad) vs. "This is *the* sh\*t" (great) — one determiner flips the polarity, which wrecks a naïve sentiment classifier. (The Felbo et al. 2017 emoji study on the slide shows how differently people react to the two.)
- **Special phrases.** **Tricky entities** ("Let It Be was recorded" — *Let It Be* is a title, not a command; "mutation of the *for* gene" — *for* is a gene name), **idioms** ("get cold feet", "lose face" — non-compositional: the meaning isn't the sum of the words), and **neologisms** ("unfriend", "retweet", "hangry" — words that didn't exist when your dictionary was built).
- **Tricky segmentation.** Even *splitting into tokens* is hard: **hyphens** ("the New York-New Haven Railroad" — is it New-York or York-New?), **punctuation** ("She was a Dr. I was not." — is that period a sentence boundary or part of "Dr."?), and **whitespace** ("本を読む" has no spaces at all in Japanese; "Just.Do.It" has periods where spaces belong). Tokenization is the very first box on the text branch — and it already leaks.

### 5.2 Practical issues: effectiveness, efficiency, robustness

Three system-level failure axes you should be able to name and define:

- **Effectiveness** — the extent to which the output of a method is *correct*. A method may simply not be accurate enough for real use.
- **Efficiency** — the run-time, space, or energy a method consumes. A method may be too slow/hungry to run on web-scale text (this is the seed of the tokenization-cost and energy discussions later).
- **Robustness** — the effectiveness of a method *across different domains* of text. A parser trained on newswire may collapse on tweets or clinical notes — i.e. it doesn't generalise to data unlike its training data.

*In words:* is it right (effectiveness), is it affordable (efficiency), and does it keep working when the text changes (robustness)? Any real deployment is a negotiation among these three.

---

## 6. Types of CL tasks: analysis vs. synthesis (NLU vs. NLG)

Now the direction of travel. Every CL task points one of two ways, and this split is worth memorising because it organises the field and shows up on the exam.

- **Analysis — Natural Language Understanding (NLU).** The **decoding of structured information *from* text.** You go from unstructured marks to structure/meaning (text → labels, trees, logic). This is "reading."
- **Synthesis — Natural Language Generation (NLG).** The **encoding of (structured) information *into* text.** You go from structure/data/meaning to fluent marks (structure → text). This is "writing."

*In words:* **analysis pulls meaning out of text; synthesis pushes meaning into text.** Machine translation is the poster child that does both: *analyse* the source sentence, then *synthesise* the target.

The lecture's selected task lists make the split concrete:

| **Analysis (NLU): text → structure** | **Synthesis (NLG): structure → text** |
|---|---|
| Token and sentence splitting | Lexicon generation |
| Stemming and lemmatization | Spelling correction |
| Part-of-speech tagging | Summarization |
| Syntactic parsing | Text style transfer |
| Named-entity recognition | |

Map these back onto the pipeline and you'll see analysis tasks are mostly *climbing* the levels (tokenize → lemmatize → tag → parse → extract), while synthesis tasks *descend* from an intended message down to well-formed surface text. Almost every later topic is an analysis task; generation is where LLMs now dominate (§7–8).

---

## 7. A bit of history: from ELIZA to ChatGPT

A quick timeline gives the field its arc — and a healthy humility, because "solved" keeps moving.

**1966 — ELIZA** (Joseph Weizenbaum, MIT). A pattern-matching "psychotherapist": it decomposed your input with keyword rules and reflected it back ("I am sad" → "Why are you sad?"). It *understood nothing*, yet people confided in it — the first demonstration that fluent-looking output can create an illusion of understanding. (You can still summon it: Emacs, `M-x doctor`.) Keep ELIZA in mind as the eternal warning label for §8.

**The Loebner Prize / Kuki (Mitsuku).** A social chatbot "designed to befriend humans," and a five-time winner (2013, 2016–2019) of the Loebner Prize, a Turing-Test-style competition. Winning a Turing test is about *appearing* human in conversation — again, fluency, not comprehension.

**Jurafsky's "how hard is it, really?" map** (~15 years ago) sorted tasks into three bins, and it's a great gut-check:

- **Mostly solved:** spam detection, part-of-speech tagging, named-entity recognition.
- **Making good progress:** sentiment analysis, coreference resolution, word-sense disambiguation, parsing, machine translation, information extraction.
- **Still really hard:** question answering, paraphrase, summarization, dialogue.

The lesson is that the frontier is a *moving line*: several "still really hard" items of 2010 are routine for a 2025 LLM — which is precisely why the course keeps asking *what is genuinely solved vs. what merely looks solved.*

**Selected milestones:** Feb 2011 Watson wins *Jeopardy!*; Oct 2011 Siri ships on the iPhone; Aug 2014 Skype translates conversations in real time; May 2018 Google Duplex books appointments by phone; Feb 2019 IBM Project Debater argues full debates; **Nov 2022 ChatGPT** leads conversations on any topic — the inflection point that put the whole field on the front page.

---

## 8. Where do LLMs fit — and where do the classical levels reappear?

The lecture ends by placing today's LLMs on this map, and it's careful to show both the power *and* the seams.

**What an LLM does, in one picture.** Give it a prefix — `<s> not all heroes wear` — and it outputs a probability distribution over the *next* token:

```
capes  90%
pants   5%
socks   2%
  ...
```

*In words:* an autoregressive LLM is a giant function that, given everything so far, guesses the next word's probability, then samples one, then repeats. That's it. (The probability machinery behind `P(capes | not all heroes wear)` — the chain rule and MLE — is the whole of topic 11; here just note that "understanding" and "generating" have collapsed into *one* next-token predictor, dissolving the NLU/NLG split of §6 into a single objective.)

**Prominent pretrained models:** **BERT** (Bidirectional Encoder Representations from Transformers, Google), **LLaMA** (Large Language Model Meta AI, Meta), **GPT** (Generative Pre-trained Transformer, OpenAI). Scale for intuition: GPT-3 was **175 billion parameters**, trained on ~410B tokens of Common Crawl plus ~89B from web text, books, and Wikipedia; GPT-4 is estimated ~1.5 trillion parameters.

**The seams are the point of this course.** Two lecture examples show the classical levels biting back:

- **Low-frequency grammatical constructions (Dentella et al. 2023):** GPT-3's grammaticality judgements were **inaccurate 79% of the time** on rarer constructions — **comparative illusions** ("*More people have been to Russia than I have*" *sounds* fine but is meaningless; "…than elephants have" is the coherent version), **agreement attraction** ("The key to the drawers *are* on the table" — the verb wrongly agrees with the nearer noun *drawers* instead of the true subject *key*), and **centre-embedding / avoidance violations** ("*Dogs dogs dog dog dogs*", "*Fish fishermen catch eat worms*"). These are *exactly* the syntactic-attachment and agreement ambiguities from §4 — the model trips on the same structures a symbolic parser is built to handle.
- **The prof's own study (Herbold, Hautli-Janisz et al. 2023):** on argumentative essays scored by seven Lower-Saxony ministry criteria, the *quality* ranking was **GPT-4 > GPT-3.5 > human students** — modern NLG genuinely surpasses average human writing on structure and lexical diversity, even as it flunks the low-frequency grammar probes above. Both facts are true at once, and holding them together is the whole skill.

## Why this matters for an AI engineer in the LLM era

The private course manifesto puts it sharply: *the linguistic levels are a diagnostic map.* When an LLM produces a wrong output, "the model hallucinated" is a non-answer. The engineer's move is to ask **which level failed** — and this chapter just gave you the checklist:

- **Tokenization/morphology.** Did the prompt get chopped badly? Ask an LLM to spell a word backwards, count the *r*'s in "strawberry", or handle a morphologically rich language, and it stumbles — because it never saw letters or morphemes, only BPE subword tokens (topic 06/03). Over-segmentation of non-English text also means **more tokens → higher latency and higher \$ cost** — a fairness issue that is literally an exam item ("languages more heavily segmented in LLMs have predictably *higher* costs").
- **Syntax.** Long-distance **subject–verb agreement** and **attachment** are standard LLM stress tests; the Dentella "agreement attraction" failure is the same phenomenon that structural probes (Hewitt & Manning 2019) look for inside attention heads. When a model builds the wrong dependency, it's a *syntax*-level bug, and constituency/dependency still drive **grammar-constrained decoding** (forcing a model's output to obey a JSON schema or CFG for reliable tool calls).
- **Semantics.** The distributional-semantics box (§3.4) is the *direct ancestor* of the embedding stack: "a word is known by the company it keeps" → word2vec → contextual embeddings → the vector database your **RAG** pipeline queries, where **cosine similarity is the workhorse of semantic search** (topic 09). What embeddings *miss* — negation, roles, compositionality — is exactly what the semantics level names.
- **Pragmatics/discourse.** Coreference, coherence, and implicature (§3.5) are what break in long-context reasoning, multi-turn dialogue, and faithful summarization — and **argument mining**, the prof's own research, is a live LLM-capability question.
- **The whole map as an eval and a guardrail.** ELIZA is the permanent warning: **fluency is not comprehension**, and passing a Turing-style test measures *appearance*. The levels give you *targeted* evals (a probe per level) instead of a single vibe-based "does it sound good?" And the recurring failures on §4's ambiguities are why deterministic, level-aware components — FSTs for text normalization, CFGs for constrained decoding, a real parser for information extraction — still ship *inside* modern systems where an LLM alone is too expensive, too slow, or too unreliable.

The one-sentence takeaway: **the classical pipeline didn't die under the Transformer; it went underground.** Every box you just learned is now either a preprocessing step, a probe target, or a named failure mode of the model you're shipping. Knowing the map is how you debug the black box.

---

## 9. Practical implementation: watching the pipeline run in spaCy

Nothing makes the levels concrete like seeing a real library emit one annotation layer per level. spaCy's default English pipeline does tokenization → lemmatization (morphology) → POS tagging → dependency parsing (syntax) → named-entity recognition (a slice of semantics), which is §3's diagram turned into code.

```python
import spacy

# small English pipeline: python -m spacy download en_core_web_sm
nlp = spacy.load("en_core_web_sm")

doc = nlp("The wizard checks the code.")

print(f"{'TOKEN':8} {'LEMMA':7} {'POS':6} {'TAG':4} {'DEP':7} {'HEAD':7} MORPH")
for t in doc:
    print(f"{t.text:8} {t.lemma_:7} {t.pos_:6} {t.tag_:4} "
          f"{t.dep_:7} {t.head.text:7} {t.morph}")

# The semantics/NER layer fires on names, so try a sentence with entities:
print()
for ent in nlp("Alan Turing visited Passau in 1936.").ents:
    print(f"{ent.text:14} {ent.label_}")
```

**Actual printed output:**

```
TOKEN    LEMMA   POS    TAG  DEP     HEAD    MORPH
The      the     DET    DT   det     wizard  Definite=Def|PronType=Art
wizard   wizard  NOUN   NN   nsubj   checks  Number=Sing
checks   check   VERB   VBZ  ROOT    checks  Number=Sing|Person=3|Tense=Pres|VerbForm=Fin
the      the     DET    DT   det     code    Definite=Def|PronType=Art
code     code    NOUN   NN   dobj    checks  Number=Sing
.        .       PUNCT  .    punct   checks  PunctType=Peri

Alan Turing    PERSON
Passau         GPE
1936           DATE
```

**Reading the output as the pipeline (line by line):**

- The **six rows** are the **tokenization** level: spaCy split the string into tokens, correctly treating the final `.` as its own token — the very step §5.1 warned is hard in general.
- The **LEMMA** column is the **morphology** level: `checks` → `check`, undoing the inflection, exactly the `foxes : fox+Noun+Pl` idea in reverse.
- The **MORPH** column makes morphology *explicit*: `checks` carries `Number=Sing|Person=3|Tense=Pres|VerbForm=Fin` — the machine-readable version of "3rd-person singular present" we wrote by hand in §3.0.
- **POS/TAG** (`VERB`/`VBZ`, `NOUN`/`NN`) sit at the **morphology↔syntax** boundary — and note the tagger *resolved* the `checks` = verb-vs-noun ambiguity from §3.0 using context. That resolution is precisely topic 07 (HMM/Viterbi tagging).
- **DEP** + **HEAD** are the **syntax** level: `wizard` is the `nsubj` (subject) of `checks`, `code` is its `dobj` (direct object), and `checks` is the `ROOT`. That *is* the tree from §3.0, written as labelled arcs (dependency grammar, topic 08).
- The **entities** block is a thin slice of the **semantics** level: `Alan Turing` → `PERSON`, `Passau` → `GPE` (geopolitical entity), `1936` → `DATE`. NER assigns *meaning categories* to spans — and notice it correctly grouped the two tokens *Alan* + *Turing* into one entity.

Discourse (§3.5) is the one level `en_core_web_sm` does *not* give you out of the box (coreference and rhetorical structure need extra components) — which is a fair reflection of §3.5's warning that pragmatics is the hard, still-open end of the pipeline.

---

## 10. Exam-style pen-and-paper drill

The intro material shows up on the exam as short *name-and-describe* and *classify* items (see the past paper's "Quiz" section). Here's a representative set in that style; try it before reading the solutions.

**Part A — Complete with the correct information.**
1. Phonetics is the study of __________ in human language.
2. The decoding of structured information from text is called __________ ; the encoding of structured information into text is called __________ .
3. A human language is a __________ / symbolic / categorical signalling system.
4. __________ are the minimal units of words that carry meaning and cannot be subdivided further.
5. The claim "the symbol is __________ across different encodings" is why speech and text can share one processing core.

**Part B — For each sentence, name the ambiguity type, the pipeline level, and give the two readings.**
6. "I saw a man with a telescope."
7. "I went to the bank."
8. "Have you emptied the dishwasher?"
9. "wreck a nice beach"

**Part C — Order the pipeline.** Put these five levels in processing order from raw text to context: *Semantic Interpretation, Tokenization, Discourse Processing, Syntactic Analysis, Morphological Analysis.*

---

### Worked solutions

**Part A.**
1. **(human) sound** — its production (articulatory), transmission (acoustic), and perception (auditive).
2. **Natural Language Understanding (NLU)** / analysis; **Natural Language Generation (NLG)** / synthesis.
3. **discrete**.
4. **Morphemes**.
5. **invariant**.

**Part B.**
6. **Attachment ambiguity — syntax.** (a) I used a telescope to see the man [*with a telescope* attaches to *saw*]; (b) I saw a man who was carrying a telescope [attaches to *a man*].
7. **Word-sense (lexical) ambiguity — semantics.** (a) *bank* = the side of a river; (b) *bank* = a financial institution.
8. **Speech-act ambiguity — pragmatics.** (a) a literal yes/no question about whether the dishwasher was emptied; (b) an indirect *request* ("please empty it") or *reproach* ("you still haven't").
9. **Phonetic ambiguity — phonetics/phonology.** (a) "wreck a nice beach"; (b) "recognize speech" — the sound stream doesn't mark word boundaries.

**Part C.** Tokenization → Morphological Analysis → Syntactic Analysis → Semantic Interpretation → Discourse Processing. *(Each level consumes the previous level's output; discourse looks beyond the single sentence and therefore comes last.)*

---

## 11. Summary

Computational Linguistics asks how to get machines to **understand and generate language**, treating language both as a **formal object** (mathematical/logical structure) and as something to build **algorithms** over. Human language is special because it is a **discrete, symbolic, categorical signalling system** whose symbols are **invariant across encodings** (sound, gesture, writing) — and that invariance is exactly what lets us factor processing into a **pipeline of levels**: phonetics/phonology (or tokenization) → morphology → syntax → semantics → discourse. The central reason the problem is hard is **ambiguity**, which strikes at *every* level (phonetic, word-sense, POS, attachment, coordination, speech-act), compounded by **non-standard language** and the practical tensions of **effectiveness, efficiency, and robustness**. Tasks split into **analysis (NLU)**, pulling structure *out* of text, and **synthesis (NLG)**, pushing structure *into* text. Historically the frontier has marched from **ELIZA (1966)** to **ChatGPT (2022)**; today's **LLMs** collapse understanding and generation into one **next-token predictor**, but they still break on the exact ambiguities and low-frequency constructions the classical levels name — which is why the pipeline survives, underground, as the **diagnostic map, probe set, and guardrail** of the modern stack.

---

## 12. Optional rabbit hole

If you want to pull one thread further before topic 02: read **Piantandosi (2023), "Modern language models refute Chomsky's approach to language."** It uses the "explain the fundamental theorem of arithmetic in the style of Donald Trump" style-transfer trick to argue that a statistical next-token predictor captures things classical generative grammar said were impossible without innate rules. It is the sharpest live version of *this course's* core tension — symbolic structure vs. distributional statistics — and reading it now will make every later "classical method vs. LLM" comparison land harder.
