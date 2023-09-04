Команды могут иметь алиасы. Просмотр и настройка осуществляется в конфигурационном файле `Commands.conf`

Команда | Пермишн | Описание
-- | -- | --
 /\<command> | commandpack.commands.user.\<command> | Базовый доступ к команде.
 /\<command> | commandpack.commands.staff.\<command> | Административный доступ к команде. При отсутствии базового доступа команда будет недоступна.
/hat | commandpack.commands.user.hat<br>commandpack.commands.staff.hat | Надеть предмет на голову.<br>Административный пермишн позволяет одевать предмет на голову другому игроку.
/suicide | commandpack.commands.user.suicide | Самоубийство.
/setspawn | commandpack.commands.staff.setspawn | Установка точки спавна.
/spawn | commandpack.commands.user.spawn<br>commandpack.commands.staff.spawn | Телепорт на точку спавна.
/home | commandpack.commands.user.home | Телепорт на точку дома. Точек может быть несколько. Лимит настраивается при помощи метаперма.
/setwarp | commandpack.commands.user.setwarp<br>commandpack.commands.staff.warp | Установка варпа.<br>С административным разрешением можно устанавливать серверные варпы.
/warp | commandpack.commands.user.warp<br>commandpack.commands.staff.warp | Телепорт на варп. Для доступа к серверному варпу необходим пермишн.<br>Административный пермишн позволяет телепортировать других игроков.
/warps | commandpack.commands.user.warps | Просмотр доступных варпов.
/teleport | commandpack.commands.staff.teleport | Телепортация к игроку.
/teleporthere | commandpack.commands.staff.tphere.one | Телепортация игрока к себе.
/teleporthereall | commandpack.commands.staff.tphere.all | Телепортация всех игроков к себе.
/tppos | commandpack.commands.staff.tppos | Телепортация в указанные координаты.
/tptoggle | commandpack.commands.user.tptoggle | Включение или выключение получения входящих запросов на телепортацию.
/tpa | commandpack.commands.user.tpa | Запрос игроку на телепортацию к нему.
/tpahere | commandpack.commands.user.tpahere | Запрос игроку на телепортацию к себе.
/tpahereall | commandpack.commands.user.tpahereall | Запрос всем игрокам на телепортацию к себе.
/randomteleport | commandpack.commands.user.randomteleport<br>commandpack.commands.staff.randomteleport | Телепортация по случайным координатам согласно настройкам в конфигурации плагина.<br>Административный пермишн позволяет телепортировать других игроков.<br>ВНИМАНИЕ!!! Рекомендуется предварительно использовать плагин/мод Chunky или аналог. Так же рекомендуется не делать слишком много попыток поиска позиции и не отключать куллдаун выполнения команды.
/back | commandpack.commands.user.back | Телепортация на предыдущую локацию до последней телепортации или респавна. Данные не сохраняются при остановке сервера.
/clear | commandpack.commands.user.clear<br>commandpack.commands.staff.clear | Очистка инвентаря.<br>Административный пермишн позволяет очищать инвентари других игроков.
/repair | commandpack.commands.user.repair<br>commandpack.commands.user.selectrepair<br>commandpack.commands.staff.repair | Ремонт предмета в основной руке.<br>Дополнительный пермишн позволяет ремонтировать предметы в различных частях инвентаря.<br>Административный пермишн позволяет ремонтировать предметы у других игроков.
/enderchest | commandpack.commands.user.enderchest<br>commandpack.commands.staff.enderchest | Просмотр эндерсундука.<br>Административный пермишн позволяет просматривать эндерсундуки других игроков.
/top | commandpack.commands.user.top | Телепортация на самую верхнюю точку на которой есть твердый блок. Координаты XZ не изменяются.
/jump | commandpack.commands.user.jump | Телепортация в направлении взгляда.
/fly | commandpack.commands.user.fly<br>commandpack.commands.staff.fly | Включение и отключение полета.<br>Административный пермишн позволяет включать и выключать полет у других игроков.
/godmode | commandpack.commands.user.godmode<br>commandpack.commands.staff.godmode | Включение и выключение неуязвимости.<br>Административный пермишн позволяет включать и выключать неуязвимость у других игроков.
/inventorysee | commandpack.commands.user.inventorysee<br>commandpack.commands.staff.inventorysee | Просмотр инвентаря других игроков.<br>Административный пермишн позволяет изменять содержимое инвентаря.
/speed | commandpack.commands.user.speed<br>commandpack.commands.user.flyspeed<br>commandpack.commands.staff.speed | Изменение скорости перемещения.<br>Дополнительный пермишн позволяет изменять скорость полета. Для этого необходимо быть в полете<br>Административный пермишн позволяет изменять скорость других игроков.
/gamemode | commandpack.commands.staff.gamemode<br>commandpack.commands.staff.othergamemode | Изменение режима игры(выживание, креатив и так далее).<br>Дополнительный пермишн позволяет изменять режим игры у других игроков.
/disposal | commandpack.commands.user.disposal | Открытие мусорной корзины вещи из которой удаляются сразу после закрытия.
/weather | commandpack.commands.user.weather<br>commandpack.commands.staff.weather | Смена погоды.<br>Дополнительным пермишеном открывается доступ к смене погоды конкретном мире<br>Административный пермишн позволяет указать целевой мир.
/time | commandpack.commands.user.time<br>commandpack.commands.staff.time | Изменение времени игрового мира.<br>Дополнительным пермишеном открывается доступ к смене времени конкретном мире<br>Административный пермишн позволяет указать целевой мир.
/craftingtable | commandpack.commands.user.craftingtable<br>commandpack.commands.staff.craftingtable | Открытие верстака.<br>Административный пермишн позволяет открыть верстак другому игроку.
/anvil | commandpack.commands.user.anvil<br>commandpack.commands.staff.anvil | Открытие наковальни<br>Административный пермишн позволяет открыть наковальню другому игроку.
/enchantmenttable | commandpack.commands.user.enchantmenttable<br>commandpack.commands.staff.enchantmenttable | Открытие стола зачарований. Уровень стола указывается в метапермах.<br>Административный пермишн позволяет открыть стол зачарований другому игроку.
/enchant | commandpack.commands.staff.enchant | Зачарование предмета в руке<br>ВНИМАНИЕ! Применяются любые чары с любым уровнем.
/backpack | commandpack.commands.user.backpack<br>commandpack.commands.staff.backpack | Открытие рюкзака. Число доступных строк слотов указывается в метапермах<br>Административный пермишн позволяет просматривать рюкзаки других игроков.
/feed | commandpack.commands.user.feed<br>commandpack.commands.staff.feed | Восстановление сытости.<br>Административный пермишн позволяет восстановить сытость другому игроку.
/heal | commandpack.commands.user.heal<br>commandpack.commands.staff.heal | Исцеление.<br>Административный пермишн позволяет восстановить здоровье другому игроку.
/broadcast | commandpack.commands.staff.broadcast | Объявление.
/sudo | commandpack.commands.staff.sudo | Принуждение игрока к выполнению команды.<br>У вас, либо у игрока должно быть разрешение на выполнение команды.<br>В случае если принуждение выполняется консолью и у игрока нет разрешения, принуждение не будет выполнено.
/vanish | commandpack.commands.user.vanish<br>commandpack.commands.staff.vanish | Включение и отключение невидимости.<br>Административный пермишн позволяет делать невидимыми других игроков, а так же отключает коллизии и звуки издаваемые игроком.
/nick | commandpack.commands.user.nick<br>commandpack.commands.staff.nick | Смена своего отображаемого ника.<br>Административный пермишн позволяет менять ник другим игрокам.
/itemname | commandpack.commands.staff.itemname | Смена отображаемого имени предмета.
/itemlore | commandpack.commands.staff.itemlore | Изменение описания предмета.
/serverstat | commandpack.commands.staff.serverstat.basic<br>commandpack.commands.staff.serverstat.systeminfo<br>commandpack.commands.staff.serverstat.worldsinfo<br>commandpack.commands.staff.serverstat.plugins.list<br>commandpack.commands.staff.serverstat.plugins.info<br>commandpack.commands.staff.serverstat.plugins.refresh<br>commandpack.commands.staff.serverstat.mods.list<br>commandpack.commands.staff.serverstat.mods.info<br>commandpack.commands.staff.serverstat.tps | Просмотр статистики сервера.<br>Дополнительные разрешения позволяют видеть больше информации<br>.Просмотр информации по модам доступен только если сервер запущен с использованием Forge.
/servertime | commandpack.commands.user.serverstat.time | Просмотр реального времени сервера.
/kit | commandpack.commands.user.kit | Просмотр и получение наборов. Условия доступности набора назначаются через команду `/kits`.<br>Просмотр доступен всегда.
/kits | commandpack.commands.staff.kit | Настройка наборов.
/afk | commandpack.commands.user.afk<br>commandpack.limits.unlimitafk | Переключение статуса AFK.<br>Дополнительный пермишн предотвращает кик игрока при слишком долгом его отсутствии.
/commandspy | commandpack.commands.staff.commandspy | Прослушка команд которые выполняют другие игроки.
/world | commandpack.commands.staff.world | Управление мирами.
/ping | commandpack.commands.user.ping<br>commandpack.commands.staff.ping | Узнать свой пинг. Административный пермишн позволяет увидеть пинг другого игрока.
/list | commandpack.commands.user.list<br>commandpack.commands.staff.list | Просмотреть список игроков. Административный пермишн позволяет увидеть в списке невидимых игроков.
/seen | commandpack.commands.user.seen<br>commandpack.commands.staff.seen | Просмотр информации об игроке. Без административного пермишена часть информации будет скрыта, а игрок с невидимостью будет отображен как не в сети.
/help | commandpack.commands.user.help | Просмотр справки. Все сообщения редактируются в файлах локализаций.
/glow | commandpack.commands.user.glow<br>commandpack.commands.staff.glow | Выдать игроку/сущности эффект свечения.<br>Административный пермишн позволяет указать целевого игрока.
/flame | commandpack.commands.user.flame<br>commandpack.commands.staff.flame | Поджечь игрока/сущность.<br>Административный пермишн позволяет указать целевого игрока.
/extinguish | commandpack.commands.user.extinguish<br>commandpack.commands.staff.extinguish | Потушить игрока/сущность.<br>Административный пермишн позволяет указать целевого игрока.
/warns | commandpack.commands.user.warnings.self<br>commandpack.commands.user.warnings.other | Просмотр предупрежений игрока.<br>Дополнительный пермишн позволяет просмотреть предупреждения другого игрока.
/banlist | commandpack.commands.user.banlist | Просмотр списка банов.
/baninfo | commandpack.commands.user.baninfo | Просмотр информации о бане.
/muteinfo | commandpack.commands.user.muteinfo | Просмотр информации о муте.
/mutelist | commandpack.commands.user.mutelist | Просмотр списка мутов.
/balance | commandpack.commands.user.balance.self<br>commandpack.commands.user.balance.other<br>commandpack.commands.user.balance.hiddenview | Просмотр баланса.<br>1 дополнительный пермишн позволяет смотреть баланс других игроков чей баланс не скрыт.<br>2 дополнительный пермишн позволяет смотреть баланс игроков, которые решили его скрыть.
/balancetop | commandpack.commands.user.balance.top<br>commandpack.commands.user.balance.other<br>commandpack.commands.user.balance.hiddenview | Просмотр топа богачей. Для использования так же необходим пермишн просмотра баланса других игроков.<br>Дополнительный пермишн позволяет смотреть баланс игроков, которые решили его скрыть.
/hidebalance | commandpack.commands.user.balance.hide<br>commandpack.commands.staff.economy | Скрытие своего баланса от просмотра другими игроками.<br>Административный пермишн позволяет указать целевой аккаунт.
/pay | commandpack.commands.user.balance.pay | Передача денег другому игроку.
/tell | commandpack.commands.user.tell<br>commandpack.commands.user.tell | Отправка личного сообщения игроку.<br>Административный пермишн позволяет писать сообщения игрокам с невидимостью.
/reply | commandpack.commands.user.reply<br>commandpack.commands.user.reply | Ответить последнему написавшему личное сообщение.<br>Административный пермишн позволяет писать сообщения игрокам с невидимостью.





