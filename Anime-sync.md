Connect AniList, MyAnimeList, or both, then send and fetch progress with the four commands below; nothing syncs on its own. Every anime note Library added works with either site, whichever one it came from. Pull updates the notes you already have and adds no new ones. Manga notes don't sync.

Keys and tokens stay in the plugin's settings in your vault and go only to their own service. If you sync or share your `.obsidian` folder, they go with it.

## Connect AniList

1. Open [anilist.co/settings/developer](https://anilist.co/settings/developer) and create a new API client.
2. Give it any name and the redirect URL `https://anilist.co/api/v2/oauth/pin`, then save. AniList shows the client's ID.
3. In Settings → Library → AniList sync, paste the ID into AniList Client ID and click Connect.
4. Approve access in the browser. AniList then shows a token; paste it into AniList access token.
5. Test connection should answer "Connected as" with your AniList name.

If Test connection later says "Token is missing or invalid", click Connect again and paste the new token.

## Connect MyAnimeList

1. Open [myanimelist.net/apiconfig](https://myanimelist.net/apiconfig), create a client, and fill in the form. The redirect URL must be `http://localhost`.
2. In Settings → Library → MyAnimeList sync, paste the Client ID, and the Client Secret too if MyAnimeList shows one for your client.
3. Click Connect and approve access in the browser.
4. The browser then opens an address that starts with `http://localhost/?code=` and fails to load. That is expected: copy the whole address from the address bar and paste it into the window Library opened.

Library says "Connected as" with your MyAnimeList name, and refreshes the MyAnimeList token on its own from then on. If the connection is ever lost, Test connection says so; click Connect again.

## Push and pull

| Command | What it does |
| --- | --- |
| `Push current note to AniList` | Sends the open note's progress, status, and score. |
| `Pull progress from AniList` | Updates your anime notes from your AniList list. |
| `Push current note to MyAnimeList` | Sends the open note's progress, status, and score. |
| `Pull progress from MyAnimeList` | Updates your anime notes from your MyAnimeList list. |

- The status follows the note's progress: full progress is Completed, some episodes watched is Watching, and nothing watched is Planning on AniList and Plan to Watch on MyAnimeList.
- The score is `My Rating`. AniList gets it on a 100-point scale (8.5 becomes 85) and shows it in your own score format; MyAnimeList gets a whole number from 1 to 10. A note without a score leaves the site's score as it is.
- Pull moves progress forward, and a title completed on the site fills the note's progress. It never lowers the progress in a note and never changes `My Rating`.

## Which notes sync

Every note with `Source: anilist` syncs: a note added from AniList has the AniList id in `Source ID`, and a note added from MyAnimeList has `mal:` and the MyAnimeList id. Library finds the other site's entry through AniList, which knows both ids. A title one site doesn't list can't sync there: the push reports "MyAnimeList has no entry for this anime".
