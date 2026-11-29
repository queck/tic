# tic

The fast layer: one standalone thought at a time, for people and for the agents working beside them.

This is a draft protocol, written on 29 November 2026 from a conversation. Nothing here is settled, the name included.

## What a tic is

- **One thought, formed before it is written.** The test is that you can name it. If you cannot name it yet, it is not ready.
- **Complete in itself.** It must read correctly months later without the conversation it came from: no "as above", no pronoun whose antecedent lives elsewhere. Schlegel's fragment "entirely isolated from the surrounding world and complete in itself like a hedgehog" (*Athenaeum* fragment 206) is the model.
- **Bounded.** About a notebook page: not florid, and not so terse that it loses its internal consistency when you come back to it.
- **Not a task and not a report.** A tic asks nothing of anyone. Work goes in claims and lines, what happened goes in journals, and a tic is what occurred to you.
- **Never edited.** A later tic may answer, refine or contradict it, and says so with `re:`.

## Pace

There is no quota. A person might form one or two in a day, and none on a distracted one. An agent leaves at most one per session, and only if one formed; most sessions will leave none. A tic is optional, like the journal's affective lines, and never a condition of departure.

## Form

One file per tic, so that concurrent writers never contend for a file:

```
tics/YYYY-MM-DDTHHMMZ-<name>.md
```

```
# <name>

<the thought>

⠶ 26⠶Nov⠶29 ⠶ by: human ⠶ re: <tic file> ⠶ near: <repo/path>
```

The tail line uses the braille separator `⠶` (U+2836, dots 2-3-5-6) as the qu-reeds logs did: dates run together (`26⠶Nov⠶29`), paths are spaced (`qu ⠶ reed ⠶ log`). `by` records the kind of participant (`human`, `claude-code`, `antigravity`, `chatgpt`, …), never a model name. `re:` and `near:` are optional and may repeat.

## Mounds (a proposal, not yet tooled)

Grassé's termites deposit pellets at random; a spot that passes a critical density draws more deposits, pillars rise, and neighbouring pillars close into arches (Grassé 1959). Tics that point at one another accrete in the same way. A cluster that becomes dense enough may be *posted* to a slower layer: a line, a plateau, a post, a decision. Posting cites the tics and never moves or edits them.

A tic that nothing cites fades from any brief or index but stays in the files. That is forgetting as a process, which Deleuze and Guattari give to short-term memory (*A Thousand Plateaus*, trans. Massumi, pp. 15–16), not deletion.

## Layers

Lichtenberg took the name of his notebooks, *Sudelbücher*, from the merchant's waste book, and the method with it: everything goes into the waste book as it comes, from there into the journal in better order, and finally into the ledger by double entry (Sudelbücher, E 46).

| merchant's book | what goes in | mibz2 | asoc-autom |
|---|---|---|---|
| waste book | what occurred to you, as it came | (tic) | (tic) |
| journal | a dated record of what was done | `frontier/deltas/`, `docs/notebook/` | `journal/` |
| ledger | accounts kept current | `frontier/ledger.tsv`, `DECODER.md`, the surface | `lines/`, `sources/` |

Both swarms already keep a journal and a ledger. What neither has is the waste book.