### Пермишены для опций команд.
Каждый указанный здесь пермишен может быть применен к конкретной команде добавлением в конце `.<command> `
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
commandpack.access.motd | Получение личного приветственного сообщения при входе.
commandpack.access.allmods | Позволяет заходить на сервер с любыми модами на клиенте, независимо от настроек в конфигурации плагина.
commandpack.access.permanent.warn | Позволяет модератору выдавать игроку перманентное предупреждение.
commandpack.access.permanent.mute | Позволяет модератору выдавать игроку перманентный мут.
commandpack.access.permanent.ban | Позволяет модератору выдавать игроку перманентный бан.
commandpack.access.hideconnect | Позволяет игроку с невидимостью входить без оповещения других игроков.
commandpack.access.currency | Позволяет игроку видеть баланс в дополнительной валюте у других игроков, а так же передавать ее командой `/pay`. В разрешении указывается отображаемое имя валюты без декорирования в нижнем регистре.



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
commandpack.keep.inventory | Шанс сохранения каждого предмета в инвентаре при смерти игрока. Значения выше 100 не имеют смысла. Не сохраненные предметы выпадут на землю.
commandpack.keep.exp | Объем опыта который будет сохранен у игрока при его смерти. Не сохраненный опыт частично выпадет на землю.


### Создание миров
Команда `/world create <WorldType> <GeneratorType> <Name> [Seed] [GenerateFeatures] [BonusChest]`
Аргумент | Описание
-- | --
WorldType | Тип мира(обычный, нижний, край и прочие зарегистрированные модами типы).
GeneratorType | Тип генератора(обычный, нижний, край, пустота).
Name | Имя мира. Будет преобразовано в нижний регистр для id мира. ID примет вид `sponge:name`
Seed | Сид мира.
GenerateFeatures | Генерация объектов в мире.
BonusChest | Создание бонусного сундука.
