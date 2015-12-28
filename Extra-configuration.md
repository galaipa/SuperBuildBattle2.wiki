![](http://i.imgur.com/ravaPNm.png?1)

The plugin is avaliable in multiple languages that can be selected in the config:

- Basque [eu]

- English [en]

- Spanish [es]

- French [fr]  -By TheIntelloBox-

- Portuguese [pl]

- Czech [cz] -By ypxo-

- Catalan [ca] -By maariiio3-

- Swedish [se] -By- Amer2013- 

- Dutch [nl] -By tredelijkheid-

- Chinese [zh] -By 4one_R-


If you translate the plugin to an other language send it to me, so I can add it to next release!

![](http://i.imgur.com/08KLo7s.png?1)

You can set the rewards of the game in the config:

**Command:** You can set a command that will be runned at the end of the game for each player. The variable for the player name is $player$

**Vault:** You can give the players money rewards. You need to have Vault and an economy plugin installed

**PlayerPoints:** Give the players points using the PlayerPoints plugin

![Signs](https://proxy.spigotmc.org/71073d17bde3acc8876e2bb398f6a43d2306f538?url=https%3A%2F%2Fi.imgur.com%2Fq0cN9wJ.png)

You can create interactive signs easily. You just have to writte [BuildBattle] in the first line and Join in the third. You can also create leave signs writting leave instead of join.

![Sign](https://www.spigotmc.org/attachments/cartel-png.47241/)
### **Commad Whitelist**
All commands are blocked during the game, but there is a whitelist, where you can add the commands you don't want to be blocked. You can add them manually in the config, or using this commands:
* /bbadmin cmdwhitelist add [Command with out the /]
* /bbadmin cmdwhitelist remove [Command with out the /]
* /bbadmin cmdwhitelist list 

### **Item BlackList**
You can block certain items to be used during the game. For that you just have to add their material names to the blacklist. Writte the items like in [this list](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html). You can add them using the commands:
* /bbadmin itemblacklist add [Item name]
* /bbadmin itemblacklist remove [Item name]
* /bbadmin itemblacklist list 

### Start Command
You can run a command to each player who joins the game. The prefix for the player name is $player$