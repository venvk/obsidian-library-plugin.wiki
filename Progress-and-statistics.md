## Series and anime

A series note's header lists the seasons. Open a season to see its episodes, with titles where the source has them, then tick an episode or the whole season as watched and score it from 1 to 10.

- `Progress` counts the ticked episodes, written as `watched/total`.
- A season's score is the average of its rated episodes. A season without rated episodes can take a score of its own.
- `My Rating` is the average of the rated seasons.

Anime works the same way, as one season without episode titles.

A series or an anime is done when its progress is full; there is no `Complete` to switch. A finished one (a series with an `End Year`, an anime that finished airing) then hides its progress. A running series at 100% keeps showing it, since new episodes may come.

Until you tick anything, the first episodes up to the `Progress` count show as watched, so a `Progress` typed by hand carries over.

## Books

Chapters come from an edition's table of contents on Open Library. When none is found, Add chapters in the note header takes a chapter count or one title per line. From then on `Progress` counts chapters instead of pages, and the pages you had read carry over as the same share of chapters.

Without chapters, `Progress` counts pages. Change the first number by hand as you read.

A book is done when its progress is full, and then hides it; there is no `Complete` to switch.

## Movies

A movie is watched or not: turn on `Complete` in the note's properties when you have seen it. Movies have no progress.

## Albums, comics, and games

These have nothing to tick. Edit `Progress` in the note's properties, or turn on `Complete` when you finish. An album counts its tracks, and a comic its issues, volumes, or chapters. A game from RAWG starts at `0/1`; one from Steam or Wikidata has no total, so `Complete` and your score are what count.

Notes from versions before 2.4.1 change once, when Library first opens them after the update: a series, anime, or book with `Complete` turned on gets full progress and loses `Complete`, and a movie's progress becomes `Complete`.

## Your score

`My Rating` is your score from 1 to 10. For series, anime, and books it follows your episode, season, or chapter scores; elsewhere, type it in the note's properties. Refresh never changes it.

## Up next

An eye on a card marks a title you haven't started: not done, no progress yet (the first number of `Progress` is 0), and no score of yours. Up next, at the end of the Library tab, gathers these titles from every category, newest first, and folds and sorts like a category.

In Settings → Library, turn off Up next block to hide it. With Not started in categories turned off, these titles show only in Up next.

## Statistics panel

The panel at the top of the Library tab shows the columns you pick in Settings → Library → Statistics:

- the three highest-rated titles of a category, by your score, or by the IMDb rating while you haven't scored them;
- the three most common values of any property your notes use, such as genres, creators, actors, or a `Shelf` from your [[template|Templates-and-skipped-properties]] (Add top, then pick the property);
- Watch time: the hours you spent on movies, series, and anime, per category.

Watch time multiplies `Runtime` by the episodes you watched; a finished title counts in full. A note without `Runtime` isn't counted and shows up as "without runtime".
