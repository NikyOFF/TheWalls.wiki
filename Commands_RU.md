_Всё что заключено в фигурные скобки {arg} - является обязательным аргументом_              
_Всё что заключено в квадратные скобки [arg] - не является обязательным аргументом_
**Index**
### /map
* [/map add](#)
* [/map remove](#)
* [/map set](#)
* [/map save](#)
* [/map setup](#)
* [/map settings](#)
### /team
* [/team add](#)
* [/team remove](#)
* [/team setSpawnPoint](#)
* [/team book](#)
* [/team join](#)
* [/team leave](#)
### /wall
* [/wall add](#)
* [/wall remove](#)
* [/wall create](#)
* [/wall save](#)
### /round
* [/round start](#)
* [/round stop](#)
* [/round check](#)
* [/round respawn](#)
* [/round devMode](#)
* [/round debugRound](#)
* [/round debugMap](#)
* [/round debugTeams](#)
* [/round debugWalls](#)

***

## /map add {mapName} [world]
Permission: TheWalls.setup     
Description: Добавляет новую карту для режима.
* mapName - название новой карты
* world - название текущего мира
## /map remove {mapName}
Permission: TheWalls.setup     
Description: Удаляет карту.
* mapName - название карты которую необходимо удалить.
## /map set {mapName}
Permission: TheWalls.setup     
Description: Устанавливает карту для игры.
* mapName - название существующей карты.
## /map save
Permission: TheWalls.setup     
Description: Сохраняет все данные режима в конфиг.
## /map setup
Permission: TheWalls.setup     
Description: Инициализирует установленную карту игры.
## /map settings
Permission: TheWalls.setup     
Description: Настройки для установленной карты.
***

## /team add {teamName} {color} {material}
Permission: TheWalls.setup     
Description: Добавляет команду для установленной карты.
* teamName - название новой команды.
* color - цвет новой команды.
* material - материал новой команды (для отображения GUI).
## /team remove {teamName}
Permission: TheWalls.setup     
Description: Удаляет команду для установленной карты.
* teamName - название существующей команды.
## /team setSpawnPoint {teamName} [x] [y] [z]
Permission: TheWalls.setup     
Description: Устанавливает точку появления для существующей команды.
* teamName - название существующей команды.
* x - координата точки возрождения x
* y - координата точки возрождения y
* z - координата точки возрождения z
## /team book
Permission: TheWalls.setup     
Description: Выдаёт книгу для выбора команды
## /team join {teamName} [player]
Permission: TheWalls.setup     
Description: Добавляет игрока в команду.
* teamName - название существующей команды.
* player - имя игрока на сервере которому необходимо присоединиться к команде.
## /team leave {player}
Permission: TheWalls.setup     
Description: Убирает игрока из команды.
* player - имя игрока на сервере который уже состоит в команде и которому необходимо её покинуть.
***

## /wall add {wallName}
Permission: TheWalls.setup     
Description: Добавляет стену для установленной карты.
* wallName - название новой стены.
## /wall remove {wallName}
Permission: TheWalls.setup     
Description: Удаляет стену для установленной карты.
* wallName - название существующей стены.
## /wall create {wallName} {is fallen?: true|false}
Permission: TheWalls.setup     
Description: Создаёт стену полную или упавшую.
* wallName - название существующей стены.
* is fallen - вопрос задаваемый исполнителю о стене имеющий два ответа
1. true - создаёт упавшую стену.
2. false - создаёт полную стену.
## /wall save {wallName} {is fallen?: true|false}
Permission: TheWalls.setup     
Description: Сохраняет стену как полную или упавшую.
* wallName - название существующей стены.
* is fallen - вопрос задаваемый исполнителю о стене имеющий два ответа
1. true - сохраняет стену в мире как упавшую.
2. false - сохраняет стену в мире как полную.
***

## /round start
Permission: TheWalls.setup     
Description: Запускает раунд.
## /round stop
Permission: TheWalls.setup     
Description: Принудительно останавливает раунд.
## /round check
Permission: TheWalls.setup     
Description: Принудительно проверяет все команды.
## /round respawn [player]
Permission: TheWalls.setup     
Description: Восстанавливает игрока если тот был в команде.
* player - имя игрока на сервере.
## /round devMode
Permission: TheWalls.setup     
Description: Включает или отключает режим разработчика.
## /round debugRound
Permission: TheWalls.setup     
Description: Отладка раунда.
## /round debugMap
Permission: TheWalls.setup     
Description: Отладка карты.
## /round debugTeams
Permission: TheWalls.setup     
Description: Отладка команд.
## /round debugWalls
Permission: TheWalls.setup     
Description: Отладка стен.