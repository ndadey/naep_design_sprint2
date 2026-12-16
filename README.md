# Next Gen NAEP · Design Sprint 2 prototypes

Working concept prototypes for the Next Gen NAEP reporting design sprint.
They are static pages: no build step, no server.

**Live site:** https://ndadey.github.io/naep_design_sprint2/

These are concept prototypes. They are not NCES or National Assessment Governing Board products.

## What is here

| Page | What it is |
| --- | --- |
| `index.html` | Hub that links every prototype and lists the known limits |
| `landscape.html` | The NAEP Output Landscape, second iteration (use map, four stops, June inventory) |
| `front-door.html` | Question-first front door: routes a plain-language question to the right NAEP resource |
| `answer-card.html` | Synthesized answer card for grade 8 mathematics, 2024, all states and DC |
| `state-console.html` | State Leader Console (fictional states, real national public anchors) |
| `state-kit/` | State NAEP Microsite Kit, worked through for Montana (`index.html`, `naep-data.js`, `state-config.js`) |
| `montana/` | Montana on NAEP: a worked single-state site with a page per audience (eight pages, `assets/`, `data/`) |
| `maine/` | Maine state test and NAEP trends, 2015 to 2025: a worked example of comparing change within each test |
| `chatbot/` | Ask NAEP, by the rules: a rule-based chatbot with no language model |
| `reporting-structure.html` | A recommended reporting structure for NAEP, draft for discussion |
| `deck/` | Reporting ideas, a 12-slide deck with five examples from NAEP results and screenshots of the mock-ups |

The first five pages started as the June 2026 set in `ndadey/neap_design_sprint1`.
The known errors in that set were corrected here in December 2026. `CHANGES.md`
says what changed, what each number was checked against, and what is still unchecked.

## Rules for this repo

- Only working pages go on `main`. GitHub Pages serves `main` from the root.
- A NAEP number is checked against the NAEP Data Service or an NCES publication
  before it is committed. A number that has not been checked is labelled as
  unchecked on the page that shows it.
- Pages are self-contained static HTML with relative links, so they work from any folder.
