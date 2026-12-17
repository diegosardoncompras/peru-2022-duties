# Who had to do what, and did they? Peru, 7 December 2022

`index.html` is a self-contained page (no server, no external requests). Open it in any browser. The interface is
in Spanish.

On 7 December 2022, Peru's president announced the dissolution of Congress, was removed from office by Congress and was
arrested the same day. Each side still says the other broke the law. This page lists the
**duties that the law in force on that day imposed on each actor**, and for each duty it shows a status:
*complied*, *did not comply*, *not on record*, *disputed*, or *may not apply yet*. Every status comes with a literal
quotation from an archived official source.

## What is in this case

- 5 actors and 7 duties: 2 complied, 4 disputed, 1 not on record. The former president is judged by the same rule as
  everyone else.
- 50 sources: 26 official records (level 1) and 24 secondary copies (level 2). A level-2 source is archived but
  does not support a status until the official record is found.
- 302 quotations. A program checks that each one appears, character by character, in the archived file. If a quotation
  is missing, the page is not built.

## How to read it

Four views use the same data: citizens and press, lawyers and defenders, technical auditors, and writers. From any
actor you can go down to a duty, then to the legal conditions it needs (necessary and sufficient), the premises, the
quotation, and the strongest argument against the status shown.

Two rules shape every status:

- Another party's opinion (a ruling or an allegation) is shown as a qualification. It does not decide the status.
  Where the page's reading of the law differs from a court's, it says so, marks the duty as disputed and shows the
  court's reasoning next to it. Two of the seven duties are in that situation. Two more are disputed because a
  fact the law requires (whether the president was fleeing) is contested in the sources.
- Each actor's own defence is looked for in the archived sources. "There is none" is written only after a documented
  search.

## Sources

`sources.csv` lists every source with its type, its level, its public URL (8 have none recorded) and the SHA-256 of
the archived file. You can use the hash to check that a copy you download is the same document.

## Status

This is a working prototype built by one person. The same engine reads a second case (AI and personal-data law in
Peru) with no case-specific code. That case is not published here.

Second example with the same method, on personal data law in Peru: https://diegosardoncompras.github.io/peru-personal-data-duties/
