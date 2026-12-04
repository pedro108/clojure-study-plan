# Clojure Study Plan

An 8-week plan for learning Clojure as an experienced full-stack developer (JavaScript/TypeScript, React, PHP/Hack). It skips general programming basics and focuses on what is new: Lisp syntax, immutable data, the REPL workflow and data-oriented design.

**Time budget:** 5–7 hours per week.

## Setup (one evening)

- Install Java 21+, the Clojure CLI (`brew install clojure/tools/clojure`) and Babashka (`brew install borkdude/brew/babashka`).
- Editor: VS Code with **Calva**. Do its built-in "Getting Started" REPL tutorial (about 1 hour).
- Bookmark: [clojure.org/guides](https://clojure.org/guides), [ClojureDocs](https://clojuredocs.org), and the Clojurians Slack (`#beginners`).

## Phase 1 — Think in Clojure (weeks 1–2)

**Goal:** read and write everyday Clojure, and work from the REPL.

| Week | Study | Practice |
|---|---|---|
| 1 | *Getting Clojure* (Russ Olsen), chapters 1–8: syntax, collections, `def`/`defn`, `let`, destructuring | 20 problems on **4ever-clojure**. Evaluate every snippet in the REPL; don't just read it. |
| 2 | Sequences, `map`/`filter`/`reduce`, threading macros (`->`, `->>`), laziness, namespaces | Exercism Clojure track, 10 exercises. Rewrite a small JS utility you know in Clojure. |

**Checkpoint:** you reach for `reduce` and threading macros by habit, and change code by evaluating forms in the REPL rather than restarting.

## Phase 2 — Data-oriented design and state (weeks 3–4)

**Goal:** model a domain with plain maps and functions instead of classes.

| Week | Study | Practice |
|---|---|---|
| 3 | Maps as entities, keywords, `assoc-in`/`update-in`, `group-by`, `frequencies`; **Malli** or `clojure.spec` for validation | **Project A — Babashka script:** read a CSV of expenses or receipts, total it by month and category, and print a summary table. |
| 4 | State: `atom`, `swap!`; when to use `ref`/`agent`; Java interop; `deps.edn` projects; `clojure.test` | Start **Project B** (below). Write the core logic as pure functions with tests. |

**Project B — task scheduler:** projects made of tasks with durations and dependencies (finish-to-start, finish-to-finish, start-to-start, plus a "no date constraint" link). Write a pure `schedule` function that walks the dependency graph and computes start and end dates.

**Checkpoint:** Project B's scheduler works and has tests, with no mutable state outside one atom.

## Phase 3 — Building real apps (weeks 5–6)

**Goal:** a full-stack app, ending on familiar ground: React.

| Week | Study | Practice |
|---|---|---|
| 5 | Back end: Ring, **Reitit** routing, middleware, `next.jdbc` with SQLite or Postgres, Integrant or Component for system setup | Expose Project B through a JSON API: create projects and tasks, then call `/schedule`. |
| 6 | Front end: **ClojureScript** with shadow-cljs, **Reagent** (React components as data), **re-frame** (central store, events, subscriptions) | A re-frame UI for Project B: a task list plus a simple Gantt view. Compare it with Redux/Relay. |

**Checkpoint:** end-to-end app running: API, database and re-frame UI.

## Phase 4 — Depth and style (weeks 7–8)

**Goal:** idiomatic code and the "why" behind the design.

| Week | Study | Practice |
|---|---|---|
| 7 | Macros (and when not to write them), protocols and multimethods, transducers, `core.async` | Refactor Project B: a multimethod per dependency type, and a transducer pipeline for reports. |
| 8 | Rich Hickey talks: "Simple Made Easy", "The Value of Values", "Are We There Yet?". Skim *Elements of Clojure* (Zachary Tellman) | Polish Project B, publish it with a README, and write a short post on what changed in how you think. |

**Checkpoint:** you can explain why Clojure prefers data over objects, and review your week-3 code critically.

## Afterwards (optional)

- **Datomic or XTDB:** immutable databases that keep history, a good fit for explaining why a scheduled date changed.
- **Advent of Code** in Clojure, and Babashka for everyday scripting.
- **Community:** London Clojurians meetup; Clojurians Slack.

## Habits that make the difference

1. Always have the REPL open, and evaluate each form as you write it.
2. Read other people's code: ClojureDocs examples and the source of `clojure.core` functions (Calva can jump to them).
3. Default to plain data and pure functions; add state at the edges, at the end.
4. Ask in Clojurians `#beginners`.

## Progress

- [ ] Setup
- [ ] Week 1
- [ ] Week 2
- [ ] Week 3 — Project A
- [ ] Week 4 — Project B core
- [ ] Week 5 — API
- [ ] Week 6 — re-frame UI
- [ ] Week 7 — refactor
- [ ] Week 8 — publish
