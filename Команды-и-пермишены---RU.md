Команда | Пермишн | Описание
-- | -- | --
 ^ | commandpack.commands.user.команда | Базовый доступ к команде.
 ^ | commandpack.commands.staff.команда | Административный доступ к команде. При отсутствии базового доступа команда будет недоступна.
/hat | commandpack.commands.user.hat 			\| 			 			 			 			commandpack.commands.staff.hat | Надеть 			предмет на голову. Административный пермишн позволяет одевать предмет на голову другому игроку.
/suicide | commandpack.commands.user.suicide | Самоубийство.
/setspawn | commandpack.commands.staff.setspawn | Установка 			точки спавна.
/spawn | commandpack.commands.user.spawn 			\| 			 			 			 			commandpack.commands.staff.spawn | Телепорт 			на точку спавна.
/home | commandpack.commands.user.home | Телепорт 			на точку дома. Точек может быть 			несколько. Лимит настраивается при 			помощи метаперма.
/setwarp | commandpack.commands.user.setwarp 			\| 			 			 			 			commandpack.commands.staff.warp | Установка 			варпа.  			 С административным 			разрешением можно устанавливать 			серверные варпы.
/warp | commandpack.commands.user.warp 			\| 			 			 			 			commandpack.commands.staff.warp | Телепорт 			на варп. Для доступа к серверному варпу 			необходим пермишн. 			  			 			 			Административный 			пермишн позволяет телепортировать 			других игроков.
/warps | commandpack.commands.user.warps | Просмотр 			доступных варпов.
/teleport | commandpack.commands.staff.teleport | Телепортация 			к игроку.
/teleporthere | commandpack.commands.staff.tphere.one | Телепортация 			игрока к себе.
/teleporthereall | commandpack.commands.staff.tphere.all | Телепортация 			всех игроков к себе.
/tppos | commandpack.commands.staff.tppos | Телепортация 			в указанные координаты.
/tptoggle | commandpack.commands.user.tptoggle | Включение 			или выключение получения входящих 			запросов на телепортацию.
/tpa | commandpack.commands.user.tpa | Запрос 			игроку на телепортацию к нему.
/tpahere | commandpack.commands.user.tpahere | Запрос 			игроку на телепортацию к себе.
/tpahereall | commandpack.commands.user.tpahereall | Запрос 			всем игрокам на телепортацию к себе.
/randomteleport | commandpack.commands.user.randomteleport 			\| 			 			commandpack.commands.staff.randomteleport | Телепортация 			по случайным координатам согласно 			настройкам в конфигурации плагина. 			 Административный 			пермишн позволяет телепортировать 			других игроков. 			 			 			 			ВНИМАНИЕ!!! 			Рекомендуется предварительно 			использовать плагин/мод Chunky или аналог. 			Так же рекомендуется не делать слишком 			много попыток поиска позиции и не 			отключать куллдаун выполнения команды.
/back | commandpack.commands.user.back | Телепортация 			на предыдущую локацию до последней 			телепортации или респавна. Данные не 			сохраняются при остановке сервера.
/clear | commandpack.commands.user.clear 			\| 			 			 			 			commandpack.commands.staff.clear | Очистка 			инвентаря. 			 			 			 			Административный 			пермишн позволяет очищать инвентари 			других игроков.
/repair | commandpack.commands.user.repair 			\| 			 			 			 			commandpack.commands.user.selectrepair 			\| 			 			 			 			commandpack.commands.staff.repair | Ремонт 			предмета в основной руке. 			 			 			 			Дополнительный 			пермишн позволяет ремонтировать 			предметы в различных частях инвентаря. 			 			 			 			Административный 			пермишн позволяет ремонтировать 			предметы у других игроков.
/enderchest | commandpack.commands.user.enderchest 			\| 			 			 			 			commandpack.commands.staff.enderchest | Просмотр 			эндерсундука  			 			 			Административный 			пермишн позволяет просматривать 			эндерсундуки других игроков.
/top | commandpack.commands.user.top | Телепортация 			на самую верхнюю точку на которой есть 			твердый блок. Координаты XZ не изменяются.
/jump | commandpack.commands.user.jump | Телепортация 			в направлении взгляда.
/fly | commandpack.commands.user.fly 			\| 			 			 			 			commandpack.commands.staff.fly | Включение 			и отключение полета  			 			 			Административный 			пермишн позволяет включать и выключать 			полет у других игроков.
/godmode | commandpack.commands.user.godmode 			\| 			 			 			 			commandpack.commands.staff.godmode | Включение 			и выключение неуязвимости  			 			 			Административный 			пермишн позволяет включать и выключать 			неуязвимость у других игроков.
/inventorysee | commandpack.commands.staff.inventorysee | Просмотр 			инвентаря других игроков.
/speed | commandpack.commands.user.speed 			\| 			 			 			 			commandpack.commands.user.flyspeed 			\| 			 			 			 			commandpack.commands.staff.speed | Изменение 			скорости перемещения  			 			 			Дополнительный 			пермишн позволяет изменять скорость 			полета. Для этого необходимо быть в 			полете  			 			 			Административный 			пермишн позволяет изменять скорость 			других игроков.
/gamemode | commandpack.commands.staff.gamemode 			\| 			 			 			 			commandpack.commands.staff.othergamemode | Изменение 			режима игры(выживание, креатив и так 			далее)  			 			 			Дополнительный 			пермишн позволяет изменять режим игры 			у других игроков.
/disposal | commandpack.commands.user.disposal | Открытие 			мусорной корзины вещи из которой 			удаляются сразу после закрытия.
/weather | commandpack.commands.user.weather 			\| 			 			 			 			commandpack.commands.staff.weather | Смена 			погоды.  			\|  			 			 			Дополнительным 			пермишеном открывается доступ к смене 			погоды конкретном мире  			 			 			Административный 			пермишн позволяет указать целевой 			мир.
/time | commandpack.commands.user.time 			\| 			 			 			 			commandpack.commands.staff.time | Изменение 			времени игрового мира  			 			 			Дополнительным 			пермишеном открывается доступ к смене 			времени конкретном мире  			 			 			Административный 			пермишн позволяет указать целевой 			мир.
/craftingtable | commandpack.commands.user.craftingtable 			\| 			 			 			 			commandpack.commands.staff.craftingtable | Открытие 			верстака  			 			 			Административный 			пермишн позволяет открыть верстак 			другому игроку.
/anvil | commandpack.commands.user.anvil 			\|  			 			 			commandpack.commands.staff.anvil | Открытие 			наковальни  			 			 			Административный 			пермишн позволяет открыть наковальню 			другому игроку.
/enchantmenttable | commandpack.commands.user.enchantmenttable 			\|  			 			 			commandpack.commands.staff.enchantmenttable | Открытие 			стола зачарований. Уровень стола 			указывается в метапермах  Административный 			пермишн позволяет открыть стол 			зачарований другому игроку.
/enchant | commandpack.commands.staff.enchant | Зачарование 			предмета в руке  ВНИМАНИЕ! Применяются 			любые чары с любым уровнем.
/backpack | commandpack.commands.user.backpack 			\|  			 			 			commandpack.commands.staff.backpack | Открытие 			рюкзака. Число доступных строк слотов 			указывается в метапермах  			 			 			Административный 			пермишн позволяет просматривать 			рюкзаки других игроков.
/feed | commandpack.commands.user.feed 			\|  			 			 			commandpack.commands.staff.feed | Восстановление 			сытости  			 			 			Административный 			пермишн позволяет восстановить сытость 			другому игроку.
/heal | commandpack.commands.user.heal 			\|  			 			 			commandpack.commands.staff.heal | Исцеление 			 			 			 			Административный 			пермишн позволяет восстановить 			здоровье другому игроку.
/broadcast | commandpack.commands.staff.broadcast | Объявление.
/sudo | commandpack.commands.staff.sudo | Принуждение 			игрока к выполнению команды  У вас, 			либо у игрока должно быть разрешение 			на выполнение команды  В случае 			если принуждение выполняется консолью 			и у игрока нет разрешения, принуждение 			не будет выполнено.
/vanish | commandpack.commands.user.vanish 			\|  			 			 			commandpack.commands.staff.vanish | Включение 			и отключение невидимости  			 			 			Административный 			пермишн позволяет делать невидимыми 			других игроков, а так же отключает 			коллизии и звуки издаваемые игроком.
/nick | commandpack.commands.user.nick 			\|  			 			 			commandpack.commands.staff.nick | Смена 			своего отображаемого ника  			 			 			Административный 			пермишн позволяет менять ник другим 			игрокам.
/itemname | commandpack.commands.staff.itemname | Смена 			отображаемого имени предмета.
/itemlore | commandpack.commands.staff.itemlore | Изменение 			описания предмета.
serverstat/ | commandpack.commands.staff.serverstat.basic 			\|  			 			 			commandpack.commands.staff.serverstat.systeminfo 			\|  			 			 			commandpack.commands.staff.serverstat.worldsinfo 			\|  			 			 			commandpack.commands.staff.serverstat.plugins.list 			\|  			 			 			commandpack.commands.staff.serverstat.plugins.info 			\|  			 			 			commandpack.commands.staff.serverstat.plugins.refresh 			\|  			 			 			commandpack.commands.staff.serverstat.mods.list 			\|  			 			 			commandpack.commands.staff.serverstat.mods.info 			\|  			 			 			commandpack.commands.staff.serverstat.tps | Просмотр 			статистики сервера  			 			 			Дополнительные 			разрешения позволяют видеть больше 			информации  Просмотр информации 			по модам доступен только если сервер 			запущен с использованием Forge.
/servertime | commandpack.commands.user.serverstat.time | Просмотр 			реального времени сервера.
/kit | commandpack.commands.user.kit | Просмотр 			и получение наборов. Условия доступности 			набора назначаются через команду 			`/kits`  Просмотр доступен всегда.
/kits | commandpack.commands.staff.kit | Настройка 			наборов.
/afk | commandpack.commands.user.afk 			\|  			 			 			commandpack.limits.unlimitafk | Переключение 			статуса AFK  			 			 			Дополнительный 			пермишн предотвращает кик игрока при 			слишком долгом его отсутствии.


