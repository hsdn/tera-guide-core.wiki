The default command is **guide**, but you can change this in your **index.js** file.

All debug messages are output to the Toolbox (Tera-Proxy) console.

Toolbox(/8) | Command description
--- | ---
guide&nbsp;debug&nbsp;g[ui] | Debug settings GUI.
guide&nbsp;debug&nbsp;s | Skills of the boss on/off.
guide&nbsp;debug&nbsp;am | Abnormality applied on you by the boss on/off.
guide&nbsp;debug&nbsp;ae | Abnormality applied on you by the server on/off.
guide&nbsp;debug&nbsp;ab | Abnormality applied on the boss on/off.
guide&nbsp;debug&nbsp;ar | Removing abnormality from you on/off.
guide&nbsp;debug&nbsp;ad | Removing abnormality from the boss on/off.
guide&nbsp;debug&nbsp;h | Health of the boss on/off.
guide&nbsp;debug&nbsp;ns | NPC spawn on/off.
guide&nbsp;debug&nbsp;nd | NPC despawn on/off.
guide&nbsp;debug&nbsp;dm | Dungeon Message on/off.
guide&nbsp;debug&nbsp;qb | Quest Balloon on/off.
guide&nbsp;debug all | **All** debug info (the above options are ignored) on/off.
guide&nbsp;debug&nbsp;chat | Debug info to the Proxy chat in the game on/off.
guide&nbsp;debug&nbsp;status | Status of all debug mode settings.

## Event handler commands
Toolbox(/8) | Command description
--- | ---
guide&nbsp;event&nbsp;g[ui] | Event settings GUI.
guide&nbsp;event&nbsp;[s]tatus | Get information about current loaded guide (ID, events, hooks, etc.).
guide&nbsp;event&nbsp;[l]oad&nbsp;`zone` | Load the guide specified in the `zone` parameter (specifies the dungeon ID from the list of supported). All hooks associated with the guide will be added on load. The **test** value can be specified to read the guide from the **guides/test.js** file ([example file](/hsdn/tera-guide-core/wiki/Test-guide-file)).
guide&nbsp;event&nbsp;[r]eload | Reload the configuration and hooks of the currently loaded guide.
guide&nbsp;event&nbsp;[u]nload | Unload all configuration and remove hooks for the currently loaded guide.
guide&nbsp;event&nbsp;[t]rigger&nbsp;`key` | Execute an event from the loaded guide, where `key` is the event key.
guide&nbsp;event&nbsp;spawn&nbsp;`context` | Create an object (item, sign, etc.), where `context` specifies a record in JSON format.
guide&nbsp;event&nbsp;text&nbsp;`context` | Display a text message in the chat or on the screen, where `context` specifies a record in JSON format.

### Examples
    /8 guide event load 3026
    /8 guide event trigger "s-3026-1000-2153-0"
    /8 guide event text '{"sub_type":"message","message":"My Message"}'
    /8 guide event spawn '{"sub_type":"item","id":"88704","sub_delay":"999999"}'

### GUI preview

![](https://i.imgur.com/zrMlDJp.png)