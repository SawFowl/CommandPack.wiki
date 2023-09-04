Commands can have aliases. Viewing and setting is done in the configuration file `Commands.conf`.

Command | Permission | Description
-- | -- | --
/\<command> | commandpack.commands.user.\<command> | Basic command access.
/\<command> | commandpack.commands.staff.\<command> | Administrative access to the command. If there is no basic access the command will not be available.
/hat | commandpack.commands.user.hat <br> commandpack.commands.staff.hat | Put item on head. <br> The administrative permission allows you to put the item on another player's head.
/suicide | commandpack.commands.user.suicide | suicide.
/setspawn | commandpack.commands.staff.setspawn | Set a spawn point.
/spawn | commandpack.commands.user.spawn <br> commandpack.commands.staff.spawn | Teleport to spawn point.
/home | commandpack.commands.user.home | teleport to home point. There can be multiple points. The limit is set with the metaperm.
/setwarp | commandpack.commands.user.setwarp <br> commandpack.commands.staff.warp | Set warp. You can set server warps with administrative permission.
/warp | commandpack.commands.user.warp <br> commandpack.commands.staff.warp | Teleport to warp. A Permission is needed to access the server warp. <br>  Administrative permission allow you to teleport other players.
/warps | commandpack.commands.commands.user.warps | View available warps.
/teleport | commandpack.commands.staff.teleport | teleport to a player.
/teleporthere | commandpack.commands.staff.tphere.one | teleport the player to himself.
/teleporthereall | commandpack.commands.staff.tphere.all | Teleport all players to yourself.
/tppos | commandpack.commands.staff.tppos | Teleportation to the specified coordinates.
/tptoggle | commandpack.commands.commands.user.tptoggle | Enable or disable receiving incoming teleportation requests.
/tpa | commandpack.commands.user.tpa | Request the player to teleport to him.
/tpahere | commandpack.commands.user.tpahere | Request the player to teleport to himself.
/tpahereall | commandpack.commands.user.tpahereall | Request all players to teleport to themselves.
/randomteleport | commandpack.commands.user.randomteleport <br> commandpack.commands.staff.randomteleport | Teleport to random coordinates according to the settings in the plugin configuration. <br>Administrative permission allows you to teleport other players. <br> WARNING!! It is recommended to use the plugin/mod Chunky or an analogue. It is also recommended not to make too many attempts to find a position and not to disable the calldown of the command.
/back | commandpack.commands.commands.user.back | Teleportation to the previous location before the last teleportation or respawn.<br>The data is not saved when you stop the server.
/clear | commandpack.commands.user.clear <br> commandpack.commands.staff.clear | Clear inventory.<br>Administrative permission allows you to clear the inventory of other players.
/repair | commandpack.commands.user.repair <br> commandpack.commands.user.selectrepair <br> commandpack.commands.staff.repair | Repair an item in the main hand.    <br> An additional permission allows you to repair items in different parts of the inventory.    <br>Administrative permission allows you to repair items from other players.
/enderchest | commandpack.commands.user.enderchest <br> commandpack.commands.staff.enderchest | View enderchest.<br>An administrative permission allows you to view other players' enderchests.
/top | commandpack.commands.commands.user.top | Teleportation to the topmost point on which there is a solid block. The XZ coordinates do not change.
/jump | commandpack.commands.user.jump | Teleportation in the direction of the gaze.
/fly | commandpack.commands.user.fly <br> commandpack.commands.staff.fly | Enable and disable flight. <br>An administrative permission allows you to enable and disable flight in other players.
/godmode | commandpack.commands.user.godmode <br> commandpack.commands.staff.godmode | Enable and disable invulnerability.<br>Administrative permission allows you to enable and disable invulnerability in other players.
/inventorysee | commandpack.commands.user.inventorysee<br>commandpack.commands.staff.inventorysee | View the inventory of other players.<br>Administrative permision allows you to change the contents of your inventory.
/speed | commandpack.commands.user.speed <br> commandpack.commands.user.flyspeed <br> commandpack.commands.staff.speed | Change the movement speed An additional permission allows you to change the flight speed. To do this, you need to be in flight. <br> The administrative permission allows you to change the speed of other players.
/gamemode | commandpack.commands.staff.gamemode <br> commandpack.commands.staff.othergamemode | Change the game mode (survival, creativity, etc.).<br>Additional permission allow you to change the game mode of other players.
/disposal | commandpack.commands.commands.user.disposal | open the trash garbage can from which things are removed immediately after closing.
/weather | commandpack.commands.user.weather <br> commandpack.commands.staff.weather | Change the weather.  | An additional permission allows access to change the weather of a specific world <br> The administrative permission allow you to specify the target world.
/time | commandpack.commands.user.time <br> commandpack.commands.staff.time | Change game world time An additional permission gives access to change the time of a specific world. <br>Administrative permission allows you to specify the target world.
/craftingtable | commandpack.commands.user.craftingtable <br> commandpack.commands.staff.craftingtable | Opening a workbench. <br>An administrative permission allows you to open a workbench for another player.
/anvil | commandpack.commands.user.anvil <br> commandpack.commands.staff.anvil | Anvil opening. <br>An administrative permission allows you to open an anvil for another player.
/enchantmenttable | commandpack.commands.user.enchantmenttable <br> commandpack.commands.staff.enchantmenttable | Open an enchantmenttable.<br>The level of the table is specified in the metaperms. <br>Administrative permission allows you to open the enchantment table for another player.
/enchant | commandpack.commands.commands.staff.enchanttable | Enchant an item in your hand.<br>WARNING! Any enchantment with any level can be applied.
/backpack | commandpack.commands.user.backpack <br> commandpack.commands.staff.backpack | Backpack opening. The number of available slot lines is specified in the metaperms. <br>Administrative permission allows you to view the backpacks of other players.
/feed | commandpack.commands.user.feed <br> commandpack.commands.staff.feed | Restore satiety.<br>The administrative permission allows you to restore satiety to another player.
/heal | commandpack.commands.user.heal <br> commandpack.commands.staff.heal | Heal.<br>An administrative permission allows you to restore health to another player.
/broadcast | commandpack.commands.staff.broadcast | Announcement.
/sudo | commandpack.commands.staff.sudo | Forcing the player to execute a command. You or the player must have permission to execute the command. In case the forcing is done by the console and the player does not have permission, the forcing will not be executed.
/vanish | commandpack.commands.user.vanish <br> commandpack.commands.staff.vanish | Enable and disable invisibility.<br>The administrative permission allow you to make other players invisible, as well as disable collisions and sounds made by the player.
/nick | commandpack.commands.user.nick <br> commandpack.commands.staff.nick | Change your displayed nickname.<br>The administrative permission allow you to change the nickname of other players.
/itemname | commandpack.commands.staff.itemname | Change the displayed name of the item.
/itemlore | commandpack.commands.staff.itemlore | Change the description of the item.
/serverstat | commandpack.commands.staff.serverstat.basic <br> commandpack.commands.staff.serverstat.systeminfo <br> commandpack.commands.staff.serverstat.worldsinfo <br> commandpack.commands.staff.serverstat. plugins.list <br> commandpack.commands.staff.serverstat.plugins.info <br> commandpack.commands.staff.serverstat.plugins.refresh <br> commandpack.commands.staff.serverstat.mods.list <br> commandpack.commands.staff.serverstat.mods.info <br> commandpack.commands.staff.serverstat.tps | View server statistics. <br>Additional permission allow to see more information.<br>View information on mods is available only if the server is running with Forge.
/servertime | commandpack.commands.user.serverstat.time | View real server time.
/kit | commandpack.commands.user.kit | View and get kits. The conditions of kit availability are assigned through command `/kits` Viewing is always available.
/kits | commandpack.commands.staff.kit | Managed kits.
/afk | commandpack.commands.user.afk <br> commandpack.limits.unlimitafk | Switching AFK status.<br>An additional permission prevents a player from being kicked if he is absent for too long.
/commandspy | commandpack.commands.staff.commandspy | Listening to other players' commands.
/world | commandpack.commands.staff.world | Worlds management.
/ping | commandpack.commands.user.ping<br>commandpack.commands.staff.ping | Get your ping. Administrative permission allows you to see the ping of another player.
/list | commandpack.commands.user.list<br>commandpack.commands.staff.list | View player list. The administrative permission allows you to see invisible players in the player list.
/seen | commandpack.commands.user.seen<br>commandpack.commands.staff.seen | View information about the player. Without an administrative permissive, some information will be hidden, and the player with invisibility will be displayed as offline.
/help | commandpack.commands.user.help | View Help. All messages are edited in the localization files.
/glow | commandpack.commands.user.glow<br>commandpack.commands.staff.glow | Give the player/entity a glow effect.<br>Administrative permission allow you to specify a target player.
/flame | commandpack.commands.user.flame<br>commandpack.commands.staff.flame | Set a player/entity on fire.<br>Administrative permission allow you to specify a target player.
/extinguish | commandpack.commands.user.extinguish<br>commandpack.commands.staff.extinguish | Extinguish a player/entity.<br>Administrative permission allow you to specify a target player.
/warns | commandpack.commands.user.warnings.self<br>commandpack.commands.user.warnings.other | Viewing player warnings.<br>An addition permision allows you to view another player's warnings.
/banlist | commandpack.commands.user.banlist | View the list of bans.
/baninfo | commandpack.commands.user.baninfo | View ban information.
/muteinfo | commandpack.commands.user.muteinfo | View information about the mute.
/mutelist | commandpack.commands.user.mutelist | Viewing the list of mutes.
/balance | commandpack.commands.user.balance.self<br>commandpack.commands.user.balance.other<br>commandpack.commands.user.balance.hiddenview | Balance view.<br>1 additional permision allows you to see the balance of other players whose balance is not hidden.<br>2 additional permision allows you to watch the balance of players who choose to hide it.
/balancetop | commandpack.commands.user.balance.top<br>commandpack.commands.user.balance.other<br>commandpack.commands.user.balance.hiddenview | View the top of the richest players. To use it you also need permision to view the balance of other players.<br>The optional permissive allows you to see the balance of players who choose to hide it.
/hidebalance | commandpack.commands.user.balance.hide<br>commandpack.commands.staff.economy | Hiding your balance from being seen by other players.<br>Administrative permision allows you to specify a target account.
/pay | commandpack.commands.user.balance.pay | Transferring money to another player.
/tell | commandpack.commands.user.tell<br>commandpack.commands.user.tell | Sending a private message to a player.<br>Administrative permissions allow you to write messages to players with invisibility.
/reply | commandpack.commands.user.reply<br>commandpack.commands.user.reply | Reply to the last person who wrote a private message.<br>Administrative permissions allow you to write messages to players with invisibility.