### Пермишены для опций команд.
Каждый указанный здесь пермишен может быть применен к конкретной команде добавлением в конце `.команда`
Пермишн | Описание
-- | --
commandpack.commands.ignore.delay.timer | Игнорирование таймера отложенного выполнения команды.
commandpack.commands.ignore.delay.moving | Игнорирование запрета двигаться при отложенном выполнении команды.
commandpack.commands.ignore.delay.othercommand | Игнорирование запрета использовать другие команды при отложенном выполнении команды.
commandpack.commands.ignore.price | Игнорирование установленной цены на выполнение команды.


### Пермишены доступа
Пример
`commandpack.access.gamemode.creative` - Предоставит игроку включать режим игры `креатив`.

Пермишн | Описание
-- | --
commandpack.access.warps | Доступ к административному варпу.
commandpack.access.worlds.randomteleport | Доступ к телепортации в случайные координаты в конкретном мире.
commandpack.access.gamemode | Доступ к режиму игры.
commandpack.access.weather | Доступ к установке выбранной погоды.
commandpack.access.worlds.weather | Доступ к смене погоды в конкретном мире.
commandpack.access.time | Доступ к установке выбранного времени - `morning`, `day`, `evening`, `night`, `add`.
commandpack.access.worlds.time | Доступ к смене времени в конкретном мире.
commandpack.access.kit | Доступ к получению конкретного набора, если он требует разрешение.


### Метапермы
Пример установки метаперма при помощи плагина LuckPerms: \
`lp group default meta set commandpack.limits.home 3` - Лимит точек дома игрока для группы по умолчанию будет равен 3.

Пермишн | Описание
-- | --
commandpack.limits.home | Лимит точек дома которые может установить игрок.
commandpack.limits.warp | Лимит частных варпов которые может установить игрок.
commandpack.limits.speed | Лимит максимальной скорости которую может установить игрок.
commandpack.limits.flyspeed | Лимит максимальной скорости полета которую может установить игрок.
commandpack.limits.enchantmenttable | Уровень стола зачарований который открывается командой `/enchantmenttable`. Минимум 2, максимум - 40.
commandpack.limits.backpack | Лимит строк слотов рюкзака. Минимум 1, максимум - 6.