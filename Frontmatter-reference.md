Each card is a note, and everything Library knows about a title is in the note's frontmatter. You can edit any of it.

A series note:

```yaml
---
Type: Series
Name: Stranger Things
Year: 2016
End Year: 2025
Season: 5
Genre: ["[[Drama]]", "[[Horror]]"]
Creator: ["[[The Duffer Brothers]]"]
Cast: ["[[Winona Ryder]]", "[[David Harbour]]"]
Rating IMDB: 8.7
Rating RT: 91
Runtime: 42
My Rating: 9
Cover: https://m.media-amazon.com/images/...
URL: https://www.imdb.com/title/tt4574334/
Trailer: https://www.youtube.com/watch?v=b9EkMc79ZSU
Gallery: ["https://image.tmdb.org/t/p/w780/56v2KjBlU4XaOv9rVYEQypROD7P.jpg"]
Seasons:
  - name: Season 1
    episodes: 8
    rating: 8.0
    episode_list:
      - title: "Chapter One: The Vanishing of Will Byers"
        watched: true
        my_rating: 9
      # ...7 more episodes
Progress: 8/42
Date: 01.03.2026
Source: omdb
Source ID: tt4574334
---
```

## Properties Library manages

| Property | Meaning |
| --- | --- |
| `Type` | The category the note belongs to. It must equal the category's Type value. |
| `Progress` | `watched/total`: episodes, chapters, pages, tracks, or issues; see [Progress and statistics](Progress-and-statistics). Movies have none. |
| `Complete` | `true` once you finish a movie, an album, a comic, or a game. Series, anime, and books have none: they are done when their progress is full. |
| `My Rating` | Your score from 1 to 10. With rated episodes, seasons, or chapters, their average. |
| `Date` | The day you added the note, as `dd.mm.yyyy`. Sorting by date uses it. |
| `Source` | The source family that filled the note. |
| `Source ID` | The title's id at that source. Refresh and sync use it. |

Renaming or removing one of these breaks refresh, statistics, or sync for that note.

## Properties from the sources

| Property | Content | Notes that have it |
| --- | --- | --- |
| `Name` | The title | all |
| `Year` | The first year | all |
| `End Year` | The last year of a finished series | series |
| `Genre` | Links to genres | all |
| `Creator` | Links to the director or writer, authors, developers, studios, the artist, or a comic's writers, artists, or publisher | all |
| `Cast` | Links to the top-billed actors | movies, series |
| `Cover` | An image address, or an image in your vault | all |
| `URL` | The title's page at its source | all but books |
| `Rating IMDB`, `Rating RT` | IMDb rating, Rotten Tomatoes score in % | movies, series |
| `Rating RAWG`, `Rating MC` | RAWG rating, Metacritic score | games |
| `Rating AniList`, `Rating MAL` | AniList score; MyAnimeList score for notes added from MyAnimeList | anime |
| `Runtime` | Minutes; for series and anime, one episode | movies, series, anime |
| `Season` | The number of seasons | series |
| `Seasons` | Seasons and their episodes, as in the example. A season's `rating` is the source's score; `watched` and `my_rating` are yours | series, anime |
| `Chapters` | Chapters, with the same `title`, `watched`, and `my_rating` | books |
| `ISBN` | The ISBN | books |
| `Trailer` | A trailer link | movies, series, anime, games |
| `Gallery` | Still images | movies, series, anime, games |
| `Status` | Release status, such as `FINISHED` | anime |
| `Playtime` | Hours played, from the Steam import | games |

Settings → Library → Skip properties keeps any of these out of notes; see [[Templates and skipped properties|Templates-and-skipped-properties]].

## Source and Source ID

| Category | `Source` | `Source ID` |
| --- | --- | --- |
| Movies, series | `omdb` | The IMDb id, such as `tt4574334` |
| Books | `books` | An Open Library work, such as `/works/OL45883W`, or a Google Books volume id |
| Games | `games` | `steam:` and the Steam app id, a Wikidata item such as `Q20060917`, or a RAWG id |
| Comics | `comics` | A Wikidata item, `manga:` and an AniList id, or a Comic Vine id |
| Anime | `anilist` | The AniList id, or `mal:` and the MyAnimeList id |
| Music | `deezer` | The Deezer album id |

Notes from older versions can have another `Source`, such as `rawg` or `steam`. They still refresh, because Library tells sources apart by the shape of `Source ID`.

## Links

`Genre`, `Creator`, and `Cast` hold internal links, so the note of a genre or a person lists its titles in backlinks and the graph. Names you type by hand become links the next time the note changes. `Rebuild graph links` converts the whole library at once.

## Cover

Settings → Library → Cover property renames the cover field, for example to `image` if you already use that name. Notes keep working after a rename, because Library also reads `Cover` and `Image`. A cover can be an image address, or an image in your vault written as a path or an internal link.

## Refresh

Library fetches a note again:

- when you open it, at most once every 5 minutes;
- when you run `Refresh metadata for current note`, or `Refresh metadata of all notes`, which goes through the library one note at a time;
- once after a plugin update or after you add or change a key, to fill in fields that are new.

A refresh fills only empty fields, so values you edited stay. The source ratings (`Rating IMDB`, `Rating RT`, `Rating MC`, `Rating RAWG`, `Rating AniList`, `Rating MAL`) are updated to their current value; `My Rating` is never touched. A refresh also updates the episode total in `Progress` (movies have no progress) and adds new seasons and episode titles. Fields in Skip properties are never added.

A note from RAWG, Comic Vine, or Google Books refreshes only while that service's key is set.
