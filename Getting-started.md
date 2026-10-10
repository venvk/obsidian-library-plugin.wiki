## Install

In Obsidian, open Settings → Community plugins → Browse, search for Library, then install and enable it. Library needs Obsidian 1.8.7 or later and works on desktop and mobile.

To install by hand, download `main.js`, `manifest.json`, and `styles.css` from the [latest release](https://github.com/Kigrok/obsidian-library-plugin/releases/latest), put them in `.obsidian/plugins/library/` inside your vault, and enable Library in Settings → Community plugins.

## Add a title

Open the Library tab with the library icon in the ribbon or the `Open Library` command. Press + at the top of the tab, or run `Add content`. The list shows your categories, then each kind of title you have no category for yet, marked "new category". Pick one and type at least two letters of a title. The kind decides where search looks; see [[Sources and API keys|Sources-and-API-keys]].

- Movies, series, games, and comics can be found by their title in another language: `унесённые призраками` finds Spirited Away.
- For movies and series, a year after the title picks between films that share a name: `dune 1984`.

Picking a title that is already in your library opens its note instead of making a second one. The check compares the `URL` property, which book notes don't have, so a book can be added twice.

The new note opens with its cover and properties filled in. All of it is in the note's frontmatter, so you can change any property by hand; see [[Note properties|Frontmatter-reference]].

The first title of a kind creates its category, named in your interface language, with a folder inside the library folder: `Library/Movies`, `Library/Books`, and so on. Manual makes a note with the title you type and no source; you fill in the rest.

## Categories and folders

Settings → Library → Categories lists your categories.

- Library folder: where new categories get their folders, `Library` by default. Change it, and the categories inside it move along.
- Add category makes a category by hand, for example a second one of the same kind.
- The chevron next to a category opens three more settings:
  - Type value: a note belongs to the category whose Type value equals its `Type` property, capitals included. The default follows the kind (`Movie`, `Series`, `Book`, `Comic`, `Game`, `Music`, `Anime`, `Manual`). Change it if your notes already use another word.
  - Folder: where new notes of the category go. Left empty, notes go to the vault root.
  - Template: a note that new notes of the category start from. See [[Templates and skipped properties|Templates-and-skipped-properties]].

When the library folder or a category's folder changes, Library counts the category's notes in the old folder and asks before moving them; subfolders move along, and a note whose new place is taken stays where it is. Old folders left empty go to the trash. Membership follows `Type`, not the folder, so notes you keep elsewhere stay in their category.

## The Library tab

Each category is a grid of cover cards. A card shows the title, creator, year, ratings, and a progress bar.

- Sort a category by name, year, rating, or the date you added it. The choice is remembered.
- Fold a category with its arrow. A folded category shows one row that scrolls sideways.
- The chips at the top jump to a category, and the search button opens any library note.

The eye on a cover, Up next, and the statistics panel are explained in [[Progress and statistics|Progress-and-statistics]].

## The note header

A library note shows a header above its text: the cover, creator, cast, years, genres, ratings, runtime, and your progress. Depending on the source it also has a trailer, a row of stills (click one to enlarge it), and the list of seasons or chapters to tick. The header is drawn on screen, and the text of the note stays as you wrote it.

Movie, series, anime, game, and book notes also show a row of similar titles you don't have yet. Click a cover to add the title. Settings → Library → Show recommendations hides the row.

Share in the header draws a card image with the cover, title, year, genres, cast, ratings, and your score. On desktop the image goes to the clipboard and the network you pick opens with a caption, ready for you to paste the image. On mobile the system share sheet gets the image. You can also copy the image or the caption, or save the image to the vault.
