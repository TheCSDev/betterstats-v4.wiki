### Ways to configure
There are currently three ways to configure this mod.
- The GUI settings menu in the "Statistics" section in-game.
- Installing [Mod Menu](https://modrinth.com/mod/mOgUt4GM) and using its GUI.
- Manually creating and editing the config file

Note that manually editing the config file is the only way to have full access to all config properties. Also keep in mind that doing so requires restarting the game for the changes to apply (as of v3.8).

## Editing the config file
First of all, to edit the config file, you need to know a few things:
- The config file is located in the `[user.dir]/config` directory, where `user.dir` refers to the directory where Minecraft is located.
    - So for example, if your Minecraft instance is installed in the `AppData/Roaming` directory, then the path to the config directory would be `://Users/[YourUserName]/AppData/Roaming/.minecraft/config` directory (this is a Windows path btw).
- The config file for `betterstats` is stored in `JSON` format.
- The config file's name is `betterstats.json`.

### Locating the config file
1. The first step is to locate the Minecraft's directory. Depending on the launcher you are using, there may be different ways of accessing the directory. I will not be explaining that here, as this wiki page is about the `betterstats` config file, and not a tutorial on locating Minecraft files. However, here are some links that may help:
    - [Vanilla launcher](https://minecrafthopper.net/help/finding-minecraft-data-folder/)
    - [Modrinth launcher](https://support.modrinth.com/en/articles/8797641)
    - [CurseForge launcher](https://www.google.com/search?q=where+is+the+curseforge+minecraft+directory)
    - For other launchers, if you installed them, then you likely already know exactly how they work. Plus I can't feature every single one of them here.
2. Once there, locate a directory called `config`. If you don't see one, then make one. Altho note that one should already be there if you're playing modded.
3. Once in the `config` directory, locate a file called `betterstats.json`. If one does not exist, then create it.
4. And that's it. Now open the `betterstats.json` file with your notepad or text editor app (whichever one you use).


### The config itself
The following is the default mod configiration. You may feel free to copy and paste it into your config file. If you do so, then remove the `__comment`s tho.
- **Note** that `server`-sided configs also apply to "integrated servers", aka single-player. So those config properties affect both dedicated servers and single-player servers.
```json
{
	"__comment1": "< v3.8",
	"guiMobsFollowCursor": true,

	"__comment2": "v3.8+",
	"client-guiMobsFollowCursor": true,
	"client-trustAllServersBssNet": true,
	"server-registerCommands": true,
	"server-enableSAS": true,
	"server-sasConfig":
	{
		"__comment1": "An array of blocks that'll be announced when mined for a player's first time",
		"firstMinedBlocks":
		[
			"minecraft:diamond_ore",
			"minecraft:deepslate_diamond_ore",
			"minecraft:ancient_debris",
			"minecraft:deepslate_coal_ore",
			"minecraft:dragon_egg",
			"minecraft:sculk_sensor",
			"minecraft:reinforced_deepslate"
		],
		
		"__comment2": "An array of items that'll be announced when crafted for a player's first time",
		"firstCraftedItems":
		[
			"minecraft:wooden_pickaxe",
			"minecraft:diamond_pickaxe",
			"minecraft:beacon",
			"minecraft:netherite_block",
			"minecraft:ender_eye"
		],
		
		"__comment3": "An array of entity types that'll be announced when killed by a player for that player's first time",
		"firstKilledEntities":
		[
			"minecraft:zombie",
			"minecraft:blaze",
			"minecraft:enderman",
			"minecraft:ender_dragon",
			"minecraft:warden",
			"minecraft:wither",
			"minecraft:player"
		],
		
		"__comment4": "An array of entity types that'll be announced when they kill a player for that player's first time",
		"firstKilledByEntities":
		[
			"minecraft:ender_dragon",
			"minecraft:warden",
			"minecraft:wither",
			"minecraft:player"
		],
		
		"__comment5": "An array of 'general stats' aka 'custom stats' that'll be announced when a player achieves them for their first time.",
		"firstCustomStats": [ "minecraft:deaths" ]
	}

	"__comment3": "v3.9.1+",
	"client-guiSmoothScroll": true,

	"__comment4": "v3.1++",
	"common-forceFullVersion": false,
	"client-allowStatsSharing": true
}
```

#### guiMobsFollowCursor
- Type: Boolean (aka `true` or `false`)
- Available in versions: < v3.8
- Side: client

When set to `true`, the GUI mobs shown in mob stat menus will follow the mouse cursor. Otherwise, they will be "static" and won't move.

#### client-guiMobsFollowCursor
- Type: Boolean (aka `true` or `false`)
- Available in versions: v3.8+
- Side: client

Same as `guiMobsFollowCursor`, just renamed in `v3.8`.

#### client-trustAllServersBssNet
- Type: Boolean (aka `true` or `false`)
- Available in versions: v3.8+
- Side: client

For privacy reasons. prior to `v3.8`, the user had to manually turn on the "betterstats network protocol" each time they join a server. This network protocol would then enable some extra features that are only available when the mod is installed on the server as well.  
Given how Fabric and its API mod works, a Fabric server technically already always knows when you have this mod installed (because of the Fabric registry system), rendering this "betterstats network protocol" toggle pointless on Fabric servers.  
As such, as of `v3.8`, by default all servers are "trusted", and the client will automatically let the servers know it has `betterstats` installed, that is, when the client detects `betterstats` on the server as well.  
If you do not feel comfortable with this `v3.8` feature, or you plan on joining non-Fabric/Forge servers you don't trust, you may set this config property's value to `false`, which will revert this behavior back to what it was prior to `v3.8`.

#### server-registerCommands
- Type: Boolean (aka `true` or `false`)
- Available in versions: v3.8+
- Side: server

When set to `true`; the `/stats`, `/statistics`, and `/badges` commands will be registered.

#### server-enableSAS
- Type: Boolean (aka `true` or `false`)
- Available in versions: v3.8+
- Side: server

When set to `true`, the "stat announcement system" will be enabled, meaning the server will broadcast messages when "special" things take place, like for example a player mining a diamond ore for their first time, or a player crafting their first pickaxe. This feature intends to promote engagement while acknowledging players doing "special" things.

#### server-sasConfig
- Type: JsonObject
- Available in versions: v3.8+
- Side: server

A JsonObject (aka the `{}` thingy) that contains configuration properties for the "stat announcement system". Please refer to the default mod properties for more info on them.

#### client-guiSmoothScroll
- Type: Boolean (aka `true` or `false`)
- Available in versions: v3.9.1+
- Side: client

When enabled, using the mouse scroll-wheel on the statistics panel will cause the panel to scroll "smoothly". You may disable this on lower-end devices if you with to "squeeze" every bit of performance you can get. You may also disable this if for some reason the scroll-whell scrolling does not work for you (Note: I do not know if disabling this fixes that bug, nor do I know what causes that bug. I do think that it may be present on lower-end devices however).

#### client-allowStatsSharing
- Type: Boolean (aka `true` or `false`)
- Available in versions: v3.11+
- Side: client

When enabled, other players using this mod can request your statistics from the server, and if the server also has this mod, it will send your statistics to the player that requested them. When you disable this, the betterstats server will refuse to send your statistics to someone else. Please note that anyone with programming knowledge could modify this mod on the server in a way that bypasses this, altho hopefully this doesn't happen.

#### common-forceFullVersion
- Type: Boolean (aka `true` or `false`)
- Available in versions: v3.11+
- Side: both (mainly client tho)

Some versions that I distribute of this mod may not be considered "full versions". Such versions will by default prompt the user to download the "full version" of this mod from a specific source such as my personal website, if said user wishes to use certain "full version" features. Enabling this config setting entirely bypasses this, and forcefully enables all features, effectively allowing the user to use all features regardless of the "full version status".  
  
Personally, I recommend this config setting to mod-pack developers, in case mod-packs wish to use all features this mod has to offer.