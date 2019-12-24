**Intended for server admins**

As a server owner you have several design choices that you can make either through the config or by making different resources available to players or not. In this page, you can get advice on how to fine-tune the plugin for your server. Have in mind that the plugin is still plug-and-play, and the default values have been considered for balanced gameplay, so you are free to leave these values as they are, and then perfect them as the game evolves in your server.

### Downgrading
The main way to make sure that this plugin is not too overpowered but is also beneficial enough to be considered by players is by changing the "limits" section in the config.

* The entry "total" defines the maximum numeric value of the combined effects that a mooshroom may hold (see [this](https://github.com/lJuanGB/suspicious-mooshroom/wiki/Breeding#downgrading) for details on how the points this value is computed). Essentially by increasing this number more effects and stronger effects can be applied in the same stew. 
* The entry "intensity" is a cap for the maximum level that an effect will have. A value of 2 will keep effects to level II (vanilla maximum). However, have in mind that the value of an effects scales as a power (2^(level - 1), again see [Breeding](https://github.com/lJuanGB/suspicious-mooshroom/wiki/Breeding#determining-when-a-mooshroom-is-too-powerful)), so an effect of level III will cost twice the points as an effect with level II, which means that very stong effects will always be very short.
* The entry "duration" is a cap for the maximum multiplier of the base duration. This means that for a maximum of 10, an effect with base duration of 1 minute has a maximum duration of 10 minutes.

Additionally, you can make obtaining powerful mooshrooms harder to achieve by increasing the value "chance.downgrade". A value of 2 will make downgrades happen twice as often as for the default value of 1 (take into account that if the chance of downgrade goes over 100% it will always happen, effectively reducing the maximum total points). You can disable random downgrades by setting this value to 0. If you are interested in how these random downgrades occur, see the follow the pseudo-code:

~~~~
int n = totalPoints
 int m = 1
 while ( (n - 2*m)/Config.limit_total > 0)
 {
    if chance Config.chance_downgrade*((n - 2*m)/Config.limit_total))
    {
	downgrade_effect
    }
    if not
    {
	break loop (stop removing effects)
    }
    m = m + 1
 }
~~~~

### Effects
There are 3 ways to balance the effects through the config so that no effect is too strong. 

* The first one is the "baseDuration", which establishes how the duration of the effect will escalate and is written in ticks. Lower values will make all effects of this type shorter (since durations are multiples of the base duration), while bigger values will make effects longer. Have in mind that saturation takes very little ticks to make an effect.
* The second one is "feedingItem". By using rarer feeding items you will force players to pay a higher price for good effects. Players will have to give one of this item per each point equivalent of the effect (acording to [this formula](https://github.com/lJuanGB/suspicious-mooshroom/wiki/Breeding#determining-when-a-mooshroom-is-too-powerful)). For example, level III and duration 2 times the base duration the player will have to feed the mooshroom 2^(3-1)*2 = 8 items of the defined type.
* The third one is "weight", which specifies how often this effect will appear. An effect with a weight 1 will appear twice as often than an effect with weight 0.5

Additionally, you can make effects only appear through mutations by setting "treasure" to true, or not appear at all by removing its entry from the config.

### Language
Remember to change the values under "language" and the "lang_potion" section of each effect to localize your plugin to the language you use in your server. You can use this section to let your players get more or less feedback from the plugin so that it is easier to use. For example, when a player tries to milk a mooshroom that has not been fed enough, the following message will be sent to the player: "There is no stew... She probably needs to eat more". You can modify this message as you wish to give more (ore less) clues to the players and help them.

### Items
Items do not naturally appear through the plugin, but are left for you to implement. Take a look at [Items](https://github.com/lJuanGB/suspicious-mooshroom/wiki/Items) to know all possible items. You can get these items by using the [command](https://github.com/lJuanGB/suspicious-mooshroom/wiki/Admin-Tools). You can sell these items in admin shops, give as rewards, make custom crafting recipes through other plugins... Or not give them to your players at all.

### Others
* "allow_convert" determines if players can turn regular cows into mooshrooms by splashing them with weakness and right-clicking with a bowl of mushroom soup. You can consider turning this off if players have easy access to mushroom islands or want to force them to look for one before getting access to this plugin. Because this requires a potion of weakness, players cannot skip finding a brewing stand (visiting the nether) to get potions. However, it does allow access to potion effects **without** having to get netherwart, which is something to keep in mind.
* "free_rename" determines if players can rename suspicious stews in anvils without spending levels or the anvil breaking. This is an essential quality of life feaure since it allows players to name the stews so that they can be identified in their inventory. If this is not allowed, players will be forced to memorize the effect of each stew in each slot in their inventory, which is not really fun. Strongly recommend to keep true and to warn your players of this feature in some way.
* "chance.brown" is the chance (over 1, so that 0.2 is 20%) that naturally spawned mooshrooms and converted mooshrooms are brown. This is essential since only brown mooshrooms spawn with effects. If this is set to 0 then players have no way to get mooshrooms with effects aside from using the [potion items](https://github.com/lJuanGB/suspicious-mooshroom/wiki/Items#fungous-solutions) (which may be desirable depending on the gameplay you are looking for). If this is set to 1, all mooshrooms are brown and therefore have effects. The downside to this is that no red mooshroom appear, thus making obtaining mushroom soup from them impossible unless the [Cannibal Fungi](https://github.com/lJuanGB/suspicious-mooshroom/wiki/Items#cannibal-fungi) item is used.
* "chance.mutation" is the chance (over 1, so that 0.05 is 5%) that when two mooshrooms of different color breed, effects of the same type produce a random "mutated" effect. See [breeding](https://github.com/lJuanGB/suspicious-mooshroom/wiki/Breeding#same-effect-type-combination) and [effects](https://github.com/lJuanGB/suspicious-mooshroom/wiki/Effects).
* "limits.milkCooldown" is the cooldown in ticks between milking for mooshrooms with a total numeric value of effects of 1. Mooshrooms with higher value get this cooldown multiplied by the value. A mooshroom with total value 10 when the milkCooldown is 600 will enforce a cooldown between milking of 5 minutes (6000 ticks). Very short values allow players to obtain a lot of stews in a short time, while long values force them to obtain more mooshrooms if they want to speed up production. This can be good gameplay-wise, but can take a hit on the performance of the server. If you enforce an animal limit per plot or town, consider making this value small. See [this](https://github.com/lJuanGB/suspicious-mooshroom/wiki/Breeding#determining-when-a-mooshroom-is-too-powerful) to see how points are computed.