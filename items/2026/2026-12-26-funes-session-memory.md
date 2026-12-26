# funes: one searchable history for several coding agents

```json
{
  "id": "2026-12-26-funes-session-memory",
  "date": "2026-12-26",
  "title": "funes: one searchable history for several coding agents",
  "kind": "release",
  "summary": "funes is an open tool from Hugging Face that indexes a person's past sessions with coding agents, such as Claude Code and Codex, on their own computer, so that any of these agents can search them all. It keeps the original words, with the session and the date of each passage, and no language model rewrites them. In the authors' test, the answer to a question about past work appeared among the first eight results for 196 of 240 questions. Three points call for care: the local index copies the sessions as written, passwords included; results are ordered by relevance, so an old decision can come before the one that replaced it; and the passages found are sent to whichever agent asked, which may run in the cloud.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["maintainer", "developer", "user", "learner"],
  "notice": {
    "maintainer": "Softanza's agent memory keeps facts with their source. funes shows the other half: the original words, searchable, with a date and an address. Its public test set gives a ready way to measure such a search.",
    "developer": "Before indexing your sessions, search them for passwords and keys, because the index makes a second copy. When you ask about a decision, give a start date, then check the answer against the code as it is now.",
    "user": "Conversations with an agent often contain private matters. A tool that indexes them deserves the same care as a mailbox: know where the copy is, who can read it, and how to delete it.",
    "learner": "A summary is shorter than the original and can be wrong. Keeping the original words with their date lets each reader judge for themselves."
  },
  "areas": ["agents", "takamba", "softanza"],
  "domains": ["agents", "data"],
  "concerns": ["trust", "sovereignty", "clarity"],
  "actions": [
    {"area": "stzlib.intelligence", "do": "weigh a recall over a folder of dated texts that returns the original passage with its file, line and date, shows a newer passage on the same subject beside an older one, and is measured with questions that share no run of four words with their answer", "state": "routed", "dates": {"proposed": "2026-12-26", "routed": "2026-12-26"}},
    {"area": "takamba", "do": "weigh letting a question to the records reach the owner's decisions and the conclusions too, each answer with its file, line and date and the newest decision first, and a rule for any search over raw sessions: outside git, cleaned of secrets first, and kept apart from the records", "state": "routed", "dates": {"proposed": "2026-12-26", "routed": "2026-12-26"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "funes, the repository", "url": "https://github.com/huggingface/funes", "by": "Hugging Face", "read": "2026-12-26"},
    {"title": "funes security policy", "url": "https://github.com/huggingface/funes/blob/main/SECURITY.md", "by": "Hugging Face", "read": "2026-12-26"},
    {"title": "Why funes", "url": "https://github.com/huggingface/funes/blob/main/docs/RATIONALE.md", "by": "Hugging Face", "read": "2026-12-26"},
    {"title": "funes recall eval", "url": "https://huggingface.co/datasets/dacorvo/funes-recall-eval", "by": "dacorvo", "read": "2026-12-26"},
    {"title": "recall-eval", "url": "https://huggingface.co/datasets/huggingface/recall-eval", "by": "Hugging Face", "read": "2026-12-26"}
  ],
  "review_by": "2027-06-26",
  "tags": ["agent-memory", "coding-agents", "retrieval", "local-first", "provenance"]
}
```

## What happened

A coding agent forgets a conversation when it ends, and another agent never saw it. funes reads the files in which each
agent records its sessions and builds one index from all of them. An agent then asks a question in ordinary words and
receives the original passages, each with its session, its date and the agent it came from.

Four choices define it, and the authors explain each one.

| choice | reason they give |
|---|---|
| keep everything, replace nothing | an old passage often holds the answer to "what did we try before?" |
| no language model while indexing | the words returned are the words that were written |
| run on the user's computer | a record of one's work is among the most sensitive data one has |
| answer only when asked | the agent's working space stays free for the task |

The search joins two methods, by meaning and by words, and a second small model puts the best passages first. A person
can also publish the index as a dataset on Hugging Face, private by default.

**How well it finds.** The authors published their questions, and the test that scores them. On the history of funes
itself, version 1.14.0 found the answer among the first eight results for 196 of 240 questions, and in first place for
49%. They state that funes was tuned on these questions, so a new history may give other results.

## What to know before using it

- **Passwords are copied too.** The local index stores sessions as written. A check removes passwords and keys only when
  the index is published, and a separate command, `funes scrub`, cleans the local copy.
- **Relevance comes before date.** A choice made in March can appear above the decision that replaced it in June. A start
  date in the question avoids this.
- **The passages travel to the agent.** The index stays on the computer. When an agent in the cloud asks, the passages it
  receives go to its provider.
- **An index from someone else is untrusted text.** It can contain sentences written to give orders to your agent. The
  authors say so in their security policy.
- **A small count is sent.** Requests to Hugging Face carry a random installation number, and a setting turns it off.

## Why it matters to Softanza

**Facts and words complete each other.** Softanza's agent memory holds facts, each with its source, and a person can remove
one. funes holds the words from which such facts come. A fact that points to its original passage can be verified by
reading.

**The newest word should be visible.** For a decision, the useful answer is the latest one, with the earlier ones behind it.
Placing a newer passage beside an older one would tell the reader at once.

**Takamba starts from the other end.** Takamba is Softanza's way of running many agent sessions on one project, with any
coding model. Each session writes down what it did, what it concluded and what it hands over, in plain files kept with the
project. The next agent, from any maker, reads those files. funes recovers what nobody wrote down, by searching the
conversations. The two complete each other: a written decision is short and signed, and the conversation behind it holds
the discussion.

**The test is reusable.** Its questions are phrased as someone would ask weeks later, and share no run of four words with
the answer, so a search by exact words has little advantage.

## What we do

- Radar proposes to the intelligence desk to weigh such a recall for dated texts, with this way of testing.
- Radar proposes to the Takamba desk that a question to a project's records also reach its decisions, the newest first.
- Look again by 2027-06-26.

## Sources

- Hugging Face, [funes](https://github.com/huggingface/funes), its
  [security policy](https://github.com/huggingface/funes/blob/main/SECURITY.md) and
  [its reasons](https://github.com/huggingface/funes/blob/main/docs/RATIONALE.md).
- [funes recall eval](https://huggingface.co/datasets/dacorvo/funes-recall-eval) and
  [recall-eval](https://huggingface.co/datasets/huggingface/recall-eval).
- Radar's entry on [a memory kept in a Google Doc](2026-12-25-gdocs-agent-memory.md).
