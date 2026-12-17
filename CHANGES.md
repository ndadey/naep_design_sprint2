# Changes and checks

Last updated December 17, 2026.

## What changed since the June 2026 set

**Fewer pages: alike mock-ups merged** (December 17, 2026)

- The Answer Card is now part of the Front Door (`front-door.html`). A question
  that names one state and asks about its results brings the card up in the
  results, under "On this page", above the links to NAEP's own tools. A question
  about "my state" brings the card up with a prompt to pick the state. At rest
  the card sits below the question box. The card's data, wording and arithmetic
  did not change. The router's reading and ranking of questions did not change
  either: its four sets of test questions give the same destinations as before,
  question by question.
- The card stays out when a question names two states or Puerto Rico, or asks
  about a subject other than mathematics, a grade other than 8, a student group
  or a district, since the card covers none of those. The router cannot always
  tell a question about a trend from one about a result, so the card says every
  time what it covers: one state's grade 8 mathematics result in 2024, with no
  trend.
- `answer-card.html` forwards to the card on the Front Door. It passes a
  two-letter state code on, so `answer-card.html#MT` opens Montana's card.
- After a question, the Front Door used to scroll its results to the very top of
  the window, where the site navigation covered the quoted question. It now
  stops just below the navigation. On a phone its "Show me" button was 19 pixels
  tall, because its height came only from the row it shared with the question
  box. It is now 48 pixels tall.
- The State Leader Console is retired, and `state-console.html` is a short
  notice. Its two decisions are worked through with Montana's real results:
  where the proficiency bar sits on the NAEP scale (`montana/legislators.html#bar`)
  and where attention is most needed (`montana/state-leaders.html#attention`).
  One panel was not carried over: it set the share of students called proficient
  on a state's own test beside the share at or above NAEP Proficient and called
  the difference a gap. The two tests use different scales and different bars.
- The state report suite and its Montana example share one card on the hub, and
  the Front Door moved to the group "Ask a question, check a claim". The shared
  navigation lists the hub, the Landscape and the Front Door.
- The two Maine pages are one page, `maine/`. It opens with the one-page brief
  for legislators (`maine/#brief`), and the full comparison follows
  (`maine/#full`). Printing the page gives the brief alone, on one sheet, and a
  button in the second part prints the whole page. `maine/brief/` forwards to
  the brief. The page is its builders' file, copied here unchanged.
- The State NAEP Microsite Kit moved to an address of its own,
  https://ndadey.github.io/naep_example_state_microsite/ (repository
  `ndadey/naep_example_state_microsite`). The files there are its builders' own, and
  they carry no research bar. `state-kit/` on this site forwards to the new
  address and passes on what follows `?` and `#`, so `state-kit/#trends` still
  opens the Trends view. The kit's card on the hub and its pill in the research
  bar open it at the new address.
- The state report suite, its Montana example and the kit are now one state
  report, the example state microsite, at that address. It adds the board
  report, the explainer of NAEP Proficient beside Montana's own Proficient, the
  legislator handouts, a page on setting it up for another state, and a part
  marked internal for agency staff. The files there are its builders' own.
  `report-suite.html` forwards to `framework.html` there, and each page in
  `montana/` forwards to the same page there, with what follows `?` and `#`
  passed on. `montana/assets/` and `montana/data/` left this repository.
- The site as it stood before these steps is commit `59c4012` of this repository.

**Mock-up notices** (December 16, 2026)

- Pages now open with a notice that they are mock-ups: the label "Mock-up" and
  a sentence saying the page is a concept prototype for discussion, not an
  official NCES or NAGB product. The hub, Front Door, Answer Card, State
  Console and reporting structure page share one banner. The Landscape, state
  kit, Montana site, chatbot, Maine page and deck carry their builders' versions
  of it, and the pages that name a state agency say they are not that agency's
  publication.
- The Answer Card also stamps the card itself, so a picture of one card still
  carries the notice. The shared navigation now reads "Mock-ups".
- Montana on NAEP carries the same label and opening words, names the Montana
  Office of Public Instruction, and repeats the label in the header that stays
  on screen. The footers of the hub and the three June pages open with "Mock-up".

**Answer Card** (on `front-door.html` since December 17, 2026)

