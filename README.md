# The Hunt

RuneLite plugin for the team-based clan minigame "The Hunt".

## Features

- Automatic Screenshot Capture on item collection and upload in a Discord webhook compatible format.
    - Privacy focused: screenshots hide DMs, and game chat. Can be toggled off for all you mad-lads out there.
    - Unlike other bingo plugins, only takes screenshots whenever a specific drop is received, not on every item drop
      from a given boss.
- Configurable Webhook URLs.
  - Supports Discord Webhooks, and the recommended [The Hunt Bot](https://github.com/GedasFX/the-hunt-bot).

## Setup (For Users)

Before users can participate in the event, you must provide them with 2 URLs in the plugin configuration:

### Configuration URL

The URL to fetch the event configuration from.

**Minimal Example (static)**:

If you want to just get going with the event without needing to set up a server, you can just create a static JSON file
with the following structure, and then put it there anywhere that hosts static content,
e.g. [Pastebin](https://pastebin.com/).

> [!NOTE]  
> When using Pastebin, make sure to set the paste to "Unlisted" or "Public" so that it can be accessed by the plugin.
>
> Make sure to use the `raw` link to get the correct URL. Example: https://pastebin.com/raw/fWhpph3z

```json
{
  "sources": [
    { 
      "source": "BOSS_NAME",
      "items": [
        { "name": "ITEM_1" },
        { "name": "ITEM_2_WITH_POINTS", "points": 20 }
      ]
    },
    {
      "source": "General Graardor",
      "items": [
        { "name": "Bandos chestplate" },
        { "name": "Godsword shard 1" }
      ]
    }
  ]
}
```

**Full Example (dynamic)**:

> [!IMPORTANT]  
> This should only be used for servers which can serve dynamic content. You will have to host one yourself.

```json
{
  "sources": [
    { 
      "source": "BOSS_NAME",
      "items": [
        { "name": "ITEM_1" },
        { "name": "ITEM_2_WITH_POINTS", "points": 20 },
        { "name": "ITEM_2_WITH_COUNT_HOW_MANY_PLAYER_OBTAINED", "dynamic": { "countPlayer": 1 } },
        { "name": "ITEM_2_WITH_COUNT_HOW_MANY_TEAM_OBTAINED", "dynamic": { "countTeam": 1 } }
      ]
    },
    {
      "source": "General Graardor",
      "items": [
        { "name": "Bandos chestplate", "dynamic": { "countPlayer": 0, "countTeam": 1 } },
        { "name": "Godsword shard 1", "dynamic": { "countPlayer": 1 } },
        { "name": "Godsword shard 2", "dynamic": { "countTeam": 1 } },
        { "name": "Godsword shard 3", "dynamic": { } }
      ]
    }
  ]
}
```

- In the `items` only the `name` field is required, but you can also specify:
  - `points` to show how many points an item is worth;
  - `dynamic` to specify dynamic content (not needed for static contexts like pastebin):
    - `countPlayer` to show how many of that item the player has obtained;
    - `countTeam` to show how many of that item the team has obtained.

### Webhook URL

The URL to send the collected data to.

> [!NOTE]  
> If you are not interested in any advanced features, you can just put a discord webhook URL here, and the plugin will
> work out of the box, sending screenshots and item data to Discord.

> [!TIP]  
> When using [The Hunt Bot](a), users should put the URL they get after clicking the `Register` button on the
> bot's announcement message (created from `/competitions create-registration`), or from running
> `/competitions register`.


This URL should accept POST requests with multipart/form-data in the format [discord webhooks expect](https://discord.com/developers/docs/resources/webhook#execute-webhook):

```
--boundary
Content-Disposition: form-data; name="payload_json"
Content-Type: application/json

{
  "username": "LOGGED_IN_USERNAME",
  "content": "**Source**: SOURCE_NAME\n**Item**: ITEM_NAME",
}
--boundary
Content-Disposition: form-data; name="files[0]"; filename="myfilename.png"
Content-Type: image/png

[image bytes]
--boundary--
```

This endpoint will be triggered whenever the player receives any registered item from all configured sources.