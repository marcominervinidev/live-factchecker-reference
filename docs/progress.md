# Progress of the private project

**English** · [Deutsch](progress.de.md)

This repository is a cleaned copy of a private project. **Its code still shows the state of 2026-11-20.** This page
says what the private project has built since then, up to 2026-12-30. Nothing on this page is in the code of this copy
yet; the next sync brings it. The terms are defined in `CONTEXT.md`; a few newer terms arrive with the next sync.

## What works today

On 2026-11-20 the product could build Turns from Segments, plan its Ticks and run the Claim Extractor and the Topic
Extractor against a mock model. Today a Claim goes the whole way to a Card with a Verdict:

```mermaid
flowchart LR
  input["Input<br/>audio or transcript"] --> stt["Speech recognition<br/>with diarisation"]
  stt -->|Segments| turns["Turn building<br/>and Ticks"]
  turns --> ce["Claim Extractor"]
  turns --> te["Topic Extractor"]
  ce -->|Candidates| res["Resolver"]
  ce -->|Claims| ver["Verifier"]
  res -->|Claims| ver
  ver -->|accepted Claims| cards["Cards per Session"]
  cards --> check["Check against Sources"]
  check -->|Verdict| cards
  cards --> page["Local viewer"]
  cards -.-> client["Client"]

  classDef built fill:#dcfce7,stroke:#15803d,color:#14532d
  classDef branch fill:#fef9c3,stroke:#a16207,color:#713f12
  classDef later fill:#f1f5f9,stroke:#64748b,color:#334155,stroke-dasharray: 5 4
  class turns,ce,te,res,ver,cards,check,page built
  class stt branch
  class input,client later
```

Green: merged in the private project. Yellow: built on a branch, not merged yet. Dashed: decided, not built.

| Part | What it does now |
|---|---|
| Resolver | Turns a Candidate into a Claim, or drops it, with one model call. |
| Verifier | Decides per Claim whether it is checkable and of public relevance, before its Card appears. |
| Model adapter | Calls a real model behind a port and records tokens and cost per call. A mock stands behind the same port. |
| Check | Every Claim the Verifier accepts gets a Card. A Claim of low Checkworthiness gets an Assessment. The others get search queries, Evidence from a web search behind a port, and a Verdict that names its Evidence. |
| Name mask | In a Check, the name of a private Speaker, and of a public Speaker without a certain Attribution, is replaced by a role word before a search query is formed. |
| Privacy guard | The direct model API and the web search refuse to run outside a declared Golden Set run. No conversation text reaches a model before an EU endpoint exists. |
| Local viewer | Plays a recorded excerpt and shows Transcript, Claims, Topics and Cards while it runs. Bound to the local machine. |
| Live speech recognition (not merged yet) | A recognizer behind a port, with a mock, and tab audio as a live Transcript in the local viewer. |

## Numbers

| | 2026-11-20 (this copy) | 2026-12-30 (private project, merged) |
|---|---|---|
| Tests, counted by the same tool | 955 | 2,931, 92 % of them unit tests |
| Architecture decision records | 13 | 16 |
| Frozen test manifests | 8 | 48 |
| Hooks for the agents | 12 | 13 |
| Skills | 12 | 13 |
| Merged pull requests since the copy | | 23 |

The tool counts test cases in the source. The README of this copy names 1,571 unit tests because it counts executed
tests, and one case in the source can run many times. The numbers of the right column were counted in the private
project on 2026-12-30. They cannot be reproduced from this copy.

## What changed in the work system

- **Tests are frozen by a tool.** After the critic passes a test design, one tool freezes it in one commit and records
  the hashes. A closed ticket releases its tests through a date in its manifest.
- **The weekly retro now reads a report.** The report is built every week from the agent logs without their text. The
  retro may propose at most five new changes; accepted changes come first.
- **A leak check for this copy.** A tool scans a tree that is about to become public for names, quotes, private links
  and paths, and fails closed. The next sync of this repository runs through it.
- **Less reading for the owner.** At the second gate the owner reads a decision page and the reviewers' verdicts, not
  the diff. Pull requests of low or medium risk are merged by the main session when all checks are green.

## What comes next

1. A model adapter for an EU endpoint, measured against the baseline.
2. The goal behind it: the owner uses the product live on a broadcast, on his own machine.
3. The web app, as the first client.
4. The sync tool for this repository, so that the code here follows the private project.
