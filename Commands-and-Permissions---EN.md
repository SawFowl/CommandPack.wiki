Command | Permission | Description
-- | -- | --
 ^ | commandpack.commands.user.command | basic command access.
 ^ | commandpack.commands.staff.command | administrative access to the command. If there is no basic access the command will not be available.
/hat | commandpack.commands.user.hat \| commandpack.commands.staff.hat | Put item on head. The administrative permutation allows you to put the item on another player's head.
/suicide | commandpack.commands.user.suicide | suicide.
/setspawn | commandpack.commands.staff.setspawn | Set a spawn point.
/spawn | commandpack.commands.user.spawn \| commandpack.commands.staff.spawn | Teleport to spawn point.
/home | commandpack.commands.user.home | teleport to home point. There can be multiple points. The limit is set with the metaperm.
/setwarp | commandpack.commands.user.setwarp \| commandpack.commands.staff.warp | Set warp.   You can set server warps with administrative permission.
/warp | commandpack.commands.user.warp \| commandpack.commands.staff.warp | Teleport to warp. A Permission is needed to access the server warp.     Administrative permissions allow you to teleport other players.
/warps | commandpack.commands.commands.user.warps | View available warps.
/teleport | commandpack.commands.staff.teleport | teleport to a player.
/teleporthere | commandpack.commands.staff.tphere.one | teleport the player to himself.
/teleporthereall | commandpack.commands.staff.tphere.all | Teleport all players to yourself.
/tppos | commandpack.commands.staff.tppos | Teleportation to the specified coordinates.
/tptoggle | commandpack.commands.commands.user.tptoggle | Enable or disable receiving incoming teleportation requests.
/tpa | commandpack.commands.user.tpa | Request the player to teleport to him.
/tpahere | commandpack.commands.user.tpahere | Request the player to teleport to himself.
/tpahereall | commandpack.commands.user.tpahereall | Request all players to teleport to themselves.
/randomteleport | commandpack.commands.user.randomteleport \| commandpack.commands.staff.randomteleport | Teleport to random coordinates according to the settings in the plugin configuration.  Administrative permissions allows you to teleport other players.    WARNING!! It is recommended to use the plugin/mod Chunky or an analogue. It is also recommended not to make too many attempts to find a position and not to disable the calldown of the command.
/back | commandpack.commands.commands.user.back | Teleportation to the previous location before the last teleportation or respawn. The data is not saved when you stop the server.
/clear | commandpack.commands.user.clear \| commandpack.commands.staff.clear | Clear inventory.    Administrative permissions allows you to clear the inventory of other players.
/repair | commandpack.commands.user.repair \| commandpack.commands.user.selectrepair \| commandpack.commands.staff.repair | Repair an item in the main hand.    An additional permutation allows you to repair items in different parts of the inventory.    Administrative permissions allows you to repair items from other players.
/enderchest | commandpack.commands.user.enderchest \| commandpack.commands.staff.enderchest | View enderchest An administrative permutation allows you to view other players' enderchests.
/top | commandpack.commands.commands.user.top | Teleportation to the topmost point on which there is a solid block. The XZ coordinates do not change.
/jump | commandpack.commands.user.jump | Teleportation in the direction of the gaze.
/fly | commandpack.commands.user.fly \| commandpack.commands.staff.fly | Enable and disable flight An administrative permutation allows you to enable and disable flight in other players.
/godmode | commandpack.commands.user.godmode \| commandpack.commands.staff.godmode | Enable and disable invulnerability Administrative permissions allows you to enable and disable invulnerability in other players.
/inventorysee | commandpack.commands.staff.inventorysee | View the inventory of other players.
/speed | commandpack.commands.user.speed \| commandpack.commands.user.flyspeed \| commandpack.commands.staff.speed | Change the movement speed An additional permission allows you to change the flight speed. To do this, you need to be in flight The administrative permissions allows you to change the speed of other players.
/gamemode | commandpack.commands.staff.gamemode \| commandpack.commands.staff.othergamemode | Change the game mode (survival, creativity, etc.) Additional permissions allow you to change the game mode of other players.
/disposal | commandpack.commands.commands.user.disposal | open the trash garbage can from which things are removed immediately after closing.
/weather | commandpack.commands.user.weather \| commandpack.commands.staff.weather | Change the weather.  \| An additional permissions allows access to change the weather of a specific world The administrative permissions allow you to specify the target world.
/time | commandpack.commands.user.time \| commandpack.commands.staff.time | Change game world time An additional permissive gives access to change the time of a specific world Administrative permissive allows you to specify the target world.
/craftingtable | commandpack.commands.user.craftingtable \| commandpack.commands.staff.craftingtable | Opening a workbench An administrative permutation allows you to open a workbench for another player.
/anvil | commandpack.commands.user.anvil \| commandpack.commands.staff.anvil | Anvil opening An administrative permutation allows you to open an anvil for another player.
enchantmenttable | commandpack.commands.user.enchantmenttable \| commandpack.commands.staff.enchantmenttable | Open an enchantmenttable. The level of the table is specified in the metaperms Administrative permissions allows you to open the enchantment table for another player.
/enchant | commandpack.commands.commands.staff.enchanttable | Enchant an object in your hand WARNING! Any enchantment with any level can be applied.
/backpack | commandpack.commands.user.backpack \| commandpack.commands.staff.backpack | Backpack opening. The number of available slot lines is specified in the metaperms Administrative permissions allows you to view the backpacks of other players.
/feed | commandpack.commands.user.feed \| commandpack.commands.staff.feed | Restore satiety The administrative permutation allows you to restore satiety to another player.
/heal | commandpack.commands.user.heal \| commandpack.commands.staff.heal | Heal An administrative permutation allows you to restore health to another player.
/broadcast | commandpack.commands.staff.broadcast | announcement.
/sudo | commandpack.commands.staff.sudo | Forcing the player to execute a command You or the player must have permission to execute the command In case the forcing is done by the console and the player does not have permission, the forcing will not be executed.
/vanish | commandpack.commands.user.vanish \| commandpack.commands.staff.vanish | Enable and disable invisibility The administrative permissions allow you to make other players invisible, as well as disable collisions and sounds made by the player.
/nick | commandpack.commands.user.nick \| commandpack.commands.staff.nick | Change your displayed nickname The administrative permissions allow you to change the nickname of other players.
/itemname | commandpack.commands.staff.itemname | Change the displayed name of the item.
/itemlore | commandpack.commands.staff.itemlore | Change the description of the item.
serverstat/ | commandpack.commands.staff.serverstat.basic \| commandpack.commands.staff.serverstat.systeminfo \| commandpack.commands.staff.serverstat.worldsinfo \| commandpack.commands.staff.serverstat. plugins.list \| commandpack.commands.staff.serverstat.plugins.info \| commandpack.commands.staff.serverstat.plugins.refresh \| commandpack.commands.staff.serverstat.mods.list \| commandpack.commands. staff.serverstat.mods.info \| commandpack.commands.staff.serverstat.tps | View server statistics Additional permissions allow to see more information View information on mods is available only if the server is running with Forge.
/servertime | commandpack.commands.user.serverstat.time | View real server time.
/kit | commandpack.commands.user.kit | View and get kits. The conditions of kit availability are assigned through command `/kits` Viewing is always available.
/kits | commandpack.commands.staff.kit | Setup kits.
/afk | commandpack.commands.user.afk \| commandpack.limits.unlimitafk | Switching AFK status An additional permutation prevents a player from being kicked if he is absent for too long.


### Permissions for command options.
Each permissive listed here can be applied to a specific command by adding `.command' at the end
Permission | Description
-- | --
commandpack.commands.ignore.delay.timer | Ignore delayed command timer.
commandpack.commands.ignore.delay.moving | Ignore the prohibition to move when command execution is delayed.
commandpack.commands.ignore.delay.othercommand | Ignore prohibition to use other commands during delayed command execution.
commandpack.commands.ignore.price | Ignore the set price for command execution.


### Access permissions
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


### Metaperms
An example of installing a metaperm using the LuckPerms plugin: \
`lp group default meta set commandpack.limits.home 3` - The player's home point limit for the group will default to 3.


Permission | Description
-- | --
commandpack.limits.home | ` The limit of home points that the player can set.
commandpack.limits.warp | the limit of private warps the player can set.
commandpack.limits.speed | The maximum speed limit that the player can set.
commandpack.limits.flyspeed | The limit of the maximum flight speed a player can set.
commandpack.limits.enchantmenttable | The level of the enchantment table that opens with the command `/enchantmenttable`. Minimum 2, maximum 40.
commandpack.limits.backpack | The limit of the rows of backpack slots. Minimum 1, maximum - 6.