- All 51 average scores, percentages at or above NAEP Basic and NAEP Proficient,
  and state-versus-nation significance labels for grade 8 mathematics, 2024, were
  re-checked against the NAEP Data Service on December 16, 2026. They matched
  for 50 of 51 jurisdictions. Texas was labelled "not significantly different"
  and now reads "significantly below U.S." (Texas 269, national public 272).
- The rank is gone. Each score now shows its margin of error (1.96 standard errors).
- The comparison with similar-poverty states now reports the difference with a
  margin of error, says when the two cannot be told apart, shows how the result
  moves when four to eight peers are used, and no longer issues a verdict.
- The methods note says why Texas is significantly below the nation although the
  gap is about the size of its own margin of error: NCES's test allows for a
  state's students being part of the national sample.
- The national backdrop names the four states that scored lower than in 2022
  (Alaska, Florida, Idaho and Nevada). No state scored higher.

**State Leader Console** (corrected December 16, retired December 17, 2026)

- The grade 4 reading national anchor is now the public-school figure, 214 and
  30% at or above NAEP Proficient. The June page used the all-schools figure,
  215 and 31%.
- The scale chart is drawn at the width of the screen, keeps every label inside
  the frame, and has a key. The Decision 2 table stacks on a phone.

**Front Door** (`front-door.html`)

- The router weighs the place (nation, state, district) as well as the task and
  no longer falls back to the general home page.
- It adds a caution when a question asks for a cause, a single school, a
  district outside the urban district assessment, or a grade or subject NAEP
  does not report at that level. It says so when it cannot read a question.
- All 25 destination links were checked on December 16, 2026.

**Landscape** (`landscape.html`)

- Replaced by the second iteration, with the shared navigation added.

**New pages**

- `state-kit/`, `report-suite.html`, `montana/`, `maine/`, `maine/brief/`, `chatbot/`, `reporting-structure.html`, `deck/` and `four-test/`.
- `montana/` was rebuilt as the worked example of the state report suite. Every
  page carries the same three sentences at the top, and each audience page is a
  packet that may not reword a result. `report-suite.html` loads files from
  `montana/`, so the two are updated together.
- The kit's Overview opens with the four-test summary card for Montana, which
  links to `four-test/`. On a phone the short version shows first, with the full
  card one tap away. The kit gives the 2026 release date as February 25, 2027.
- The hub opens with the nation's one-line four-test summary. The block sits
  between the `four-test-strip` comments in `index.html` and is written by the
  four-test build: replace the whole block, and do not edit a figure by hand.
- The public `maine/` page, the brief at its top included, leaves out one note
  that the private drafts carry: an open question about a Maine Department of
  Education release that has not been put to the Department yet.

## Known limits

- Answer Card: the child poverty rates (American Community Survey, 2023) that
  pick each state's peers were transcribed in June 2026 and have not been
  re-checked against the Census Bureau.
- Front Door: a keyword router. On 60 questions written fresh for testing, it
  sent 43 to the right place on the first try. The questions were written by
  the builder, not by outside readers. It cannot always tell a question about a
  trend from one about a result, so the Answer Card can come up for a trend
  question. The card has no trend and says so each time.
- State NAEP Microsite Kit: Montana's state-test figures were transcribed from
  state reports and are marked unconfirmed.
- Ask NAEP, by the rules: its figures were copied by hand from the NAEP Data
  Service for the demo. The page says to check before citing.
- State report suite: one shared core for every reader is a judgment, not a
  tested result. No reader from any of its audiences has tried the suite, and no
  state agency, NCES or the Governing Board has reviewed it.
- Four-test summary: the average, its margin of error and its higher or lower
  are calculated for the mock-up. NCES publishes no combined figure, and the
  margin rests on a cautious assumption in place of NCES's replicate weights.
- The checks on each page were run by its builder. No outside reader has
  tested the pages yet.

## How the pages were tested

A headless Chrome run at laptop width (1280) and phone width (390) loads every
page and checks for script errors, failed requests, sideways scroll and broken
hub links, then page-specific checks: every Answer Card state renders, Texas
and Maryland read as described above, the console chart labels stay inside the
frame in every state and subject view, and the Front Door answers a set of
questions as expected. The run also checks that each page shows its mock-up
notice in the first screen, says it is not official, has one notice strip and not
two, and keeps the notice in print view. On December 16, 2026, all 439 checks
passed across the 25 pages.

