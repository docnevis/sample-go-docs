# HTTP API

Every HTTP route the server exposes, and the Note resource the routes exchange.

## Conventions

Request and response bodies are JSON. Each note is serialized with the keys `id`, `title`, `body`, `tags`, `pinned`, `created_at` and `updated_at`. Timestamps are stored in UTC.

Every request passes through two middleware layers that wrap the router: `logRequests` logs each request to the server's `slog` logger, and `recoverPanics` handles panics raised by a handler. If no logger is passed to `New`, log output is discarded.

All handler errors go through `writeError`. Errors created with `badRequest` produce a 400 Bad Request. These include malformed query parameters and a PATCH body that changes nothing. Field validation failures are `ValidationError` values. Each one names a field and a message, and its text has the form `field: message`, for example `title: must not be empty`. A missing note is reported with `ErrNotFound` ("note not found").

Input is normalized before it is validated:

- **Title:** runs of whitespace collapse to single spaces and the ends are trimmed. The result must not be empty and can be at most `MaxTitleLength` (200) characters.
- **Body:** stored as sent. It must be valid UTF-8 and at most `MaxBodyLength` (65536) bytes.
- **Tags:** each tag is trimmed, lowercased and stripped of a leading `#`. Empty tags are dropped. Each remaining tag must match `^[a-z0-9][a-z0-9_-]{0,31}$`. The list is then sorted and deduplicated, and can hold at most `MaxTags` (20) tags.

`GET /notes` accepts these query parameters:

- `tag`: only return notes with this tag. The value is normalized the same way as stored tags, so `#Work` matches `work`.
- `q`: free-text search. The query is lowercased and split on whitespace. A note matches only if every term appears in its title or body, ignoring case.
- `sort`: sort order. The value is lowercased before use.
- `pinned`: filter by pinned state. Accepts any value Go's `strconv.ParseBool` understands (`true`, `false`, `1`, `0`, …). Any other value returns 400 with `query parameter "pinned" must be true or false`.
- `offset`, `limit`: integers used for pagination. If omitted, they default to 0. Values that are not integers return 400 with `query parameter "offset" must be an integer` (or `"limit"`).

## Routes

<!-- docnevis:begin id=api-api-route -->
| Method | Path | Handler | Description |
| --- | --- | --- | --- |
| DELETE | /notes/{id} | handleDeleteNote | Deletes the note with the given id and returns 204 No Content. |
| GET | /healthz | handleHealth | Liveness probe that returns 200 with a status of ok while the process can serve requests. |
| GET | /labels | handleListTags | Returns all tags as a JSON object with a "tags" key and 200 OK. |
| GET | /notes | handleListNotes | Lists notes, filtered by the tag, q, sort, pinned, offset, and limit query parameters, and returns 200 OK; invalid offset, limit, or pinned values produce an error response. |
| GET | /notes/count | handleCountNotes | Returns {"count": n} with the number of notes matching the same filters as GET /notes, returning 200 or 400 for invalid query parameters. |
| GET | /notes/pinned | handlePinnedNotes | Lists only pinned notes as a page with HTTP 200. |
| GET | /notes/{id} | handleGetNote | Returns the note with the given id as JSON with 200 OK. |
| GET | /notes/{id}/tags | handleNoteTags | Returns the tags of the note with the given id as JSON with HTTP 200, or an error status if the note is not found. |
| GET | /version | handleVersion | Returns the service version string as JSON with HTTP 200. |
| PATCH | /notes/{id} | handleUpdateNote | Applies a JSON patch to the note with the given id and returns 200 OK with the updated note; a body that changes no fields produces a 400 Bad Request error. |
| POST | /notes | handleCreateNote | Creates a note from the JSON request body and returns 201 Created with a Location header pointing to the new note. |
<!-- docnevis:end -->

## Note resource

<!-- docnevis:begin id=api-note-field -->
| Field | JSON name | Go type | Validation |
| --- | --- | --- | --- |
| `Body` | body | string | At most 65536 bytes (MaxBodyLength); must be valid UTF-8. |
| `CreatedAt` | created_at | time.Time | none |
| `ID` | id | string | none |
| `Pinned` | pinned | bool | none |
| `Tags` | tags | []string | Each tag must match ^[a-z0-9][a-z0-9_-]{0,31}$ after normalization; at most 20 tags (MaxTags); empty tags are dropped and duplicates removed. |
| `Title` | title | string | Must not be empty after whitespace normalization; at most 200 characters (MaxTitleLength). |
| `UpdatedAt` | updated_at | time.Time | none |
<!-- docnevis:end -->

## Examples

In these examples, `<id>` and the timestamps stand in for values the server generates.

**Create a note.** The server normalizes the title and tags:

```http
POST /notes
Content-Type: application/json

{"title": " Weekly review ", "body": "Plan next sprint", "tags": ["#Work", "work", "planning"]}
```

```http
HTTP/1.1 201 Created
Location: /notes/<id>
Content-Type: application/json

{"id": "<id>", "title": "Weekly review", "body": "Plan next sprint", "tags": ["planning", "work"], "pinned": false, "created_at": "2026-11-05T09:00:00Z", "updated_at": "2026-11-05T09:00:00Z"}
```

**Partially update a note.** Only the fields in the body change, and `updated_at` is set to the current time:

```http
PATCH /notes/<id>
Content-Type: application/json

{"pinned": true}
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id": "<id>", "title": "Weekly review", "body": "Plan next sprint", "tags": ["planning", "work"], "pinned": true, "created_at": "2026-11-05T09:00:00Z", "updated_at": "2026-11-05T09:30:00Z"}
```

A PATCH body that sets no fields, such as `{}`, returns 400 Bad Request with the message `request body must change at least one field`.

**Validation error.** A title that is only whitespace becomes empty after normalization, so the request fails with a `ValidationError` reported as `title: must not be empty`:

```http
POST /notes
Content-Type: application/json

{"title": " ", "tags": ["ok"]}
```

In the same way, a tag such as `"bad tag!"` is rejected with `tags: invalid tag "bad tag!"`.

**Delete a note:**

```http
DELETE /notes/<id>
```

```http
HTTP/1.1 204 No Content
```
