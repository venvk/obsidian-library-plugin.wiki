Each category searches these sources:

| Category | Sources |
| --- | --- |
| Movies, series | Cinemeta, Wikidata |
| Books | Open Library |
| Games | Steam, Wikidata |
| Comics | Wikidata; AniList for manga, manhwa, and light novels |
| Anime | AniList |
| Music | Deezer |

A key adds a service or data:

| Key | For | Adds |
| --- | --- | --- |
| [OMDb](#omdb) | Movies, series | OMDb results, listed first, with Rotten Tomatoes scores |
| [TMDB](#tmdb) | Movies, series | Season ratings, more stills and trailers, and its own recommendations |
| [Google Books](#google-books) | Books | Google Books results, listed first |
| [RAWG](#rawg) | Games | RAWG results, listed first, with its rating, the Metacritic score, screenshots, covers for games not on Steam, and its own recommendations |
| [Comic Vine](#comic-vine) | Comics | Comic Vine results, listed first, with covers and issue counts |
| [Twitch](#twitch-for-game-trailers) | Games | A YouTube trailer from IGDB for nearly every game |
| MyAnimeList Client ID | Anime | MyAnimeList results, listed first, and sync; see [Anime sync](Anime-sync) |
| Steam Web API key | Games | Import of the games you own; see [Steam library import](Steam-library-import) |

Keys go in Settings → Library → API keys; the MyAnimeList Client ID goes in Settings → Library → MyAnimeList sync. Keys and tokens stay in the plugin's settings in your vault and go only to their own service. If you sync or share your `.obsidian` folder, they go with it.

A note from RAWG, Comic Vine, or Google Books refreshes only while that service's key is set.

## OMDb

Get a free key at [omdbapi.com/apikey.aspx](https://www.omdbapi.com/apikey.aspx); OMDb emails it with a link you open once to activate it. Paste it into OMDb API key.

A free key allows 1,000 requests a day. When OMDb reports the limit, Library uses Cinemeta for the next hour.

## TMDB

Create a free account at [themoviedb.org](https://www.themoviedb.org/), then request an API key under [Settings → API](https://www.themoviedb.org/settings/api). Paste the short API Key, not the long Read Access Token, into TMDB API key.

## Google Books

1. In the [Google Cloud console](https://console.cloud.google.com/apis/library/books.googleapis.com), create a project.
2. Enable the Books API.
3. Create an API key under Credentials.
4. Paste it into Google Books API key.

Google's keyless quota is shared by everyone and is usually used up, so Library searches Google Books only with a key.

## RAWG

Create an account at [rawg.io](https://rawg.io/) and get a key at [rawg.io/apidocs](https://rawg.io/apidocs). Paste it into RAWG API key.

Its recommendations are the rest of the series and the top games of the same genre.

## Comic Vine

Sign in at [comicvine.gamespot.com/api](https://comicvine.gamespot.com/api/) to see your key. Paste it into Comic Vine API key.

## Twitch, for game trailers

Game trailers come from IGDB, which signs in with a Twitch application.

1. At [dev.twitch.tv/console/apps](https://dev.twitch.tv/console/apps), register an application with the OAuth redirect URL `http://localhost`.
2. Copy its Client ID, and click New Secret for the Client Secret.
3. Paste both into Twitch Client ID and Twitch Client Secret.
