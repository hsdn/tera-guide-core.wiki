All functions are described in the `Spawn` class in the file *lib/spawn.js*.

### item - Создать предмет (выброшенный на землю)
Аргументы функции: `item`, `angle`, `distance`, `delay`, `duration`
Аргумент | Значение | Использование
--- | --- | --- 
item | Число | Идентификатор предмета, см. https://teralore.com/en/items/
angle | Число | Угол поворота относительно точки привязки (допускается отрицательное значение)
distance | Число | Смещение относительно точки привязки в единицах (25 ед. = 1 метр)
delay | Число | Временная задержка до спауна в миллисекундах
duration | Число | Продолжительность спауна в миллисекундах
#### Пример использования:
    { "type": "spawn", "func": "item", "args": [88704, 0, 0, 0, 1000] }

### marker - Создать маркер (табличка с надписью)
Аргументы функции: `target`, `angle`, `distance`, `delay`, `duration`, `highlight`, `label`
Аргумент | Значение | Использование
--- | --- | --- 
target | true, false | Использование сущности **dest** вместо **loc** при определении точки привязки
angle | Число | Угол поворота относительно точки привязки (допускается отрицательное значение)
distance | Число | Смещение относительно точки привязки в единицах (25 ед. = 1 метр)
delay | Число | Временная задержка до спауна в миллисекундах
duration | Число | Продолжительность спауна в миллисекундах
highlight | true, false | Разрешить/запретить свечение (создание доп.объекта)
label | [Строка, Строка], null | Тексты надписей на табличке (заголовок, текст)
#### Пример использования:
    { "type": "spawn", "func": "marker", "args": [false, 180, 100, 0, 2000, false, ["CENTER", "IN"]] }

### point - Создать точку
Аргументы функции: `item`, `angle`, `distance`, `delay`, `duration`
Аргумент | Значение | Использование
--- | --- | --- 
item | Число | Идентификатор предмета, см. https://teralore.com/en/gatherables/
angle | Число | Угол поворота относительно точки привязки (допускается отрицательное значение)
distance | Число | Смещение относительно точки привязки в единицах (25 ед. = 1 метр)
delay | Число | Временная задержка до спауна в миллисекундах
duration | Число | Продолжительность спауна в миллисекундах
#### Пример использования:
    { "type": "spawn", "func": "point", "args": [553, 120, 250, 0, 3000] }

### vector - Создать вектор (линию)
Аргументы функции: `item`, `offsetAngle`, `offsetDistance`, `angle`, `length`, `delay`, `duration`
Аргумент | Значение | Использование
--- | --- | --- 
item | Число | Идентификатор предмета, см. https://teralore.com/en/gatherables/
offsetAngle | Число | Угол поворота смещения относительно точки привязки (допускается отрицательное значение)
offsetDistance | Число | Смещение относительно точки привязки в единицах (25 ед. = 1 метр)
angle | Число | Угол поворота вектора относительно смещения (допускается отрицательное значение)
length | Число | Длина вектора в единицах (25 ед. = 1 метр)
delay | Число | Временная задержка до спауна в миллисекундах
duration | Число | Продолжительность спауна в миллисекундах
#### Пример использования:
    { "type": "spawn", "func": "vector", "args": [553, 0, 0, 240, 380, 0, 2000] },
    { "type": "spawn", "func": "vector", "args": [553, 0, 0, 120, 380, 0, 2000] }

### circle - Создать круг
Аргументы функции: `target`, `item`, `offsetAngle`, `offsetDistance`, `interval`, `radius`, `delay`, `duration`
Аргумент | Значение | Использование
--- | --- | --- 
target | true, false | Использование сущности **dest** вместо **loc** при определении точки привязки
item | Число | Идентификатор предмета, см. https://teralore.com/en/gatherables/
offsetAngle | Число | Угол поворота смещения относительно точки привязки (допускается отрицательное значение)
offsetDistance | Число | Смещение относительно точки привязки в единицах (25 ед. = 1 метр)
interval | Число | Интервал чередования объектов (меньшее значение - больше объектов)
radius | Число | Радиус круга в единицах (25 ед. = 1 метр)
delay | Число | Временная задержка до спауна в миллисекундах
duration | Число | Продолжительность спауна в миллисекундах
#### Пример использования:
    { "type": "spawn", "func": "circle", "args": [true, 553, 0, 300, 12, 228, 0, 3000] }

### semicircle - Создать полукруг
Аргументы функции: `degree1`, `degree2`, `item`, `offsetAngle`, `offsetDistance`, `interval`, `radius`, `delay`, `duration`
Аргумент | Значение | Использование
--- | --- | --- 
degree1 | Число | Градус первой половины полукруга (допускается отрицательное значение)
degree2 | Число | Градус второй половины полукруга (допускается отрицательное значение)
item | Число | Идентификатор предмета, см. https://teralore.com/en/gatherables/
offsetAngle | Число | Угол поворота смещения относительно точки привязки (допускается отрицательное значение)
offsetDistance | Число | Смещение относительно точки привязки в единицах (25 ед. = 1 метр)
interval | Число | Интервал чередования объектов (меньшее значение - больше объектов)
radius | Число | Радиус круга в единицах (25 ед. = 1 метр)
delay | Число | Временная задержка до спауна в миллисекундах
duration | Число | Продолжительность спауна в миллисекундах
#### Пример использования:
    { "type": "spawn", "func": "semicircle", "args": [-60, 70, 912, 0, 50, 8, 450, 0, 4000] },
    { "type": "spawn", "func": "semicircle", "args": [120, 250, 912, 0, 50, 8, 450, 0, 4000] }

## Parameter "targer" in spawn functions

When enabled, this parameter will use **dest** property instead of **loc** when defining an anchor point. The dest is a entity object of the boss skill taken from `S_ACTION_STAGE`. Its needed on some mechanics for more accurate binding to NPC in action (e.g. boss). Best practice is to use **dest** for items attached to the boss action stage, and use **loc** for items where the boss is standing (AoEs, donuts, waves, etc.).

## Basic marker objects
id | Name
-- | --
553 | Cyasma Cylinder
912 | Struthio Egg
445 | Aefra
537 | Mutated Mushroom
413 | Sweet Hayblossom
476 | Azure Shard
548 | Reflective Root

![](http://dev.hsdn.org/git/items.png)

## Highlight marker objects
id | Name | Lighting
-- | -- | --
89542 | Annihilation Disc | Blue pillar of light
89543 | Annihilation Disc | Violet pillar of light
206960 | Zenobia's Breeze Crate | Red pillar of light
110684 | Tier 21 Superior Twin Swords | Blue pillar of light (without name)
88704 | Velika Banquet Coin | High pillar of light

![](http://dev.hsdn.org/git/items_markers4.png?01)

## Dungeon ID List
https://teralore.com/en/instances/