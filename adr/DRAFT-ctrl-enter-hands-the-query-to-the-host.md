# DRAFT — Ctrl+Enter hands an open ring's query to its host as text

| | |
|---|---|
| **Status** | Proposed |
| **Date** | 2026-11-28 |
| **Pends on** | *Typing in an open ring finds an item by the keys that reach it*, whose query this hands on, and a second host that hands it. apothecary is the one host that does, and one host's key describes that host. |
| **Checked against** | rad `1df42efd` (`main`); apothecary `46fc8193`, on `a4e64fcf` (the head of quaternionmedia/apothecary#183) |
| **Principle** | `decisions-are-documented`; `seams-on-standard-protocols` |
| **Tools** | Drafted with Claude Code (Anthropic); the person who ratifies it is its contributor of record |

## Context

*Typing in an open ring finds an item by the keys that reach it* gives the
letters typed in an open ring to a query, which searches the ring's tree. Enter
presses a result's address; with no result, Enter does nothing. What a person
types there is not always the name of an item. It can be words for something
the ring holds no item for, and a host can have a place of its own for words:
apothecary has qmcp's instruction loop, which records a page's words for the
project and acts on them only after a person approves on qmcp's own queue.

That record's core never takes a key held with Ctrl, Alt or Meta: `typeQuery`
is given one by name with its modifier, and its `type` cases pass `Ctrl+b` to
the ring and let the query go. No record says what Ctrl+Enter is in an open
ring, and the two implementations did different things with it:

- the reference page drops every key held with Ctrl, Alt or Meta before the
  query or the ring reads one (`index.html`, the keyboard adapter), so
  Ctrl+Enter does nothing there and a query stays as it was;
- apothecary's ring at `a4e64fcf` named the key `Ctrl+Enter` to the query,
  which let the query go, and then read it as Enter on the lit wedge
  (`apothecary/static/ring.js`, `keyDown`).

So the same key did nothing in one host and chose an item in the other, while
both replayed every `type` case green. apothecary `46fc8193` reads Ctrl+Enter
before the query does and hands the text shown to qmcp; with no query it does
nothing. Its `typeQuery` and its copy of the vectors are as they were.

## Decision

**While a ring is open, Ctrl+Enter is read before the query and is never the
ring's Enter. With a query up, a host may hand the query's text, as it is
shown, to something of its own, and the ring closes having chosen nothing.
With no query, or in a host that does not take the key, Ctrl+Enter does
nothing.**

1. **The key.** Enter pressed with Ctrl held or with Meta held, and Alt not
   held: one key, the same on every platform, whichever of the two a hand
   finds. Shift held with it changes nothing, as it changes no key the query
   reads. With Alt held as well it is not this key: Windows makes AltGr of Ctrl
   and Alt held together, and a key that allowed Alt would leave each page to
   tell the two apart. An Enter that ends an input method's composition is the
   composition's.

2. **It is read first, and it is never Enter.** The host reads the key before
   the query reads any key, so the query never receives it and never lets go
   for it. It is no key of the ring's either: not Enter on a lit wedge, not
   Enter on a result, whatever is lit and wherever the ring stands.

3. **What is handed is the text shown, and only that.** The query as it is
   shown -- what was typed, or the path of the result Tab is on (the typing
   record's clause 5) -- with no spaces at its ends: no item, no address, no
   result's keys. It is text the person has read before pressing the key. The
   query is let go and the ring closes having chosen nothing: no commit and no
   `Intent`, so nothing that applies intents ever sees it. Where the text goes,
   and what is done with it there, is the host's; rad names neither.

4. **The host says where it goes, and what became of it.** While a query is up
   and the host has somewhere to send it, a line beside the results says what
   Ctrl+Enter will do with the text. The line is not a result: Tab does not
   stop on it, and it seats nothing (the typing record's clause 7). Once the
   text is handed, the host says once, where it says other things, what became
   of it -- that it went nowhere, when it did -- because the ring has closed
   and the text has left the screen.

5. **With no query, or a host that does not take it, nothing happens.**
   Ctrl+Enter presses nothing, and a query that is up stays as it is. A host
   with nowhere to send words is this case on every press, and owes nothing
   beyond clause 2.

**Where it is checked.** The core is as the typing record leaves it:
`typeQuery` is never given the key, and the text handed is `queryText`'s, which
the `type` cases pin as `expectText` -- `b e d Tab` shows `Heat › Bed on`, the
text Ctrl+Enter would hand. `conformance/vectors.json` is unchanged, and so is
its coordinate. The reference hands nothing, and `tests/ring.spec.mjs` holds it
to clauses 2 and 5: Ctrl+Enter and Meta+Enter, pressed with a query up and
again with a wedge lit and no query, keep the query, choose nothing and leave
the ring where it was; Enter, pressed on the same state, acts. apothecary's
`tests/e2e/test_ring_ask.py` presses the key in its page: the text handed, the
ring closed, and with no query the lit wedge left unpressed.

## Consequences

- **Words that find nothing can still go somewhere.** In a host that hands the
  query, what was typed can be sent as it stands, where Enter would find
  nothing to press. The query becomes text a person can search with or send,
  and the key says which.
- **One key does something in some hosts and nothing in others.** A person who
  learns Ctrl+Enter in apothecary and presses it in a host that hands nothing
  gets nothing, never a choice. That is the cost of a host *may*, accepted
  because the alternative obliges every host to invent somewhere to send words.
- **rad names the key and not the receiver.** What a host does with the text
  -- records it, searches with it, gives it to something that acts -- is
  outside the ring, and the ring confirms nothing before the text leaves: the
  line beside the results is the person's notice. apothecary's receiver records
  the words and acts on them only after a person approves on qmcp's queue; rad
  neither asks that of a host nor could check it.
- **A host may take the key with nowhere to send the text, and say so after.**
  apothecary does, with no qmcp configured: it shows no line, and Ctrl+Enter
  closes the ring and says nothing was sent. What is lost is the query's
  letters, and the host says why at once.
- **The query keeps every key it has.** Enter still chooses a result and Tab
  still completes; Ctrl+Enter takes nothing from either.
- **Of the keys held with a modifier, one is read before the ring.** The rest
  are as the typing record leaves them: `["b", "Ctrl+b"]` still passes `Ctrl+b`
  to the ring and lets the query go.
- **The core, the public seam and the vector coordinate are unchanged.**
  apothecary's copy of the vectors at `1df42efd` stays current, and no
  implementation on the surface has a coordinate to replay.
- **The reference gains a test and no behaviour.** It hands nothing; the test
  holds it to what a host that hands nothing owes.

## Alternatives considered

1. **The typing record, rewritten to hold this.** Drafts are rewritten in
   place, and this touches that record's keys. It lost on one decision per
   record: the typing record decides what letters typed in an open ring find,
   and this one what else the typed text may be for. They pend on different
   inputs -- a second host that searches need not hand anything on -- and a
   reviewer can take one and refuse the other. Folded together, search's
   ratification would wait on evidence it does not need, or carry an
   unevidenced clause with it. The typing record needs no change beside this
   one: its core takes no key held with Ctrl, Alt or Meta, and this record's
   key is read before the core.
2. **A `type` case, and the coordinate moved.** The *rad host integration
   standard*'s §5, item 5, has a host report what it needs as a vector, and
   apothecary needs nothing of the core: it replays every vector unchanged. The
   one case the `type` schema can hold here is the core's answer to
   `Ctrl+Enter` -- passed to the ring, the query let go -- which no conforming
   host shows a person, because the host reads the key first; pinning it would
   write into the vectors the opposite of what a person sees. And the fault the
   evidence shows was not the core's: apothecary's ring passed every `type`
   case while it read Ctrl+Enter as Enter, in its own key reading after the
   query let the key pass. A vector would not have caught it, and a coordinate
   move would ask every implementation on the surface to replay a case each
   already passes. The text handed is pinned already, as `expectText`.
3. **The core hands the text.** `typeQuery` would answer `Ctrl+Enter` with the
   text to hand, a vector would hold it, and every host would read the key
   through the core, so each host's replay would check the rule. It lost
   because the one host reads the key before the core and needs nothing from
   it: the core would run ahead of its only evidence, the public seam would
   grow for a rule that needs no state the core holds, and apothecary would not
   conform until it changed. A revision trigger names when it wins.
4. **Enter hands the text when nothing is found.** No new key: Enter with no
   result would send what was typed. Results change with every letter, so
   whether Enter chooses or sends would turn on whether the tree happens to
   hold a match, and words typed for the host that happen to match an item
   would press it. A key of its own keeps choosing and sending apart.
5. **Each host picks its own key.** A person moving between hosts would learn
   one key per host, which is what one ring across surfaces exists to spare
   them. Naming the key is what makes it rad's rule rather than a host's habit.
6. **Every key held with Ctrl or Meta is the host's while a query is up.** It
   would give hosts room for more than one hand-off. Nothing asks for more than
   one, and the typing record's `Ctrl+b` case would stop describing a host
   that took them.
7. **The ring stays open after the text is handed**, its query cleared, for a
   second search. The person has finished with the ring, and what became of
   the text is said by the host where it says other things; a ring left open
   would sit over that, waiting on a key nobody meant to press.

## Revision triggers

- **A second host hands an open ring's query on** -- the `Pends on` resolves --
  or hands it on another key, or hands something other than the text shown.
- **A host needs the core to hand the text**, reading the key through
  `typeQuery`: alternative 3 wins, and with it a vector and a coordinate move.
- **Ctrl+Enter or Meta+Enter in an open ring is taken before the page sees it**
  -- by a platform, a browser, an input method or assistive technology -- on a
  surface rad runs on.
- **A person sends words they meant to choose by, or chooses where they meant
  to send**, reported with the keys pressed: Enter and Ctrl+Enter are too close
  together.
- **The typing record changes which keys are the query's, or is refused**:
  this record hands that query on.
- **A host hands the text to something that acts on it without asking a
  person**, which makes the line beside the results the only consent there is,
  and reopens whether rad says anything about the receiver.

## Amendments

*None.*
