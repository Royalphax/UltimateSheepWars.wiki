### Introduction
In this tutorial, we will explain how to use the latest API version for developers in order to create your own boosters.

We will assume that this is not your first Java programming session with the bukkit API so as not to waste time going back over details like : <a href="https://www.youtube.com/results?search_query=how+to+install+eclipse" target="_blank">how to install an IDE as eclipse</a> and <a href="https://www.youtube.com/results?search_query=how+to+create+first+bukkit+plugin" target="_blank">how to create its first bukkit plugin</a>. There's already a lot of really good tutorials on the internet for that.

### Add plugin as a dependency
First of all, you will need to add <a href="https://files.therenceforot.fr/USW-DEV-API.jar">`USW-DEV-API.jar`</a> to the Librairies of your plugin if it's not already done.

**Eclipse Path :** _Right click on your Java Project → Build Path → Configure Build Path → Librairies → Add External JARs..._

### Your first booster class
Then, you can create a new class with your booster's name. In this tutorial, we will take as example the more sheep booster.

Now that you've created your class, you can extend it with `SheepWarsBooster` located at `fr.asynchronous.sheepwars.core.booster.SheepWarsBooster`, then add the default methods & constructor to your class.

It should look something like this :
```java
public class MoreSheepBooster extends SheepWarsBooster
{
    public MoreSheepBooster() {
        super(name, displayColor, duration);
    }

    @Override
    public boolean onStart(final Player player, final TeamManager team) {
        return true;
    }
    
    @Override
    public void onFinish() {
	// Do nothing
    }
}
```
A strong description of each method & constructor is available thanks to the [javadocs](https://royalphax.github.io/UltimateSheepWars/).

Regarding our example :
* `onStart([...])` _The more sheep booster is special because it is an instant booster. We mean that its duration must be 0. Indeed, when activated, it only gives one sheep to the players in the shooter team. It gives no effect that lasts in time. So we just need to give one sheep to every player in the shooter team._
```java
for (final Player teamPlayer : team.getOnlinePlayers()) {
    SheepWarsSheep.giveRandomSheep(teamPlayer);
}
return true;
```
* `onFinish([...])` _As the effect of this booster is instantaneous, we have nothing to do when it ends. Also, note that it ends as fast as it starts and so we could give the sheep either in the first method or in this one. It wouldn't change anything._
```java
// Do nothing
```

You can have a look at the final class MoreSheepBooster [here](https://github.com/Royalphax/UltimateSheepWars/blob/master/boosters/MoreSheepBooster.java).

Moreover, some trickier booster classes are available in the [code section](https://github.com/Royalphax/UltimateSheepWars/tree/master/boosters).

### Register your booster
Finally, to register your booster, simply use `SheepWarsAPI.registerBooster(<Instance of your booster class>);`

If you have any question, feel free to contact us on [Twitter](https://twitter.com/AsyncDevTeam). It will be a pleasure to help you to use our product.

Have a good day/night !