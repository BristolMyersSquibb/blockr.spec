# The system prompt
Status: settled on 2026-11-14. Design for [Assistant as a plugin](Rewrite-1.4).

One of the design pages of the assistant ([Assistant as a plugin](Rewrite-1.4)): what the model is told before each call, the template and the rules after it, the sections that the plugin writes from the skills, the app's plugins and board options, the board and the focus, which of the board's blocks the Board section holds within its cap, the order in which a call sends them, the note of what others changed in the board, and where a package or a deployment adds instructions of its own, or a deployment replaces the template.
It shapes the requests in R that list the skills and read a deployment's template ([blockr.assistant#222](https://github.com/BristolMyersSquibb/blockr.assistant/issues/222)), what each call sends ([blockr.assistant#227](https://github.com/BristolMyersSquibb/blockr.assistant/issues/227)), the cache breakpoints on the calls to Anthropic's models through OpenRouter ([blockr.assistant#261](https://github.com/BristolMyersSquibb/blockr.assistant/issues/261)), the note of what others changed ([blockr.assistant#228](https://github.com/BristolMyersSquibb/blockr.assistant/issues/228)), the Board section within one cap and what moves to the system prompt ([blockr.assistant#285](https://github.com/BristolMyersSquibb/blockr.assistant/issues/285)), the rules, the preambles and the tools' descriptions for the new tools ([blockr.assistant#235](https://github.com/BristolMyersSquibb/blockr.assistant/issues/235)), the `layout` skill of blockr.dock ([blockr.dock#597](https://github.com/BristolMyersSquibb/blockr.dock/issues/597)), the migration notes ([blockr.assistant#240](https://github.com/BristolMyersSquibb/blockr.assistant/issues/240)) and the guide ([blockr.assistant#241](https://github.com/BristolMyersSquibb/blockr.assistant/issues/241)).
The tools that the prompt teaches are [The assistant's tools](Rewrite-1.4.2)'s, and how a change to the prompt is judged is [The assistant's benchmark](Rewrite-1.8.1)'s.

## What must hold

1. Every rule of today's template, and of the preambles of its sections, carries over, changes with what it describes, or goes with its reason (Today).
2. The prompt names only tools that the model has, statuses that the scheduler gives and commands that the command registry holds, and nothing of staging.
3. The model is told the focus, and as much of the board as one cap holds, as they are when each call goes out, with what the call most likely needs first: the blocks that failed or are invalid, the block that has focus, the blocks that changed since the conversation's previous call and those on screen, each with its status and the links into it, while counts and the tools that read the rest stand for what the cap leaves out.
4. Each section that the plugin writes is bounded, the Board section by one cap whatever the size of the board, so that what a call reads anew does not grow with the board: on the board of 100 blocks in the notes, the message of the app's holds at most 3,500 characters, where cutting each part of the Board section on its own, as today, gives 6,561 and leaves out every block that failed.
5. A deployment adds instructions of its own as skills, and may replace the template with one file of its own through the blockr option `assistant_template`, which keeps, rearranges or leaves out the template's sections by their ids and adds text of its own, while the rules, the sections that the plugin writes and the note of what changed reach the model whatever the file holds.
6. After `js-state` has merged into main, a change to the template, the rules, the preambles, the format of the plugin's sections or of the note of what changed, a tool's description or a skill that a package of the new stack gives, such as the dock's `layout`, merges only once [The assistant's benchmark](Rewrite-1.8.1#what-must-hold) has compared it with the version before it.
7. Before each call, the model learns what the user, another conversation or another plugin changed in the board's blocks, links and stacks since the conversation's previous call, while the board stayed open, and the conversation keeps what it learned.
8. A package gives the model guidance on its block classes and plugin classes as skills of its own, with no dependency on blockr.assistant, and the model sees them only in an app that offers those block classes or runs plugins of those classes.
9. What does not change while the board is open, the app's plugins and the board options that its packages define, reaches the model once, in the system prompt, rather than with every call, and so does the fixed text of the message of the app's, but for a sentence that says that the app writes it.

## Today

Today's prompt has three parts, which `default_system_prompt()` joins in R ([R/system-prompt.R#L57-L103](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/R/system-prompt.R#L57-L103)), and which the server builds again whenever the board or the focus changes ([R/ext-server.R#L805-L840](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/R/ext-server.R#L805-L840)):

- The template, 944 words in ten paragraphs, which 20 commits have shaped ([inst/prompts/system-prompt.md](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/inst/prompts/system-prompt.md)).
- Three sections that R puts at the template's end, where its last line reads `<<skills>><<board>><<focus>>`, which `glue::glue_data()` fills ([inst/prompts/system-prompt.md#L104](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/inst/prompts/system-prompt.md#L104), [R/system-prompt.R#L88-L102](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/R/system-prompt.R#L88-L102)): `## Skills`, the catalogue of the skills that the model may read and that no block class or extension scopes, under a preamble ([R/skills-render.R#L1-L70](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/R/skills-render.R#L1-L70)), `## Board`, the board with the dock's views ([R/describe-board.R](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/R/describe-board.R)), and `## Focus`, the blocks that the user last clicked or has in view and those that the user added with @, each kind under a preamble of its own ([R/system-prompt.R#L105-L190](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/R/system-prompt.R#L105-L190)).
- The `system_prompt` of `new_assistant_extension()`, which replaces the template, and which no app in the workspace passes ([Assistant as a plugin](Rewrite-1.4#today)).

Each paragraph of the template, and each preamble, goes as follows:

| Today, at `fcbdb27` | Where it goes |
|---|---|
| The role, "an assistant embedded next to a blockr data analysis board", and that "The Board section below is the current shape of the board" ([#L1-L3](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/inst/prompts/system-prompt.md#L1-L3)) | Carried over, with the Board section in a message of the app's after the conversation's last message, rather than below the template (What a call sends) |
| A result's summary is "a bounded overview, never the object itself", so the model never guesses at a result and reads it with `inspect_results`, "read-only R over any block's result" ([#L5-L12](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/inst/prompts/system-prompt.md#L5-L12)) | Carried over, as a rule that names no tool (The rules), since both tools stay and their descriptions say what each reads ([The assistant's tools](Rewrite-1.4.2#the-tools)), with `inspect_results` reading the results of the blocks that the model names ([The assistant's tools](Rewrite-1.4.2#the-requests-in-r)) |
| The state that `describe_block` reports is bounded too, with an arg "too long to show" left out and marked, so the model reads it with `get_block_state` before rewriting it, since `modify_block` "replaces the whole value" ([#L14-L19](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/inst/prompts/system-prompt.md#L14-L19)) | Changed, since a delta sets any of a block's state args and leaves the others ([Board updates](Rewrite-1.1.2#deltas)): the model reads an arg that `describe_block` leaves out before it sets that arg anew |
| The statuses that mark a block, `waiting`, `unset`, `failed`, `unevaluated` and `stale`, what each says, that an `unevaluated` or `stale` block is off screen and has no result to read, and that a commit evaluates the blocks it changed and those linked to them, "and nothing further downstream" ([#L21-L42](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/inst/prompts/system-prompt.md#L21-L42)) | Changed: `invalid` takes the place of `unset`, and `unevaluated` and `stale` hold on screen as off it, as the scheduler gives them ([Evaluation in the client](Rewrite-1.1.10#statuses)). A request evaluates the blocks that it reads first, so `get_block_result` and `inspect_results` read the result of an `unevaluated` or `stale` block rather than finding none ([The assistant's tools](Rewrite-1.4.2#the-requests-in-r)). The edit tool returns once every block downstream of an edit is current ([The assistant's tools](Rewrite-1.4.2#the-edit-tool)), so the warning about stale blocks further downstream goes, and where an edit leaves out the statuses of the blocks past `assistant_review_max_blocks`, the model says that it has not checked them (The rules) |
| Staging: the mutation tools stage, `commit` applies and reads back, `discard` drops, and a turn never ends with changes staged ([#L44-L61](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/inst/prompts/system-prompt.md#L44-L61)) | Replaced by what the edit tool's description says of an edit (The rules) |
| Ids never change, so renaming one is a removal and an addition, which "tears down the block server", after asking ([#L63-L67](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/inst/prompts/system-prompt.md#L63-L67)) | Changed: `blockr.core-rename_block` changes a block's name and never its id ([Board updates](Rewrite-1.1.2#commands)), so changing an id stays a removal and an addition, after asking, which evaluates again what is downstream, while the block's server goes with Shiny |
| The tool `modify_block` changes only the args that the Board section marks with `*`, and the block's name ([#L69-L72](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/inst/prompts/system-prompt.md#L69-L72)) | Dropped, since every block's state is open to external control on a board that is not locked ([Board updates](Rewrite-1.1.2#commands)), and the Board section marks no arg |
| The typed tools `add_<type>` and `modify_<type>`, and when to prefer them ([#L74-L83](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/inst/prompts/system-prompt.md#L74-L83)) | Dropped with the typed tools ([The assistant's tools](Rewrite-1.4.2#today)) |
| "Build, don't ask": what the user wants analysed is built rather than described, a choice left open takes the default that the data suggests, which the reply names, and only a real ambiguity is asked about ([#L85-L102](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/inst/prompts/system-prompt.md#L85-L102)) | Carried over, with an edit in place of staging and committing |
| "Answer concisely." ([#L104](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/inst/prompts/system-prompt.md#L104)) | Carried over |
| The preamble of the skills' catalogue: the skills are "Guidance authored for this deployment", the model reads one with `read_skill` and follows it before acting where the skill bears on what the model is about to do, a skill is "instruction text, not extra capability", and where a skill and the prompt disagree, "this prompt wins" ([R/skills-render.R#L54-L66](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/R/skills-render.R#L54-L66)) | Changed: the guidance comes from the app's packages as well as from the deployment (What a package adds). The rest carries over, since `read_skill` stays ([The assistant's tools](Rewrite-1.4.2#the-tools)) |
| The preamble on the blocks last clicked or in view: what the user writes without naming a block is "most likely about the block they last clicked", though a click can be old ([R/system-prompt.R#L160-L172](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/R/system-prompt.R#L160-L172)) | Carried over as a rule (The rules), with the block that has focus in `CoreApi.focus` ([Plugins](Rewrite-1.1.12#what-a-frontend-offers-other-plugins)), and with the blocks and plugins on screen in `CoreApi.onScreen` in place of the blocks in view (The sections) |
| The preamble on the blocks added with @: they say "where the user's attention is", narrow nothing, and ask for no `focus_panel` ([#L174-L190](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/R/system-prompt.R#L174-L190)) | Dropped with the @ button, since the user no longer picks blocks ([The assistant's chat](Rewrite-1.4.4#today)) |

## Proposal

### What a call sends, and in which order

Each call to the model sends, in this order:

1. The tools' definitions, which change only with a release of blockr.assistant, since the edit tool takes any command by its id ([The assistant's tools](Rewrite-1.4.2#the-tools)).
   That holds for the edit tool, the first version.
   The two versions that the benchmark compares with it put the schemas of the app's commands or block classes into the definitions, so that theirs change with the app's packages, and within a conversation where the tools for block classes come a few at a time ([The assistant's tools](Rewrite-1.4.2#the-edit-tool)).
   The benchmark reports, for each version, how many of its input tokens the cache served ([The assistant's benchmark](Rewrite-1.8.1#what-a-comparison-reports)).
2. The system prompt, which changes only with the app's skills and its template: the template, then the rules (The rules), then the app's plugins and the board options that its packages define, which do not change while the board is open (The sections), then the catalogue of the skills that no block class or plugin scopes (What a deployment adds).
3. The conversation's messages, those that the plugin keeps in its memory included ([The assistant's state](Rewrite-1.4.3#how-much-of-a-conversation-the-state-keeps)).
4. The board, as much of it as the Board section's cap holds, and the focus, as they are when the call goes out, which the plugin adds after the last message, and which the conversation never keeps (The sections).

The plugin adds the board and the focus through pi's `transformContext`, which runs before each call, so that no call goes out for them alone.
At a turn's first call, they show the board that the user's new message is about.
At each later call of the turn, they come after the results of the tools that the call before it ran, so that the model sees what its own edits did, and what the user changed meanwhile, before it says that it is done.
They go in a user message that the plugin marks as the app's, and whose preamble says that the app writes it, so that the model does not take the board for the user's words, whichever template the call sends (What a deployment adds).
A system message would speak for the app, but pi sends one after the first only to the models that its catalogue lists as accepting one, such as Claude Opus 5.5, and folds it into the system prompt at the start for every other model, which breaks the cache as today's prompt does (notes).
The checks of pi in the notes of [Assistant as a plugin](Rewrite-1.4) added the board after the last message on Anthropic's Messages API and on OpenAI's Responses API, and those of [blockr.assistant#227](https://github.com/BristolMyersSquibb/blockr.assistant/issues/227) on OpenAI's Chat Completions API too, where the board followed a tool's result (notes).

The call that writes a summary for compaction sends only the older messages, under a prompt of its own and with no tools, as today's does ([The assistant's state](Rewrite-1.4.3#compaction)), so neither the template nor a deployment's template reaches it.

A provider's prompt cache serves the start of a call that matches an earlier one, and charges a fraction of the price of new input for it (notes).
Today's board section sits at the end of the system prompt, so each change to the board or the focus changes the system prompt, and the cache serves none of the conversation after it, which is read again in full at the price of new input.
Today's assistant cannot send the board in a message instead, since shinychat's `chat_server()` sends what the user typed alone, and gives an app no way to add context to it ([shinychat#375](https://github.com/posit-dev/shinychat/issues/375)).
In this order, the cache serves the tools, the system prompt and the conversation so far, and only the board, the focus and the newest messages are read anew.
Anthropic's cache keeps the start of a call only up to a cache breakpoint, a block of the call that carries `cache_control`.
So each call puts a cache breakpoint at the end of the conversation, before the board, since a cache breakpoint on the board would keep a start that no later call repeats (notes).
Through OpenRouter, Anthropic's models cache only up to a cache breakpoint too, which pi puts on a call only where the provider is named `openrouter`, so the plugin has pi put cache breakpoints on those calls as well, and moves the last one in the same way ([blockr.assistant#261](https://github.com/BristolMyersSquibb/blockr.assistant/issues/261)).
[The assistant's benchmark](Rewrite-1.8.1) compares this order with today's, by the questions that pass and by cost.

### What changed under the model

The board stays open to the user while a turn runs, and between turns, so it can change under the model ([The assistant's chat](Rewrite-1.4.4#while-a-turn-runs)).
The board after the last message shows the board as it is, but neither what changed nor who changed it.
So a model that said it added a block `adults` would later read a board without `adults`, and nothing to tell it why, which is what shinychat#375 describes for a context that a message does not keep.

To tell the model, the plugin follows the store, and records each change to the board's blocks, links and stacks that the conversation's own edits did not make, with who made it, by the origin that the store gives the change: the user, whose Undo and Redo count as theirs, in the frontend or through `/undo` and `/redo` ([Board updates](Rewrite-1.1.2#undo)), the assistant in another conversation, or another plugin, by its name ([Board updates](Rewrite-1.1.2#the-store)).
Before each call, the plugin adds a note of the changes since the conversation's previous call to the conversation, as a message of its own, which it marks as the app's rather than the user's, as it marks the board, and whose preamble says that the app writes it ([The assistant's state](Rewrite-1.4.3#the-state)).
So the conversation keeps the note, as shinychat#375 asks of a message's context, and a call with no such changes carries none.

The plugin builds the note from what the store gives, with no text diff, since the store announces each change as a delta keyed by the ids of the blocks, links and stacks that it touches, with its origin ([Board updates](Rewrite-1.1.2#deltas)).
For each conversation, it keeps a copy of the board's blocks, links and stacks as the conversation's previous call saw them, and the ids that each change since then touched, with the change's origin and, for a block, the args that the change set or unset.
Before the conversation's next call, it compares the entry in the copy of each id that another origin touched with the board's.
The note says who changed each that differs.
The blocks that one origin added share a line, as do those that it removed, with the links that came or went with them, as in `- Blocks d and e, with their links ad, de and be: removed by the user.`, and so do its other links and its stacks.
Removing ten blocks with their links then takes one line rather than one for each block and each link, and the model reads those links as gone with their blocks rather than as a change of their own.
Each entry that another origin changed has a line of its own, with what another origin changed of it, such as a block's name or the names of its args rather than their values, which `get_block_state` reads.
So an arg set and set back leaves no line, and the note grows with what changed rather than with the board.
A conversation's first call carries no note, since the conversation has no copy to compare with yet.
Every conversation edits as the origin `assistant`, so the plugin tells the conversation's own edits from another conversation's by the turn that ran them, since one turn runs at a time ([The assistant's chat](Rewrite-1.4.4#while-a-turn-runs)).
The store gives the undo that `/undo` asks for the origin `assistant` too, since it takes back the assistant's step, so the plugin counts that undo as the user's ([The assistant's chat](Rewrite-1.4.4#slash-commands)).
The note comes before the board, which the call adds after the conversation's last message, so that the cache serves the conversation up to the note on the calls after.
The board itself stays out of the conversation, since a board for every call would fill the model's context window.
The note stays within `assistant_board_section_max_chars`, as the Board section does.
The plugin records the changes while the board stays open, so the first call after the board opens again, as after a reload, carries no note of what changed before it.

What the note holds and how much, so that the model stays in step without reading updates that it does not need, is a decision that [The assistant's benchmark](Rewrite-1.8.1#the-decisions-it-compares) compares, version against version, such as this note against a summary of the board after others changed it.

### The rules

The rules follow the template in the system prompt, whatever the template holds, since they describe what is the same in every deployment (What a deployment adds).
A template that left them out would leave the model wrong about the board, as about a `stale` block that it might then set out to repair.
They name no tool, since each tool's definition gives the tool's description with every call, and a second copy in the rules would drift from it.
They say:

- That a message of the app's follows the conversation's last message before each call, with the board and what the user has on screen (What a call sends), and that its Board section holds the whole board only where the board fits the section's cap, and otherwise what the call most likely needs first, with what it leaves out, so that the model reads a block that the section leaves out rather than taking it for absent (The sections).
- That a request that names no block is most likely about the block that has focus, and otherwise about a block on screen, though a click can be old, so that a request that fits that block poorly, or names another, goes by the request, as the preamble of today's Focus section says (Today).
- What each status of the Board section means, as the scheduler gives it, and that an `unevaluated` or `stale` block is work that the board defers, no fault and no reason to change the block, though no sign of health either, since it has raised nothing yet or its conditions come from its last evaluation (Today).
- That what the model sees of the board is bounded, since a result's summary, the state that `describe_block` reports and a class's description are bounded, and the Board section shows no plugin's state in full, so the model reads what an edit relies on rather than guessing at it, or inventing a column or a value to fit a request.
- That ids never change, so changing the id of a block, a link or a stack is a removal and an addition, which for a block evaluates again what is downstream, after asking the user (Today).
- That a note of what the user changed says what the user wants, so the model builds on it, rather than putting back what the user removed or took back, unless the user asks for that (What changed under the model).

What the model needs to know of a tool goes in the tool's description instead ([The assistant's tools](Rewrite-1.4.2#the-tools)):

- One edit is one batch, which applies all or none, in the order given: a block before its links, with an id that the model gives it, so that later commands of the batch name it ([The assistant's tools](Rewrite-1.4.2#the-edit-tool)).
  An edit is one undo step, unless every command of it has `undo: false`, as the dock's command that switches views has, or it sets only board options ([Board updates](Rewrite-1.1.2#undo)).
  An edit holds one change that the user would take back as one, so that the frontend's Undo and `/undo` take back what the user expects ([The assistant's chat](Rewrite-1.4.4#undoing-the-assistants-edits)).
- An edit returns a review of the blocks that it changed, of the blocks that feed them directly and of every block downstream: each block's status, the conditions that appeared since the edit began, what `describe_result()` writes about its result, and the state of each block that it added ([The assistant's tools](Rewrite-1.4.2#the-edit-tool)).
  The model checks the review against what the user asked, and corrects with another edit, rather than reporting as done a change that left a block `failed`, `invalid` or `waiting`.
  Where the review leaves out the blocks past `assistant_review_max_blocks`, the model says that it has not checked them, rather than reporting the change as verified.
- A refused edit names the command and why, so the model changes the args or the commands rather than sending the same list again.
- The commands come from `list_commands`, so the model looks up the frontend's own for views and panels, as the dock's are, and a plugin's own or `blockr.core-set_plugin_state` for that plugin's state, rather than assuming any.
- The tool `undo_edit` takes back the assistant's last undo step, for when the user asks for that in words, while `/undo` does it without the model ([The assistant's tools](Rewrite-1.4.2#the-edit-tool), [The assistant's chat](Rewrite-1.4.4#slash-commands)).
  That step may be an edit of another conversation, and `undo_edit` passes over an edit that took no undo step, such as one that only switched views.
  So the model tells the user what `undo_edit` took back, as its result says, rather than taking for granted that it was the model's own last edit.
- On a locked board, the model tells the user what the lock refuses, as the edit tool, `undo_edit` and `inspect_results` return it, rather than trying another way ([The assistant's tools](Rewrite-1.4.2#on-a-locked-board)).

How to arrange the dock's views stays out of the template and the rules, which the calls under every frontend send, and comes from the dock's `layout` skill (What a package adds).

### The sections

The plugin writes four sections from what `CoreApi` gives, in place of the generics `describe_board()` and `describe_block()` in R ([Assistant as a plugin](Rewrite-1.4#today)):

| Section | What it holds | Where it goes, within which cap |
|---|---|---|
| Skills | The name and description of each skill that the model may read and that no block class or plugin scopes, from the reply to `list_skills`, under today's preamble, changed as Today has it | The system prompt, after the template, each description cut at `assistant_skill_description_max_chars`, 1024, while the catalogue is not cut, and R logs a warning where it passes `assistant_skill_catalogue_max_chars`, 4000, as today |
| Plugins and board options | The app's plugins but for the assistant's own, which `list_plugins` leaves out too, each by its class's id and name, with the description that the schema of its state gives, from `plugins.appPlugins()`, and the board options that the app's packages define, each by its id and category, from `options.registered()` | The system prompt, after the rules, since neither changes while the board is open, each part within `assistant_board_section_max_chars` |
| Board | A line of counts of the blocks, the links and the stacks, and of the blocks by each status that marks one, then the blocks, each with its id, its class, the names of its state args, its status and the counts of its conditions, the links into each block listed, the stacks that hold a block listed, each with the blocks listed and a count of its others, and, where the dock is the frontend and has more than one view, its views with the panels of each, the active one first, from `store.board()` and `scheduler.status()` | After the last message, within `assistant_board_section_max_chars`, 3000, for the whole section rather than for each part |
| Focus | The block that has focus in `CoreApi.focus`, the blocks and plugins on screen in `CoreApi.onScreen`, where the frontend sets it ([Plugins](Rewrite-1.1.12#what-a-frontend-offers-other-plugins)), but for the assistant's own plugin, as the Board section leaves it out, and, where the dock is the frontend, the active view ([The dock's state](Rewrite-1.2.1#grids)), while its preamble is a rule (The rules) | After the last message, after the board |

The Board section takes the blocks in this order, each with the links into it, until its cap runs out:

1. The blocks that failed or are invalid, since a request about what went wrong needs them.
2. The block that has focus.
3. The blocks that the store's deltas touched since the conversation's previous call, those of the note of what others changed and those of the conversation's own edits (What changed under the model).
4. The blocks on screen.
5. The rest, in the board's order.

The stacks of the blocks listed come next, and then the views.
Each part that the cap cuts ends with a line that counts what it leaves out and names the tool that gives it, such as `… and 88 more blocks: list_blocks gives every block`, so that the model reads a block that the section leaves out rather than taking it for absent (The rules).
A board of some 20 blocks fits the cap whole, in that order, while on a board of 100 the cap holds every block that failed or is invalid, the focus, the blocks that changed and those on screen, where cutting each part on its own held the first 23 blocks in the board's order and none that failed (notes).
So what a call reads anew stops growing with the board, and what the cap leaves out is what a call is least likely to need (conditions 3 and 4).

Each section keeps today's headings, lines and markers, with the client's names in place of R's, such as a class's registry id in place of its S3 class, and with these changes:

- The status `invalid` in place of `unset` ([Evaluation in the client](Rewrite-1.1.10#statuses)).
- No `*` on args, and no list of what an extension lets others control, since every block's state and every plugin's state is open to external control on a board that is not locked ([Board updates](Rewrite-1.1.2#commands)).
- The app's plugins in place of the extensions, each by its class's id and name, with the description that the schema of its state gives ([Plugins](Rewrite-1.1.12#which-plugins-a-board-has)).
- The new tools and commands in place of those that today's lines name, such as `get_plugin_state` in place of `list_views`, and core's command `blockr.core-set_option` in place of the tool `set_board_option` ([The assistant's tools](Rewrite-1.4.2#today)).
- One cap for the whole Board section, filled in the order above, in place of a cap for each part, with the links into the blocks listed and the stacks naming only those blocks.
- The app's plugins and the board options in the system prompt rather than the Board section, the board options as those that the app's packages define rather than those that the board holds, since neither changes while the board is open (condition 9).
- The preamble of the Focus section as a rule (The rules), and the preamble of the message of the app's as one sentence that says that the app writes it (condition 9).

So the first comparison with today's baseline turns on the tools, the rules, the order, the note of what changed and which blocks the Board section holds, which on a board that fits its cap are all of them ([The assistant's benchmark](Rewrite-1.8.1#todays-assistant-as-the-baseline)).

### What a package adds

A package that registers block classes or plugin classes may give the model guidance on them, as skills of its own.
Each skill is a directory under `inst/skills` in the package's source, with a `SKILL.md` that has YAML frontmatter, in the form that a deployment's skills and blockr.assistant's own take today.
So a package gives its skills as files, with no code of the assistant's and no dependency on blockr.assistant (condition 8).

R lists the skills in its reply to the request `list_skills` ([The assistant's tools](Rewrite-1.4.2#the-requests-in-r)), in this order:

1. The skills of each package whose block classes the app offers or whose plugin classes it runs, in the order of the packages' names.
2. The skills of the directory that the blockr option `assistant_skills` names.

A skill shadows one of the same name that R listed before it, as today, so a deployment's skill takes the place of a package's (notes).
A skill that names no class in `blocks:` or `plugins:` goes into the catalogue of the system prompt.
A skill that names classes is listed where the model reads those classes ([The assistant's tools](Rewrite-1.4.2#the-tools)).
Either way, the model sees a package's skills only in an app that offers the package's block classes or runs its plugin classes.

A package teaches the model in other ways too, which [The assistant's tools](Rewrite-1.4.2) gives:

- The description and guidance that each of its block classes registers, the class's arg specs and the JSON Schema of its state, which `describe_block_type` gives ([The tools](Rewrite-1.4.2#the-tools)).
- The JSON Schema of each of its plugin classes' state, whose `description` keywords say what the state holds, which `get_plugin_state` gives with a plugin's state, so that the model sets that state as the schema has it ([The tools](Rewrite-1.4.2#the-tools)).
- The description and args of each command that the package registers ([The edit tool](Rewrite-1.4.2#the-edit-tool)).
- A method of `describe_result()` for a class of results ([The requests in R](Rewrite-1.4.2#the-requests-in-r)).

The dock gives its guidance on arranging views as the skill `layout` of blockr.dock, in place of blockr.assistant's skill of that name.
The dock knows its views and grids best, and today's skill teaches the view tools, which the dock's commands replace ([Assistant as a plugin](Rewrite-1.4#today)).
What the skill says of the dock's commands and grids ([The dock's state](Rewrite-1.2.1#grids)) is blockr.dock's to write, from an issue there ([blockr.dock#597](https://github.com/BristolMyersSquibb/blockr.dock/issues/597)), as any package writes its own.
The assistant asks only that it names no class in `blocks:` or `plugins:`, so that the catalogue lists it in every app that runs the dock.
The model then learns of it before it arranges a view, as it learns of today's `layout`.
The skill is the first form to try.
Whether the model does better with it, or with the same guidance in the descriptions of the dock's commands, is for the benchmark to show.
The benchmark compares the two as versions of blockr.dock ([The assistant's benchmark](Rewrite-1.8.1#the-decisions-it-compares)).

### What a deployment adds

A deployment adds instructions of its own as skills, through the blockr option `assistant_skills`, as the script of the clinical data explorer adds eight, two of them scoped to block classes.
A skill's description in the catalogue tells the model when to read it, as the explorer's test questions expect the first call to read its skill on working with an existing study board ([The assistant's benchmark](Rewrite-1.8.1#today)).
A deployment's skill takes the place of a package's skill of the same name (What a package adds).
Where a skill would contradict the template, a deployment replaces the template instead, since a skill that contradicts it leaves the model two instructions to choose between, and the catalogue's preamble tells the model that the prompt wins (Today).
The template holds what is a matter of taste, which a deployment may want otherwise, in three sections, each with an id: `role`, who the assistant is, `build`, whether it builds what the user asks for or asks first, and `style`, how it answers.
The template that blockr.assistant ships sets them out, each as `<<id>>` on a line of its own, in the order in which the model reads them, as today's template marks where R puts its sections (Today), and the text of each section lives beside the template (How the template changes).
A deployment's template is one Markdown file, which the blockr option `assistant_template` names, and which takes the place of blockr.assistant's.
In it, `<<id>>` puts in blockr.assistant's section of that id, so the file keeps a section by naming it, rearranges the sections by the order in which it names them, leaves one out by not naming it, and adds text of its own around them.
Neither the rules nor the sections that the plugin writes are among the template's, so that no file can leave them out or move them: the plugin puts the rules and then the catalogue of skills after the template, whichever template it is, as the tools come before it and the board and the focus after the last message (What a call sends, The rules).
So a package's skills, such as the dock's `layout`, reach the model whatever a deployment's template holds (What a package adds).
R reads the file in its reply to the request `read_template`, which the plugin sends once a board opens, as it sends `list_skills` ([The assistant's tools](Rewrite-1.4.2#the-requests-in-r)), and the plugin puts in the sections that the file names.
A file that R cannot read, or an `<<id>>` that names no section of blockr.assistant's template, is an error that the chat shows, as it shows a directory of skills that R cannot list ([The assistant's chat](Rewrite-1.4.4#what-fails)).
So a release that renames a section fails where the deployment sees it rather than dropping the section, while the calls go on with blockr.assistant's template until the next board opens.
A section that a release adds reaches the model under a deployment's template once the file names it.
The `system_prompt` argument goes all the same, since a function in R cannot shape a prompt built in the browser ([Assistant as a plugin](Rewrite-1.4#today)).

### One template for every model

The template is the same for every provider and model that [Model access](Rewrite-1.4.1) reaches.
Whether a model does better with words of its own is for the benchmark to show, and a template chosen by the model's id stays possible, which nothing here rules out.

### How the template changes

The template, its sections, the rules, the preambles and the code that writes the plugin's sections live in blockr.assistant, in the plugin's bundle, and change with its releases.
After `js-state` has merged into main, a pull request that changes any of them, or a tool's description, shows the benchmark's comparison of the change with the version before it (condition 6), while a deployment's template is the deployment's to judge.
So does a pull request of another package that changes what the model reads, such as one of core that changes a command's description, or one of blockr.dock that changes its `layout` skill, since the model reads those as it reads the template ([The assistant's benchmark](Rewrite-1.8.1#where-it-lives)).
A Vitest snapshot of the prompt takes the place of today's golden copy ([tests/testthat/_snaps/system-prompt.md](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/tests/testthat/_snaps/system-prompt.md)), since it catches a change that nobody meant, while only the benchmark says whether a change that someone meant helps.
The ids of the template's sections are part of blockr.assistant's interface, which the help page of `new_assistant_plugin()` and the guide list, since a deployment's template names them (What a deployment adds).

## Open questions

None.

<details><summary>Notes for implementers</summary>

Read on 2026-11-13:

- Anthropic: "Prompt caching covers the full prefix: `tools`, `system`, and `messages` (in that order)", and "Changes at each level invalidate that level and all subsequent levels", while a cache lives five minutes by default and a read costs 0.1 times the price of new input, 0.05 times on Claude Opus 5.5 and Claude Sonnet 5.5 ([Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)).
  "Cache writes occur only at your breakpoint", and a read walks back from a breakpoint over at most 20 positions, "looking for prior writes, not for stable content", where a run of `tool_result` blocks counts as one position (same page).
- OpenAI: "Prompt caching is enabled by default for supported OpenAI models", "Cache reuse requires the entire rendered prefix to match", and the guide advises "Put stable developer instructions and shared reference material first", with what changes "at the end rather than the beginning" ([Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)).

Read on 2026-11-13 in pi at [`e3da248`](https://github.com/earendil-works/pi/tree/e3da248ea9100a3b5d53f9c701b6a47ef7f58d6e): on Anthropic's Messages API, pi puts a cache breakpoint on the system prompt, the last tool and the last block of the last message ([anthropic-messages.ts#L1236-L1243](https://github.com/earendil-works/pi/blob/e3da248ea9100a3b5d53f9c701b6a47ef7f58d6e/packages/ai/src/api/anthropic-messages.ts#L1236-L1243), [#L1526-L1552](https://github.com/earendil-works/pi/blob/e3da248ea9100a3b5d53f9c701b6a47ef7f58d6e/packages/ai/src/api/anthropic-messages.ts#L1526-L1552), [#L1655](https://github.com/earendil-works/pi/blob/e3da248ea9100a3b5d53f9c701b6a47ef7f58d6e/packages/ai/src/api/anthropic-messages.ts#L1655)).
With the board after the last message, that last cache breakpoint falls on the board.
The plugin moves it to the block before the board through pi's `onPayload`, whose return replaces the request's params ([#L656-L659](https://github.com/earendil-works/pi/blob/e3da248ea9100a3b5d53f9c701b6a47ef7f58d6e/packages/ai/src/api/anthropic-messages.ts#L656-L659)).
A system message after the first goes in place only to the models whose `supportsMidConvoSystemMessages` pi's catalogue sets, such as Claude Opus 5.5, Sonnet 5.5 and Haiku 5.5 ([families/anthropic.ts#L28-L34](https://github.com/earendil-works/pi/blob/e3da248ea9100a3b5d53f9c701b6a47ef7f58d6e/packages/ai/catalog/families/anthropic.ts#L28-L34)), while "Every other model receives `collapseSystemMessages(transcript)`: the replayed prompt and current tools as the leading system message, with later system messages dropped" ([README](https://github.com/earendil-works/pi/blob/e3da248ea9100a3b5d53f9c701b6a47ef7f58d6e/packages/ai/README.md?plain=1#L1651)).

Measured on 2026-11-17 through the loop of [blockr.assistant#259](https://github.com/BristolMyersSquibb/blockr.assistant/pull/259): on OpenAI's Chat Completions API, a turn on gpt-4o-mini called `list_blocks` and then answered from the board at its second call, where the message of the app's followed the tool's result, and the cache served 2,816 tokens of that call.
The loop adds the message of the app's as a message of a role of its own among the messages of pi's agent, `app`, which the loop's `convertToLlm` turns into a message of the role user for the call, and on Anthropic's Messages API it moves pi's last cache breakpoint to the last block of the message before it, through `onPayload`.

Measured on 2026-11-18 on a stand-in for `CoreApi` in blockr.assistant's tests, holding a board of 100 blocks in ten stacks of ten, with 108 links, six board options, five plugins besides the assistant's, six views of the dock, three blocks that failed and two that are invalid, and the focus and the four blocks on screen in the first stack:

- With each part of the Board section cut at 1500 characters, as [blockr.assistant#227](https://github.com/BristolMyersSquibb/blockr.assistant/issues/227) built it, the message of the app's held 6,561 characters, about 1,640 tokens at four characters a token.
  Its Blocks held the first 23 blocks in the board's order and none of the five that failed or are invalid, its Links 33 of the 108, its Stacks every block's id again in 1,466 characters, and its Options and Plugins 935 characters that do not change while the board is open.
- Uncut, the Board section held 13,912 characters, about 3,500 tokens.
- A prototype that listed the blocks in the order of The sections within 2,000 characters, with the links into each on its line, the stacks and the views by name and count, and neither the plugins, the board options nor the preambles, held 2,559 characters, about 640 tokens, with the five blocks that failed or are invalid, the focus, three blocks that changed and the blocks on screen.

The commits that shaped today's template hold the lessons behind its rules, such as "Warn that an off-screen block's conditions are a snapshot" ([16a97d3](https://github.com/BristolMyersSquibb/blockr.assistant/commit/16a97d3)), which carries over with the statuses, and "State commit/discard as a hard end-of-turn rule to the model" ([669444b](https://github.com/BristolMyersSquibb/blockr.assistant/commit/669444b)), which goes with staging, so the issue that writes the rules and the preambles reads each with `git log -p -- inst/prompts/system-prompt.md`.

The preambles of the skills' catalogue and of the focus section are R code today, `skill_catalogue_preamble()` and `screen_preamble()`, and become text in the plugin's bundle beside the template, while `focus_preamble()`, on the blocks added with @, goes.

Today, `skill_sources()` lists the directory `skills` that blockr.assistant installs, then the directory that `assistant_skills` names ([R/skills-scan.R#L21-L45](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/R/skills-scan.R#L21-L45)).
Then `scan_skills()` lets a skill shadow one of the same name listed before it, and logs that it does ([#L54-L68](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/R/skills-scan.R#L54-L68)).
R finds a package's directory with `system.file("skills", package = pkg)`, as it finds blockr.assistant's own.

Today's tests read what R logs about the skills through `capture_logs()`, which sets a function as the blockr option `logger` ([tests/testthat/helper-skills.R#L14-L36](https://github.com/BristolMyersSquibb/blockr.assistant/blob/fcbdb2756a8965915159b7b5ec51197ae458c2c8/tests/testthat/helper-skills.R#L14-L36)).
On the new stack, that option takes only `"console"`, `"otel"` or `"condition"` ([blockr.core#551](https://github.com/BristolMyersSquibb/blockr.core/issues/551)), so the helper sets `"condition"` and catches the messages and the warnings.

</details>
