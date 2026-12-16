# Next Gen NAEP · Design Sprint 2 prototypes

Working, checked concept prototypes for the Next Gen NAEP reporting design sprint.
They are static pages: no build step, no server.

**Live site:** https://ndadey.github.io/naep_design_sprint2/

## What is here

| Page | What it is |
| --- | --- |
| `index.html` | Hub that links every prototype |
| `landscape.html` | The NAEP Output Landscape, second iteration (use map, four stops, June inventory) |
| `front-door.html` | Question-first front door: routes a plain-language question to the right NAEP resource |
| `answer-card.html` | Synthesized answer card for grade 8 mathematics, 2024, all states and DC |
| `state-console.html` | State Leader Console (illustrative states, real national anchors) |

These pages started as the June 2026 set in `ndadey/neap_design_sprint1`. The known
errors in that set were corrected here in December 2026; each page's footer and
`CHANGES.md` say what changed and what each number was checked against.

## Rules for this repo

- Only working, checked pages go on `main`. GitHub Pages serves `main` from the root.
- Every NAEP number on a page is checked against the NAEP Data Service or an NCES
  publication before it is committed, and the page says which.
- Pages are self-contained static HTML with relative links, so they work from any folder.
