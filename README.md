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
| `share/` | A short page to share: three mock-ups, each with one line on who it is for (the state microsite at its own address, the Explorer with an agent, and the Landscape's 24 questions), and a link to everything else |
| `landscape.html` | The NAEP Output Landscape, second iteration (use map, four stops, June inventory) |
| `front-door.html` | Question-first front door with the Answer Card built in. A question about one state's grade 8 mathematics result (2024, all states and DC) is answered on the page with the card. Every other plain-language question is routed to the right NAEP resource |
| `answer-card.html` | Forwards to the Answer Card on `front-door.html`. The card was a page of its own until December 17, 2026 |
| `state-console.html` | A notice that the State Leader Console was retired on December 17, 2026, with links to the two Montana sections that took over its decisions |
| `state-kit/` | Forwards to the State NAEP Microsite Kit, worked through for Montana. The kit moved to an address of its own on December 17, 2026: https://ndadey.github.io/naep_example_state_microsite/ (repository `ndadey/naep_example_state_microsite`). What follows `?` and `#` in the address is passed on |
| `report-suite.html` | Forwards to `framework.html` on the example state microsite, https://ndadey.github.io/naep_example_state_microsite/ (repository `ndadey/naep_example_state_microsite`). The suite was a page of this site until December 17, 2026 |
| `montana/` | Each page forwards to the same page in `montana/` on the example state microsite, with what follows `?` and `#` passed on. The Montana report, its `assets/` and `data/` moved there on December 17, 2026 |
| `maine/` | Maine state test and NAEP trends, 2015 to 2025: a worked example of comparing change within each test. The page opens with the one-page brief for legislators (`maine/#brief`), and the full comparison follows (`maine/#full`) |
| `maine/brief/` | Forwards to the brief at the top of `maine/`. The brief was a page of its own until December 17, 2026 |
| `chatbot/` | Ask NAEP, by the rules: a rule-based chatbot with no language model |
| `nde-agent/` | A working copy of the NAEP Data Explorer that reads NCES's public NAEP Data Service live from the browser, with a rule-based agent (no AI model) that sets it up and answers. The browser sends NCES only the settings, with no cookies and no referrer |
| `reporting-structure.html` | A recommended reporting structure for NAEP, draft for discussion |
| `deck/` | Reporting ideas, an 18-slide deck with five examples from NAEP results, screenshots of the mock-ups, a proposed shift to one shared core and a draft plan for release day, with the mock-up built for each of its nine audiences |
| `four-test/` | The four-test summary: one figure across the four NAEP tests, with the rules that keep it honest, worked for Montana and the nation |

The hub, the Landscape, the Front Door, the Answer Card and the State Leader Console
started as the June 2026 set in `ndadey/neap_design_sprint1`. The known errors in
that set were corrected here in December 2026. On December 17, 2026 the Answer Card
became part of the Front Door and the Console was retired, as the first step of
merging mock-ups that tried the same idea. The site as it stood before that is
commit `59c4012` of this repository. `CHANGES.md` says what changed, what each
number was checked against, and what is still unchecked.

<!-- groups:start -->
## How the pages are grouped

The hub lists the mock-ups in five groups, by the idea each one tries. Several mock-ups try the same
idea in different ways, and each group on the hub says how its pages relate.

| Group | Pages |
| --- | --- |
| Where it starts | `landscape.html`, `reporting-structure.html` |
| A state's own report, one message for every reader | the state kit at https://ndadey.github.io/naep_example_state_microsite/ |
| A state's own test beside NAEP | `maine/` |
| Ask a question, check a claim | `front-door.html`, `chatbot/`, `nde-agent/`, `four-test/` |
| The argument in one deck | `deck/` |

Pages in a group of two or more mock-ups open with a grey striped bar marked **Research navigation**. It
links the pages of that group to each other and back to the hub. The bar is there for this research only. It is
not part of any page's design, it would not be deployed, and it is left out of print. A script adds it
when a page is put in this repository, between the `research-nav` comments, so the builders' own files
do not carry it. Take the block out, with the line break before it, and the file is the builder's own
again, byte for byte. The bar sits above the page's own mock-up notice, which stays in the first
screen. The hub and the deck do not carry the bar.

The state kit lives at an address of its own since December 17, 2026. Its pill in the bar carries an
arrow and opens it there. That site carries no research bar, so the way back from it is its link to the hub.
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
  get a second one. On the pages that carry the research bar (see "How the
  pages are grouped"), the bar is added above the notice when the page is put
  in this repository, so there the notice is the first thing under the bar.
- A NAEP number is checked against the NAEP Data Service or an NCES publication
  before it is committed. A number that has not been checked is labelled as
  unchecked on the page that shows it.
- Pages are self-contained static HTML with relative links, so they work from any folder.
- An address that has been public keeps working. When a page is merged into another,
  its old address forwards to the new place or says where its content went.