The hub's four-test strip keeps its styles inside a shadow root, which that run
cannot read. A second check looks inside it at 320, 390 and 1280 pixels wide: the
strip draws, carries its mock-up label, fits its column and links to
`four-test/`. All 24 of its checks passed on the same day, and the same check passed on the
kit's Overview and the Montana home page, which carry the summary too.

Two pages behave differently on the live address: the deck and the chatbot show
a link back to the hub only when their host name ends in `github.io`. So both
runs were repeated in a test browser that answers
`https://ndadey.github.io/naep_design_sprint2/` from the files in this
repository, without fetching anything from the real site. That rehearsal found
that the deck was too wide for a phone once its link showed, which a local
server could not reveal. The deck was fixed, and all 439 checks now pass there
too. A link check in the same rehearsal read 2,672 links across the 25 pages at
both widths: every link that points inside the site leads to a page or a place
on a page that exists. Links to other sites were counted, not followed.

On December 17, 2026, the deck grew from 16 slides to 18, and the rehearsal was
repeated with it in place. All 439 checks passed, the link check read 2,676
links and found none broken, and each of the 18 slides fits its window at 27
sizes from a small phone to a projector.

The site went live on December 17, 2026, when GitHub Pages published commit
`ac90339`. That morning all 25 pages were opened on the real address in a
desktop browser. Each page, and each script, style and data file a page loads,
came back with the same byte count as the file in this repository. Each page
showed its mock-up notice, and the pages that draw their content with scripts
drew it. The deck showed 18 slides, its Next and Previous buttons worked, and
the deck and the chatbot showed their link back to the hub. At phone width (375
pixels) the hub, the deck and the chatbot fit the screen. Every page was
checked in its opening view only; the other views of each page were checked in
the rehearsal.

<!-- groups-note:start -->
On the morning of December 17, 2026 the hub was regrouped. Its thirteen cards were
put in five groups, by the idea each mock-up tries, and each group says how its pages relate.
The cards' own wording did not change. The same morning the deck's 18 slides
were put in the order of the same groups, and slides 2 to 17 each carry a
one-line label that names the groups and marks the slide's own. No slide was
added or cut. In the text only the example numbers and the slide numbers that
three sentences name changed, to follow the new order.

Twenty-three of the 25 pages were then given a grey striped bar marked Research
navigation. It links the pages of one group to each other and back to the hub,
and it says that it is there for this research only and is not part of the
design. It would not be part of a deployed report. A script adds the bar when a
page is put in this repository, so the builders' own files do not carry it, and
taking it out gives each builder's file back byte for byte. The bar is left out
of print. The hub and the deck do not carry it. With the bar in place, that morning, on the
rehearsed live address, the site test passed all 439 checks, the link check read
2,938 links and found none broken, and 1,255 checks of the bar itself passed at
laptop and phone widths: it sits at the top of each page, nothing in it is cut
off or overlaps, its links resolve, it marks the page you are on, and each page
still shows its mock-up notice in the first screen. On a phone the bar is three
or four lines tall, so a page starts about 90 to 120 pixels lower there.
<!-- groups-note:end -->

<!-- consolidation-note:start -->
After these steps, on December 17, 2026, the checks were run again on the rehearsed live
address, at laptop and phone width, with the kit's new site rehearsed beside this one.
The site test passed all 466 of its checks across 22 pages and the three forwarding
pages. On the Front Door: the Answer Card comes up for a question about one state, asks
which state when a question says "my state", and stays out for two states or for
another grade and subject. The quoted question stays below the site navigation. Every
state's card renders on the Front Door. `answer-card.html` forwards with scripts on and
off and passes a state code on. The Console notice links to two Montana sections, and
each opens at its heading. On the Maine page: the brief is on top with the notice in it
and the full comparison follows, `maine/#brief` and `maine/#full` each open at their
part, both print buttons work, and `maine/brief/` forwards to the brief with scripts on
and off, never inside a frame. `state-kit/` forwards to the kit's own address with
scripts on and off, passes on what follows `?` and `#`, and lands on the view that was
asked for. The link check read 2,742 links and 137 anchors and found none broken. The
research bar is on 18 pages and passed 996 checks, and the hub's four-test strip passed
its 24. At its own address the kit passed 229 checks at laptop, phone and small-phone
width, its builders' 128 checks of every view and setting, the 27 checks of its
four-test card, and a link check of 470 links. The router's four sets of test questions
gave the same output as before the merge, line for line.
<!-- consolidation-note:end -->
