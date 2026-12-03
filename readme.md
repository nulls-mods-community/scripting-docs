# NB Scripting

[English version](en) of this documentation is also available.

#### Канал в ТГ: [@danyanull](https://t.me/danyanull)

NB Scripting — это технология, позволяющая создавать и использовать пользовательские скрипты в боях Null’s Brawl.

## Как это работает?

При запуске каждого боя сервер проверяет заданы ли для него пользовательские скрипты. Если да — они загружаются.

Загруженные скрипты имеют доступ только к своему бою. Подробнее о том, как мы изолируем скрипты, смотрите в разделе [Безопасность](#безопасность).

Каждый скрипт должен иметь глобальную функцию `tick()`, которая будет вызываться каждый игровой тик.

Скриптам также предоставлена возможность подписываться на различные события, например, при получении урона конкретным персонажем.

При завершении боя скрипты уничтожаются.

## Язык программирования

Скрипты пишутся на языке Lua. В качестве основного интерпретатора на данный момент используется [Luau](https://luau.org).

Поведение Luau в некоторых аспектах может отличаться от того, что ожидается стандартами Lua. Подробнее об этом читайте здесь: https://luau.org/compatibility/.

## Доступное API

Важно заметить: наш сервер боев написан на языке Java. Поэтому наше API строится поверх работы с Java-объектами.

Каждый из этих объектов в рамках Lua представлен как *userdata*, а не *table*. Вы не можете создавать такие объекты самостоятельно — только получать их при
помощи нашего API.

Каждый Java-объект принадлежит своему классу, от которого зависят доступные поля и методы. Полный список классов есть в отдельном
документе: [API Reference](reference.md).

У каждого скрипта есть доступ к объекту класса [Server](reference.md#server). Этот объект существует в единственном экземпляре и является основной точкой входа
в наше API. Он доступен посредством глобальной переменной **server**.

### Основные действия с Java-объектами

Вы можете получать и выставлять поля также, как с обычной Lua-таблицей:

```lua
clientInfo.ultiCharge = math.min(server.tick, clientInfo.maxUltiCharge)
```

Имейте в виду, что если поле помечено как readonly, то попытка его изменить не выбросит ошибку. Но и значение изменено не будет.

Вы можете вызывать доступные методы с помощью оператора двоеточия:

```lua
clientInfo = server:getClientInfo(0)
```

Для объектов класса Iterable и наследников (List, ArrayList) можно использовать цикл for:

```lua
for i, character in server.objectManager:getCharacters() do
    ...
end
```

### Статические поля Java-классов

Некоторые классы в Java могут иметь <b>статические</b> поля и методы. Они отличаются от обычных тем, что их поведение не привязано к какому-то конкретному
объекту. В большинстве случаев, такие поля используются для констант, а методы — для вспомогательных функций.

Для каждого Java-класса в Lua создается своя таблица (*table*), доступная как одноименная глобальная переменная. Например, `AttackOrigin` или `LogicCharacter`.
Эта таблица не является классом, однако хранит **копию** его статических полей и методов.

Это особенно актуально для классов-перечислений (enums), таких, как [AttackOrigin](reference.md#attackorigin) или [GameMode](reference.md#gamemode). Объекты
таких классов всегда постоянны и хранятся как их статические поля.

Примеры использования:

```lua
if server.gameMode ~= GameMode.GEM_GRAB then
    character:takeHeal(character.index, 4000, true, nil, AttackOrigin.WEAPON)
end
```

```lua
local character = server.objectManager:getObject(1000000)
GamePlayUtil.killCharacter(character)
```

Важно: вызов статических методов происходит через точку, а не двоеточие.

Если класс не имеет доступных статических полей и методов, то таблица всё равно будет создана и будет пустой.

### Вспомогательные функции

Наше API предоставляет несколько вспомогательных функций. Они не работают с Java-кодом сервера напрямую, но помогают вам создавать или получать доступ к
некоторым объектам.

| Название       | Тип                                     | Применение                                                                               |
|----------------|-----------------------------------------|------------------------------------------------------------------------------------------|
| lookup         | (subtype: number, name: string) ⇒ Data  | Позволяет получить объект Data по его типу и названию.                                   |
| createObject   | (data: Data) ⇒ LogicGameObject          | Позволяет создать новый экземпляр LogicGameObject для конкретного Data.                  |
| createCallback | (class: string, arg: function) ⇒ Object | Позволяет преобразовать Lua-функцию в Java-объект. Используется для подписки на события. |
| log            | (params: string...) ⇒ void              | Печатает сообщение в отладочные журналы и в чат дружеской комнаты, если применимо.       |
| event          | (action: string, data: table) ⇒ void    | Отправляет событие на клиент.                                                            |

Эти функции доступны глобально.

### Стандартная библиотека Lua

Доступна стандартная библиотека интерпретатора Luau: https://luau.org/library/.

### Работа с JSON

Для каждого скрипта глобально доступна библиотека для работы с JSON: https://github.com/rxi/json.lua.

Пример:

```lua
local values = {}
values.key = "value"
log(json.encode(values))
```

### Наследование и полиморфизм

Некоторые классы в Java могут быть абстрактными. Такие классы не могут иметь экземпляров. Они используются, чтобы обобщить несколько классов-наследников в один
тип с общими полями или методами.

Например, [LogicGameObject](reference.md#logicgameobject) — это абстрактный класс. Когда вы вызываете `createObject()` или `objectManager:getObject()`,
фактически вы получите экземпляр одного из классов наследников: [LogicCharacter](reference.md#logiccharacter), [LogicItem](reference.md#logicitem),
[LogicProjectile](reference.md#logicprojectile) или [LogicAreaEffect](reference.md#logicareaeffect).

Это работает в обе стороны: `objectManager:addObject()` в качестве аргумента тоже может принять любой из этих классов-наследников.

Более того, это работает не только с абстрактными классами. В Java всегда можно передать или вернуть объект дочернего класса, даже если ожидается объект
родительского класса. Правда примеров таких классов в доступном API сейчас нет.

Дополнительно стоит рассмотреть Iterable, List и ArrayList. ArrayList является наследником абстрактного класса List, а он в свою очередь наследует абстрактный
класс Iterable. В рамках доступного API другие наследники List или Iterable не используются — а значит, если вы видите Iterable или List, то это всегда
ArrayList.

### Подписка на события

Рассмотрим [LogicCharacter](reference.md#logiccharacter) и его поле **takingDamageListeners**. Это список подписок на событие получения урона.

Этот список представлен классом ArrayList. То есть это Java-объект, который внутри себя хранит другие Java-объекты. Мы не можем взять и добавить в него
произвольную Lua-функцию напрямую.

Поэтому и существует `createCallback()`. Его использование выглядит так:

```lua
local callback = function(target, projectile, damage, someData, origin)
    ...
end

local callbackImpl = createCallback("DamageEventListener", callback)
character.takingDamageListeners:add(callbackImpl)
```

С помощью этой функции мы преобразовали Lua-функцию в Java-объект класса DamageEventListener, который уже пригоден для добавления в список. Потрясающе!

Обратите внимание: если вызвать `createCallback()` дважды с одной функцией, вы получите два разных объекта. Имейте это в виду, если захотите проверить подписку
на событие с помощью `takingDamageListeners:indexOf()`.

На данный момент поддерживаются следующие классы:

| Название            | Тип                                                                                                                               |
|---------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| DamageEventListener | (source: LogicCharacter,<br/>projectile: LogicProjectile, <br/>damage: number,<br/> data: Data,<br/> origin: AttackOrigin) ⇒ void |
| SkillEventListener  | (skill: Skill) ⇒ void                                                                                                             |
| SourceListener      | (origin: AttackOrigin) ⇒ void                                                                                                     |
| BasicListener       | () ⇒ void                                                                                                                         |
| InputListener       | (index: number, spec0: number, spec1: number) ⇒ void                                                                              |

## Безопасность

Каждый отдельный скрипт выполняется в своей изолированной песочнице. Доступа к системным API нет. Вы можете работать только с теми объектами, которое вам
предоставляет API NB Scripting, а также с некоторыми безопасными функциями стандартной библиотеки.

Каждый скрипт имеет квоту по памяти и CPU Time. Скрипт может быть выгружен в любой момент, если квота будет превышена.

| Ресурс   | Базовая квота                                                     |
|----------|-------------------------------------------------------------------|
| CPU Time | Не более 15 миллисекунд реального времени за один вызов Lua-кода. |
| Память   | Не более 16 MiB на весь скрипт. Java-объекты не учитываются.      |

## Интересные факты

В Brawl Stars симуляция игровой логики происходит на сервере с периодичностью в 20 тиков в секунду.

### Основные таблицы с игровыми данными

| Тип | Файл(ы)                                           | Класс                                             |
|-----|---------------------------------------------------|---------------------------------------------------|
| 6   | projectiles_skin.csv, projectiles_logic.csv       | [ProjectileData](reference.md#projectiledata)     |
| 15  | locations.csv                                     | [LocationData](reference.md#locationdata)         |
| 16  | characters.csv                                    | [CharacterData](reference.md#characterdata)       |
| 17  | area_effects_skin.csv, area_effects_logic.csv     | [AreaEffectData](reference.md#areaeffectdata)     |
| 18  | itemы_skin.csv, items_logic.csv                   | [ItemData](reference.md#itemdata)                 |
| 20  | skills.csv                                        | [SkillData](reference.md#skilldata)               |
| 23  | cards.csv                                         |                                                   |
| 27  | tiles.csv                                         | [TileData](reference.md#tiledata)                 |
| 29  | skins.csv                                         | [SkinData](reference.md#skindata)                 |
| 50  | accessories.csv                                   | [AccessoryData](reference.md#accessorydata)       |
| 52  | emotes.csv                                        |                                                   |
| 68  | sprays.csv                                        |                                                   |
| 108 | traits.csv                                        | [TraitData](reference.md#traitdata)               |
| 117 | status_effects_skin.csv, status_effects_logic.csv | [StatusEffectData](reference.md#statuseffectdata) |
