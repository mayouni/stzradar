# LangExtract: facts taken from a text, each with its place, and why the kind of match matters

```json
{
  "id": "2026-12-29-langextract-facts-with-their-place",
  "date": "2026-12-29",
  "title": "LangExtract: facts taken from a text, each with its place, and why the kind of match matters",
  "kind": "release",
  "summary": "LangExtract is an open Python library, published by Google engineers, that asks a language model to take facts out of free text: a medicine and its dose, a complaint, a name. The user gives a description and a few examples. Its best idea is that a program, after the model, looks for each fact in the source and records where it stands. The program accepts three kinds of place: exact, partial and approximate. Radar read that rule in version 1.7.3 and rewrote it in a short Haro program. A dose of 250 mg taken from a text that says 500 mg still receives a place, marked partial. So a place alone is a help for a reader, and an exact match is the proof that the words were copied.",
  "stance": "learn",
  "relevance": "high",
  "level": "advice",
  "audiences": ["developer", "user", "maintainer"],
  "notice": {
    "developer": "With LangExtract, read alignment_status as well as char_interval. Keep match_exact as copied words, and send match_lesser and match_fuzzy to a person, above all when the value holds a number or a negation.",
    "user": "When a program shows where it found a fact, open the place and compare the words. A highlighted passage can be the right place for a wrong value.",
    "maintainer": "Let the model propose the value and let a program find its place. Report three results apart: copied word for word, close with the words that differ, and absent."
  },
  "areas": ["softanza", "aicha", "foundry"],
  "domains": ["models", "data"],
  "concerns": ["correctness", "trust"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "let a field of a declared answer say that its value is copied from the source text; the check then finds the place, returns every place when the words occur more than once, and refuses a value that differs, naming the words that differ", "state": "routed", "dates": {"proposed": "2026-12-29", "routed": "2026-12-29"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "LangExtract, the repository", "url": "https://github.com/google/langextract", "by": "Akshay Goel and contributors, Google", "read": "2026-12-29"},
    {"title": "LangExtract, the program that places a value in the source (resolver.py)", "url": "https://github.com/google/langextract/blob/main/langextract/resolver.py", "by": "Google", "read": "2026-12-29"},
    {"title": "Issue 664: repeated mentions that need approximate matching all receive the first place", "url": "https://github.com/google/langextract/issues/664", "by": "a user of the library", "read": "2026-12-29"}
  ],
  "review_by": "2027-06-29",
  "tags": ["extraction", "structured-output", "evidence", "knowledge-graph", "documents"]
}
```

## What happened

A widely shared post recommends **LangExtract**, a Python library that turns free text into data. The library dates from July 2025; version 1.7.3 came out on December 22, 2026.

It works in four steps:

1. You describe what to find and show a few examples. The model needs no training of its own for the task.
2. The library cuts a long text into pieces and sends them to a language model, several at a time. It can read the text more than once, to miss fewer facts.
3. The model writes the facts it found.
4. **A program, which is ordinary code, looks for each fact in the source** and records its first and last character. A web page then shows the facts highlighted in the text.

The model can be Google's or OpenAI's, reached over the internet, or a model on your own computer through Ollama. The licence is Apache 2.0. The authors state that this is not an officially supported Google product.

## The good idea: the model proposes, a program finds

A language model asked "at which character does this begin?" often answers with a wrong number. Here the model is never asked. It gives the words, and the program finds them. A fact that was invented,
or taken from the examples, receives no place, and the user can remove it.

## What a place proves

The words of a model are often a little different from the source, so the program accepts three kinds of match:

- **exact**: the same words in the same order, capitals aside;
- **partial**: only the beginning of the value was found;
- **approximate**: at least three words of four were found, close enough together.

The three receive a place. Radar rewrote this rule in a short Haro program, from reading the code, and gave it six values:

| the text says | the value says | published rule | word-for-word rule |
|---|---|---|---|
| amoxicillin 500 mg twice daily | the same | exact | accepted |
| amoxicillin 500 mg twice daily | amoxicillin **250** mg twice daily | partial, placed on "amoxicillin" | refused |
| the tenant must pay 1,250 dinars before 30 June | tenants must pay **1,750** dinars before 30 June | approximate, 9 words of 10 | refused |
| the scan shows **no** sign of fracture in the left wrist | a scan shows sign of fracture in the left wrist | approximate, 9 words of 10 | refused |
| a fracture in the **left** wrist | fracture in the **right** wrist | partial, placed on "fracture in the" | refused |
| amoxicillin 500 mg twice daily | penicillin allergy | no place | refused |

One word can change everything, and a rule that counts words gives a number or a "no" the same weight as any other word.

The library is open about this: every fact carries its kind of match, and both looser kinds can be switched off. The advice in its guide, however, is to keep every fact that has a place. For a dose, an amount or a
date, keep the exact ones and let a person read the others.

A user also reported in December 2026 that when a value is close but not exact, and the text mentions it twice, both facts receive the first place.

## Why it matters to Softanza

Softanza already declares the shape of an answer: a name, an age between 0 and 130, a mood from a closed list. A model's answer enters whole or is refused. Its own guide says it plainly: the right shape can hold a
false value. A place in the source narrows that gap, because it ties the value to words a person can open.

Softanza also measured the other side in November 2026, on 36 support messages. Each of five small models had to copy the sentence that states the problem. The word-for-word check caught every rewording. Between 3 and 16
answers of 36 were copied faithfully and were still the wrong sentence. So the check answers one question, "are these words in the text?", and the choice of the right words is measured apart, on examples whose answer is known.

## What it prepares for later

- **Facts that enter a knowledge graph with their proof.** A graph built from documents can keep, beside each fact, the document and the characters it came from. When the document changes, the program knows which facts to read again.
- **Long documents.** Cutting a text into pieces and reading it twice finds more facts, and costs twice as much. The gain can be measured on a document whose facts are known.

## What we do

- Propose to Softanza's work on models that a field can be declared "copied from the source", with three separate results: copied, close with the words that differ, absent.
- Look again by 2027-06-29.

## Sources

- [LangExtract](https://github.com/google/langextract), read on 2026-12-29: the guide, the notes of versions 1.5.0 to 1.7.3, and the program that places the values. The library was read and not run; the table comes from Radar's own
  rewriting of the rule with its default settings.
- [Issue 664](https://github.com/google/langextract/issues/664), December 2, 2026.
