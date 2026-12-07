# The Connect backend: the visitor's key, pins and sharing
Status: settled on 2026-12-01. Design for [Record storage as a plugin](Rewrite-1.6).

One of the design pages of blockr.storage ([Record storage as a plugin](Rewrite-1.6)): how R serves the storage API on Connect, with the key that it exchanges for the visitor's session token, what the visitor's role on Connect allows, the calls to Connect's API behind each operation, the pins that hold records, which R writes and reads itself under a pin tag of their own, the Connect tag, sharing and the search of users and groups, the fixtures that its tests run against, and what building it checks on a Connect server.
It shapes the issues of [Record storage as a plugin](Rewrite-1.6#work) that let a plugin's request function read the headers of the HTTP request that opened the session, [blockr.core#924](https://github.com/BristolMyersSquibb/blockr.core/issues/924), exchange the visitor's session token for a key, [blockr.storage#5](https://github.com/BristolMyersSquibb/blockr.storage/issues/5), and serve the storage API from R on Connect, [blockr.storage#7](https://github.com/BristolMyersSquibb/blockr.storage/issues/7).
The issues that add the sharing settings, offer the controls without a backend and write the user guide rely on it too: [blockr.storage#9](https://github.com/BristolMyersSquibb/blockr.storage/issues/9), [blockr.storage#10](https://github.com/BristolMyersSquibb/blockr.storage/issues/10) and [blockr.storage#13](https://github.com/BristolMyersSquibb/blockr.storage/issues/13).
The operations are [The storage API](Rewrite-1.6.1)'s, and so is how R answers them as the plugin's requests ([The storage API](Rewrite-1.6.1#serving-the-api-from-r)), while the dialog in which a user shares a record is [The controls and dialogs](Rewrite-1.6.3#the-dialogs)'s.

## What must hold

1. On Connect, a visitor who is signed in lists, opens, saves, versions, shares and deletes their records through R, which serves the storage API on pins with the visitor's key ([Record storage as a plugin](Rewrite-1.6#what-must-hold), condition 2).
2. R exchanges the visitor's session token for a key once for each R process that serves the page, and keeps the key in that process, so that no reply carries it to the browser.
3. A visitor reaches only what their own key reaches, and lists only the records that the key may open, so that no visitor lists or opens the records of another but those shared with them, whatever role their key holds.
4. A record that the plugin saves on Connect is a pin in pins' own format, which `pins::pin_download()` reads, as the records saved today are.
   Those records list, and open once blockr.convert's `convert_file()` has converted them ([Records, links and app scripts across the switch](Rewrite-1.6.5#records-and-files-saved-today), [Record storage as a plugin](Rewrite-1.6#what-must-hold), condition 6).
5. The capabilities follow what the visitor's key may do, as Connect reports it for that key, so that the controls offer no Save of a record on a key that may not create content, such as a viewer's, while they list and open the records shared with its visitor.

## Today

Where the visitor carries a session token, `user_pins_board()` exchanges it for a key through `connectapi::connect(token = )` and opens a pins board on that key, else a board on the app's own key, else a local board ([R/backend.R#L40-L99](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/backend.R#L40-L99)).
The listing searches for the Connect tag where `session_connect_tag` names one, 500 content items to a request, and otherwise takes the content that the key sees in one request, each item with its owner, keeping the items that are pins ([R/connect.R#L85-L149](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/connect.R#L85-L149), [#L550-L584](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/connect.R#L550-L584)).
Each save applies the Connect tag, which `session_connect_tag` names by a tag's name or by its path, as `Category/Name` ([R/connect.R#L236-L345](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/connect.R#L236-L345)).
Each save adds a version through `pins::pin_upload()`, which takes these steps ([R/board_connect.R#L262-L360](https://github.com/rstudio/pins-r/blob/335be1f83d889d3bd1ad9d149f3a06a1059ff4c9/R/board_connect.R#L262-L360)):

1. It finds the content item through `GET /v1/content?name=<key>`, and the name of each owner of an item of that name through `GET /v1/users/{guid}` ([#L459-L502](https://github.com/rstudio/pins-r/blob/335be1f83d889d3bd1ad9d149f3a06a1059ff4c9/R/board_connect.R#L459-L502)).
2. It sets the item's title again through `PATCH /v1/content/{guid}`, or creates the item where it found none.
3. It builds a bundle of the file, its `data.txt`, a preview page, `index.html`, with the scripts and styles that the page loads, and a `manifest.json` ([R/board_connect_bundle.R#L1-L71](https://github.com/rstudio/pins-r/blob/335be1f83d889d3bd1ad9d149f3a06a1059ff4c9/R/board_connect_bundle.R#L1-L71)).
4. It uploads the bundle as a gzipped tar archive through `POST /v1/content/{guid}/bundles`.
5. It deploys the bundle through `POST /v1/content/{guid}/deploy`, and polls the deploy's task through `GET /v1/tasks/{id}` until the deploy finishes.

Pins returns the pin's name rather than the new version, so today's save then asks Connect for the version ([R/connect.R#L369-L412](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/connect.R#L369-L412)).
To read a version, `pins::pin_meta()` finds the content item as in step 1, and reads `data.txt` from the path `_rev<bundle>/` of the content's URL ([R/board_connect.R#L214-L259](https://github.com/rstudio/pins-r/blob/335be1f83d889d3bd1ad9d149f3a06a1059ff4c9/R/board_connect.R#L214-L259)).
Then `pins::pin_download()` finds the content item a second time, before it reads the file.
Sharing sets the content's access type and its permissions, and the search of users is Connect's ([R/connect.R#L433-L516](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/connect.R#L433-L516)).
Today's blockr.session offers all three only on the visitor's key, whatever role the key holds, and offers saving to every visitor ([R/connect.R#L411-L428](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/connect.R#L411-L428)).
Its shares are every user and group on the content item's permissions, collaborators included, and a group shows by its GUID, since each share is named through Connect's users ([R/connect.R#L486-L507](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/connect.R#L486-L507)).
Its README has the integration cap keys at Viewer, which it calls enough for reading and writing pins ([README.Rmd#L71-L79](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/README.Rmd#L71-L79)).

## Proposal

### The visitor's key

If the blockr option `pins_backend` is `"connect"`, R's function for the request `backend` takes these steps, each call on the content's own key, `CONNECT_API_KEY`:

1. It lists the integrations that are associated with the app, through `GET /v1/content/{guid}/oauth/integrations/associations`.
   It fails if none of them has the template `connect`, the Visitor API Key integration, which gives keys to Connect's own API.
2. It fails if Shiny's session names no user, since Connect names one only for a visitor who is signed in.
3. It posts the visitor's session token to Connect's `/__api__/v1/oauth/integrations/credentials`, as a token exchange of [RFC 8693](https://datatracker.ietf.org/doc/html/rfc8693) that requests `urn:posit:connect:api-key`, as connectapi's `get_oauth_credentials()` does ([R/get.R#L803-L828](https://github.com/posit-dev/connectapi/blob/7c4683625ef05b0f233a525195f1893608ed9636/R/get.R#L803-L828)).
   Where the app has more than one integration, as an app that also reaches a database through one has, it names the Visitor API Key integration in `audience`, which Connect then needs ([OAuth integrations](https://docs.posit.co/connect/user/oauth-integrations/)).
   It fails if Connect passed no session token.
   It fails as well if Connect gives no key for the token, and its message then gives Connect's status and error.
4. It keeps the key in its process, under the visitor's session token, and replies `{ backend: "connect" }`.

The reply is that of [The storage API](Rewrite-1.6.1#the-once-per-page-request).
The option asks for Connect's pins on the visitor's own key, so a missing integration or sign-in is a fault of the deployment.
In either case, the request fails with a message that names the fix, rather than replying that there is no backend.
Core shows the message as a notification of the plugin ([Notifications, logging and tracing](Rewrite-1.1.14#notifications)), and the plugin has no backend until the next board opens ([The controls and dialogs](Rewrite-1.6.3#without-a-backend)).

- R's functions read the token from the header `Posit-Connect-User-Session-Token` of the HTTP request that opened the session, and the user from Shiny's session.
  The session holds that request in `session$request`, and the user in `session$user`, which Shiny takes from the header `Shiny-Server-Credentials`.
  R's functions find the session with core's `get_session()`, since core runs a plugin's request inside the page's Shiny session ([blockr.core#928](https://github.com/BristolMyersSquibb/blockr.core/pull/928)).
- The function of each operation takes the key that the process keeps under the session's token, and exchanges the token itself if the process keeps none, as `backend` does.
  It fails with the storage API's `unauthorized` if it gets no key.
- Connect has added a Visitor API Key integration by default since 2025.05.0, and the app's owner associates it with the app ([Obtaining a visitor API key](https://docs.posit.co/connect/user/oauth-integrations/#obtaining-a-visitor-api-key), [Posit Connect 2025.05.0](https://docs.posit.co/connect/news/#posit-connect-2025.05.0)).
  The exchange needs Connect 2025.01.0 or later, and `audience` needs 2025.07.0, as connectapi checks ([R/connect.R#L1034](https://github.com/posit-dev/connectapi/blob/7c4683625ef05b0f233a525195f1893608ed9636/R/connect.R#L1034), [R/get.R#L811-L813](https://github.com/posit-dev/connectapi/blob/7c4683625ef05b0f233a525195f1893608ed9636/R/get.R#L811-L813)).
  So R leaves `audience` out where the app has that integration alone.
- Connect associates no Visitor API Key integration with an app that is open to anyone without a login, so its visitors get no key, and the request `backend` fails there (notes).
- The key carries only the visitor's own rights, at the lesser of the visitor's role and the role that the integration caps it at ([Connect API integrations](https://docs.posit.co/connect/admin/integrations/oauth-integrations/connect/)).
- No reply carries the key, so the browser never holds it, and R calls Connect at the address that `CONNECT_SERVER` gives, which may be one that only R reaches (notes).
- The key lives as long as the R process that asked for it, since Connect deletes it as that process exits (notes), and so does what the process keeps of it.
- The app's own Connect key, which today's `user_pins_board()` takes where the visitor has no key, goes, since every visitor saves under the publisher's account on it, and so lists, opens and overwrites the records of all the others (notes).
  A deployment that wants one store that every visitor shares sets the blockr option `pins_backend` to a pins folder board instead ([The storage API](Rewrite-1.6.1#the-folder-backend)), and the Roadmap places calls on such a key with a server of our own ([Roadmap](Roadmap#a-server-of-our-own)).

### What a visitor's role allows

- By default, Connect lets a publisher create, deploy and delete content and list users, and a viewer none of these, while since Connect 2026.09.0 an administrator may change which permissions each of the two roles holds ([Role permissions](https://docs.posit.co/connect/admin/user-management/role-permissions/), [Posit Connect 2026.09.0](https://docs.posit.co/connect/news/#posit-connect-2026.09.0)).
- A key may hold a lower role than its visitor, where the app's integration caps keys below the visitor's role (above).
  So the Connect backend learns what the key may do from Connect, on the key itself ([Connect's API](https://docs.posit.co/connect/api/)).
  The call `GET /v1/roles` gives the key's own role alone, unless the key holds the permission `roles:read`, as only an administrator's key does, and then gives every role.
  The call `GET /v1/roles/{name}/permissions` gives what the key's role may do, while the Administrator role holds every permission.
- The capabilities follow those permissions ([The storage API](Rewrite-1.6.1#the-operations)): `saving` where the role holds `content:publish`, `content:update`, `bundles:upload` and `bundles:deploy`, `visibility` where it holds `content:update`, through which the owner or a collaborator of a content item changes who may open it, `sharing` where it also holds `users:read`, which Connect needs for a share that names another user, `user_discovery` where it holds `users:read`, and `group_discovery` where it holds `groups:read` and Connect has groups turned on, which R learns from whether `GET /v1/groups?page_size=1` succeeds (notes).
- Where Connect answers `GET /v1/roles` with 404, as a server without its roles API does, the backend takes the key's role from the `user_role` of `GET /v1/user`, and Connect's default permissions for that role (notes).
  Building the backend checks which role that call gives on a key that the integration caps below its visitor's role (below), since where it gives the visitor's own, the capabilities offer what the key may not do, and those calls fail with `forbidden`.
- On a key with the Viewer role and Connect's default permissions, the capabilities give `saving`, `sharing`, `visibility` and `user_discovery` as false.
  The controls then list and open the records that others share with the visitor, and save a download in place of a record ([The controls and dialogs](Rewrite-1.6.3#without-a-backend)).
- So the plugin works under any cap of the integration, while a cap at Publisher gives it all that it does and keeps an administrator's rights out of R's process, which holds the key.
  Under a cap at Viewer, which today's README sets, no key may create content by Connect's default permissions, so the plugin saves no record for anyone, which building the backend checks (below).
  Under a cap at Administrator, an administrator's key sees every content item on the server, of which `list_records` keeps those that the key may open (below).

### Records as pins

- A record is a pin, a content item whose `content_category` is `pin`, as today, named by the record's key, which Connect keeps unique among its owner's content, so that a record's owner and key find its content item through `GET /v1/content?name=<key>&include=owner` ([Connect's API](https://docs.posit.co/connect/api/)).
- R calls Connect on the visitor's key alone, as today's `user_pins_board()` opens its board on it ([R/backend.R#L83-L99](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/backend.R#L83-L99)).
- R answers each operation of the storage API with these calls to Connect's API under `/__api__`, and reads the files of a version from the content item's URL (below):

| Operation | What R calls |
|---|---|
| `capabilities` | `GET /v1/roles` and `GET /v1/roles/{name}/permissions` for the key's role, or `GET /v1/user` where Connect has no roles API, which set the flags (above) |
| `user` | `GET /v1/user`, whose `username` is the owner and whose first and last names, or else its `username`, are the name |
| `list_records` | `GET /v1/content?include=owner`, or `GET /v1/search/content?q=tag:"<tag>"&include=owner` page by page where the Connect tag is set, keeping the pins whose `app_role` is not `none`, which Connect gives an item that the key sees but may not open, as an administrator's key sees every item, each with its owner's `username`, its `last_deployed_time` as the time it was saved, and `writable` where its `app_role` is `owner` or `editor` |
| `record_versions` | `GET /v1/content/{guid}/bundles` page by page, each bundle's `id` being a version and its `created_time` the time it was saved (notes) |
| `read_version` | The version's `data.txt`, and then the file that it names, from the path `_rev<version>/` of the content item's URL, the version being the content item's `bundle_id` where the args name none, and the `created` of `data.txt` being the time it was saved |
| `suggest_key` | No call to make the key, which R makes by its rule ([The storage API](Rewrite-1.6.1#serving-the-api-from-r)) within the 3 to 64 characters that Connect takes, adding `-workflow` to a shorter key, as `q3-workflow`, and cutting a longer one so that its suffix fits, then `GET /v1/content?name=<key>&include=owner` for each key that it tries, until the user's account holds no content item of that name |
| `create_record` | `POST /v1/content` with the key as its `name` and `title` and the access type `acl`, then the calls of `add_version`, and `DELETE /v1/content/{guid}` where those fail, so that the key is free again |
| `add_version` | `POST /v1/content/{guid}/bundles` with the version's bundle (below), whose `id` is the version and whose `created_time` is the time it was saved, then `POST /v1/content/{guid}/deploy`, and `GET /v1/tasks/{id}` until the deploy finishes, as pins deploys a bundle for today's save (Today) |
| `delete_version` | `DELETE /v1/content/{guid}/bundles/{version}`, for a version other than the content item's `bundle_id`, which Connect refuses to delete while it serves it ([The storage API](Rewrite-1.6.1#the-operations)) |
| `delete_record` | `DELETE /v1/content/{guid}` |
| `access` | The content item's `access_type`, and every user and group of `GET /v1/content/{guid}/permissions`, collaborators included, each `group` where its `principal_type` is `group` and `writable` where its `role` is `owner`, Connect's collaborator, each user named from `GET /v1/users/{guid}` and each group from `GET /v1/groups/{guid}` (below) |
| `set_access` | `PATCH /v1/content/{guid}` with the `access_type` |
| `share` | `PUT /v1/content/{guid}/permissions/{id}` on the principal's permission from `GET /v1/content/{guid}/permissions`, or `POST /v1/content/{guid}/permissions` where it holds none, with the principal as `principal_guid`, the `principal_type` `group` where `group` holds and `user` otherwise, and the `role` `owner` where `writable` holds and `viewer` otherwise, as connectapi's `content_add_user()` does (notes) |
| `unshare` | The permission of the user or group from `GET /v1/content/{guid}/permissions`, then `DELETE /v1/content/{guid}/permissions/{id}` |
| `find_users` | `GET /v1/users?prefix=<query>`, each user's `guid` being the principal, its first and last names, or else its `username`, the name, beside its `email`, where Connect gives one, and its `username` |
| `find_groups` | `GET /v1/groups?prefix=<query>`, each group's `guid` being the principal and its `name` the name |

- R writes and reads the files of a version itself, rather than through pins, since pins makes more calls to Connect (Today).
  A save through `pins::pin_upload()` makes at least six calls, and a seventh for the version, which pins does not return.
  R makes at least four.
  A read through `pins::pin_meta()` and `pins::pin_download()` makes at least six calls, and R makes three.
  A record that the URL names opens as the page starts, so these calls hold up the first paint.
- The bundle that `add_version` uploads holds the files of pins' own bundle, but for the scripts and styles of pins' preview.
  Those files are the board's text as the file `<key>.json`, a `data.txt` with pins' metadata, which gives the key as the pin's title and the pin tag `blockr-board`, an `index.html` that names the record and links its file, and a `manifest.json` for static content of the category `pin` (notes).
  So `pins::pin_download()` reads every record that the plugin saves (condition 4), and each version is some 20 KB smaller, gzipped, than pins would make it (notes).
- R builds the bundle from the board's text that the client sends, which R stores without reading it, as it does on every backend ([The storage API](Rewrite-1.6.1#serving-the-api-from-r)).
  A bundle that the client built would save R no call to Connect, since only R holds the key.
  The client would then have to write pins' format for one backend alone.
- The backend hands Connect the key as it is, and replies `invalid_key` where Connect refuses the name, so that a key follows Connect's own rule ([The storage API](Rewrite-1.6.1#records-and-versions), notes).
- Connect's failures map to those of the storage API, whether R calls Connect's API or reads a version's files: a 404 to `not_found`, a 403 to `forbidden`, a 401 to `unauthorized`, a 409 with Connect's code 26, a name that the owner holds already, to `key_taken`, and a 400 with Connect's code 5, a name that Connect does not take, to `invalid_key` ([Connect's API](https://docs.posit.co/connect/api/), [The storage API](Rewrite-1.6.1#failures)).
  Any other failure replies `failed`, with the message of Connect's reply.
- Without the Connect tag, the listing holds every pin that the visitor sees, as today's does, and a pin that holds no record shows only as it fails to open, since only its metadata tells, which the listing does not read.
- A pin without the pin tag `blockr-board` holds no record, so `read_version` replies `not_found`, as today's refuses a pin without its own tag (notes).
  Its message says that the pin holds no workflow that blockr.storage can open, so that a user who opens such a pin from the workflows menu learns why it does not open.
  Today's records carry today's tag, `blockr-session`, so they are no records to the new stack until a deployment converts them ([Records, links and app scripts across the switch](Rewrite-1.6.5#records-and-files-saved-today)).
- The Connect tag, which the blockr option `storage_tag` names, as today's `session_connect_tag` does, filters the listing on Connect's side, and `create_record` applies it to the record's content item with `POST /v1/content/{guid}/tags`, resolving its id from `GET /v1/tags` (notes).
  The content item keeps the tag through every later version, so no other save applies it, where today's applies it at each save.
  R reads that blockr option itself.
- Today's renaming of a record through a content's title goes, since no control uses it once the plugin sets no board's name ([The storage API](Rewrite-1.6.1#records-and-versions)).

### Sharing

- A share makes its user a viewer of the record, as today's shares do, or a collaborator where the share is `writable`, so that the user may also add versions to the record ([The storage API](Rewrite-1.6.1#the-operations)).
  The dialog's Private is the access type `acl` with no shares.
- Connect lets a collaborator upload and deploy the bundles of a content item on a key whose role holds `bundles:upload` and `bundles:deploy`, as the Publisher role does by default ([Connect's API](https://docs.posit.co/connect/api/)).
  So a collaborator with the Publisher role adds versions to a record that its owner shared `writable`.
  A user whose key may not save, as a viewer's may not by default, still only opens such a record, since the capability `saving` is then false ([What a visitor's role allows](#what-a-visitors-role-allows), notes).
- The shares that `access` gives are every user and group on the content item's permissions, collaborators included, as today's are, whether the dialog or Connect's own settings made them, so that the dialog never shows Private for a record that others open (Today).
- A share with a group is a permission whose `principal_type` is `group`, which Connect gives each of the group's members, those who join it later included.
  The backend names a group from `GET /v1/groups/{guid}`, where today's shows its GUID.

### Tests

- The Connect backend's tests run in R against fixtures that a run of the tests against a Connect server records, as today's tests record theirs where `connect_test_recording` is set, with today's helper `connect_fixture()` ([R/tests.R#L73-L132](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/tests.R#L73-L132)).
- The run records the calls that today's backend does not make the same way, such as `GET /v1/roles`, `GET /v1/groups` and the reads of a version's files.

### What building it checks

- Building the backend checks on a Connect server with a Visitor API Key integration which role `GET /v1/roles` and `GET /v1/user` give for a visitor with the Publisher role on a key that the integration caps at Viewer, whether that key may create content, as today's README expects (Today), and which cap the integration that Connect adds by default has.
- It also checks that `pins::pin_download()` reads a record that R saved, one whose key holds a period among them, and that Connect gives the record's content item the category `pin`, by which the listing finds it.
- It checks that a visitor with the Publisher role adds a version, on their own key, to a record that its owner shared with them `writable`, and which `app_role` the listing gives a visitor with the Viewer role on such a record.
- It checks how `GET /v1/groups` fails on a server whose groups are turned off.
- It measures how long `add_version` takes there, and how long an evaluation queued behind the save waits, since R answers both from one queue ([The storage API](Rewrite-1.6.1#serving-the-api-from-r)).
- Its issue lists these under "To settle here", and the run records the responses as fixtures of the tests (above).

## Open questions

None.

<details><summary>Notes for implementers</summary>

Today's records are pins written with `pins::pin_upload()` from the serialized board, with `format = "v1"` and a `content_hash` in their metadata, and with the pin tag `blockr-session` ([R/connect.R#L369-L412](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/connect.R#L369-L412)).
A pin without that tag refuses to open as a record ([R/pins.R#L324-L360](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/pins.R#L324-L360)).
On Connect, the Connect tag goes through Connect's tag API, and shares through its permissions API.
On the app's own key, today's second tier, every visitor saves under the publisher's account, so that each visitor lists, opens and overwrites the records of all the others ([R/backend.R#L60-L70](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/backend.R#L60-L70)).
Today's `connect_content_find()` takes the first content item of a name, whoever owns it ([R/connect.R#L586-L598](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/connect.R#L586-L598)), while the backend picks the item of the record's owner, whom `include=owner` gives with each item.

On pins 1.4.2, `pins::pin_download()` calls `pin_meta()` again through `pin_fetch()`, so a read finds the content item twice ([R/board_connect.R#L248-L259](https://github.com/rstudio/pins-r/blob/335be1f83d889d3bd1ad9d149f3a06a1059ff4c9/R/board_connect.R#L248-L259), [R/pin-upload-download.R#L19-L26](https://github.com/rstudio/pins-r/blob/335be1f83d889d3bd1ad9d149f3a06a1059ff4c9/R/pin-upload-download.R#L19-L26)).
Pins reads a version's `data.txt` and then each file that it lists, since Connect's download of a whole bundle needs a collaborator, and R reads them the same way ([#L249-L250](https://github.com/rstudio/pins-r/blob/335be1f83d889d3bd1ad9d149f3a06a1059ff4c9/R/board_connect.R#L249-L250)).
Every bundle that pins builds holds the scripts and styles of its preview, highlight.js and pagedtable, 67 KB in all ([R/board_connect_bundle.R#L54-L71](https://github.com/rstudio/pins-r/blob/335be1f83d889d3bd1ad9d149f3a06a1059ff4c9/R/board_connect_bundle.R#L54-L71)).
For a board of 20 KB, the gzipped bundle is 26.8 KB with them and 7.0 KB without them.
Building the bundle takes R 48 ms through pins and 12 ms without the preview, measured on an Intel Xeon D-1537.
Pins' `data.txt` is YAML with `file`, `file_size`, `pin_hash`, `type: file`, `title`, `description`, `tags`, `urls`, `created` and `api_version: 1`, where `pin_hash` is the xxhash64 of the file that `digest::digest()` gives, and `created` is the time in UTC as `%Y%m%dT%H%M%SZ` ([R/meta.R#L35-L55](https://github.com/rstudio/pins-r/blob/335be1f83d889d3bd1ad9d149f3a06a1059ff4c9/R/meta.R#L35-L55)).
Its `manifest.json` gives `appmode: static`, `primary_html: index.html` and `content_category: pin` ([R/board_connect_bundle.R#L34-L52](https://github.com/rstudio/pins-r/blob/335be1f83d889d3bd1ad9d149f3a06a1059ff4c9/R/board_connect_bundle.R#L34-L52)).
As today's `session_connect_tag` does, the blockr option `storage_tag` takes a tag's name or its path, `Category/Name`, and a tag at the top of Connect's tree of tags, a category, filters the listing but cannot be applied, since Connect applies only the tags beneath one ([R/backend.R#L17-L21](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/backend.R#L17-L21)).

Connect gives running content its own GUID in `CONNECT_CONTENT_GUID`, and in `CONNECT_SERVER` the address of its setting `Server.EnvAddress`, which an administrator may point at an internal address that only the content reaches ([Content settings](https://docs.posit.co/connect/user/content-settings/)).
Connect binds a visitor's key to the content process that requested it and deletes it as the process exits, so a key stops working across a restart, and a client takes a fresh key from the latest session token rather than caching one ([Connect API integrations](https://docs.posit.co/connect/admin/integrations/oauth-integrations/connect/)).
Viewer integrations support neither content open to anyone without a login nor share links ([OAuth integrations](https://docs.posit.co/connect/user/oauth-integrations/)), and Connect refuses to associate a Visitor API Key integration with content that is open to anyone, with its error code 237 ([Connect's API](https://docs.posit.co/connect/api/)).
Connect's default permissions give the Publisher and Administrator roles every permission that the capabilities read, and the Viewer role none of them, but `users:read` where content runs as the visiting user through Connect's own nameservice ([Role permissions](https://docs.posit.co/connect/admin/user-management/role-permissions/)).
A role that holds what a save needs but not `content:delete`, which an administrator may revoke, saves records and fails to delete them with `forbidden`.
Connect gives a content item's `app_role` as `none` where the key may read the item's settings but not open it, as an administrator's key may for every item, and as `owner` or `editor` to the item's owner and its collaborators ([Connect's API](https://docs.posit.co/connect/api/)).
Connect's API takes `owner` as the `role` of a collaborator's permission and `viewer` as a viewer's, as connectapi's `content_add_user()` gives them ([R/content.R#L1197-L1213](https://github.com/posit-dev/connectapi/blob/7c4683625ef05b0f233a525195f1893608ed9636/R/content.R#L1197-L1213)).
Its current `POST /v1/content/{guid}/permissions` adds a permission or changes the one that the principal holds, while connectapi changes an existing permission through `PUT`, as the backend does, so that it does not rely on the newer behavior ([R/content.R#L1248-L1271](https://github.com/posit-dev/connectapi/blob/7c4683625ef05b0f233a525195f1893608ed9636/R/content.R#L1248-L1271)).
Uploading a bundle needs `bundles:upload` and `bundles:deploy`, and the rights of a collaborator or the owner, and a share that names another user needs `users:read` ([Connect's API](https://docs.posit.co/connect/api/)).
Connect treats an account whose role lacks `content:update` as a viewer of every content item, those that it is a collaborator of included ([Role permissions](https://docs.posit.co/connect/admin/user-management/role-permissions/)).
Connect's groups API answers only where groups are turned on, through its setting `Authorization.UserGroups`, and fails otherwise, while no setting that a key may read says whether they are ([Connect's API](https://docs.posit.co/connect/api/)).
A key whose role lacks `groups:read` sees only the groups that its user belongs to, though the Viewer, Publisher and Administrator roles all hold it by default.

Connect's API takes for a content item's name letters, digits, periods, hyphens and underscores, and its error code 5 says that the name must be 3 to 64 of them, though the API's description of the property gives no length ([Connect's API](https://docs.posit.co/connect/api/)).
The pins package creates a content item only for a name of letters, digits, hyphens and underscores ([R/board_connect.R#L504-L519](https://github.com/rstudio/pins-r/blob/335be1f83d889d3bd1ad9d149f3a06a1059ff4c9/R/board_connect.R#L504-L519)), while its reads check no name ([#L459-L502](https://github.com/rstudio/pins-r/blob/335be1f83d889d3bd1ad9d149f3a06a1059ff4c9/R/board_connect.R#L459-L502)), so `pins::pin_download()` reads a record whose key holds a period too (condition 4).

A content item keeps its name once `POST /v1/content` has created it, so `create_record` deletes the content item where its first version fails, and the key is free again.
Connect gives its search of content, the bundles of a content item and its users in pages, 20 bundles to a page by default, so the backend follows the pages, as today's search does ([R/connect.R#L550-L584](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/connect.R#L550-L584)).
In pins 1.4.2, `pin_versions()` asks Connect for the bundles of a content item with one call, and so reads the first page alone.
Today's save uploads a temporary file, so a pin saved today names its file at random, such as `file745265fc9d34b.json` ([R/rack.R#L466-L474](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/rack.R#L466-L474)), where `add_version` names it after the key.
So `read_version` takes the file's name from `data.txt`.

On `js-state`, since [blockr.core#928](https://github.com/BristolMyersSquibb/blockr.core/pull/928), R runs a plugin's request function inside the page's Shiny session.
There, core's `get_session()` finds the session, and `session$request` holds the headers of the request that opened it.
That settled [blockr.core#924](https://github.com/BristolMyersSquibb/blockr.core/issues/924) without the reserved argument `headers` that the issue asked for.

</details>
