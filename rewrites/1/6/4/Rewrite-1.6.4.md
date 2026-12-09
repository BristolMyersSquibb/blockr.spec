# Drafts in the browser
Status: settled on 2026-12-01. Design for [Record storage as a plugin](Rewrite-1.6).

One of the design pages of blockr.storage ([Record storage as a plugin](Rewrite-1.6)): the drafts of unsaved work that the plugin keeps in the browser's own storage, where in the browser they live, what a draft holds, when the plugin writes one, the drafts button and its dialog, restoring and discarding a draft, when a draft goes, and how long the browser keeps what the plugin stores.
It shapes the issue of [Record storage as a plugin](Rewrite-1.6#work) that writes drafts of unsaved work and lists them for Restore and Discard, [blockr.storage#12](https://github.com/BristolMyersSquibb/blockr.storage/issues/12).
The issue that writes the user guide relies on it too, [blockr.storage#13](https://github.com/BristolMyersSquibb/blockr.storage/issues/13).
The save status that says "Saved as draft" or "Autosave failed" is [The controls and dialogs](Rewrite-1.6.3#the-controls)'s.

## What must hold

1. Outside the load lock, unsaved work survives a crash of R's process, of the page or of the browser, and the user can restore it in the same browser ([Record storage as a plugin](Rewrite-1.6#what-must-hold), condition 5).
   That needs no blockr option, and holds unless an app turns drafts off with the blockr option `storage_drafts`.
2. A draft costs no call to a backend, and works with every backend and without one.
3. The plugin lists a draft only in the app that wrote it, which it tells by the origin and the path of the page's URL, whatever the URL's query.
4. Each board that a page opens has a draft of its own, so that two pages on one record, or two boards that one page opens in turn, never overwrite each other's unsaved work.

## Today

Today, drafts are off unless an app sets the blockr option `session_autosave` to an interval in seconds ([R/draft.R#L1-L29](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/draft.R#L1-L29)).
Today's drafts are rack records at reserved keys, written at that interval where the board holds a block and its content hash differs from the hash of what the session last opened, saved or wrote as a draft ([R/draft.R#L31-L151](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/draft.R#L31-L151)).
A record has one draft, which every session that opens it writes and which never expires, and a board that no record holds has one draft for each session, which expires after `session_draft_ttl` days, 7 by default.
A save drops the draft of its session, the drafts notice lists the drafts of sessions and the open record's draft, and Restore reloads the page with `recover`, where the restoring session drops the old draft once its own holds the work ([R/draft.R#L153-L394](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/draft.R#L153-L394)).
The save status says "Saved as draft" or "Autosave failed", in place of a toast for each write.

## Proposal

### Where drafts live

- The plugin keeps its drafts in IndexedDB, in the database `blockr-storage` and its object store `drafts`.
  It does not use localStorage, which holds 5 MiB for each origin and blocks the page while it writes: a board's JSON may be larger, and a write after a change should not hold up the page ([Storage quotas and eviction criteria](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)).
  Nor does it use sessionStorage, which keeps what a tab stored for that tab alone, and only until the tab closes ([Window: sessionStorage property](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage)).
- So a draft costs no call to a backend, and works with every backend and without one.

### What a draft holds

With illustrative names:

```ts
interface Draft {
  id: string;                      // minted by the page that writes it, as the board opens
  app: string;                     // the path of the page's URL, such as "/content/0c1d…/"
  record: { owner: string; key: string; version: string } | null;   // the open record, null for a board that no record holds
  name: string;                    // the board's name, for the drafts dialog
  board: string;                   // the text that `core.store.save()` wrote
  written: string;                 // when, in ISO 8601
}
```

- The draft holds the open record, so that restoring it makes that record the open one again, and the app, so that two apps on one server keep their drafts apart (notes).
- A draft holds no user.
  In practice one person uses a browser's profile, and a deployment where several people share one browser turns drafts off (Writing a draft).

### Writing a draft

- The plugin writes drafts in every app outside the load lock, unless the app turns them off (below), since a draft in the browser costs no call to a backend, while each of today's writes is one (notes).
- The blockr option `storage_drafts` takes the place of `session_autosave` ([Records, links and app scripts across the switch](Rewrite-1.6.5#app-scripts)).
  With `TRUE`, its default, the plugin checks the board 5 seconds after a change (below).
  A number gives those seconds instead, and `0` has the plugin check the board after every step.
  With `FALSE`, the plugin writes no drafts and leaves out the drafts button, as under the load lock, for a deployment where several people share one browser.
- The blockr option `storage_draft_ttl` takes the place of `session_draft_ttl`.
  It gives how many days a draft lives after its last write, 7 by default (When a draft goes).
- R reads both options as the app starts, and sends their values with its reply to the once-per-page request ([The storage API](Rewrite-1.6.1#the-once-per-page-request)): the seconds of `storage_drafts`, or `false`, and the days of `storage_draft_ttl`.
  It refuses a value of `storage_drafts` other than `TRUE`, `FALSE` or a number of 0 or more, and a value of `storage_draft_ttl` other than a finite number above 0.
  The plugin writes, lists and deletes no draft before that reply has come.
  Reading the options through `core.blockrOption()` would cost a request of its own, and core could not convert the string that an environment variable gives `storage_drafts`, which is either a logical or a number ([Board options and blockr options](Rewrite-1.1.13#blockr-options)).
- The plugin's `start` follows the board ([Board updates](Rewrite-1.1.2#opening-a-board)).
  The first change since the plugin last checked the board starts a timer of the seconds that `storage_drafts` gives, and the plugin checks the board once the timer runs out.
  Later changes do not restart the timer.
  So a burst of changes costs one check, and a draft is never more than those seconds behind, even while changes keep coming (notes).
  Without a change, no timer runs, unlike today's ticks, so a page that nobody uses does nothing.
- The page mints a draft's id as each board opens, in the plugin's `start`, whether it opens a record, New or a draft, and writes that board's draft under it.
  So a page writes one draft at a time, the draft of the board that it has open.
  Two pages on one record keep their drafts apart, where today's two sessions write the record's one draft in turn.
  A page that opens another board leaves the draft of the board before in place, and the drafts button counts that draft with the others.
- The draft's id is its only key.
  The board's id, the record's key and the URL would not do as keys: two pages on one record share all three, every New opens the board that R sent under the same id, and the URL changes as records open and save.
- The plugin records `core.store.lastUndoStep()` for the board as it opened, once every plugin's `start` has run on it (notes), and again once a save lands ([Board updates](Rewrite-1.1.2#undo)).
  So a board that nobody has changed leaves no draft, whether R sent it or a record held it.
- The board holds unsaved work while the number differs from the one that the plugin recorded.
  A step that undo does not take back, such as a switch of views or a message of the assistant, does not change the number, so it leaves no draft (notes).
- Each time the plugin checks the board, it writes the board's text as the board's draft, if the board holds a block and unsaved work.
  It writes nothing if the draft holds that text already.
  So where another page deleted the draft, as a page without the Web Locks API may (below), the plugin writes it again the next time it checks the board, as long as the board still holds that work (notes).
- If the number is the recorded one again, as after an undo back to the save, the plugin deletes the draft, since no work is unsaved.
  It does the same where the board holds no block, which leaves nothing to restore.
  The save status then says again how long ago the open version was saved.
- The plugin does not record a number for a draft that it restores, since the work that the draft holds is saved nowhere else.
  So the board holds unsaved work, and the work stays in a draft, until a save lands.
  Save then adds a version, since the restored board is no version that the plugin opened or saved ([The storage API](Rewrite-1.6.1#records-and-versions)).
- The plugin also checks the board as the page hides, on `visibilitychange`, since a browser may end a hidden page without warning.
  It checks the board again as the page shows, so that a draft that another page deleted meanwhile comes back once its own page is in use again.
- It also checks the board before it opens another board, whether a record, New or a draft, so that the draft of the board before holds all of its work.
- The save status says "Saved as draft" once a write works, and "Autosave failed" once one fails, as where the browser's storage is full, in place of a toast for each write, as today ([The controls and dialogs](Rewrite-1.6.3#the-controls)).
- Under the load lock, the plugin writes no drafts and leaves out the drafts button, since restoring a draft would open another board, which the lock forbids ([Locked boards and the properties of blocks](Rewrite-1.1.11#three-locks)).

### The drafts button and its dialog

- Each page holds a Web Lock named after its draft's id, from the moment that it mints the id until it opens another board or closes ([Web Locks API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Locks_API)).
  The browser releases a page's locks once the page unloads or ends, a crash included ([Web Locks](https://w3c.github.io/web-locks/#termination-of-locks)).
- The drafts button, such as "2 drafts", counts the drafts of the app whose lock no page holds, which `navigator.locks.query()` reports, and opens the drafts dialog ([The controls and dialogs](Rewrite-1.6.3#the-controls)).
  So it counts the drafts of pages that have closed, and the drafts that any page, this one included, left in place as it opened another board.
  It never counts a draft that an open page still writes.
  The page reads the drafts and the locks again as it shows and as the dialog opens, so that the button also counts a draft whose page closed meanwhile.
- The dialog lists the drafts of every record, not only those of the open record.
  Today's notice lists a record's draft only once that record is open.
- A page without the Web Locks API, which exists only in a secure context, counts and lists every draft of its app but its own, as today's notice lists the drafts of sessions that still run ([R/draft.R#L292-L313](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/draft.R#L292-L313)) (notes).
  There, a second page lists the unsaved work of the first.
  Where the user restores or discards that draft there, the first page writes it again the next time it checks its board, as long as that board still holds the work (above).
- The drafts dialog lists the drafts, the latest first, each with Restore and Discard, as today's does.
  A row names the draft's record by its key, with its owner before it where another user owns it, as the workflows menu names a record ([The controls and dialogs](Rewrite-1.6.3#the-controls)), or else the board's name, and says how long ago the draft was written.
- Restore opens the draft's board with `core.store.open()`, with no reload, and makes the draft's record the open record, with the URL moved to it ([The controls and dialogs](Rewrite-1.6.3#the-url)).
  So Save adds a version to that record, as today, and the URL's `recover` goes ([Records, links and app scripts across the switch](Rewrite-1.6.5#links-made-today)).
- The plugin then checks the board at once, which writes the board as a draft under the id that the page minted as the board opened.
  Once that write has worked, the plugin deletes the draft that it restored, as today's restoring session drops the old draft once its own holds the work.
  So the work stays in a draft throughout, and no two pages write one draft, as they would if the page took the restored draft's id over while the page that wrote it is still open.
- While the plugin saves or opens a board, Restore greys out, as every control that opens a board does, so that a late save never moves the URL to another board ([The controls and dialogs](Rewrite-1.6.3#saving)).
- A draft that does not open leaves the open board as it was, and the plugin tells the user why, as for a record ([The controls and dialogs](Rewrite-1.6.3#opening)).
- Discard deletes the draft, and the dialog closes once no draft is left.

### When a draft goes

- A draft goes once its page saves the board, once the board is back where it opened or was last saved, or holds no block (above), once the user restores or discards it, or once it was last written longer ago than `storage_draft_ttl` gives, 7 days by default.
- As the plugin starts, once R's reply has come, it deletes the drafts of its app that were last written longer ago than that, since no page lists them any more, and no browser deletes them on its own (notes).
  It leaves a draft whose lock a page holds, since that page still holds the work, and would write the draft again only once it checks its board.
- Every draft expires, while today's drafts of records never do.
  A draft here belongs to one board that one page opened, so drafts pile up, as today's drafts of sessions do, which expire for that reason.

### What the browser keeps

- The browser keeps a draft on its own machine, so only that browser can restore it, while today's drafts open on any device (notes).
- In a private window, a draft survives a reload and a crash of R's process or of the page, but goes once the user closes the private windows, since browsers usually delete what private browsing stored then ([Storage quotas and eviction criteria](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria#private_browsing)).
- A browser may delete what a site stored once the device runs short of space ([Storage quotas and eviction criteria](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria#storage_pressure_eviction)).
- Some browsers also delete what a site's script stored once the user has not interacted with the site in seven days of browser use ([Storage quotas and eviction criteria](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria#proactive_eviction)).
  That rule deletes no draft within 7 days, since the user interacted with the site as they made the work that the draft holds.
  A longer `storage_draft_ttl` holds in such a browser only for a user who comes back to the app within every seven days of browser use.
- The plugin does not ask for persistent storage through `navigator.storage.persist()`.
  Persistent storage would keep drafts once the device runs short of space, but a browser may ask the user for it in a prompt ([Storage quotas and eviction criteria](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria#does_browser-stored_data_persist)), which a draft that expires within days does not justify.

## Open questions

None.

<details><summary>Notes for implementers</summary>

On Connect, each of today's draft writes uploads a pin bundle, which Connect deploys as it deploys any content ([R/draft.R#L116-L130](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/draft.R#L116-L130)).
Should drafts in the browser prove too narrow, a backend can hold them again, apart from its records.

Each check that finds unsaved work writes the whole board's text again, not the change alone.
In headless Chromium 148, on an 8-core Xeon D-1537 at 1.7 GHz, writing out a synthetic board and handing it to IndexedDB held the page's main thread this long:

| Board | Text | Main thread |
|---|---|---|
| 99 blocks, as many as the clinical data explorer's board holds | 100 KiB | 3–6 ms |
| 300 blocks | 305 KiB | About 9 ms |
| 300 blocks with 2.5 MiB of the assistant's conversations | 2.5 MiB | 37–66 ms |

So where every keystroke in a block's input is a step, a check after every step makes typing stutter on a board that holds large conversations.
Checks 5 seconds apart cost such a board about 1% of the main thread while changes keep coming, and a crash that ends the page before its next check loses at most 5 seconds of work.
VS Code backs up an unsaved editor one second after a change, but restarts that wait at each change ([workingCopyBackupTracker.ts#L84-L94](https://github.com/microsoft/vscode/blob/3fc6c732c2169dcd4467366be08123c0a7ed419b/src/vs/workbench/services/workingCopy/common/workingCopyBackupTracker.ts#L84-L94), [#L169-L179](https://github.com/microsoft/vscode/blob/3fc6c732c2169dcd4467366be08123c0a7ed419b/src/vs/workbench/services/workingCopy/common/workingCopyBackupTracker.ts#L169-L179)).
Changes less than that wait apart would put such a backup off for as long as they keep coming, so the plugin's timer runs from the first change.
With `0`, the plugin checks the board once the task that took a step has ended, so that the steps of one task cost one check.

Connect serves every content item at a path of the server's one host, under its GUID or a vanity path ([Content settings](https://docs.posit.co/connect/user/content-settings/)), and its dashboard shows content in frames that only the same server may embed ([Embedding and cross-origin access](https://docs.posit.co/connect/admin/security/embedding-cors/)).
So the browser keeps one storage for every content item on a server, since it keeps storage by a page's scheme, host and port, and another app on the same server can read the drafts that this one writes.
That adds little, since a page on the same server can already frame this app and read what it shows while the user has it open.
The plugin keys a draft on the page's path, so that two apps on one server keep their drafts apart, while an app reached both under its GUID and under its vanity path keeps two sets.

The plugin records the number once every plugin's `start` has run on the board, since a `start` may change the board as it opens, as the DAG's gives a position to each block that lacks one ([The DAG's state](Rewrite-1.3.1#starting-on-a-board)).
Recorded before that, the number would differ the first time that the plugin checks the board if such a change takes an undo step, and every page that opened that board would leave a draft.
Today's first tick takes its hash at the session's first flush, before the user can have changed anything ([R/draft.R#L79-L93](https://github.com/BristolMyersSquibb/blockr.session/blob/66d950549a905066a2860c1d39da1cf6cf320bc8/R/draft.R#L79-L93)).

The page draws a draft's id from random bytes, as blockr.core draws its UUIDs, since `crypto.randomUUID()` exists only in a secure context, which a page served over plain HTTP to a host other than localhost lacks ([srcts/store/ids.ts#L107-L111](https://github.com/BristolMyersSquibb/blockr.core/blob/6141ff4d28cf6ed1d782b1c797612dcb1056f36e/srcts/store/ids.ts#L107-L111)).

Every current browser has the Web Locks API, since Chrome 69, Firefox 96 and Safari 15.4, but only in a secure context, as for `crypto.randomUUID()` (above).
A page holds its lock through `navigator.locks.request()`, with a callback whose promise settles only as the page opens another board, and `navigator.locks.query()` gives the locks that the origin's pages hold.
The apps on one origin share one space of lock names, so a lock is named `blockr-storage-draft:` followed by the draft's id.
A hidden or frozen page keeps its lock, so its draft stays out of the other pages' count while the page still holds the work.

Without the Web Locks API, a page that stays hidden while another page deletes its draft writes the draft again only once it shows again or its board changes.
So where the browser closes first, a discarded draft stays discarded, as the user asked in the other page, and a restored one lives on in the copy that the restoring page wrote.

The store never changes a board in place ([State in JS](Rewrite-1#principles)).
So if `core.store.board()` returns the object that the plugin read at its last check, as when the page hides or shows with no change since, the board has not changed.
If that board holds unsaved work, the plugin then only checks that the board's draft is still in the browser, by one read of its id.
Comparing numbers costs nothing that grows with the board, so a check needs `core.store.save()` only to write a draft.
The board object and the store's count of steps ([Board updates](Rewrite-1.1.2#the-store)) would tell that the board took a step, but not that an undo took the step back.
An undo is a step too, with a number of its own.
The board's text would tell that an undo took the step back, but it would also count a step that undo does not take back as unsaved work, as in this case ([blockr.core#989](https://github.com/BristolMyersSquibb/blockr.core/issues/989)):

1. The assistant edits a block.
2. The assistant adds its reply, a step that undo does not take back.
3. The user undoes the edit.

The board's text then differs from the text at the opening by the reply, although undo has nothing left to take back.

IndexedDB has no expiry of its own.
Chromium-based browsers can expire a whole storage bucket, opened with `expires` ([Storage Buckets](https://wicg.github.io/storage-buckets/)), but no other browser has storage buckets, and they exist only in a secure context.
So the plugin deletes expired drafts itself as it starts, through an index on `written`.

</details>
