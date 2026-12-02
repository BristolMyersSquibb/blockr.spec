# Locked boards and the properties of blocks
Status: settled on 2026-11-08. Design for [Client-owned board state](Rewrite-1.1).

One of the API proposals for the client-owned board ([Client-owned board state](Rewrite-1.1)): the three locks an app sets, on loading, on the board and on each block, what each fixes and what R refuses for them, and the properties of a block besides its state, which are core's, while what a plugin keeps about a block lives in the plugin's state ([Plugins](Rewrite-1.1.12#a-plugins-state)).
It shapes the locks ([blockr.core#434](https://github.com/BristolMyersSquibb/blockr.core/issues/434)) and core's properties of a block, such as `locked`.
The properties of the protocol's messages that carry the locks, `lock` in the reply to `hello` and a block's `locked` in an evaluation, are [Wire protocol](Rewrite-1.1.9#locked-boards)'s, and the rest of what a block is, [Board objects](Rewrite-1.1.1#blocks)'.
Block attributes, which said which of a block's sections show and which blocks a lock left open, are gone ([blockr.core#474](https://github.com/BristolMyersSquibb/blockr.core/pull/474), [blockr#503](https://github.com/orgs/BristolMyersSquibb/discussions/503#discussioncomment-19354484)), and this page settles what takes their place.

## What must hold

1. Where the load lock and the board lock are both on, R evaluates only the opening board's blocks, with their opening links, and every locked block with its opening state, whatever a client sends, as condition 2 of [Client-owned board state](Rewrite-1.1#what-must-hold) asks, for a JSON board that `serve()` is given as for a script's board.
2. An app sets each lock on its own: the load lock fixes the app to its opening board, the board lock fixes what every board the app shows holds but its blocks' state, its board options and its plugins' state, and a block's lock fixes the block's state where the board lock is on.
3. Without the load lock, the board lock and the block locks hold for a client that plays by the rules: the store refuses what they fix, a frontend draws no control for it, and R refuses an evaluation that rebinds a block's data inputs or changes a locked block's state, while a client that opens a board it changed loosens them.
4. Whether the board lock leaves a block open is a property of that block, which a script or a JSON board sets, and never what a frontend shows, and a block for which neither sets it follows the board lock, so that the board lock locks every block of a board that today's packages saved, as the dock does today.
5. The board lock leaves board options open, such as dark mode, since no board option reaches what R evaluates.
6. The board lock stops none of the app's plugins, its frontend and storage plugin among them, which go on running but change nothing that a lock fixes, while what a plugin keeps in its state is the plugin's own to lock.
7. What a plugin keeps about a block, such as the dock's record of which sections of a card show, lives in the plugin's state, keyed by the block's id, so core needs nothing new for it: the store checks it against the plugin class's schema, saves and undoes it, and drops it with the plugin.
8. A block constructor takes the block's state args and core's properties alone, so a misspelled state arg still fails there, and a script sets what a plugin keeps about a block in the plugin's constructor.

## Today

An app locks a board through the blockr option `locked` ([R/board-lock.R#L39-L47](https://github.com/BristolMyersSquibb/blockr.core/blob/da3fcb499549043d02d0300e05c7161f528c8729/R/board-lock.R#L39-L47)), and a locked core board drops every update that changes the board, while a block's own inputs stay editable unless a frontend reports them hidden through core's `frozen` channel ([R/board-server.R#L377-L386](https://github.com/BristolMyersSquibb/blockr.core/blob/da3fcb499549043d02d0300e05c7161f528c8729/R/board-server.R#L377-L386), [R/block-server.R#L143-L153](https://github.com/BristolMyersSquibb/blockr.core/blob/da3fcb499549043d02d0300e05c7161f528c8729/R/block-server.R#L143-L153)).
The dock freezes every block on a locked board, and on any board a block whose card hides its inputs, from what the client reports its cards show ([blockr.dock R/board-server.R#L386-L433](https://github.com/BristolMyersSquibb/blockr.dock/blob/fd806ec45fd7158c32ae13b59cdca9386f34a985/R/board-server.R#L386-L433)), and restores any board in locked mode, since "locking is about preventing layout / structural mutations, not blocking a wholesale state import/export" ([blockr.dock#125](https://github.com/BristolMyersSquibb/blockr.dock/pull/125)).
A deployment that only hides the authoring controls uses a separate option of the dock's, which refuses nothing ([blockr.dock#475](https://github.com/BristolMyersSquibb/blockr.dock/issues/475)).
The dock writes which sections of a card show into the block's payload as it saves ([blockr.dock R/utils-serdes.R#L12-L33](https://github.com/BristolMyersSquibb/blockr.dock/blob/fd806ec45fd7158c32ae13b59cdca9386f34a985/R/utils-serdes.R#L12-L33)), and `new_block()` passes its `...` on to the block as R attributes ([R/block-class.R#L180-L184](https://github.com/BristolMyersSquibb/blockr.core/blob/da3fcb499549043d02d0300e05c7161f528c8729/R/block-class.R#L180-L184)).
So a script can set a block's sections in its constructor, as `new_head_block(visible = "outputs")`, which the dock reads with `attr(blk, "visible")`, showing both sections where a block has none ([blockr.dock R/plugin-block.R#L38-L40](https://github.com/BristolMyersSquibb/blockr.dock/blob/fd806ec45fd7158c32ae13b59cdca9386f34a985/R/plugin-block.R#L38-L40)), while no app script, example or vignette of the blockr packages does so.

## Proposal

### Three locks

An app sets three locks, each on its own, while a frontend or a plugin may lock more of what it alone keeps, as the dock locks the arrangement of its panels ([Client-drawn dock](Rewrite-1.2)).
The load lock fixes the app to its opening board, the board lock fixes what the board holds, its blocks and links above all, and a block's lock fixes the block's state.
They meet in two places: a block's lock takes effect only under the board lock, and R can guarantee the board lock and the block locks only where the load lock is on too ([What R refuses](#what-r-refuses)).
A locked board is one under the board lock, whatever the load lock says.
R reads each of the two blockr options as `TRUE` or `FALSE`.
An environment variable gives a string, which R reads with `as.logical()`, as the client does for a blockr option whose fallback is a logical ([Wire protocol](Rewrite-1.1.9#blockr-options)).
R refuses any other value, so that a deployment that misspells one fails as the app starts rather than running unlocked.

### The load lock

The blockr option `lock_load`, which an app sets as `blockr.lock_load` and a deployment as `BLOCKR_LOCK_LOAD`, fixes the app to its opening board, the one that the app script built or that `serve()` was given, and is off unless one of them sets it.
While it is on, the store refuses every `store.open()` of a board's text, so that no board that a control of the storage plugin opens replaces the opening board, the storage plugin gives no control for opening one ([Plugins](Rewrite-1.1.12#storage)), a frontend draws no control of its own for it, and core keeps the board R sent, calling no `storage.load()` of the storage plugin, which could name another ([Drawing the board](Rewrite-1.1.8#starting-the-page), [blockr.core#588](https://github.com/BristolMyersSquibb/blockr.core/pull/588)).
The store still opens the opening board, which `store.open()` opens where it is given no text, since the lock fixes the app to that board ([Board updates](Rewrite-1.1.2#opening-a-board)).
It fixes nothing of the opening board itself, so an app with the load lock alone shows one board that a user may still edit, while an app that shows a fixed setup to anyone on the internet sets the board lock too.

### The board lock

The blockr option `locked`, which an app sets as `blockr.locked` and a deployment as `BLOCKR_LOCKED`, as today, locks whichever board the app shows, and is off unless one of them sets it.
While it is on, the store refuses every change but three: one to the state of a block that the board lock leaves open ([Block locks](#block-locks)), one to a board option's value ([Board options on a locked board](#board-options-on-a-locked-board)), and one inside a plugin's state ([Plugins on a locked board](#plugins-on-a-locked-board)).
So it fixes the board's DAG, its blocks and links, and with it the board's name, every block's name and `locked`, and the stacks, while the app sets which plugins run and names them, on a locked board as on any other ([Plugins](Rewrite-1.1.12#which-plugins-a-board-has)).
A frontend draws no control for what it fixes, and nor does a plugin.
Without the load lock, a reader may open other boards, each locked, but change the setup of none, as today's dock restores any board in locked mode ([blockr.dock#125](https://github.com/BristolMyersSquibb/blockr.dock/pull/125)), while a deployment that only hides the authoring controls keeps the dock's option for that, which refuses nothing ([blockr.dock#475](https://github.com/BristolMyersSquibb/blockr.dock/issues/475)).

### Block locks

Every block holds `locked`, a property of core's beside `name`: `TRUE` locks the block, `FALSE` leaves it open, and `NA`, which a JSON board holds as `null`, follows the board lock.
Core fixes a block's state only where both the board lock and the block's lock are on, which under the board lock is every block whose `locked` is `TRUE` or `NA`, and the store says which blocks it fixes, so that no frontend reads `null` as open.
A block's `locked` is `NA` unless a script or a command sets it, and a board that today's packages saved opens with `NA` in every block, so that the board lock locks every block of such a board, as the dock does today.
Under the board lock, a locked block keeps its opening state, and the store refuses every change to it.
So an author leaves a block open to readers by setting its `locked` to `FALSE` in an app without the board lock, saves the board and serves it with the board lock on.
Without the board lock, core fixes no block, and what a block whose `locked` is `TRUE` does there is the frontend's to decide, such as marking the block's card as locked.

### Board options on a locked board

The board lock leaves board options open, so that a reader may switch to dark mode or show more rows of a table, as on any board.
A block class reads board options only in its requests, and an output family as it makes an output, so no board option reaches a block expression ([Block classes in R](Rewrite-1.1.5#requests)), and a reader who changes one changes nothing that R evaluates.
So R takes the board option values that a request carries, under the locks as without them, for every output and every request, a locked block's among them ([What R refuses](#what-r-refuses)).
A board option is the client's concern, and no lock fixes one.
A board option's own request runs under the board lock as on any board, as a plugin's does (below).

### Plugins on a locked board

A board holds the state of its plugins in `plugins`, a property of core's board, while the app sets which plugins run and names them, since no change adds or removes a plugin ([Plugins](Rewrite-1.1.12#which-plugins-a-board-has)).
So every patch to `plugins` is inside a plugin's state, such as `/plugins/blockr.graph-graph_plugin/positions/a`, on a locked board as on any other, and no command renames a plugin.
A plugin goes on running under the board lock, but only reads the board: the store refuses every change that a lock fixes, whichever plugin's command makes it, so that neither the DAG nor the assistant adds a block, links one or changes a locked block's state.
A plugin reads the board and its results as on any board, and draws no control for what a lock fixes, as a frontend draws none, by the locks that core's API holds ([Drawing the board](Rewrite-1.1.8#what-core-gives-plugins)).
What sits inside a plugin's state stays the plugin's own to lock, so the store applies a patch inside a plugin's state under the board lock, and the plugin's commands refuse what the plugin locks.
A locked dock, for example, still lets a reader switch views, though the active view is part of the dock's state, while it offers no view to add, rename or remove, as today ([blockr.dock R/dock-view.R#L32-L35](https://github.com/BristolMyersSquibb/blockr.dock/blob/fd806ec45fd7158c32ae13b59cdca9386f34a985/R/dock-view.R#L32-L35), [Client-drawn dock](Rewrite-1.2)).
R reads no plugin's state, so a plugin's own lock is the client's alone, and R runs a plugin's request under the board lock as on any board ([Plugins](Rewrite-1.1.12#a-plugins-requests), [Wire protocol](Rewrite-1.1.9#requests)).
A request that should not run on a locked board, such as the assistant's request that runs R code its model writes, and so evaluates what the client sends ([Assistant as a plugin](Rewrite-1.4)), is its package's to refuse, by reading the blockr option `locked`.

### What R refuses

R refuses only what it can tell breaks the board lock or a block's lock, and nothing for the load lock, which the client keeps, since no message opens a board ([Wire protocol](Rewrite-1.1.9#opening-a-board)).
What R refuses, it refuses with an `error` that names the lock, while it draws outputs and answers requests as on any board.
Under the board lock, R holds every block to its data inputs, which the board lock fixes, and every locked block to its state, which the block's lock fixes: it refuses an evaluation that binds a block's data inputs to other blocks or gives a locked block another state.
It runs every request, an action among them, as on any board, since the locks fix the board and its blocks' state, which no request changes.
A request runs only its package's function, with what the client sends decoded into plain values ([Wire protocol](Rewrite-1.1.9#decoding)), so what it does is its package's concern.
What R holds a block to depends on the load lock, since R can hold a block to a board only where it has that board itself and no other board replaces it, while a client that may load another board can load one it changed.
Where the load lock is on too, R holds every block to the opening board, which it built, or read where `serve()` was given a JSON board (below): it evaluates only that board's blocks, with their opening links, and every locked block with its opening state, whatever a client sends, so that the R process evaluates only what the deployer intends.
When the app starts, R builds from the opening board every block's class and the ids its inputs bind to, and for a locked block the block expression it evaluates, such as `dplyr::filter(a, Species == "setosa")`, so that a locked block's state and the ids its inputs bind to are fixed together, and its `expr` never runs again, as `lock_board()` sketches it ([Wire protocol](Rewrite-1.1.9#locked-boards)).
A locked block whose opening state cannot run, such as a merge whose `by` is unset, keeps the `blockr_invalid()` that building it signalled, and R replies `invalid` with it to every evaluation of the block.
Any other error from building a locked block's expression stops the app as it starts, naming each such block, since a broken board served locked is the operator's to fix.
In a session with both locks, R evaluates a locked block with the block expression it built at startup, and a block left open with a block expression it builds from the request's state and from the class and the ids its inputs bind to, which it built at startup.
To evaluate, it takes from the request only the block's id, refusing one the opening board lacks, the revisions of the inputs, which say only which of its own results to bind, the parameters, and the state of a block left open.
It reads the rest of the request only to check it against the opening board.
An evaluation whose inputs name other blocks than the opening links, or that gives a locked block another state, gets an `error` that names the lock.

Without the load lock, R cannot tell which board the client shows, since the board is the client's, so it holds a block to what the client sent before.
An evaluation carries the block's `locked`, which R reads as the store does, and once R has evaluated a block since the board opened, which starts the session afresh ([Wire protocol](Rewrite-1.1.9#opening-a-board)), it holds the block to the data inputs of that evaluation and, where the block is locked, to its state.
That holds against a defect, such as a store that applies a change it should refuse, but not against a client that sends another `locked`, adds a block or opens a board it changed, beforehand or through code of its own run in the page, so the board lock and the block locks are a guarantee only with the load lock.

A block left open may parse what a reader types into code, as most of blockr.dplyr's builders do, and then runs whatever a reader types.
A lock is no sandbox, and core decides nothing about what is safe to run: the deployment sandboxes the R process, for a locked board as for any other ([Principles](Principles#a-board-runs-arbitrary-r-code-and-the-deployment-sandboxes-the-r-process)).
The board lock leaves whole blocks open rather than single args, which a later version can add, since only what a block's `locked` holds would change.

### Serving a JSON board locked

Where the load lock and the board lock are both on, R reads the blocks, links and their `locked` of a JSON board that `serve()` was given, to hold every block to it ([What R refuses](#what-r-refuses)), where it passes any other JSON board on unread.
R builds every block as the app starts and runs no migration, since migrations run in the client ([Serialization](Rewrite-1.1.4#migrations)).
So, with both locks on, R refuses a JSON board that it cannot read as today's packages write one: a board with a block whose class the app's block registry lacks, or with a block's state recorded at a version other than the one R gives.
Its error names each such block, and the deployer opens and saves the board once with today's packages, which migrate it in the client.
Locking only the blocks that R can read would leave the others open, against condition 1, or show readers a board without them.
R ignores the versions of plugin classes, since it reads no plugin's state ([Plugins](Rewrite-1.1.12#a-plugins-state)).

### The locks in the reply to `hello`

R sends the locks with its reply to `hello`, as `{ "board": true, "load": true }`, with `false` for a lock that the app does not set, so that the client knows whether the board lock and the load lock are on, while each block's `locked` says whether the board lock leaves the block open ([Block locks](#block-locks), [Wire protocol](Rewrite-1.1.9#handshake)).

### What a plugin keeps about a block

What a plugin keeps about a block lives in the plugin's state, keyed by the block's id, as the DAG keeps a block's position, so core adds nothing to blocks for it ([Plugins](Rewrite-1.1.12#a-plugins-state)).
The dock keeps in its state which sections of each card show, as `visible: { a: ["outputs"] }`.
The store checks that state against the plugin class's schema after every change, a JSON board saves it, undo takes it back, and the plugin's `update` drops a removed block's entry in the same step, while changing it bumps no revision, since it is not the block's state.
A block that a board action or a command copies gets what each plugin's `update` gives a new block, or what its batch adds itself, as the DAG's Paste adds the pasted blocks' positions in the same step ([Board updates](Rewrite-1.1.2#plugins)).

### Block properties in R

A block constructor takes `block_name` and `locked` besides its state args, and nothing else, as `new_head_block(n = 10L, locked = FALSE)`, so a misspelled state arg still fails there, and `locked` is `NA` unless a script gives it.
What a plugin keeps about a block, a script gives the plugin's constructor, keyed by the block's id, as `new_dock_plugin(visible = list(a = "outputs"))`, and R writes it by the schema of the plugin class's state, which the plugin's package ships beside the class's module ([Serialization](Rewrite-1.1.4#state-values-between-the-client-and-r)).

## Open questions

None.

<details><summary>Notes for implementers</summary>

The page was started from the session of [blockr.core#474](https://github.com/BristolMyersSquibb/blockr.core/pull/474), which removed `attrs`, core's `visible` and `blockr.core-set_block_attribute`, and left the lock's list of open blocks to this page.
R applies the schemas of plugin classes' states and board options' values to the board in `shape_json_board()`, in `R/utils-serdes.R` on `js-state`, before core's schema of a JSON board, and core's build writes the schemas of its board options next to its runtime with `runtimeSchemas()` in `srcts/build/build.ts`, which a package's build can follow for the state of its plugin classes.
Both yyjsonr and jsonlite write `NA` as `null` but read `null` in an object back as `NULL`, so R reads a block's `locked` by the schema of core's block, which turns `null` into `NA`.
R reads the opening board in `lock_board()`, in `R/evaluator-lock.R` on `js-state`.
A method of `serve()` calls it once as the app starts, in `serve_app()` in `R/utils-serve.R` on `js-state`, and hands what it returns to the evaluator of every session, which no longer calls it itself ([blockr.core#545](https://github.com/BristolMyersSquibb/blockr.core/pull/545)).
R compares a request's state with the state it holds by their JSON, in `same_json()`, so that a whole number matches whether R decodes it as an integer or a double.
An `identical()` shortcut comes first, which keeps the check to about 0.1 ms, where evaluating the cheapest block, a head block, takes about 3 ms.

</details>
