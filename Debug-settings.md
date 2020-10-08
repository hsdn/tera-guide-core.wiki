The default command is **guide**, but you can change this in your **index.js** file.

All debug messages are output to the Toolbox (Tera-Proxy) console.

Toolbox(/8) | Command description
--- | ---
guide&nbsp;debug&nbsp;s | Displaying information about the skills of the boss on/off.
guide&nbsp;debug&nbsp;am | Displaying info about the abnormality applied on you by the boss on/off.
guide&nbsp;debug&nbsp;ae | Displaying info about the abnormality applied on you by the server on/off.
guide&nbsp;debug&nbsp;ab | Displaying info about the abnormality applied on the boss on/off.
guide&nbsp;debug&nbsp;ar | Displaying info about removing abnormality from you on/off.
guide&nbsp;debug&nbsp;ad | Displaying info about removing abnormality from the boss on/off.
guide&nbsp;debug&nbsp;h | Displaying info about the health of the boss on/off.
guide&nbsp;debug&nbsp;ns | Displaying info about the NPC spawn on/off.
guide&nbsp;debug&nbsp;nd | Displaying info about the NPC despawn on/off.
guide&nbsp;debug&nbsp;dm | Displaying info about the Dungeon Message on/off.
guide&nbsp;debug&nbsp;qb | Displaying info about the Quest Balloon on/off.
guide&nbsp;debug all | Displaying of **all** debug info (the above options are ignored) on/off.
guide&nbsp;debug&nbsp;chat | Displaying debug info to the Proxy chat in the game on/off.
guide&nbsp;debug&nbsp;status | Display the status of all debug mode settings.

## Event handler commands
Toolbox(/8) | Command description
--- | ---
guide&nbsp;event&nbsp;load&nbsp;`zone` | Load the guide specified in the `zone` parameter (specifies the dungeon id from the list of supported). The **test** value can be specified to read the guide from the *guides/test.js * file ([example file](/hsdn/tera-guide-core/wiki/Test-guide-file)). All hooks associated with the guide will be added on upload.
guide&nbsp;event&nbsp;reload | Reload the configuration and hooks of the currently loaded guide.
guide&nbsp;event&nbsp;unload | Unload all configuration and remove hooks for the currently loaded guide.
guide&nbsp;event&nbsp;trigger&nbsp;`key` | Execute an event from the loaded guide, where `key` is the event key.
guide&nbsp;event&nbsp;spawn&nbsp;`context` | Create an object (item, sign, etc.), where `context` specifies a record in JSON format.
guide&nbsp;event&nbsp;text&nbsp;`context` | Display a text message in the chat or on the screen, where `context` specifies a record in JSON format.

### Examples
    /8 guide event load 3026
    /8 guide event trigger "s-3026-1000-2153-0"
    /8 guide event text '{"sub_type":"message","message":"My Message"}'
    /8 guide event spawn '{"sub_type":"item","id":"88704","sub_delay":"999999"}'
