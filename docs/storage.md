# Storage backends

The Store interface and its in-memory and file-backed implementations.

## How storage works

`Store` is the interface between the rest of the application and persistence. It defines six operations: `Create`, `Get`, `Update`, `Delete`, `List` and `Tags`. Each one takes a `context.Context`. Two backends implement it: `Memory` and `File`.

**Memory.** `NewMemory` returns a store that keeps notes in a map. A `sync.RWMutex` guards the map: reads take the read lock and writes take the write lock, so a single `Memory` is safe to use from multiple goroutines. Every method checks `ctx.Err()` before doing any work. Returned notes are clones, so callers can't change stored state by accident. `Options` lets you inject the clock (`Now`) and the ID generator (`NewID`). They default to `time.Now` and `RandomID`.

**File.** `OpenFile` builds a `Memory` store and fills it from a JSON file at the given path. If the file doesn't exist, the store starts empty. When the file is loaded, the store checks that:

- the file's `version` matches `FileFormatVersion`
- every note has a unique, non-empty ID
- every note passes validation again through `note.New`

If any check fails, `OpenFile` returns an error wrapping `ErrCorrupt`.

After that, the in-memory copy serves all reads (`Get`, `List`, `Tags`). Writes (`Create`, `Update`, `Delete`) are serialized by a separate `writeMu`. Each write changes the in-memory store and then rewrites the whole file immediately.

The rewrite works like this:

1. Encode the full sorted snapshot as indented JSON.
2. Create the parent directory if it's missing.
3. Write the JSON to a temporary file in the same directory.
4. Call `Sync` on the temporary file, then close it.
5. `os.Rename` it over the target path.

Readers of the file therefore see either the old contents or the new contents, never a partial write. If writing to disk fails, the in-memory change is rolled back: a created note is removed, and an updated or deleted note is restored. The caller then gets the error.

## Backends

<!-- docnevis:begin id=storage-store-backend -->
| Name | Constructor | Persistence | Description |
| --- | --- | --- | --- |
| `File` | OpenFile | JSON file on disk, written atomically via a temporary file and rename; reads are served from an in-memory Memory store loaded at open. | A file-backed note store that keeps notes in memory and writes the full set to disk after every change. |
| `Memory` | NewMemory | in memory | In-memory implementation of the note store that creates, reads, updates, deletes, lists, and tags notes behind a read-write mutex. |
| `Store` | none | none | Interface defining the operations to create, get, update, delete, list, and count tags for notes. |
<!-- docnevis:end -->

## Adding a backend

A new backend is a type that implements all six `Store` methods with the same signatures:

- `Create`: build a note from a `note.Draft` and return it.
- `Get`: return the note with the given ID, or `note.ErrNotFound`.
- `Update`: apply a `note.Patch`, or return `note.ErrNotFound`.
- `Delete`: remove the note with the given ID, or return `note.ErrNotFound`.
- `List`: run `Query.Normalize` on the query, filter and sort the notes, and return a `Page` with `Total`, `Offset` and `Limit` set.
- `Tags`: return a `TagCount` for each tag, sorted by count descending, then by tag name.

The new backend should behave like the existing ones. It should:

- return an error from `ctx.Err()` when the context is already cancelled
- be safe for concurrent use
- return copies of notes rather than references to stored state

To check at compile time that a type satisfies the interface, use the same pattern as `file.go`, for example `var _ Store = (*File)(nil)`.

Another option is to wrap a `Memory` store, as `File` does: reads go to `Memory`, and each write is persisted after the in-memory change, with rollback if persisting fails.
