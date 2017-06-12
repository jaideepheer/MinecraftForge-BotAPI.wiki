
### Welcome to the **BotAPI** wiki!

This page tells you about the mod BotAPI and gives you a hint on how to get started.

**BotAPI** is a mod for **MinecraftFroge** which provides an API to control every **_compatible game entity_** and use custom **AI logic** on it.

The basic layout of a bot is as follows :-
<blockquote><table>
<tr>
<td>
<img src="https://github.com/eileen12/MinecraftForge-BotAPI/raw/master/Wiki/images/Basic%20Layout.png" width=1200 /><br />
</td>
<td>

* The **Entity** to be controlled is **binded** to a **Body** which provides basic functions like movement/look functions.

* The **Body** is then passed to a **Bot** which manages the **Actions** and **Responsibilities** gives to it.
</tr>
</table></blockquote>
 
Note that the **Bot** maintains two separate **threads** to manage the actions and responsibilities.