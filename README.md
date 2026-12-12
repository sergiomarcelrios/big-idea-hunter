# big-idea-hunter

**Maps a decade of federally funded US research (grants, SBIR awards, patents, university tech-transfer listings) and grades which projects look ready to become companies.**

![Deal list](docs/deal-list.png)

> This repo is a showcase: architecture, screenshots and design notes. The source is private.
> Every institution, investigator, project, award number and patent number in the screenshots is synthetic.

## The problem

The US government spends billions a year on research, and a lot of the hard, expensive part of building a company
gets paid for there: years of lab work on grant money before anyone forms a startup. The records are public, but
they're scattered across NIH, NSF, DOE, DoD, SBIR, the patent office and hundreds of university licensing sites, and
nobody reads 200,000 abstracts. So technology scouting ends up running on conferences, press releases and whoever
happens to know whom.

## What it does

- **One graph.** Funders → awards → institutions → investigators → projects → patents, rebuilt from about 36 public
  sources, with awards from different agencies resolved into one project when they're the same line of work.
- **Four gates per project, A to D.** *Significance* (is the advance important to an industry?) and *Market* (is
  there a buyer who already spends on the problem?) are judged by an LLM against a written rubric. *Ownership* (who
  holds the patents, how long they have left) and *Path* (is there a company, an SBIR Phase II, a PI with a spinout?)
  are set by rules over the graph. Shortlist = all four at B or better.
- **Evidence on every grade.** Each band shows the rule it met, the quoted spans it rests on, the judge's case
  against itself and what would move it. A human can override any gate, with a reason.
- **Lab vs. company.** Projects still in a university lab and projects that already have a company are ranked
  separately, because they need different things.
- **Financeability lens and funding cliff.** Whether a project fits a target round size and milestone window, and
  when its last award ends (the moment a lab either spins out or winds down).
- **Scout.** A second funnel over university licensing listings: a mechanical screen, an LLM judge per sector
  profile, then a live check on each survivor (is it already licensed, spun out, funded?) before it reaches a person.
- **Landscape.** A 2-D map of every project by what its abstract says, so crowded areas and empty ones are visible
  at a glance.

## How it works

```mermaid
flowchart TD
    subgraph S[Sources · Python adapters, scheduled]
      direction LR
      G[Grants<br/>NIH · NSF · DOE · DoD · SBIR] ~~~ P[Patents<br/>grants · applications · assignments] ~~~ T[Tech-transfer listings<br/>university sites]
      F[Form D raises] ~~~ C[Clinical trials · FDA] ~~~ O[Preprints · fellowships · accelerators]
    end

    S --> R[(Raw store<br/>every payload kept once)]
    R --> DB[(Postgres graph<br/>evidence + confidence on every edge)]
    DB --> ER[Entity resolution<br/>awards → projects, people, institutions]
    ER --> DB
    DB --> J[LLM judge<br/>Significance · Market]
    DB --> RU[Rules in code<br/>Ownership · Path]
    J --> SC[Scoring run<br/>versioned, calibrated]
    RU --> SC
    DB --> EM[Embeddings → 2-D layout]
    SC --> APP[Web app<br/>deals · project pages · landscape]
    EM --> APP
```

**Every adapter has the same shape.** `fetch → store raw → parse → upsert`, independently runnable, tested against
fixture files. Raw payloads are kept, so a parser fix re-parses instead of re-fetching. Every row carries
`first_seen`, `last_seen` and the source it came from, so refreshes are incremental from day one.

**The model judges two things; code decides the rest.** The LLM only answers the questions that need reading
(is this important, who would buy it). Anything that can be counted (patents, assignees, years left, SBIR phase,
company formation) is a rule, with the reason stored as a sentence.

**Grades are versioned and calibrated.** Every judgment stores the model, prompt version, input hash and cost. A
scoring run is a named version; the app shows one live version at a time, and each run records its agreement with
hand-labeled projects. A band from a prompt with no agreement numbers says "uncalibrated" on screen.

**Polite to public sources.** Big backfills run off-peak on the schedule agencies ask for, with rate limits per
source, and a status command lists every scheduled job that failed, stalled or quietly stopped firing.

## Screenshots

| | |
|---|---|
| ![Deal table](docs/deal-table.png) | ![Project gates](docs/project-gates.png) |
| Table view: four gates, the deciding reason, flags and the funding cliff per project | Project page: each gate with its band and reason, then the financeability lens |
| ![Project memo](docs/project-memo.png) | ![Landscape](docs/landscape.png) |
| The memo: what's new, the call, the counterargument and the first thing a human should check | Landscape: every project placed by what its abstract says; red dots are the shortlist |
| ![Scout](docs/scout.png) | ![Watchlist](docs/watchlist.png) |
| Scout: university licensing listings screened by profile, judged, then live-checked for licenses, spinouts and funding | Watchlist as a board: new, reviewing, contacted, pursuing, passed (with the reason) |

## Stack

| Layer | Tools |
|---|---|
| Pipeline | Python, psycopg2, about 36 source adapters, pytest with fixture files |
| Data | Postgres 17 + pgvector locally, Supabase for the deployed app, plain SQL migrations |
| LLM | Claude as the judge (pinned model, versioned prompts, structured JSON output) |
| Embeddings and map | Voyage embeddings, UMAP |
| App | Next.js 15 (App Router), TypeScript, PDF and Word memo export |
| Ops | launchd jobs on a Mac for refreshes, Vercel for the app, SSO in front |

## What I learned

- **Separate reading from counting.** The first version asked the model for all four grades. Moving Ownership and
  Path to rules made them cheaper, explainable and stable across runs, and left the model doing the part only it can do.
- **A grade without its evidence is noise.** Showing the rule met, the quoted spans and the strongest case against
  each band is what made people trust (and argue with) the list.
- **Quiet failures are the dangerous ones.** A job that errors is easy to spot. A schedule that stopped firing or a
  lock nobody released looks exactly like nothing happening, so the status check looks for those too.

*Grades are sourcing-prioritization signals, not investment recommendations.*
