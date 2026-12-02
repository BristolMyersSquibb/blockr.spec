# State in JS
Status: review.

State in JS moves board state from R to the browser: the client becomes the only writer of the board, and R evaluates what it is sent.
Core is rewritten around a client-side store, the dock is drawn in the browser, the dock's extensions are rebuilt as plugins on core's JS API, and the block packages are ported to block classes.

## Problem

Board state lives in R.
The `board_server()` function of blockr.core holds the blocks and their args, links, stacks and board options, and runs board management, block construction, demand and visibility gating and every block's UI logic as Shiny reactives in the session's R process, on its one thread.
Evaluation, the only part that needs R, waits behind all of it.

Much of core's recent work goes into working around this: deferred and prioritized construction ([blockr.core#243](https://github.com/BristolMyersSquibb/blockr.core/issues/243), [blockr.core#275](https://github.com/BristolMyersSquibb/blockr.core/issues/275)), the render gate ([blockr.core#257](https://github.com/BristolMyersSquibb/blockr.core/issues/257)), and the visibility channels [blockr#489](https://github.com/orgs/BristolMyersSquibb/discussions/489) moves out of core.
Where the client holds state too, the two copies need guarding: blockr.dplyr's `js-block.R` keeps an echo guard, message priorities, a client-side queue and a ready handshake ([blockr.core#317](https://github.com/BristolMyersSquibb/blockr.core/issues/317)) only to keep a block's state in step between JS and R.
The dock, which draws the board from R with DOM operations, shows the same split: 37 of 100 defects in the shell's history are that protocol failing ([blockr#493](https://github.com/orgs/BristolMyersSquibb/discussions/493)).

## What must hold

1. The client is the only writer of board state, opened boards and AI edits included.
2. R holds results and no board state.
   It evaluates what it is sent, so a client that starts a new R session with its board loses only recomputation.
