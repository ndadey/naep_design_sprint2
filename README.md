# Next Gen NAEP · Design Sprint 2 prototypes

**Everything here is a mock-up.** These are concept prototypes made for discussion
in the Next Gen NAEP reporting design sprint. None is an official product of NCES,
the National Assessment Governing Board or any state agency.

They are static pages: no build step, no server.

**Live site:** https://ndadey.github.io/naep_design_sprint2/

## What is here

| Page | What it is |
| --- | --- |
| `index.html` | Hub that links every prototype and lists the known limits. It opens with the nation's one-line four-test summary |
| `landscape.html` | The NAEP Output Landscape, second iteration (use map, four stops, June inventory) |
| `front-door.html` | Question-first front door: routes a plain-language question to the right NAEP resource |
| `answer-card.html` | Synthesized answer card for grade 8 mathematics, 2024, all states and DC |
| `state-console.html` | State Leader Console (fictional states, real national public anchors) |
| `state-kit/` | State NAEP Microsite Kit, worked through for Montana (`index.html`, `naep-data.js`, `state-config.js`) |
| `report-suite.html` | The state report suite: one shared core of results, three layers of depth and a packet for each audience. It draws its example from the files in `montana/`, so the two are updated together |
| `montana/` | Montana on NAEP: the worked example of the suite (twelve pages, `assets/`, `data/`) |
| `maine/` | Maine state test and NAEP trends, 2015 to 2025: a worked example of comparing change within each test |
| `maine/brief/` | Maine test trends: a one-page brief for legislators, built from the Maine page |
| `chatbot/` | Ask NAEP, by the rules: a rule-based chatbot with no language model |
| `reporting-structure.html` | A recommended reporting structure for NAEP, draft for discussion |
| `deck/` | Reporting ideas, an 18-slide deck with five examples from NAEP results, screenshots of the mock-ups, a proposed shift to one shared core and a draft plan for release day, with the mock-up built for each of its nine audiences |
| `four-test/` | The four-test summary: one figure across the four NAEP tests, with the rules that keep it honest, worked for Montana and the nation |

The first five pages started as the June 2026 set in `ndadey/neap_design_sprint1`.
The known errors in that set were corrected here in December 2026. `CHANGES.md`
says what changed, what each number was checked against, and what is still unchecked.

<!-- groups:start -->
## How the pages are grouped

The hub lists the mock-ups in five groups, by the idea each one tries. Several mock-ups try the same
idea in different ways, and each group on the hub says how its pages relate.

| Group | Pages |
| --- | --- |
| Where it starts | `landscape.html`, `front-door.html`, `reporting-structure.html` |
| A state's own report, one message for every reader | `report-suite.html`, `montana/`, `state-kit/`, `state-console.html` |
| A state's own test beside NAEP | `maine/`, `maine/brief/` |
| Ask a question, check a claim | `answer-card.html`, `chatbot/`, `four-test/` |
| The argument in one deck | `deck/` |

Pages in a group of two or more open with a grey striped bar marked **Research navigation**. It links the
pages of that group to each other and back to the hub. The bar is there for this research only. It is
not part of any page's design, it would not be deployed, and it is left out of print. A script adds it
when a page is put in this repository, between the `research-nav` comments, so the builders' own files
do not carry it. Take the block out, with the line break before it, and the file is the builder's own
again, byte for byte. The bar sits above the page's own mock-up notice, which stays in the first
screen. The hub and the deck do not carry the bar.
<!-- groups:end -->

## Rules for this repo

- Only working pages go on `main`. GitHub Pages serves `main` from the root.
- The empty `.nojekyll` file at the root tells GitHub Pages to serve the files
  exactly as they are, with no Jekyll build in between. Keep it.
- Every page opens with a mock-up notice: the label "Mock-up", then a sentence
  saying it is a concept prototype for discussion and not an official NCES or
  NAGB product. A page that names a state agency also says it is not that
  agency's publication. A page without the notice does not go on `main`.
  The shared banner sits between the `mockup-banner` comments at the top of
  `index.html`: paste it as the first thing inside `<body>` and keep
  `id="mockup-banner"`. A page that already carries its own notice does not
  get a second one. On the 23 pages that carry the research bar (see "How the
  pages are grouped"), the bar is added above the notice when the page is put
  in this repository, so there the notice is the first thing under the bar.
- A NAEP number is checked against the NAEP Data Service or an NCES publication
  before it is committed. A number that has not been checked is labelled as
  unchecked on the page that shows it.
- Pages are self-contained static HTML with relative links, so they work from any folder.
