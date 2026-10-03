## Category templates

A template is an ordinary note that new notes of a category start from. Use it for things the sources don't fill: a shelf of your own, tags, or sections you always write.

1. Create the template, for example `Templates/Movie`:

   ```markdown
   ---
   Shelf: watchlist
   tags: [movie]
   ---
   ## Notes

   ## Quotes
   ```

2. In Settings → Library → Categories, open the category with its chevron and enter the template's path in Template, for example `Templates/Movie`. The `.md` ending is optional. Existing notes don't change.

From then on, every note added to the category starts as a copy of the template, properties and text, whether it comes from search, from a Manual category, or from the Steam import. Library then adds its own fields:

- The seven properties Library manages, listed in [[Note properties|Frontmatter-reference]], are always set by Library. The template doesn't need them.
- Fields from the sources, such as `Name`, `Year`, `Genre`, the cover, or the ratings, are written only where the template leaves them empty. Leave them out of the template, or its value ends up in every new note.
- Everything else in the template is copied as it is, including the text under the properties. Template variables such as `{{title}}` and Templater code are copied without being run.
- Pick names the sources don't use. AniList writes `Status` into anime notes, so a `Status` in the template would block it.

Keep templates in a folder named `Templates`, or in a folder or file whose name starts with `_`. Library ignores notes there, so a template never shows up as a card. A template kept anywhere else must not have the category's `Type`.

If the template is moved or deleted, Library shows "Template not found" and creates the note without it.

## Skipped properties

Settings → Library → Skip properties takes the fields that notes should not get from the sources, separated by commas, for example `Cast, Gallery, Trailer`. New notes leave them out, and a refresh doesn't add them. Values already in your notes stay; delete them by hand if you want them gone.

- Capitals don't matter.
- The cover can be listed under either name: with Cover property set to `image`, both `Cover` and `image` skip it.
- The seven properties Library manages can't be skipped: Library needs them.
- Some fields feed features. Without `Runtime` the watch-time chart can't count a title, and without `Seasons` or `Chapters` there is nothing to tick in the note header.

Other property names can't be changed, because refresh, statistics, and sync read them by name. The cover is the one exception; see [[Note properties|Frontmatter-reference]].
