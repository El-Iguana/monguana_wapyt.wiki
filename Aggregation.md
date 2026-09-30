Choose **aggregate** in a collection tab's mode dropdown. The pipeline shows
in one of two forms, switched with **Stages | Raw** at any time:

- **Stages:** a card per stage, each with its own editor. A card can be
  moved, disabled, removed, or **run to here** to see the output up to that
  stage. The stage list offers each operator with a template.
- **Raw:** the pipeline as text, `[{$match: …}, {$group: …}]`.

The raw text is what runs; the cards are another view of it. A disabled stage
stays in the text as a `/* off: … */` comment.

**Ctrl+Enter** runs the pipeline from anywhere in the tab. Results are capped
at 1,000 documents, and the query has a 30-second limit on the server.

## Read-only by design

`$out` and `$merge` are refused at any depth, including inside `$lookup` and
`$facet`, as is server-side JavaScript (`$where`, `$function`,
`$accumulator`). Use the update and delete modes to change data.

## On tinymongo

tinymongo runs `$match`, `$sort`, `$skip`, `$limit`, `$count`, `$project`,
`$set`/`$addFields`, `$unset` and `$group` (with `$sum`, `$avg`, `$min`,
`$max`, `$first`, `$last`, `$push`, `$addToSet`). Any other stage is refused
with tinymongo's own message.
