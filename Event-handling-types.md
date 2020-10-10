Several types of event handling are available, allowing you to specify certain actions in the guide script as a reaction to a registered dungeon event (hook). For each individual type of handlers, it is possible to specify additional parameters to customize the processing behavior. Below is a table of all types of handlers and parameters.

Read more about event handling [here](https://github.com/hsdn/tera-guide-core/wiki/How-to-make-a-guide).

## Delay events

There is a possibility of specifying a time pause, allowing to postpone (delay) the execution of events. To specify the time delay, **for all types** of event, you can specify an optional parameter **`delay`**, the value of which is a number in milliseconds.

Example:
```
{ type: "text", sub_type: "message", message: "Text", message_RU: "Сообщение", delay: 3000 }
```

## Events filtering by game classes

To bind a specific event to the required playable character class, the optional **`class_position`** parameter is used, in the value of which the following words are allowed: _tank, dps, heal, priest, mystic, lancer_. If this parameter is specified, the event will be executed only for the specified game class of the player.

Example:
```
{ type: "text", sub_type: "message", message: "Clense", message_RU: "Клинс", class_position: "heal" }
```

## Binding point (entity)

A special object containing the entity of data about the NPC or player placed on the map. The entity is used for bind to coordinates of the boss, NPC, animation, etc. The definition and transfer of this entity to the spawn function occurs automatically when the event handler is called. If the handler was called from within the context of a function called with a handler of type **func**, entity transfer occurs automatically by writing and reading the **ent** variable (which is not required in the arguments).

## Available event types

### Displaying messages

**Important!** The required parameter **`message`** is used to specify the text of messages. Simultaneous setting of several message texts in different languages is allowed. For this, the specify keys in the **`message_LANG`** format (where `LANG` is the ISO language code) can be used, for example: `message_RU`.

Type&nbsp;`type` | Sub&nbsp;type&nbsp;`sub_type` | Description
--- | --- | --- 
text | message | Display a text message on the screen (green background).<br>![](https://i.imgur.com/JIzjhEf.png)
text | alert | Display text message on screen (red background).<br>![](https://i.imgur.com/pIfnaUi.png)
text | warning | Display a text message on the screen (blue background).<br>![](https://i.imgur.com/fwP78Zq.png)
text | notification | Send a text message of the raid leader.<br>![](https://i.imgur.com/k79SP2X.png)
text | speech | Play voice message.

Examples:
```
{ type: "text", sub_type: "message", message: "Standard text", message_RU: "Стандартное сообщение" },
{ type: "text", sub_type: "alert", message: "Alert text", message_RU: "Важное сообщение", delay: 2000 },
{ type: "text", sub_type: "warning", message: "Warning text", message_RU: "Предуп. сообщение", delay: 4000 },
{ type: "text", sub_type: "notification", message: "Notification text", message_RU: "Уведомление", delay: 6000 },
```

***

### Built-in object spawning methods

**Important!** All types of events that use this methods of spawning objects require specifying the mandatory parameter **`sub_delay`**, which specified the display time of the created object. The parameter value is a number in milliseconds. It is possible to use the optional **`force_gameId`** parameter to specify a unique identifier used for despawn of an object by the **despawn** handler.

The value from the **ent** variable is used to bind the created object.

Type&nbsp;`type` | Sub&nbsp;type&nbsp;`sub_type` | Add. parameter | Description
--- | --- | ---  | --- 
spawn | collection | No | Spawn item.
spawn | item | No | Create an item dropped to the ground.
spawn | build_object | No | Create an object (sign).
spawn | bonfire | `id` | Create a bonfire. In add. parameter `id` can be specified with the following values: _normal, fire, santa, blue, purple, sacrifice_
despawn | No | `id` | Delete the spawned item specified in add. parameter `id` (specified when creating the item in the `force_gameid` parameter).
despawn_all | No | No | Remove all spawned objects and items.

It is allowed to specify additional parameters responsible for the positioning of the created objects: **`distance`** (distance in units, 1 meter = 25 units), **`offset`** (offset angle relative to NPC), **`pos`** (coordinates on the map as an object `{x:, y:, z:}`). It is not allowed to specify the **`offset`** and **`pos`** parameters together.

Examples:
```
{ type: "spawn", sub_type: "item", id: 206960, offset: 45, distance: 100, sub_delay: 2000 },
{ type: "spawn", sub_type: "item", id: 206960, pos: { x: 53192, y: 100761, z: 14233 }, sub_delay: 2000 },
```

***

### Functional object spawning methods

The value from the **ent** variable is used to bind the created object.

Type&nbsp;`type` | Add. parameters | Description
--- | --- | ---
spawn, spawn_func | `func`,&nbsp;`args` | Create an object or figure, the type of which is indicated in the add. parameter `func`. More about types [read here](/hsdn/tera-guide-core/wiki/Spawn-functions). To specify an array of `[...]` properties of the created figure, use the required `args` parameter.

Examples:
```
{ type: "spawn", func: "item", args: [88704, 0, 100, 0, 2000] },
{ type: "spawn", func: "marker", args: [false, 0, 100, 2000, 2000, true, ["Test", "Marker"]] },
{ type: "spawn", func: "point", args: [537, 0, 100, 4000, 2000] },
{ type: "spawn", func: "vector", args: [553, 0, 0, 0, 300, 6000, 2000] },
{ type: "spawn", func: "circle", args: [true, 553, 0, 0, 12, 250, 8000, 2000] },
{ type: "spawn", func: "semicircle", args: [-90, 90, 553, 0, 0, 18, 150, 10000, 2000] },
```

***

### Placing markers on a target

**Important!** The **marker** event type requires the mandatory **`sub_delay`** parameter to specify the display time of the placed marker. The parameter value is a number in milliseconds.

Type&nbsp;`type` | Add. parameter | Description
--- | --- | ---
marker | `id`&nbsp;(optional) | Place a marker on a player or NPC whose identifier is indicated in the add. parameter `id`. If no identifier is specified, the value from the **ent** variable is used for binding.
marker_remove | `id` | Remove the placed marker by gameId, which is specified in the add. parameter `id`.
marker_remove_all | No | Remove all placed markers (only markers placed by the script will be removed).

Examples:
```
{ type: "marker", color: "red", sub_delay: 2000 },
{ type: "marker", color: "yellow", delay: 2000, sub_delay: 2000 },
{ type: "marker", color: "blue", delay: 4000, sub_delay: 50000 },
{ type: "marker_remove_all", delay: 6000 },
```

***

### Other handlers

Type&nbsp;`type`| Add. parameter | Description
--- | --- | ---
func | `func` | Call the specified function in add. parameter `func` with the following arguments: <br>**ent** - the boss object entity,<br>**event** - the event entity,<br>**handlers** - the handler entity.<br><br>Is possible sending an additional arguments to the called function (to the start of the argument list) using the array `[...]` specified in the optional `args` parameter.<br><br>When a function is called by this handler, the current binding point is written to the **ent** variable, which allows using the object spawn methods inside the called function without manually binding them to the current binding point.
event | `args` | Execute the event or chain of events specified (listed as objects) in the array `[...]` in add. the ʻargs` parameter.
alias | `id` | Execute an existing event from the script, the identifier of which is specified in add. parameter `id`. It is not allowed to specify a custom key value as an identifier value.
stop_timers | No | Stop all event delay timers.

Examples:
```
{ type: "func", func: test_event, args: ["Foo", "Bar"] },
{ type: "event", args: [{ type: "text", sub_type: "message", message: "Text", message_RU: "Сообщение" }] },
{ type: "alias", id: "s-735-1000-111-0" },
{ type: "stop_timers" },
```