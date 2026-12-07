# Records, links and app scripts across the switch
Status: settled on 2026-12-01. Design for [Record storage as a plugin](Rewrite-1.6).

One of the design pages of blockr.storage ([Record storage as a plugin](Rewrite-1.6)): how what users made with today's blockr.session crosses the switch.
It covers the records that today's blockr.session saved, which open once `convert_file()` has converted them, today's drafts, the files of today's stack that a visitor uploads, the links made today, and the app scripts and deployments that call blockr.session's functions or set its blockr options, with its migration notes.
It builds on [The conversion and the migration notes](Rewrite-1.8.3), which settles the conversion as a whole, and shapes the issues of [Record storage as a plugin](Rewrite-1.6#work) that open the record that a URL names, [blockr.storage#11](https://github.com/BristolMyersSquibb/blockr.storage/issues/11), rebuild today's session management as Record storage, [blockr.storage#6](https://github.com/BristolMyersSquibb/blockr.storage/issues/6), add the dialog of records, whose Upload skips a file of today's stack, [blockr.storage#8](https://github.com/BristolMyersSquibb/blockr.storage/issues/8), and write the migration notes, [blockr.storage#14](https://github.com/BristolMyersSquibb/blockr.storage/issues/14).
The issues that serve the storage API from R on a pins folder and on Connect rely on it too: [blockr.storage#4](https://github.com/BristolMyersSquibb/blockr.storage/issues/4) and [blockr.storage#7](https://github.com/BristolMyersSquibb/blockr.storage/issues/7).

## What must hold

1. The plugin converts nothing that today's stack saved: it refuses a file of today's stack with core's error, and a pin that today's blockr.session saved is no record to it ([Record storage as a plugin](Rewrite-1.6#what-must-hold), condition 6).
   A record that blockr.session stored today opens once a deployment has converted it with blockr.convert's `convert_file()`, as the migration notes say.
2. A link made today opens the record that its `id` names, once that record has been converted ([Record storage as a plugin](Rewrite-1.6#what-must-hold), condition 3).
3. An app script that uses blockr.session today runs on the new stack once it makes the changes that the migration notes list.
4. The code of blockr.storage reads none of today's blockr options, and no parameter of today's URLs but `id`, `user` and `version`.
   What crosses the switch goes through blockr.convert and the migration notes ([State in JS](Rewrite-1#migration)).

## Today

Today's blockr.session exports the plugin `manage_project()` with its server and UI, the loader `rack_loader()`, the backend `user_pins_board()`, `avatar_navbar_item()`, and the rack layer's constructors, generics and entry points ([NAMESPACE](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/NAMESPACE)).
The blockr option `session_mgmt_backend` takes a backend, a pins board or an object of class `rack_backend`, or a function that returns one, `user_pins_board()` by default ([R/utils.R#L1-L25](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/utils.R#L1-L25)).
On Connect, that default exchanges the visitor's session token for a key on the visitor's own account.
Connect sends the token only where a Visitor API Key integration is associated with the app and the visitor is signed in.
Without a token, the default takes a board on the app's own key instead, under the publisher's account, which every such visitor shares ([R/backend.R#L1-L58](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/backend.R#L1-L58)).
The README sets the integration's maximum role to Viewer ([README.Rmd#L73-L79](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/README.Rmd#L73-L79)).

The URL names a record in `id`, or `board_name` where `id` is missing, `user` and `version` ([R/utils.R#L131-L139](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/utils.R#L131-L139)).
New puts `new` in the URL, and a draft's link puts `recover` there with the draft's key.
A bare `recover` opens the list of drafts ([R/draft.R#L242-L261](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/draft.R#L242-L261)).
As a record opens, the board takes the record's title as its name, and Save gives a new record its key as its title ([R/server.R#L68-L82](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/server.R#L68-L82), [#L199](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/server.R#L199)).

Today's drafts are records at keys that start with `blockr-draft-`, which `rack_records()` leaves out of the listing ([R/rack.R#L359-L366](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/rack.R#L359-L366)).
For a record that a user saves, `rack_create()` refuses such a key ([R/rack.R#L399-L415](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/rack.R#L399-L415)).
An upload stores a file only once `blockr_deser()` reads it, and skips any other file with a message that names it ([R/transfer.R#L33-L76](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/transfer.R#L33-L76)).

## Proposal

### Records and files saved today

- The plugin converts nothing that today's stack saved.
  A deployment converts on purpose, in R, only the records that it keeps, so that whoever converts them sees the warning that names what each conversion left out ([The conversion and the migration notes](Rewrite-1.8.3#what-a-session-cannot-rebuild)).
  So R converts nothing as a record opens.
- Every pin that today's blockr.session saved, a record or a draft, carries the pin tag `blockr-session`.
  The new stack writes and reads records under the pin tag `blockr-board` alone, on Connect and in a pins folder ([The Connect backend](Rewrite-1.6.2#records-as-pins), [The storage API](Rewrite-1.6.1#the-folder-backend)).
  So no pin that today's stack saved is a record to the plugin, and reading one answers `not_found`, as for any pin that holds no record.
- The folder backend leaves such pins out of its listing.
  Connect's listing, which reads no pin's metadata, still holds them, as it holds every pin that the visitor sees unless the Connect tag filters it ([The Connect backend](Rewrite-1.6.2#records-as-pins)).
  They stay there until a deployment converts them or deletes them.
  A deployment that wants a list without them sets `storage_tag` to a Connect tag that today's records lack, since the Connect backend applies it to each record as it creates one.
- An upload skips a file of today's stack, as it skips every file that `core.store.check()` refuses, and Open refuses one where the plugin has no backend ([The controls and dialogs](Rewrite-1.6.3#the-dialogs), [The controls and dialogs](Rewrite-1.6.3#without-a-backend)).
  So the plugin saves no board of today's stack to a backend.
- A deployment that keeps records saved today runs `convert_file()` over them in R, and the migration notes say how.
  It writes each JSON board back as a new version of its record, under the pin tag `blockr-board`, so that the record keeps its key and its title, and the links made today open it (Links made today).
  The versions that today's stack saved stay as they were, under today's tag, so reading one of them still answers `not_found`.
  Where the deployment sets `storage_tag`, the migration notes also have it apply that Connect tag to each record that it converts, which today's stack created without it.
  A deployment that saved its records today through a backend of its own may serve them through a service of its own, and converts those that it keeps in the same way.
- A converted record opens under the name that its board held when it was saved, since the conversion takes the board's name from today's `board_name` board option ([Defining a board in R](Rewrite-1.1.3#the-script)).
  Today's open names the board after the record's title instead, which Save sets to the record's key (Today).
  This follows from the plugin setting no board's name as a record opens ([The controls and dialogs](Rewrite-1.6.3#opening)).

### Today's drafts

- The new stack keeps its drafts in the browser ([Drafts in the browser](Rewrite-1.6.4)), so no record serves as a draft.
  The plugin hides no key from the listing, where today's `rack_records()` hides the drafts (Today), and the key chooser refuses no prefix ([The controls and dialogs](Rewrite-1.6.3#the-key)).
- Today's drafts are pins under today's tag, so they are no records to the plugin either (Records and files saved today), and are not offered again.
  Unsaved work that one holds is the user's to restore before the switch.
- A deployment may delete them with pins in R, as the migration notes say.

### Links made today

- A URL names a record in `id`, `user` and `version`, as today.
  So a link made today opens the record that its `id` names, once that record has been converted (Records and files saved today).
- A version names the same thing as today: a bundle's id on Connect, and a pin's version on a folder board.
  So a link made today that names a version names one that today's stack saved, since converting a record adds a version rather than changing one in place.
  Reading that version answers `not_found`.
- The plugin reads no other parameter of today's URLs (condition 4).
  It leaves each of them in the URL, as it keeps every parameter that it does not write ([The controls and dialogs](Rewrite-1.6.3#the-url)).
- Today's stack reads `board_name` where `id` is missing (Today).
  A link that names its record in `board_name` alone opens the board that R sent, as a URL that names no record does.
- A link with `new` or `recover` opens what it opens without them: the record that its `id` names, or else the board that R sent.
  A bare `recover` no longer opens the list of drafts.
  The plugin's drafts button shows whenever a draft waits instead ([The controls and dialogs](Rewrite-1.6.3#the-controls)).

### App scripts

A function or blockr option of today's that the new stack replaces goes, with no alias and no error of its own ([State in JS](Rewrite-1#migration)).
So a script that still sets one of today's blockr options runs as though it did not set it, and the migration notes name the option that takes its place.

What changes for an app script, each change argued on the page that it links:

- The package blockr.session becomes blockr.storage, since it stores boards rather than managing sessions ([Record storage as a plugin](Rewrite-1.6)).
  A script loads blockr.storage in its place and writes `blockr.storage::` where it wrote `blockr.session::`, and a package that imports blockr.session in its DESCRIPTION imports blockr.storage instead.
- Today's blockr.session gets no release of the new stack, since blockr.storage is a new package in a repo of its own ([blockr.storage#1](https://github.com/BristolMyersSquibb/blockr.storage/issues/1)).
  At the switch, the repo of blockr.session is archived with a pointer to blockr.storage, and the package on CRAN is either archived or given a last release that points to blockr.storage, a choice made at the switch.
- The `manage_project()` plugin goes, with `manage_project_server()` and `manage_project_ui()`, since blockr.storage's plugin runs by default wherever blockr.storage is installed ([Record storage as a plugin](Rewrite-1.6#proposal)).
  A script drops it from the plugins that it passes to `serve()` ([Plugins](Rewrite-1.1.12#boards-and-app-scripts-from-today)).
- The loader `rack_loader()` goes, since the plugin's `storage.load()` opens the record that a URL names ([The controls and dialogs](Rewrite-1.6.3#opening)).
  A script drops the `loader` that it passes to `serve()`, which takes none any more ([Defining a board in R](Rewrite-1.1.3#the-opening-board)).
  That holds as well for a loader of the script's own that wraps `rack_loader()`, such as one that keeps the script's board where the URL names no record, since that board is what such a URL opens now.
- The blockr option `session_mgmt_backend` becomes `storage_backend`, which takes `"pins"`, its default, or a service's URL, where today's holds a backend or a function that returns one ([The storage API](Rewrite-1.6.1#choosing-the-backend)).
  A script drops it where its value is `user_pins_board()`, `pins::board_local()`, or a function of the script's own that does what `user_pins_board()` does: a board on the visitor's key on Connect, and a local board elsewhere.
  On Connect, the script's deployment sets the blockr option `pins_backend` to `"connect"` instead, since R refuses to start there without it (Deployments, below).
  A script that sets it to `pins::board_folder()` sets the blockr option `pins_backend` to that board instead, which R then serves wherever it runs, Connect included ([The storage API](Rewrite-1.6.1#the-folder-backend)).
  A script may set it to a board on the app's own Connect key, such as `pins::board_connect`, which today's README gives for one store that every visitor shares.
  Such a script drops it, and its deployment changes as Deployments says (below).
  A script that sets it to a backend of its own, of class `rack_backend`, names in `storage_backend` a service that speaks the storage API instead ([The storage API](Rewrite-1.6.1#a-deployments-own-service)).
- The function `user_pins_board()` goes, since the blockr option `pins_backend` names the pins backend: Connect's pins on the visitor's key, or a pins folder board ([The storage API](Rewrite-1.6.1#choosing-the-backend)).
- The function `avatar_navbar_item()` goes, since the avatar is one of the plugin's storage controls, with the id `avatar` ([The controls and dialogs](Rewrite-1.6.3#the-avatar)).
  A dock app that appends it to its navbar appends blockr.dock's `navbar_storage("avatar")` instead, as in `c(default_navbar(), navbar_storage("avatar"))` ([The dock's navbar](Rewrite-1.2.5#app-scripts-from-today)).
- The rack layer's exports go, since the storage API takes their place ([The storage API](Rewrite-1.6.1#the-operations)): `as_rack_id()`, `new_rack_id()`, `new_rack_record()`, and every function whose name starts with `rack_` but `rack_loader()` (above).
  A backend of a deployment's own that fills the rack generics becomes a service that speaks the storage API.
- The blockr option `session_connect_tag` becomes `storage_tag`, which the Connect backend alone reads ([The Connect backend](Rewrite-1.6.2#records-as-pins)).
- The blockr options `session_autosave` and `session_draft_ttl` give way to `storage_drafts` and `storage_draft_ttl`, as the package's name moves from blockr.session to blockr.storage ([Drafts in the browser](Rewrite-1.6.4#writing-a-draft)).
  The plugin writes drafts in every app, 5 seconds after a change by default, where `session_autosave` left them off unless it gave an interval.
  So a script drops `session_autosave`, or sets `storage_drafts` to the seconds that it gave, and renames `session_draft_ttl` to `storage_draft_ttl`.

### Deployments

- On Connect, a deployment that saves for its visitors sets the blockr option `pins_backend` to `"connect"`, associates a Visitor API Key integration with the app, and sets the integration's maximum role to Publisher.
  It sets `pins_backend` in the app's settings, as the environment variable `BLOCKR_PINS_BACKEND`, or in the script.
  R refuses to start on Connect without it ([The storage API](Rewrite-1.6.1#choosing-the-backend)).
  Its visitors need the Publisher role too ([The Connect backend](Rewrite-1.6.2#what-a-visitors-role-allows)).
  On Connect's default roles, a key at the Viewer role creates no content ([Role permissions](https://docs.posit.co/connect/admin/user-management/role-permissions/)), so a visitor whose key is capped at Viewer saves downloads alone.
  A cap at Publisher gives the plugin all that it does, while a higher cap would put an administrator's rights in R's process, which holds the key ([The Connect backend](Rewrite-1.6.2#what-a-visitors-role-allows)).
  So the migration notes raise the maximum role that today's README sets to Viewer (Today), to Publisher and no higher.
- A deployment on Connect without that integration saves today under the publisher's account, through the app's own key (Today).
  After the switch, R fails the once-per-page request with a message that names the missing integration, and the deployment's visitors have no backend until the integration is associated ([The controls and dialogs](Rewrite-1.6.3#without-a-backend)).
  An app that is open to anyone without a login gets no visitor's key at all ([The Connect backend](Rewrite-1.6.2#the-visitors-key)), so its visitors save downloads alone, unless it sets `pins_backend` to a pins folder board or runs a service of its own.
  Its records stay under the publisher's account, for the deployment to sort out by hand.
  A deployment that needs one store that every visitor shares, as such an app's visitors share one today, sets `pins_backend` to a pins folder board whose folder lies on a disk that every R process of the app reaches, or runs a service of its own ([The storage API](Rewrite-1.6.1#the-folder-backend)).
- A deployment that keeps the records that its visitors saved today converts them with `convert_file()`, after which they open (Records and files saved today).

### The migration notes

- The migration notes of blockr.storage are a vignette that lists each change above that an app script or a deployment needs, written for an AI to apply ([The conversion and the migration notes](Rewrite-1.8.3#the-migration-notes)).
- They are checked as [The conversion and the migration notes](Rewrite-1.8.3#testing) checks every package's notes.
  Among the examples that an AI changes there, with nothing but the notes of the packages that a script calls, are those that pass `manage_project()`, such as blockr.dplyr's `duckdb-lazy` ([inst/examples/duckdb-lazy.R#L155](https://github.com/BristolMyersSquibb/blockr.dplyr/blob/58f232f5baebfab329e54255feca3ef9341d97e1/inst/examples/duckdb-lazy.R#L155)).
- The tests of blockr.convert convert a record that today's blockr.session saved in a pins folder, as the migration notes say, so that blockr.storage needs blockr.convert nowhere, its tests included ([The conversion and the migration notes](Rewrite-1.8.3#testing)).
  They check that the version that the conversion adds keeps the record's key and title, carries the pin tag `blockr-board`, and holds a board that opens.

## Open questions

None.

<details><summary>Notes for implementers</summary>

Today's content hash is `rlang::hash()` of the R list that a save writes ([R/rack.R#L478-L480](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/rack.R#L478-L480)), which the new stack neither reads nor writes, since the plugin tells a changed board itself.

Today's drafts take the key `blockr-draft-record-<hash>` for the draft of a record, and `blockr-draft-session-<epoch>-<hash>` for the draft of a board that no record holds, where the hash is the first eight characters of `rlang::hash()` of the record's key or of the session's own key ([R/rack.R#L393-L430](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/rack.R#L393-L430)).
So nothing but the prefix tells a draft from a record, and only R can tell which record a draft belongs to.

</details>
