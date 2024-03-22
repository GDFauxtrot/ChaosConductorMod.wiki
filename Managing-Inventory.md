Managing inventory in your custom story is a special case that requires a bit more in-depth detail. Follow along and learn how to use the already in-game inventory items, as well as create your own custom inventory items!

Inventory items should also not be confused with the in-environment equivalent items, or any triggers that give them to the player - the concept of items and inventory is a bit looser than that (and currently this mod does not support creating in-world objects for the player to interact with -- yet!)

# Using Existing Inventory Items

Utilizing the existing Inventory items is pretty straightforward. There are a few helper functions to let you add and remove Inventory list items to the player's current inventory (see "Inventory" in the Ink Variables section).

So, if you wanted to repurpose Amy's Hammer as a plot point, you would simply give it to the player like this:

```
~ getItem(amyshammer)
```

And, you would check if the player was holding Amy's Hammer like this:

(TODO bake this into Conductor-Core.Ink with a "hasItem" function)
```
{ Inventory ? amyshammer:
    (Things to happen if player has Amy's Hammer)
- else:
    (Things to happen if player does not have Amy's Hammer)
}
```

(TODO MOVE TO DOCUMENTATION)
All of the built-in inventory items are listed below, and also defined in Conductor-Core.ink:

Value | Inventory Item Name        | Preview
------|----------------------------|----------
1     | crackonshelf               |
2     | stick                      |
3     | amyshammer                 |
4     | usedcups                   |
5     | smashedarcade              |
6     | menu                       |
7     | mirageexpressmanual        |
8     | shadowslock                |
9     | librarymap                 |
10    | vectorticket               |
11    | crumpledpaper              |
12    | hiddenpassage              |
13    | keyring                    |
14    | blowdart                   |
15    | blueprints                 |
16    | brokenrobotarm             |
17    | trainmap1                  |
18    | trainmap2diningcloset      |
19    | trainmap3messydiningcar    |
20    | trainmap4saloon            |
21    | trainmap5library           |
22    | trainmap6casino            |
23    | trainmap7lounge            |
24    | trainmap8conductorcar      |
25    | trainmap9lockdowndiningcar |

There are a lot of inventory items unique to the built-in story, which is why you may want to figure out how to add inventory items of your own...


# Adding New Inventory Items

(**NOTE:** This feature is **NOT AVAILABLE** yet!! I wrote this documentation ahead of time, as I intend for the behavior of custom inventory items to basically match the existing items, just so there's no extra steps involved in utilizing custom items alongside the built-in ones. If any extra steps get added, or something doesn't work the way I expect it to, this documentation will be updated!)

The Ink variable "Inventory" is a set-in-stone collection of enumerated values, AKA a "List" in Ink. It is also inextricably tied to the game via variable and value checks, AssetBundle name matches, etc... somehow we would want to *extend* the Inventory list to include our own custom items, right? Well, using a bit of Ink trickery (and some extra work from Chaos Conductor), we can actually *add* our own items to the Inventory list and use them in-game!

Taking a look at the definition for Inventory, there are 25 items the player can possibly hold. However, if we wish to, we could extend the definition of Inventory by adding entries at the end of the list! How do we do this?

In order to do so, we'll first have to note that each Inventory item has a numbered value attached to them. So as long as we assign *any* number after 25 to your custom Inventory item, it'll be valid. Here is how you would create a new Inventory item named "chilidog", and another named "ring":

```
~ Inventory.chilidog = 26
~ Inventory.ring = 27
```

By putting this at the top of your Ink after the ```INCLUDE Conductor-Core.Ink``` line, you will be effectively extending the definition of Inventory with your own new item! Note that "chilidog" contains a value of 26 and "ring" is 27, which should not conflict with the original Inventory items as the list ends at 25. Hell, we could assign "chilidog" to 99999 and it would still be okay! (My recommendation, however -- stick to counting up from 26).

From here, assigning images to custom inventory items is simple: create a folder called "Items" in your custom story folder, and place your inventory item PNG images in there with a file name that *exactly matches* the name in Ink (minus the "Inventory." part)! Following up with the example above, I'd place the following files into my "Items" folder:

```
chilidog.png
ring.png
```

As for the size of the file - you'll want to stick to square PNG files, with a resolution of 256x256 pixels. Different sized images may appear squashed & stretched, or too big/small!