### Permissions for command options.
Each permission listed here can be applied to a specific command by adding `.<command>' at the end
Permission | Description
-- | --
commandpack.commands.ignore.delay.timer | Ignore delayed command timer.
commandpack.commands.ignore.delay.moving | Ignore the prohibition to move when command execution is delayed.
commandpack.commands.ignore.delay.othercommand | Ignore prohibition to use other commands during delayed command execution.
commandpack.commands.ignore.price | Ignore the set price for command execution.


### Access permission
Example
`commandpack.access.gamemode.creative` - Allows the player to turn on the `creative` gamemode.

Permission | Description
-- | --
commandpack.access.warps | Access to administrative warp.
commandpack.access.worlds.randomteleport | Access to teleportation to random coordinates in a specific world.
commandpack.access.gamemode | Access to game mode.
commandpack.access.weather | Access to set selected weather.
commandpack.access.worlds.weather | Access to change the weather in a specific world.
commandpack.access.time | Access to set the selected time - `morning`, `day`, `evening`, `night`, `add`.
commandpack.access.worlds.time | Access to change the time in a particular world.
commandpack.access.kit | Access to get a specific kit if it requires permission.
commandpack.access.motd | Receive a personal greeting message when you login.
commandpack.access.allmods | Allows you to enter the server with any mods on the client, regardless of the settings in the configuration of the plugin.
commandpack.access.permanent.warn | Allows a moderator to give a player a permanent warning.
commandpack.access.permanent.mute | Allows a moderator to give a player a permanent mute.
commandpack.access.permanent.ban | Allows a moderator to give a player a permanent ban.
commandpack.access.hideconnect | Allows a player with invisibility to login to the server without alerting other players.
commandpack.access.currency | Allows the player to see the balance in the additional currency of other players, as well as transfer it with the command `/pay`. The permission specifies the displayed currency name without decoration and in lower case.


### Metaperms
An example of installing a metaperm using the LuckPerms plugin: 
`lp group default meta set commandpack.limits.home 3` - The player's home point limit for the group will default to 3.


Permission | Description
-- | --
commandpack.limits.home | ` The limit of home points that the player can set.
commandpack.limits.warp | the limit of private warps the player can set.
commandpack.limits.speed | The maximum speed limit that the player can set.
commandpack.limits.flyspeed | The limit of the maximum flight speed a player can set.
commandpack.limits.enchantmenttable | The level of the enchantment table that opens with the command `/enchantmenttable`. Minimum 2, maximum 40.
commandpack.limits.backpack | The limit of the rows of backpack slots. Minimum 1, maximum - 6.
commandpack.keep.inventory | The chance of saving each item in the inventory when the player dies. Values above 100 are meaningless. Items that are not saved will fall to the ground.
commandpack.keep.exp | The amount of experience that will be saved when the player dies. Unsaved experience will partially fall to the ground.


### Creating worlds
Command `/world create <WorldType> <GeneratorType> <Name> [Seed] [GenerateFeatures] [BonusChest]`
Argument | Description
-- | --
WorldType | World type (normal, nether, end, and other types registered by mods).
GeneratorType | Generator type(normal, nether, end, empty).
Name | World name. Will be converted to lowercase for the world id. The ID will become `sponge:name`.
Seed | The seed of the world.
GenerateFeatures | Generating objects in the world.
BonusChest | Creating a bonus chest.