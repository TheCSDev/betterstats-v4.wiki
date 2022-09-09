This page contains information on how to configure the latest version of the mod. All config files for this mod can be either found or created in the `config` directory where Minecraft is installed.

## Main config (also known as Options)
- File name: `betterstats.properties`
- File format: `Properties`

To get started, create the `betterstats.properties` config file in the `config` directory, if there isn't one already. And from there, define whichever properties and values you wish to configure. This config can also be modified in-game by using the Options tab. Below is the list of all properties you can use, and their default values:
```properties
# To access the options tab, hold down the ctrl key while cycling tabs. Disabling this
config property will disable the options tab as well, making it inaccessible.
BS_OPTIONS_GUI=true

# This property keeps track of whether or not the user has seen the better statistic screen
# before. It is used for drawing a red dot in the top right corner of the "Statistics" button.
# In other words, if the user never saw the screen before, a small red dot will let them know
# to click on the "Statistics" button.
SEEN_BSS=false

# This one is an extra unused feature I decided to include. At first I was gonna use it, but
# I then changed my mind, as I couldn't come up with a cool texture for the button.
# When turned on, the `betterstats:textures/gui/stats_btn_bg.png` image will be drawn below
# the "Statistics" button's text. You can use this to customize the button if you wish to.
# Don't forget to keep the texture's edges transparent, so as to let the game's button outline
# work properly. You can find the placeholder image you could use in the mod's `assets` folder.
BSS_BTN_IMG=false

# When enabled, you will be able to shift+[click/enter] an item stat to /give yourself that item.
# Requires permission level 2 or OP regardless of whether this property is enabled or not.
ALLOW_CHEATS=false

# Some modded entities might not support the way this mod handles and renders them, resulting in
# errors that end up crashing the game. This option makes this mod try to ignore those errors.
# For example, some entities may always assume they are in a ServerWorld, while this mod renders
# them on the screen using the ClientWorld.
# Please see COLOR_STAT_BG_ERRORED as well.
IGNORE_ENTITY_RENDER_ERRORS=true

# When enabled, you will be able to middle-mouse-click mod and item stats to open their Wiki
# article. For modded mobs and items, you will have to define their Wiki site manually using
# the Wiki config.
ENABLE_WIKI_LINKS=true

# When enabled, you will be able to left/right-mouse-click an item stat to open the REI
# screen for the given item. Requires the REI mod to be installed.
ENABLE_REI_LINKS=true

# Filters
FILTER_HIDE_EMPTY_STATS=false
FILTER_SHOW_ITEM_NAMES=true

# Colors for tooltips displayed by this mod
COLOR_TOOLTIP_TEXT=-1
COLOR_TOOLTIP_BG=-15794161
COLOR_TOOLTIP_OUTLINE=-15007682

# Statistics colors and content pane colors
COLOR_CONTENTPANE_BG=2013265920
COLOR_STAT_GENERAL_TEXT=-1
COLOR_STAT_BG=599045300
COLOR_STAT_BG_ERRORED=771724950
COLOR_STAT_OUTLINE=-4144960

# Category name colors:
# Certain stats such as item stats are divided into categories. Each category has it's
# name displayed on the top of the category. Item stats category texts always use the
# COLOR_CATEGORY_NAME_HIGHLIGHTED color. As for food and monsters killed stats, they
# use the COLOR_CATEGORY_NAME_NORMAL color. Once all food items were eaten in a given
# category or all hostile mobs were killed in a given category, the
# COLOR_CATEGORY_NAME_HIGHLIGHTED color will be used. This highlighted color acts as
# an indicator that you ate all food items or killed all monsters in a given category.
COLOR_CATEGORY_NAME_NORMAL=-922747136
COLOR_CATEGORY_NAME_HIGHLIGHTED=-256
```
When it comes to color properties, you need to assign them an integer representing the RGBA color you wish to use. As for obtaining integer numbers for given RGBA values, I have created a Java code snippet on the online compiler site that you can use right now to obtain the integer for any color you wish to use. You can see it by [clicking here](http://tpcg.io/_YRQJVE).

## Mob stat renderer config
*Under construction...*

## Mob and item Wiki sites config
*Under construction...*