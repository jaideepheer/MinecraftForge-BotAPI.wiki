
### Welcome to the **BotAPI** wiki!

This page tells you about the mod BotAPI and gives you a hint on how to get started.

**BotAPI** is a mod for **MinecraftFroge** which provides an API to control every **_compatible game entity_** and use custom **AI logic** on it.

The basic layout of a bot is as follows :-
<table>
<tr>
<td>
<img src="https://github.com/eileen12/MinecraftForge-BotAPI/raw/master/Wiki/images/Basic%20Layout.png" width=800 /><br />
</td>
<td>

***

* The **Entity** to be controlled is **binded** to a [**Body**](../blob/master/src/main/java/mod/jd/botapi/Bot/Body/Body.java) which provides basic functions like movement/look functions.
> * The [**Body**](../blob/master/src/main/java/mod/jd/botapi/Bot/Body/Body.java) executes its **update()** functions on the **Game's Events**.

***

* The [**Body**](../blob/master/src/main/java/mod/jd/botapi/Bot/Body/Body.java) is then passed to a [**Bot**](../blob/master/src/main/java/mod/jd/botapi/Bot/Bot.java) which manages the [**Body**](../blob/master/src/main/java/mod/jd/botapi/Bot/Body/Body.java) according to the [**Algorithm**](../blob/master/src/main/java/mod/jd/botapi/Bot/AI/Algorithms/Algorithm.java) given to it.

> * The [**Bot's onTick()**](../blob/master/src/main/java/mod/jd/botapi/Bot/Bot.java#L90) function runs on a separate **thread** synchronized with the **Game's tick events**.
> * The [**Bot's onTick()**](../blob/master/src/main/java/mod/jd/botapi/Bot/Bot.java#L90) function provides tick updates to its [**Algorithm**](../blob/master/src/main/java/mod/jd/botapi/Bot/AI/Algorithms/Algorithm.java).
***


</tr>
</table>
 
Note that the [**Bot**](../blob/master/src/main/java/mod/jd/botapi/Bot/Bot.java) maintains a separate **thread** to follow the [**Algorithm**](../blob/master/src/main/java/mod/jd/botapi/Bot/AI/Algorithms/Algorithm.java) given to it.

> # To Be Continued...