# The storage API: operations, the client and the folder backend
Status: settled on 2026-12-01. Design for [Record storage as a plugin](Rewrite-1.6).

One of the design pages of blockr.storage ([Record storage as a plugin](Rewrite-1.6)): the operations through which the plugin reaches every backend, with their args, their replies and their failures, what a record and a version are to them, who the user is, which a service learns from the sign-in that it shares with the app, how the plugin chooses its backend and learns of it in its once-per-page request, a service of a deployment's own, which speaks the storage API in any language, how R serves the API on pins, on Connect or on a pins folder, and the folder backend, through which R serves it on a pins folder of its own disk.
It shapes the issues of [Record storage as a plugin](Rewrite-1.6#work) that send the storage plugin's requests while its `storage.load()` runs, [blockr.core#923](https://github.com/BristolMyersSquibb/blockr.core/issues/923), write the storage API's description and its client, [blockr.storage#2](https://github.com/BristolMyersSquibb/blockr.storage/issues/2), document the API in a vignette, [blockr.storage#3](https://github.com/BristolMyersSquibb/blockr.storage/issues/3), and serve it from R on a pins folder and on Connect, [blockr.storage#4](https://github.com/BristolMyersSquibb/blockr.storage/issues/4) and [blockr.storage#7](https://github.com/BristolMyersSquibb/blockr.storage/issues/7).
The issues that exchange the visitor's session token for a key, rebuild today's session management as Record storage, add the sharing settings, offer the controls without a backend and write the user guide rely on it too: [blockr.storage#5](https://github.com/BristolMyersSquibb/blockr.storage/issues/5), [blockr.storage#6](https://github.com/BristolMyersSquibb/blockr.storage/issues/6), [blockr.storage#9](https://github.com/BristolMyersSquibb/blockr.storage/issues/9), [blockr.storage#10](https://github.com/BristolMyersSquibb/blockr.storage/issues/10) and [blockr.storage#13](https://github.com/BristolMyersSquibb/blockr.storage/issues/13).
How R calls Connect behind the same operations is [The Connect backend](Rewrite-1.6.2)'s, and what the controls and the dialogs do with them is [The controls and dialogs](Rewrite-1.6.3)'s.

## What must hold

1. The plugin reaches every backend through the storage API alone, whose client in the browser sends each operation to a service or to R, so that the controls and the dialogs know no backend.
2. A service speaks the storage API from its description alone, in any language, and keeps a database, S3 or other storage behind it, with that storage's own credentials, such as a database's password, out of the browser.
3. A service needs only the ten operations that every backend gives, and may leave out sharing, the six operations `access`, `set_access`, `share`, `unshare`, `find_users` and `find_groups`, as the folder backend does, while on Connect the plugin shares records and sets who may open them, as today, and who may also save to them.
4. No call to a service goes through R, and R serves the API itself on pins, on Connect with the visitor's key or on a pins folder, only where the blockr option `storage_backend` is `"pins"`, so that no call reaches pins through R where a service holds the records ([Record storage as a plugin](Rewrite-1.6#what-must-hold), condition 2).
5. Creating a record under a key that another record of its owner holds fails, so that a first save never adds a version to another record ([Record storage as a plugin](Rewrite-1.6#what-must-hold), condition 4).
6. A service learns who the user is from the sign-in that it shares with the app, through the browser's cookies, and on Connect from the header that Connect passes an API on the app's server, so that neither R nor the plugin holds a credential of it, while the API fixes only what the plugin needs to know: who the user is, or that nobody is signed in.

## Today

The rack layer is S3 generics over a backend, which a pins board fills, and which a database or another store fills by carrying the class `rack_backend` ([R/rack.R#L1-L95](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/rack.R#L1-L95)).
A `rack_id` names a record by its `id`, its `user` and its `version`, as the URL does, and `rack_list()` gives one row for each record, with its `id`, a display `name`, its `user` on Connect and the time it was `saved` ([R/connect.R#L130-L149](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/connect.R#L130-L149)).
The flags of `rack_capabilities()` turn on the generics that a minimal backend leaves out: `versioning`, `tags`, `metadata`, `sharing`, `visibility` and `user_discovery`.
A save writes the board as JSON with a content hash of the R list ([R/rack.R#L466-L480](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/rack.R#L466-L480)).
The dialog fetches every record at once and searches and pages them in R, matching the query against each record's display name ([R/server.R#L1317-L1329](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/server.R#L1317-L1329)).

## Proposal

### The interface

- The rack layer becomes a storage API of named operations, each with JSON args and a JSON reply (below), with what not every backend gives, such as saving and sharing, behind capabilities, as today's generics have it (notes).
- In the browser, the client of the storage API holds these operations, as a method for each, named in camelCase, such as `listRecords()` for `list_records`.
  A method takes the operation's args as one object and resolves with its reply, or rejects with a `StorageError` that carries the failure's code.
  The args and the replies keep the API's snake_case, as the JSON between the client and R does ([State in JS](Rewrite-1#principles)).
  It sends each operation to a service as a POST to the URL that the reply to the once-per-page request gives (below), with the operation's name appended to the URL's path and the args as a JSON body, `{}` for an operation that takes none.
  To R, which serves the API on Connect and on a pins folder, it sends each operation as one of the plugin's requests, named after the operation (below).
- The controls and the dialogs call that client alone, and leave out what the backend's capabilities do not give ([The controls and dialogs](Rewrite-1.6.3)).

### Records and versions

- A record is a board that the backend keeps under a key, with every version of it, each version being the JSON board that one save added ([Glossary](Glossary)).
- Its owner and its key name a record, so that two owners may each hold a record under the same key, as two accounts on Connect may each hold a pin of the same name.
  The owner is a string that the backend gives, such as the account's name on Connect, or the user under whom R runs in the folder backend (below).
  The URL's `user` names the owner where the owner is not the user whom the backend's `user` gives, as today ([R/utils.R#L158-L171](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/utils.R#L158-L171)).
- A record's key is fixed once the user picks it, as today, since a URL and every link to the record name it by its key, and since some backends cannot rename a key at all (notes).
- The storage API fixes no form for a key, as today's rack layer fixes none ([R/rack.R#L101-L109](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/rack.R#L101-L109)).
  Each backend takes the keys that it can keep, and `create_record` refuses any other with `invalid_key`, whose message says which keys the backend takes (below).
  Each backend also makes keys by its own rule: `suggest_key` turns a name, such as the board's or a file's, into a key that the backend takes and that is free for the user (below).
  So the plugin holds no rule for keys: the key chooser checks no form, starts from the key that `suggest_key` gives, and shows the backend's message where the backend refuses a key that the user typed ([The controls and dialogs](Rewrite-1.6.3#the-key)).
- The plugin keys a record on neither the board's name nor the board's id ([Plugins](Rewrite-1.1.12#storage)).
- A version is named by a string that the backend gives, such as the version of a pin, and holds the JSON board that a save stored and the time of the save.
- Whether a board changed is the plugin's to tell, and no backend's: the plugin keeps the board object of the version that it opened or saved last, with the text that `core.store.save()` writes for it, and Save adds no version where the store still holds that object, or where `core.store.save()` writes the same text again ([The controls and dialogs](Rewrite-1.6.3#saving)).
  The store never changes a board in place and makes a new board object with each step, so the object costs nothing to check, and the plugin writes out the text only where a step was taken, which a save then needs anyway (notes).
  The text catches what the object cannot: an edit that an undo took back, which leaves another object that holds the same board, as the store's count of steps, which an undo raises too, cannot either ([Board updates](Rewrite-1.1.2#the-store)).
  It compares the text itself, rather than a hash of it, since a hash would need the text written out as well, and the browser's `crypto.subtle` exists only in a secure context, which a page served over plain HTTP lacks unless it comes from `localhost` (notes).
  The plugin keeps neither the object nor the text for a draft that the user restored, so that Save adds a version with the work that only the draft holds ([Drafts in the browser](Rewrite-1.6.4#the-drafts-button-and-its-dialog)).
  So no backend stores or computes a hash, and listing a record's versions costs Connect one call ([The Connect backend](Rewrite-1.6.2#records-as-pins)), where a hash for each version would cost a read of each.
- Where the backend keeps no versions, its capability `versioning` is false, a record holds one version, which `add_version` replaces, and the controls leave out the version history.

### The operations

Every backend gives the first ten operations, five of them only where its capability `saving` says so: `suggest_key` and the four that change records.
It gives the last six where its capabilities say so.

| Operation | Args | Reply | Fails with |
|---|---|---|---|
| `capabilities` | None | `{ api, saving, versioning, sharing, visibility, user_discovery, group_discovery }`, where `api` is the version of the storage API that the backend speaks, `1`, and the rest are flags | |
| `user` | None | `{ owner, name }` of the user whom the backend knows, where `owner` names the user as an owner of records | `unauthorized` |
| `list_records` | None | `{ records }`, each `{ owner, key, saved, writable }`, every record that the user may open, the user's own and those shared with them, the latest save first, where `writable` says whether the user may add versions to the record | |
| `record_versions` | `{ owner, key }` | `{ versions }`, each `{ version, saved }`, the latest first | `not_found` |
| `read_version` | `{ owner, key, version }`, where a missing `version` reads the latest | `{ version, saved, board }`, where `board` is the JSON that the save stored | `not_found` |
| `suggest_key` | `{ name }` | `{ key }`, a key that the backend makes from `name` by its own rule, which it takes and which is free for the user | |
| `create_record` | `{ key, board }` | `{ owner, key, version, saved }`, the record created under the user whom the backend knows | `key_taken`, `invalid_key` |
| `add_version` | `{ owner, key, board }` | `{ version, saved }` | `not_found`, `forbidden` |
| `delete_version` | `{ owner, key, version }` | `{}` | `not_found`, `forbidden`, `invalid` |
| `delete_record` | `{ owner, key }` | `{}` | `not_found`, `forbidden` |
| `access` | `{ owner, key }` | `{ access, shares }`, where `access` is `acl`, `logged_in` or `all`, and each share is `{ principal, name, group, writable }`, a user, or a group where `group` holds, that may open the record, and that may also add versions to it where `writable` holds | `not_found` |
| `set_access` | `{ owner, key, access }` | `{}` | `not_found`, `forbidden` |
| `share` | `{ owner, key, principal, group, writable }` | `{}` | `not_found`, `forbidden` |
| `unshare` | `{ owner, key, principal }` | `{}` | `not_found`, `forbidden` |
| `find_users` | `{ query }` | `{ users }`, each `{ principal, name, email, username }`, the users whose name starts with `query` | |
| `find_groups` | `{ query }` | `{ groups }`, each `{ principal, name }`, the groups whose name starts with `query` | |

- The capability `saving` gives `suggest_key`, `create_record`, `add_version`, `delete_version` and `delete_record`, which a backend may withhold from a user who may only open records, as Connect withholds them from a viewer ([The Connect backend](Rewrite-1.6.2#what-a-visitors-role-allows)), and where it is false, the controls save a download in place of a record ([The controls and dialogs](Rewrite-1.6.3#without-a-backend)).
- The capability `visibility` gives `access` and `set_access`, `sharing` gives `share` and `unshare`, and `user_discovery` gives `find_users`, as today's flags give their generics.
  The capability `group_discovery` gives `find_groups`, which today's stack lacks, so that a backend without groups leaves them out.
  The flags `tags` and `metadata` go, since no operation needs them (notes).
- The operation `suggest_key` leaves its rule to the backend, as `create_record` leaves which keys it takes, so that the key that it gives passes `create_record` unless another page takes that key first, which `key_taken` then reports.
  Where the key that a name gives is taken, the backend changes it until it is free, as R adds `-2`, `-3` and on (below).
- An access of `acl` lets only the owner and the users and groups that `shares` lists open the record, `logged_in` every user who is signed in, and `all` everyone, as Connect's access types do, while the dialog's Private is `acl` with no shares, as today's is ([R/server.R#L980-L1000](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/server.R#L980-L1000)).
- A share's `principal` names a user or a group, which its `group` tells apart, and on Connect the shares hold every user and group of a content item's permissions, its collaborators included, so that the dialog never calls Private a record that others can open ([The Connect backend](Rewrite-1.6.2#sharing)).
  So `share` takes either, a user that `find_users` gives or a group that `find_groups` gives, as the dialog's search picks one, and `unshare` takes either from the shares that `access` gives.
- A group's members open a record that is shared with the group, and add versions to it where the share is `writable`, so that a member who joins later needs no share of their own.
- The operation `delete_version` refuses with `invalid` to delete the record's latest version, the one that `read_version` reads where the args name none, since Connect deletes no bundle while the content item serves it (notes).
  So a record always has a latest version, and `delete_record` deletes the record with every version.
- A record's `writable` holds where the user may add versions to it: on each of the user's own records, and on one that is shared with the user `writable`, directly or through a group, which on Connect makes the user a collaborator ([The Connect backend](Rewrite-1.6.2#sharing)).
  What Save does with it is [The controls and dialogs](Rewrite-1.6.3#saving)'s.
- The operation `share` adds a share, or sets `writable` on the share that the principal holds already, so that the dialog changes whether a user may save without removing the share.
  Every backend that gives `sharing` takes `writable`, so no capability turns it off: Connect makes such a user a collaborator, and a service stores `writable` with the share.
  Whether that user can then save is for the user's own `saving` and `writable` to say, as on Connect, where it rests on the user's role ([The Connect backend](Rewrite-1.6.2#sharing)).
- A user that `find_users` gives carries `email` and `username` where the backend has them, so that the dialog tells two users of one name apart, as today's search shows the email, or else the username, under the name ([R/server.R#L1069-L1070](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/server.R#L1069-L1070)).
- A time is a string in ISO 8601, with its time zone.
- A board in the args or a reply, as `board` is, is the JSON board itself, a JSON object, rather than a string that holds its text.
- The plugin uses a backend only where `api` names a version of the storage API that the plugin speaks, `1` for now, and otherwise has no backend, with a notification that names both versions ([The controls and dialogs](Rewrite-1.6.3#without-a-backend)).
- A version that today's blockr.session saved on pins carries today's pin tag rather than `blockr-board`, so R replies `not_found` for it, as for any pin that holds no record ([Records, links and app scripts across the switch](Rewrite-1.6.5#records-and-files-saved-today)).
  R's message then says that the pin holds no workflow that blockr.storage can open, rather than that nothing was found, since Connect's listing shows such a pin ([The Connect backend](Rewrite-1.6.2#records-as-pins)).
  A board of today's stack that a service serves holds no `format`, so the store refuses to open it.
  Converting a record worth keeping with blockr.convert's `convert_file()` adds a version to it that opens.

### Failures

- Over HTTP, an operation that succeeds replies with status 200 and its reply as JSON, and one that fails replies with the status of its code and `{ "error": { "code", "message", "sign_in" } }`, where `message` is for the user to read, and `sign_in`, which only `unauthorized` carries and may leave out, is the URL of the service's sign-in (below).
  R replies with the same JSON, without a status (below).
- The codes are `not_found` (404), `key_taken` (409), `invalid_key` (422), `forbidden` (403), `unauthorized` (401), `unsupported` (501), for an operation that the backend's capabilities do not give, and `invalid` (400), for args that do not fit the operation.
- Any other status, a reply that is no such JSON, or a request that R fails to answer or drops, rejects with the code `failed`, and the plugin raises a notification for every failure that the user's action meets ([The controls and dialogs](Rewrite-1.6.3#notifications)).

### Who the user is

- The storage API leaves how a user signs in to each implementation of it, and fixes only what the plugin needs: who the user is, through `user`, and that nobody is signed in, through the failure `unauthorized`.
- The client of the storage API sends every call to a service with the browser's own credentials, through `credentials: "include"`, such as the cookie of a sign-in that guards both the app and the service, and adds none of its own, so that neither R nor the plugin holds a credential of the service.
  So a service shares the app's site, as a path on the app's server or another host of the app's domain does, since browsers withhold the cookies of a sign-in from calls to another site (notes).
- On Connect, a service runs as an API on the server that serves the app, such as a Plumber or a FastAPI API, so that the page and the service share one origin and the page's calls carry Connect's session cookie, while Connect passes the service the user's name and groups in the header `RStudio-Connect-Credentials` ([Plumber](https://docs.posit.co/connect/user/plumber/), [FastAPI](https://docs.posit.co/connect/user/fastapi/)).
  Whether Connect lets a page's call through to an API that only signed-in users may open, on that cookie alone, is for the Work item that documents the service to check on a Connect server (notes).
- A service refuses an operation that needs a user with `unauthorized` while nobody is signed in, and may give `sign_in` with it, which the plugin's status links in place of the records ([The controls and dialogs](Rewrite-1.6.3#without-a-backend)).
- On Connect, the visitor's key, which R holds, tells Connect who the user is ([The Connect backend](Rewrite-1.6.2#the-visitors-key)), and in the folder backend, which knows no visitor, even on Connect, the user is the one under whom R runs (below).
- A service on another site, which the browser's cookies do not reach, is later work: R could take a token for the visitor from one of Connect's OAuth integrations with the company's login service and hand it to the page, or the page could sign the user in itself, as the assistant's login with OpenRouter does ([Model access](Rewrite-1.4.1#how-a-call-is-authenticated)), or R could read a token that a proxy in front of the app puts in the session's headers (notes).
- A server of our own, which the Roadmap considers for leaving Shiny ([Roadmap](Roadmap#a-server-of-our-own)), may take signing in over, adding what it needs to each call without changing an operation.

### Listing and search

- The operation `list_records` gives every record that the user may open at once, as today's `rack_list()` does, and the plugin searches and pages them in the browser, as today's dialog does in R, so that a service needs no search and no paging of its own (Today).
- What the search matches and how the dialog loads more rows are [The controls and dialogs](Rewrite-1.6.3#the-dialogs)'s.

### Choosing the backend

- A service that speaks the storage API is the main backend going forward, and the one that production deployments need is built outside this rewrite.
  Until it exists, the apps on Connect save through R, which serves the API on pins there, as it does on a pins folder for demos, examples and an easy setup.
- The blockr option `storage_backend` is `"pins"`, its default, or the URL of a service that speaks the API, so that a database, S3 or other storage, such as the PocketBase that [blockr.session#27](https://github.com/BristolMyersSquibb/blockr.session/issues/27) asks for, sits behind a service of the deployment's own, in any language, which also keeps the credentials of that storage out of the browser.
- If it is `"pins"`, R serves the API on the pins backend that the blockr option `pins_backend` names:
  1. A pins folder board, such as one that `pins::board_folder()` makes, wherever R runs, Connect included (below).
  2. On Connect alone, the string `"connect"`, for Connect's pins on the visitor's own key ([The Connect backend](Rewrite-1.6.2#the-visitors-key)).
- If `pins_backend` is unset, R serves the API on `pins::board_local()` off Connect (below), and refuses to start on Connect.
  So where R runs decides only what R refuses, and no app switches its store without saying so.
- A board goes only into an R option, since an environment variable holds a string.
  The string `"connect"` also goes into the environment variable `BLOCKR_PINS_BACKEND`, which a Connect app sets in its settings.
  R refuses a board of any other kind, such as one on S3, until each kind has an issue and tests of its own.
- No setting is guessed: as the app starts, blockr.storage refuses a value of `storage_backend` other than `"pins"` or a URL, a `pins_backend` beside a URL, and `storage_tag` if `pins_backend` is not `"connect"`, so that a setting of blockr.storage that would do nothing fails rather than being ignored (notes).
  Nothing reads today's `session_mgmt_backend` and `session_connect_tag`, so a script that still sets them runs as though it did not ([State in JS](Rewrite-1#migration)).
- R makes this choice in its reply to the once-per-page request (below), so that the plugin asks R once as the page starts.
  Reading `storage_backend` through `core.blockrOption()` would cost a request to R of its own, ahead of that one ([Board options and blockr options](Rewrite-1.1.13#blockr-options)).
- R makes every call to Connect, on the visitor's key, which no reply carries to the browser, while no call to a service goes through R ([The Connect backend](Rewrite-1.6.2#the-visitors-key)).
- The browser's own storage holds no record, since it keeps a record in one browser alone, which may clear it.
- The plugin takes the initials of the user from the operation `user`, which R answers from Connect's API on Connect, and a service answers itself.
  It gives no avatar in the folder backend, whose `user` is the account that R runs under rather than the visitor, even on Connect, where the visitor signed in.

### The once-per-page request

- The plugin asks R through its request `backend` as its `storage.load()` runs, which core sends though no board is open yet ([Drawing the board](Rewrite-1.1.8#starting-the-page)).
- Its reply names the backend, by the first of these cases that holds:

| Reply | Where |
|---|---|
| `{ backend: "service", url }`, with the URL that `storage_backend` gives | That blockr option is a URL |
| `{ backend: "folder" }`, for the folder backend (below) | The blockr option `pins_backend` gives a pins folder board, or is unset off Connect |
| `{ backend: "connect" }` | The blockr option `pins_backend` is `"connect"`, and R exchanged the visitor's session token for a key, which it keeps |

- If `pins_backend` is `"connect"` and R gets no key for the visitor, the request fails with a message that says why ([The Connect backend](Rewrite-1.6.2#the-visitors-key)).
  The option asks for Connect's pins on the visitor's own key, so R never replies that there is no backend.
  Core shows the failure as a notification of the plugin ([Notifications, logging and tracing](Rewrite-1.1.14#notifications)), and the plugin has no backend until the next board opens ([The controls and dialogs](Rewrite-1.6.3#without-a-backend)).
- Every reply also holds `drafts`, how many seconds after a change the plugin checks the board for a draft, or `false` where the blockr option `storage_drafts` turns drafts off, and `draft_ttl`, how many days a draft lives after its last write, which the blockr option `storage_draft_ttl` gives ([Drafts in the browser](Rewrite-1.6.4#writing-a-draft)).
- Where the reply names `connect` or `folder`, the client sends every operation to R (below), and the two differ for the plugin only in whether anyone signs in.
- The plugin waits for the reply in its `storage.load()` only where the URL names a record, and otherwise resolves at once and draws its controls once the reply comes.
- Under the load lock, where core calls no `storage.load()`, the plugin asks as its `start` first runs.

### A deployment's own service

- The blockr.storage package ships a description of the API as an OpenAPI 3.1 file in `inst/`, which a service is written against in any language, and from which the TypeScript types of the client of the storage API are generated, so that the two cannot drift.
- Its vignette documents the API, the operations, the failures and the capabilities, and how a service learns who the user is from the sign-in that it shares with the app, on Connect from the header that Connect passes an API, in place of today's on a backend of one's own ([vignettes/custom-storage-backend.qmd](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/vignettes/custom-storage-backend.qmd)).
- The tests of the client of the storage API run against the description's examples, and so do the tests of R, which answers the same operations on Connect and on a pins folder (below).
- Where the service runs on another host of the app's site, it answers the browser's CORS preflight for the app's server and allows credentials, which the vignette shows ([CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)), while an API on the server that serves the app on Connect shares the app's origin and needs no CORS.
- A service refuses a call whose `Content-Type` is not `application/json` with `invalid`, so that a page of another site cannot send it an operation with the user's cookies (notes).

### Serving the API from R

- R serves the storage API itself on pins: on Connect through Connect's API with the visitor's key, writing and reading the pins itself ([The Connect backend](Rewrite-1.6.2#records-as-pins)), or on a pins folder, the folder backend, through today's methods of the rack generics for pins boards (below).
- Each operation is one of the plugin's requests, named after the operation, which the plugin's method of `plugin_requests()` gives beside `backend` ([Plugins](Rewrite-1.1.12#a-plugins-requests)), so that R needs no URL of its own for the API (notes).
  The method gives them only where `storage_backend` is `"pins"`, and `backend` alone where it names a service, so that R then holds no request that reaches pins.
  Its args are the operation's, but for `board`, which goes in the request's body, and its reply is the JSON that a service replies with, `{ error }` included, which the client of the storage API reads as it reads a service's (above).
  The reply of `read_version` goes in the reply's body, through `new_reply_body()`, since it holds a board.
  So no message on the websocket carries a board, as a message holds at most 4 MiB by default, while the transport carries a body over HTTP (notes).
- R stores a board's text as the client sent it, and sends it back as it stored it, without reading the board, so that R holds no board state ([State in JS](Rewrite-1#what-must-hold), condition 2).
- R makes the key of `suggest_key` on both of its backends in this order:
  1. It turns the name to lower case and drops its accents.
  2. It turns every run of characters other than the letters `a` to `z`, digits and underscores into one hyphen.
  3. It trims hyphens from the key's ends.
  4. It falls back to `workflow` where nothing is left.
  5. Where the key is taken, it adds `-2`, then `-3` and on, until the key is free: in a pins folder, of every pin, and on Connect, of every content item that the user's account holds ([The Connect backend](Rewrite-1.6.2#records-as-pins)).
- So R makes `sales-review` from the board's name "Sales review", and `sales-review-1` from the name `sales-review (1)` of an uploaded file.
- R answers requests one at a time, in the order they came, so a call to R waits for the evaluations queued before it, and an evaluation waits for a call that R runs, such as a save on Connect, which uploads and deploys a bundle (notes).
  The apps on Connect accept that wait until their own service exists, as demos, examples and an easy setup can, and the issue that serves the API on Connect measures it there ([blockr.storage#7](https://github.com/BristolMyersSquibb/blockr.storage/issues/7)).
  R may later run these requests beside its evaluations, since they read no results, with no change to the plugin or to a message ([Backlog](Backlog#storage-requests-beside-evaluations)).
  Opening a board drops the requests that R still holds for the board before ([Drawing the board](Rewrite-1.1.8#opening-a-board)), so the plugin opens a board only once its calls to R have come back.

### The folder backend

- If `storage_backend` is `"pins"`, R serves the storage API on the pins folder board that the blockr option `pins_backend` gives, as `session_mgmt_backend = pins::board_folder()` does today, wherever R runs, Connect included.
  If `pins_backend` is unset, R serves it on `pins::board_local()` off Connect, as today's `user_pins_board()` falls back to a local board.
- Every visitor of an app shares that one folder, as today's local board is shared, so that it suits demos, examples and an easy setup, while a deployment for many visitors uses Connect or a service of its own.
  On Connect, a pins folder board in `pins_backend` gives the visitors of an app one store that they all share, as the board on the publisher's account that today's README offers does, if its folder lies on a disk that every R process of the app reaches (notes).
- It writes each version under the pin tag `blockr-board`, as the Connect backend does ([The Connect backend](Rewrite-1.6.2#records-as-pins)), and lists and reads only the pins that carry that tag, as today's methods do with today's tag, `blockr-session` ([R/pins.R#L133-L144](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/pins.R#L133-L144)).
  So a pin that today's blockr.session saved in the folder is no record to it ([Records, links and app scripts across the switch](Rewrite-1.6.5#records-and-files-saved-today)).
- It knows no visitor, even on Connect, so its `user` gives the user under whom R runs, from `Sys.info()`, who owns every record in it, each `writable`, while its capabilities give `saving` and `versioning` alone.
- It takes every key that pins takes on a folder board, unless the key would lead pins to another folder than the record's.
  So R refuses a key or a version that is empty, `.` or `..`, or holds a slash or a backslash, before it calls pins, with `invalid_key` from `create_record` and `not_found` from every other operation.
  The pins package builds a folder's path from each, and deletes that folder without checking either, so `delete_record` on the key `..` would empty the folder that holds the board's folder (notes).
- Its `create_record` refuses with `key_taken` a key that any pin in the folder holds, a pin of today's stack among them, as Connect refuses a name that its owner holds for any content item, so that a first save never writes into a pin that holds no record.

## Open questions

None.

<details><summary>Notes for implementers</summary>

The operations take what the controls and the dialogs use from today's generics: the records (`rack_list()`), a record's versions (`rack_info()`), reading a version (`rack_download()`), creating a record and adding a version (`rack_create()`, `rack_append()` and `rack_upload()`), deleting a version or a record (`rack_delete()` and `rack_purge()`), the capabilities (`rack_capabilities()`), and the access type, the shares and the search of users (`rack_acl()`, `rack_set_acl()`, `rack_share()`, `rack_unshare()`, `rack_shares()` and `rack_find_users()`).
Two parts of sharing have no generic today and are new: `writable` on a share, which today only Connect's own settings set, as a collaborator, and the search of groups, `find_groups`, since today's sharing adds no group and names one only by its GUID.
The operation `suggest_key` is new as well, since today's key chooser makes its suggestion in R itself, the board's id or the record's key with `-copy`, and asks `rack_exists()` for each `-copy` that it tries ([R/server.R#L1439-L1481](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/server.R#L1439-L1481)).
Whether a key is taken (`rack_exists()`) becomes the failure `key_taken` of `create_record`, so that no other save can take the key between the check and the create.
Today's `rack_rename()`, `rack_name()`, `rack_tags()` and `rack_set_tags()` go, since no control uses them once the plugin sets no board's name, and so does the `draft` of `rack_create()` and `rack_records()`, since drafts leave the backend ([Drafts in the browser](Rewrite-1.6.4)).
So does `rack_content_hash()`, since the plugin tells a changed board itself.
With them go the flags `tags` and `metadata`, while the Connect tag stays the Connect backend's own ([The Connect backend](Rewrite-1.6.2#records-as-pins)).
Connect's API takes a new `name` for a content item ([Connect's API](https://docs.posit.co/connect/api/)), but pins finds a pin by its owner and `name`, so a renamed key would leave every URL and link that names the record by its old key opening nothing.
The same API refuses to delete the bundle that a content item serves, which is a record's latest version: "Deletion is not allowed while the bundle is still active."

On `js-state`, the store's getters return the same object until the change that replaces it is announced, and a delta gives a new board that shares with the old one whatever it did not change ([srcts/store/store.ts#L8-L10](https://github.com/BristolMyersSquibb/blockr.core/blob/33b3107ff28c95a4c65af13d2f7056799745f961/srcts/store/store.ts#L8-L10), [srcts/store/commit.ts#L1-L3](https://github.com/BristolMyersSquibb/blockr.core/blob/33b3107ff28c95a4c65af13d2f7056799745f961/srcts/store/commit.ts#L1-L3)).
An undo puts back what a step removed at the place that it held, before the same entry of its collection ([srcts/store/commit.ts#L28-L31](https://github.com/BristolMyersSquibb/blockr.core/blob/33b3107ff28c95a4c65af13d2f7056799745f961/srcts/store/commit.ts#L28-L31)), so a board that an undo takes back writes the same text as before the step.
The text that `core.store.save()` writes is the same for the same board only where core writes the same board as the same text, its collections in the same order.
Where it does not, Save adds a version for a board that did not change, which costs a version and loses nothing.
A browser gives `crypto.subtle` only to a page in a secure context, one served over HTTPS or from `localhost` ([Secure contexts](https://developer.mozilla.org/en-US/docs/Web/Security/Secure_Contexts)), so an app that a Shiny Server serves over plain HTTP on a company's network would have no hash.
Keeping the text costs the page one more copy of the board's JSON, and comparing it costs one pass over that text.

A form, or a `fetch()` whose `Content-Type` is `text/plain`, reaches another site without a CORS preflight ([Simple requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS#simple_requests)), and carries the cookies that the browser sends to that site.
A service that takes only `application/json` answers only the calls that a preflight let through.

Safari blocks the cookies of every call to another site by default ([Full Third-Party Cookie Blocking](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/)), and Firefox keeps a separate cookie jar for each site that the user visits ([Total Cookie Protection](https://blog.mozilla.org/en/mozilla/firefox-rolls-out-total-cookie-protection-by-default-to-all-users-worldwide/)), so the cookie of a sign-in on another site never reaches the calls that the app's page makes there.
A host of the app's own domain is the same site, whose cookies the browser sends with a call that sets `credentials: "include"`, once the service's reply to the CORS preflight allows the app's server with credentials.

Connect's documentation describes the header `RStudio-Connect-Credentials` for Plumber, FastAPI and Flask, which gives "the username and the names of groups of the current logged in user", and the Swagger UI that Connect serves for a Plumber API calls the API from the browser, as a page would ([Plumber](https://docs.posit.co/connect/user/plumber/)).
It recommends API keys for an API that only some users may open, and does not say whether Connect's session cookie lets a page's call through.
It describes a check against forged requests, a cookie `RSC-XSRF` that Connect's own client copies into the header `X-Rsc-Xsrf`, without saying whether it covers calls to content ([HTTP headers](https://docs.posit.co/connect/admin/security/http-headers/)).
Connect strips the header `Authorization` from a request before it passes the request to content (same page), so a bearer token reaches no service that runs on Connect.
For a service on another site, Connect's viewer OAuth integrations give R a visitor's access token from a login service, such as Okta through a Custom integration, with the scopes that the deployment sets ([OAuth integrations](https://docs.posit.co/connect/user/oauth-integrations/), [Custom](https://docs.posit.co/connect/admin/integrations/oauth-integrations/custom/)), while Connect asks publishers to protect such a credential from "caches outside of the content process, and other external observation" ([Security](https://docs.posit.co/connect/admin/integrations/oauth-integrations/security/)).

On `js-state`, at `f139384`, `core.request()` refuses a plugin's request until a board is open, since `appPlugins()` gives no plugin while the store holds no board ([srcts/core/plugins.ts#L150-L152](https://github.com/BristolMyersSquibb/blockr.core/blob/f139384947271f29917687bb90dbf8736e0868eb/srcts/core/plugins.ts#L150-L152), [srcts/core/requests.ts#L62-L64](https://github.com/BristolMyersSquibb/blockr.core/blob/f139384947271f29917687bb90dbf8736e0868eb/srcts/core/requests.ts#L62-L64)).
R would answer such a request, since it checks the request's plugin against the app's plugins alone ([R/request-types.R#L184-L220](https://github.com/BristolMyersSquibb/blockr.core/blob/f139384947271f29917687bb90dbf8736e0868eb/R/request-types.R#L184-L220)), and the scheduler holds back evaluations until the frontend's `render()` has returned, but not requests.
The issue [blockr.core#923](https://github.com/BristolMyersSquibb/blockr.core/issues/923) changes this.

On `js-state`, at `cc9d457`, R answers every request from one queue, one at a time, in the order they came, evaluations included, and runs each from `later::later()`, outside the session's reactive domain ([R/evaluator-class.R#L481-L506](https://github.com/BristolMyersSquibb/blockr.core/blob/cc9d457bf6cd736fe551f6061d768c35b5aa5e83/R/evaluator-class.R#L481-L506)).
So a request finds no Shiny session through `shiny::getDefaultReactiveDomain()`, with which it could give the API in R a URL of its own through Shiny's `session$registerDataObj()`.
Handing requests a way to register one would take a reserved argument in core that blockr.storage alone would use, while the plugin's requests reach R already.
A message on the websocket holds at most the blockr option `max_message_size`, 4 MiB by default, while the transport posts a request's body over HTTP and serves a large body of a reply from a URL ([R/shiny-transport.R#L23-L34](https://github.com/BristolMyersSquibb/blockr.core/blob/cc9d457bf6cd736fe551f6061d768c35b5aa5e83/R/shiny-transport.R#L23-L34), [R/shiny-transport.R#L387-L399](https://github.com/BristolMyersSquibb/blockr.core/blob/cc9d457bf6cd736fe551f6061d768c35b5aa5e83/R/shiny-transport.R#L387-L399)).
Connect runs a process of its own for each session of an app where *Max connections per process* is 1 ([State in JS](Rewrite-1#proposal)), so the folder of the board that `pins_backend` gives on Connect lies on a disk that every process of the app reaches and that outlives a deploy, which is the administrator's to give.
Shiny refuses any HTTP request larger than `shiny.maxRequestSize`, 5 MiB by default, with status 413, so a board larger than that saves through R, on Connect or on a pins folder, only where the app raises that option.
Leaving Shiny brings a server of our own ([Roadmap](Roadmap#a-server-of-our-own)), which can host or route the storage API itself, so that R may then serve it over HTTP, as a service does.

On a folder board, the `pin_delete()` of pins checks only that the folder that a name gives exists, and `pin_version_delete()` checks nothing, before each deletes that folder ([R/board_folder.R#L65-L71](https://github.com/rstudio/pins-r/blob/335be1f83d889d3bd1ad9d149f3a06a1059ff4c9/R/board_folder.R#L65-L71), [#L129-L131](https://github.com/rstudio/pins-r/blob/335be1f83d889d3bd1ad9d149f3a06a1059ff4c9/R/board_folder.R#L129-L131)).
With pins 1.4.2, `pin_delete()` on the name `..` deleted everything in the folder above the board's folder, the board's folder and a folder beside it included, and only then failed, since the path that it was given no longer led anywhere.
Today's rack methods hand them the key and the version as they are ([R/pins.R#L402-L427](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/pins.R#L402-L427)), which came from R's own listing, while the browser now sends both.

R calls the method of `plugin_requests()` for the plugin's class as `serve()` builds the app ([Plugins](Rewrite-1.1.12#plugin-classes)), so that method is where blockr.storage checks its blockr options as the app starts ([Choosing the backend](#choosing-the-backend)), and where it reads `storage_backend` to give the operations or not ([Serving the API from R](#serving-the-api-from-r)).

</details>