3. A board edit costs no R time beyond evaluating what is demanded and fetching data for what is on screen, except what an app has R evaluate in the background while it has nothing else to run ([Evaluation in the client](Rewrite-1.1.10#demand)).
4. Boards written by today's `blockr_ser()` open, with the dock's views, their grids and the DAG's positions, for block classes that have been ported ([Serialization](Rewrite-1.1.4)).
5. A full app is still defined by R code calling board and block constructors ([Defining a board in R](Rewrite-1.1.3)), and a block is still an S3 object.
6. Every UI that blockr's packages draw, core's among them, draws with the components of blockr.ui, which are React Aria's, after React Aria's Tailwind starter kit, wherever blockr.ui has one, and with its theme variables ([UI kit and design system for the client](Rewrite-1.7)).
   Their look roughly keeps that of today's [design system](https://bristolmyerssquibb.github.io/blockr.ui/articles/design-system.html), tweaked where that is warranted, while blockr.ui is built anew on Tailwind CSS and the conventions of kits built on it, such as shadcn/ui's, rather than on today's code.
   An app that uses core without core's blocks and plugins draws with whatever it likes, since everything that core draws is a default that the app may swap ([Drawing the board](Rewrite-1.1.8#cores-basic-frontend), [Board actions](Rewrite-1.1.16#roles)).

## Principles

This is the second rewrite of blockr, and it must not undo what the first one fixed: the rewrite into blockr.core and the packages around it handed each block to its author ([Principles](Principles#authors-own-their-blocks-and-core-treats-a-blocks-ui-as-a-black-box)), and replaced linear stacks, which passed results between them through a result field, with links between blocks.

Keep what has served us well:

- Two ways to extend a board, as blockr.dock's extensions have shown: a block, for logic that belongs to one block, and a plugin, for whatever shows or changes the board as a whole, such as the DAG, tools for bulk changes, AI that works on the whole board, and reports like blockr.md's.
- Well-defined APIs.
  Keeping blockr in separate packages forced us to think through what each one offers the others.
- A package plugs into another only through a hook the other offers, as `tabular_display()` is today, never by patching what it owns, in JS as in R.
- One shared toolkit per language, used instead of ad-hoc helpers.
- Gates that let nothing through: no lints, no failing tests and a clean check, in TypeScript as in R.

Improve what has not, which the Problem above sets out: state kept in two places, UI logic in R's reactive graph with the workarounds its cost needs, and a dock drawn from R.
The same goes for the two mechanisms that extend the board as a whole today, core's plugins and the dock's extensions, which give way to one, the plugins of [Plugins](Rewrite-1.1.12).

Keep edge cases out of core ([Principles](Principles#core-gives-a-basic-implementation-and-ways-to-extend-it)).

Translate rather than transliterate.
The client follows established JS patterns, as the module contract follows anywidget's, and R's idioms stay in R, unless a page gives a strong reason to carry one over, as the last item below does:

- S3 classes stay in R and in the files R reads.
  Where R dispatches on a class, the client looks the object up by id, as it looks up block classes in the block registry and commands in the command registry, and what the methods did becomes data on one type, so a board option is an instance of one `Option` type rather than a type of its own ([Board options and blockr options](Rewrite-1.1.13#defining-a-board-option)).
- Names follow each language, snake_case in R and camelCase in TypeScript, while the JSON between them keeps the snake_case it has today.
- Core's type-stable helpers, such as `chr_ply()` and `lst_xtr()`, are not ported, since the type checker and the standard library do their work.
- R's lack of scalars stays in R, which converts at the boundary, so the client sees plain JSON values.
- Shiny's reactives become signals for derived values inside core, with effects only at the edges, while core's JS API follows changes through a getter and a subscription, which any framework can use ([UI modules in JS](Rewrite-1.1.7#the-contract)).
- R's conditions become exceptions within JS, and cross the boundary as data that keeps their class.
- Dependencies are passed in, as the host and `CoreApi` are, rather than read from R options or the session where needed.
- What R gave for free is kept on purpose: copy-on-modify becomes a store that never changes a board in place, which read-only types enforce.

## Proposal

- Each piece of state has one writer.
  The board is plain data held by a TypeScript store in core's JS API, and what R holds is either computed from the board at one moment, as a result is, or handed over once, as the opening board is, so nothing has to be kept in step with it.
  The table in [Board objects](Rewrite-1.1.1#what-lives-where) gives each object, where it lives and for how long.
- Every edit, by the user or a plugin, the assistant among them, is a versioned delta through one command registry in core, and the same deltas give undo ([Client-owned board state](Rewrite-1.1), [Board updates](Rewrite-1.1.2)).
- Whatever does not need R moves to the browser.
  R is an evaluator, one process per session.
  A request carries the recipe, and a result is named by block id and revision, never by process, so a client that starts a new session with its board loses only recomputation, and putting several sessions on one process, or one session on several, stays a server-side change.
- The client schedules: it bumps revisions, tracks what is stale and what is demanded, and requests results by the evaluation priority each demand gives and in topological order within one, which replaces construction ordering, the render gate and the visibility channels in R ([Evaluation in the client](Rewrite-1.1.10)).
- Plugins are the only way to extend a board besides block classes, and core defines them: a plugin keeps its state in the board, works on it through core's JS API, and offers its UI as an ES module that core mounts where the frontend places it, so that it works under every frontend ([Plugins](Rewrite-1.1.12)).
  The frontend is a plugin too: the dock is a React app on core's JS API, which places the other plugins in its panels, and core's basic frontend, which an app runs wherever no other available package gives a frontend, is another ([Client-drawn dock](Rewrite-1.2), [Plugins](Rewrite-1.1.12#the-frontend)).
- Block UIs keep a contract free of any framework: an ES module mounted with an injected host, which React reaches through its build, from the one copy that blockr.ui puts on the page ([UI modules in JS](Rewrite-1.1.7)).
  Core draws its own UIs with that copy too, as the dock does, and with blockr.ui's components, built from React Aria's, which blockr.ui offers every package, so that they are written as the UIs of packages are, while core's React SDK holds the hooks over the hosts ([UI modules in JS](Rewrite-1.1.7#react), [UI kit and design system for the client](Rewrite-1.7)).
  A way for authors to compose a UI in R from blockr.ui's components, without writing JS, is a later project in the [Backlog](Backlog#block-uis-composed-in-r).
- Core has a JS API and an R API, with a versioned wire protocol between them that both sides test against shared fixtures ([Wire protocol](Rewrite-1.1.9)).
- The code that a board's script exports is the code that ran, since R builds every block's expression from its block class's `expr`, while exporting it is a plugin's, blockr.code's, rather than core's.
  A board can run any R code, since a block may parse a string into code, so a client can read whatever the R process can, its environment variables and R options included ([Client-owned board state](Rewrite-1.1#proposal)), and limiting what the R process may do, and who may read what, is the deployment's job: core knows nothing about users, and results are never shared between sessions.
- Shiny stays as host and transport for now, since on Connect a Shiny app with *Max connections per process* at 1 gives each session its own process.
  One small module, the Shiny transport, carries the protocol, and leaving Shiny later replaces only that module ([Client-owned board state](Rewrite-1.1)).
- The assistant is a collaborator, editing the board beside the user, which is why collaboration shapes the design now: a delta names its origin, so that the store tells the assistant's steps from the user's, while both go into one history, which the user's undo takes back in order ([Board updates](Rewrite-1.1.2#undo)).
  Collaboration between people is not built, but stays open on the same terms, with the dock plugin's state holding what opening, saving and restoring a board need, and a later relay free to keep each person's switching between views on their own screen ([Client-drawn dock](Rewrite-1.2)).
  Early cutoff is not built either and can come later, opt-in per block class.

## Migration

The switch is one step, since a board mirrored in R would be two owners again.
The new client and the slimmer core are built beside the current stack, on a `js-state` branch in every repo the rewrite changes, while main keeps the current stack until the switch.
Block packages port one at a time.

Files of today's stack cross through blockr.convert, a package of its own, rather than through core ([Serialization](Rewrite-1.1.4#files)), which turns each file into a JSON board once.
It holds the methods that read today's files for every package that wrote them, so that no other package keeps code for today's files ([The conversion and the migration notes](Rewrite-1.8.3)).

A function or blockr option of today's that the new stack replaces goes, with no alias and no error of its own, since the blockr packages are still at 0.x.
Each package's migration notes, a vignette, say what takes its place instead, written so that an AI can apply them to an app script, and [The conversion and the migration notes](Rewrite-1.8.3) checks them against the examples of every package.

## Open questions

None.

## Parts

Each repo of today's stack, with what the rewrite does to it, in an order in which the parts can start:

| Repo or area | Change | Page | Builds on |
|---|---|---|---|
| blockr.ui | Rewritten as the client's UI kit: the one copy of React, React Aria's components after its Tailwind starter kit and Lucide's icons, the theme variables with their defaults, the build preset and, in R, `new_blockr_theme()` for an app's theme, in roughly today's look, depending on no other blockr package and holding nothing of theirs, while today's widgets, R helpers and table preview go | [UI kit and design system for the client](Rewrite-1.7) | |
| blockr.core | Rewritten around the client's store, with core's JS API, the wire protocol, R's evaluator, block classes, plugins and core's basic frontend | [Client-owned board state](Rewrite-1.1) | blockr.ui |
| blockr.dock | The dock plugin, a frontend drawn in the browser with dockview, which places every plugin that has a UI in a panel | [Client-drawn dock](Rewrite-1.2) | blockr.core |
| blockr.graph | New: the DAG plugin, drawn in the browser with React Flow, in the place of blockr.dag | [Client-drawn DAG](Rewrite-1.3) | blockr.core |
| blockr.assistant | A plugin whose agent loop runs in the browser | [Assistant as a plugin](Rewrite-1.4) | blockr.core, blockr.dock |
| blockr.code | A plugin whose code export is a request to R | [Code export as a plugin](Rewrite-1.5) | blockr.core, blockr.dock |
| blockr.storage | New: a storage plugin that reaches every backend from the browser through one storage API, which a deployment's own service speaks, or R on pins, in the place of blockr.session | [Record storage as a plugin](Rewrite-1.6) | blockr.core, blockr.dock |
| blockr.dplyr, blockr.ggplot, blockr.io, blockr.dm and blockr.ai | Ported to block classes, one package at a time, with their UIs drawn with blockr.ui's components | [Block classes in R](Rewrite-1.1.5) | blockr.core |
| blockr.md | Its documents become one plugin, in place of its extension | None yet | blockr.dock |
| blockr.bench | New: the benchmarks of the new stack, the speed of the client and R against today's stack, with where the new stack spends its time and a comparison on each pull request, and how well the assistant does what users ask | [The speed benchmark](Rewrite-1.8.4), [The assistant's benchmark](Rewrite-1.8.1) | A proof of concept of the new stack |
| blockr.convert | New: turns each file of today's stack into a JSON board once, and checks the migration notes of every package against the files that its examples saved | [The conversion and the migration notes](Rewrite-1.8.3) | Every package that wrote today's files or whose functions app scripts call |
| Every package with client code | Roxygen2's R reference and TypeDoc's TypeScript reference join hand-written guides to the client internals on one pkgdown site per package | [Documentation of the new stack](Rewrite-1.8.2) | The package's client |
| blockr | Kept, attaching blockr.core, blockr.dock, blockr.graph and blockr.assistant at first, and another package once it has been ported and is judged relevant enough to include, with integration tests that run them together every night | [The `blockr` meta-package](Rewrite-1.8.5) | blockr.core, blockr.dock, blockr.graph, blockr.assistant |
| blockr.cdex, the clinical data explorer, blockr.sandbox, where its boards are developed, both private, and blockr.uat | Kept, with their app scripts changed as the migration notes say | [The conversion and the migration notes](Rewrite-1.8.3#the-migration-notes) | The packages they use |
| dockViewR | No longer used, since blockr.dock draws dockview in the browser | [Client-drawn dock](Rewrite-1.2) | |
| blockr.session | No longer used, since blockr.storage takes its place: at the switch, its repo is archived with a pointer to blockr.storage, and the package on CRAN is either archived or given a last release that points to blockr.storage, a choice made at the switch | [Records, links and app scripts across the switch](Rewrite-1.6.5#app-scripts) | |
| blockr.dag | Left to its maintainer, who may retire it or rewrite it for the new stack, while blockr.graph draws the new stack's DAG | [Client-drawn DAG](Rewrite-1.3) | |
| blockr.viz and blockr.script | Left to their maintainer, who may port them to block classes, while the meta-package blockr no longer attaches them | [The `blockr` meta-package](Rewrite-1.8.5#what-it-attaches) | |
| blockr.theme | Left to its maintainer for now, since an app makes its theme with blockr.ui's `new_blockr_theme()`, and blockr.theme's own theme, `theme_blockr()`, sets nothing on the page but a font | [An app's theme](Rewrite-1.7.5) | |
| g6R | Not used by blockr.graph, which draws the DAG with React Flow | [Client-drawn DAG](Rewrite-1.3) | |
| typedjson | Leaves blockr.core, and reads today's files for blockr.convert, in a release after 0.1.2 that refuses code | [The conversion and the migration notes](Rewrite-1.8.3#the-package) | |

## Conventions

- Label: `js-state`, named after the integration branch, on every spec and issue and on the thread.
- Integration branch: `js-state`, in every repo the rewrite changes and in every package between two of them, which needs one for its pins.
  The first PR in a repo to need it creates it from main, adds it to the branch filters of the repo's workflows, and gives it the rulesets main has.
  Its revdep check lists no downstream at first, and adds each one, checked at its own `js-state`, once that branch exists.
- Versions: on `js-state` every package carries a 0.2 version, which the switch releases: 0.2.0, or the next patch above main's where main has already reached 0.2.0.
  So blockr.core goes from 0.1.4 to 0.2.0, and blockr.dock, whose main says 0.2.0, to 0.2.1.
  A package requires its upstreams at their `js-state` versions, so that a build against main fails at install.
- Pins: a package's `js-state` pins each upstream's in `Remotes:`, as `BristolMyersSquibb/blockr.core@js-state`, and so does every package between them, since pak cannot resolve one package at two refs.
  The pins come out at the switch.
- Thread: [blockr#502](https://github.com/orgs/BristolMyersSquibb/discussions/502), where comments on any page go.
- Issue footer: "Branch from `js-state` and open the PR against it, creating the branch from main if this is the first PR to need it: that branch collects the client-owned board until the switch, and main keeps the current stack."
- Terms: the [Glossary](Glossary), whose names every page, spec and issue of the rewrite uses in the senses it gives.
- Principles beyond this rewrite: the [Principles](Principles), which hold for every blockr package.
- Backlog: the [Backlog](Backlog) lists the small and medium additions beyond parity that are not ready for a spec, each with what it would remove and what it would cost.
- Code: the R code on the pages sketches what an API looks like and how it behaves, and is not to be carried over verbatim.
  It does not follow the patterns and utilities the blockr packages have settled on, internal ones such as blockr.core's `chr_ply()` family, `coal()` and `blockr_abort()`, which a sketch writes as `vapply()`, `is.null(x) ||` and `stop()`, and third-party ones such as rlang, vctrs and cli, so an implementation adapts it to the package it lands in.
  Adapting it is no departure from the pages.
- TypeScript: client code is strict TypeScript, or JS checked through `// @ts-check`, gated in each package's CI by `tsc`, typescript-eslint and Vitest on happy-dom, and a package that builds bundles its modules with esbuild into `inst/`, which it commits, while CI checks that a rebuild changes nothing there ([UI modules in JS](Rewrite-1.1.7#packaging)).
  A package's own code stays unminified in what it builds, so that a diff of `inst/` shows what an edit changed.
  The tarball of a package leaves out its TypeScript, so what it builds is the only form of its own code there.
  Unminified, that code comes close to the "source or something which can easily be converted back to source" that [CRAN's policy](https://cran.r-project.org/web/packages/policies.html) asks of every component.
  The libraries that a package bundles go, minified, into one file for those it loads up front, and into one more file for each part that it loads on demand, such as pi, which the assistant loads as the first turn starts ([Assistant as a plugin](Rewrite-1.4#proposal)).
  A package's build lists what each file that it writes imports up front in `inst/js/preload.json`, with `staticImports()` from blockr.ui's build preset, `@blockr/ui/build` ([blockr.core#652](https://github.com/BristolMyersSquibb/blockr.core/pull/652), [Building on blockr.ui](Rewrite-1.7.4#the-build-preset)).
  R names those files in the head of the page that it serves, so that the browser fetches them as the page loads, rather than each once the file that imports it has loaded.
- Documentation: a pull request that changes a package's client updates its client guide and the comments of the exports that it changes, once they exist ([Documentation of the new stack](Rewrite-1.8.2#ownership-and-checks)).
  A package whose `js-state` branch starts later sets up the documentation build and the site under `dev/` on that branch, following the packages before it.
