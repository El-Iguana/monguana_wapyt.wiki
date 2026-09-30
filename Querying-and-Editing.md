Double-click a collection (or right-click → **Open in new tab**) to open it
in a tab. Open as many as you like, several on the same collection; each tab
keeps its own query, page and view.

## Views

- **Table.** Columns are the union of every field on the page. Clicking a
  header sorts **on the server**, not just the page on screen. Drag a column's
  edge to resize it, or its header to move it. Each cell shows its BSON type
  as an icon.
- **JSON.** The page as Extended JSON.
- **Tree.** Documents as expandable trees; it caps depth and size, and says
  when it does.

The column layout, and which view you last used, are remembered per
collection for your account, on any browser.

## Query modes

The dropdown at the left of the query bar:

| Mode | What it does |
|---|---|
| `find` | Filter, sort and projection. |
| `aggregate` | A pipeline; see [Aggregation](Aggregation). |
| `updateOne`, `updateMany` | A filter and an update. **Preview** shows how many documents match and the first 20; nothing changes until you confirm. |
| `deleteOne`, `deleteMany` | The same, for deletes. An empty filter needs an extra confirmation. |

## Query syntax

The boxes read **mongo shell syntax**, and Extended JSON:

```js
{status: 'paid', total: {$gte: NumberDecimal("100")}, placed: {$gte: ISODate("2026-01-01")}}
{_id: ObjectId("65a1b2c3d4e5f60718293a4b")}
{name: /^ad/i}                    // regex literals, and comments
{key: UUID("12345678-1234-5678-1234-567812345678")}
```

Unquoted and dotted keys, single quotes and trailing commas all work. What the
viewer shows pastes straight back with its types. Errors point at the line and
column.

Every box is a code editor with highlighting, bracket matching and
completions for operators, BSON helpers and the collection's own field paths.

## Paging, counting, explaining

- **Pagination** with first/last and jump-to-page; 50 per page by default.
- The total is counted with a 5-second limit. Past it, an unfiltered view
  shows the collection's estimated size and a filtered one says the total is
  unknown; **Count** counts in full.
- **Explain** shows which index a query uses and how many documents it
  examined (MongoDB only).

## The query builder

**Builder** opens conditions as rows (field, operator, value type, value)
joined with AND or OR, with a live preview of the filter. Each value is
written as its type: a date as `ISODate`, an id as `ObjectId`, and a zip code
stays a string. The type defaults to the one the field was sampled with.
**Apply** writes the filter into the filter box.

## Fields

**Fields** samples the collection and lists every field path with its types.
Add one to the filter, the sort or the projection with a click; double-click
adds it to the filter.

## Documents

- **Insert** one document, or an array of them.
- **Edit** opens the whole document, even under a projection, and saves the
  whole document, so a field you delete in the editor is really deleted. The
  `_id` cannot change; **Clone** makes a copy to edit instead.
- **Delete** one document, or select rows for **bulk delete** or a **bulk
  update** with any update operators.

The editor shows every type in shell syntax (`NumberLong("5")`, `1.0` for a
double), so saving keeps it: a small 64-bit integer does not come back as a
32-bit one.

## Keyboard

See [Keyboard Shortcuts](Keyboard-Shortcuts).
