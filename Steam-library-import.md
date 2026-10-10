`Import Steam library` adds a note for every game you own on Steam, with the hours you played in `Playtime`. The notes go to your Games category, made with the first game if you have none.

A game you added earlier from RAWG, or from Wikidata without a Steam page, gets a second note from the import; see the end of this page.

1. Get a Steam Web API key at [steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey). Steam asks for a domain name; any name works, such as `localhost`.
2. In Settings → Library → API keys, paste the key into Steam Web API key, and fill in Steam profile with your SteamID64, your profile address, or your custom profile name. Both stay in the plugin's settings in your vault and go only to Steam's Web API (`api.steampowered.com`). If you sync or share your `.obsidian` folder, they go with it.
3. On Steam, open your profile → Edit Profile → Privacy Settings and set Game details to Public.
4. Run `Import Steam library` from the command palette.

Library adds the games one by one, a couple of seconds apart, so a large library takes a few minutes. New notes start from the Games category's template, if it has one.

Run the import again whenever you like: it adds the games you bought since and updates `Playtime` in the notes it finds.

The import finds a game's note by its Steam store address in `URL`, which notes added from Steam search have too. A game you added from RAWG, or from Wikidata without a Steam page, has another `URL`, so the import makes a second note for it, and `Find & remove duplicates` won't pair them either. Delete the one you don't want.
