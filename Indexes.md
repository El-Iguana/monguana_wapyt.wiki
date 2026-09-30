Right-click a collection → **Indexes…** (or press **I** in its tab). The
dialog lists the indexes with their options and sizes, and has a form to
create one.

## Creating

| Field | Example |
|---|---|
| Keys | `{email: 1}`, `{status: 1, placed: -1}`, `{title: 'text'}`, `{loc: '2dsphere'}`, `{id: 'hashed'}`, `{"$**": 1}` |
| Name | Blank generates one |
| TTL seconds | Documents expire this long after the indexed date |
| Partial filter | `{status: 'active'}` |
| Other options | `{collation: {locale: 'en', strength: 2}}` — also `weights`, `default_language`, `language_override`, `wildcardProjection`, `bits`, `min`, `max` |
| Unique, Sparse, Hidden from planner | Checkboxes |

## Editing

Double-click an index, or right-click → **Edit…**. Monguana works out a plan
and shows it before anything changes:

- **In place**: a TTL set or changed, hidden on or off, and unique turned on.
  If existing documents share a key, turning unique on is undone and the first
  few colliding `_id`s are named.
- **Rebuild**: anything else (keys, name, sparse, partial filter, options, a
  TTL removed, unique turned off). Renamed, the new index is built **before**
  the old one is dropped, so the collection is never without it. Under the
  same name (MongoDB cannot rename an index), the old one is dropped first,
  and restored exactly if the new one fails to build.

**Hide / unhide** keeps an index maintained but invisible to the query
planner: a safe way to test dropping it. The `_id_` index cannot be changed.

## On tinymongo

tinymongo indexes are **ascending only**, and it has no TTL, hidden indexes
or collations, so those fields are not shown. Every change is a rebuild.
