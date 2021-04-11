## Greetings
Hey Developer!

In order to allow you to adapt the plugin to your server, I developed an API so that you can change as many aspects as possible.

In the following small tutorials, I assume that this is not your first Java programming session with the bukkit API so as not to waste time going back over details like : <a href="https://www.youtube.com/results?search_query=how+to+install+eclipse" target="_blank">how to install an IDE as eclipse</a> and <a href="https://www.youtube.com/results?search_query=how+to+create+first+bukkit+plugin" target="_blank">how to create its first bukkit plugin</a>. There's already a lot of really good tutorials on the internet for that.

### Available Tutorials
* [How to create your own sheeps](https://github.com/Roytreo28/UltimateSheepWars/wiki/Custom-Sheeps)
* [How to create your own boosters](https://github.com/Roytreo28/UltimateSheepWars/wiki/Custom-Boosters)
* [How to create your own kits](https://github.com/Roytreo28/UltimateSheepWars/wiki/Custom-Kits)

Some piece of examples are available in the [code section](https://github.com/Royalphax/UltimateSheepWars).

### What else ?
* You can listen to four unique events of UltimateSheepWars :
    * `fr.asynchronous.sheepwars.core.event.usw.SheepGiveEvent`
    * `fr.asynchronous.sheepwars.core.event.usw.SheepLaunchEvent`
    * `fr.asynchronous.sheepwars.core.event.usw.GameStartEvent`
    * `fr.asynchronous.sheepwars.core.event.usw.GameEndEvent`

:arrow_right_hook: If their names don't tell you anything, there should be a little description in the [javadocs](https://royalphax.github.io/UltimateSheepWars/) for you.
* You can get a player's game data by using the method `getPlayerData(OfflinePlayer)` of `fr.asynchronous.sheepwars.core.data.PlayerData`.
* _Other tips will be added over the time_

Thanks for reading & hope it helps !


Regards,<br/>Royalpha from the [Asynchronous Developers Team](https://twitter.com/AsyncDevTeam).