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

There are a lot of [inventory items](https://github.com/GDFauxtrot/ChaosConductorMod/wiki/Inventory-Items) unique to the built-in story, which is why you may want to figure out how to add inventory items of your own...


# Adding New Inventory Items

The Ink variable "Inventory" is a set-in-stone collection of enumerated values, AKA a "List" in Ink. It is also inextricably tied to the game via variable and value checks, AssetBundle name matches, etc... somehow we would want to *extend* the Inventory list to include our own custom items, right? Well, using a bit of trickery from Chaos Conductor, we can actually do this and *add* our own items to the Inventory list for use in-game!

In order to create new Inventory items, there are two main areas to make your changes: in your custom story Ink, and in a special folder in your custom story.

In your custom story Ink, to kick off your new Inventory items you'll want to begin by creating a special list called ```CustomInventory```. I recommend doing this around the top of your custom story Ink, below your author/description/version/etc. tags and above your first story knot.

The names of the inventory items you'll be providing in ```CustomInventory``` will be with no punctuation, capitalization or spaces. Essentially, treat them like variable names or code words!

Additionally, you'll be specifying your items' names and descriptions with special tags in the following format:

```
customitem_[inventory item name]_name: [Full Inventory Item Name]
customitem_[inventory item name]_description: [Full Inventory Item Description (keep it relatively short!)]
```

So, for an example where I wish to add two new inventory items to the game, a Chili Dog and a Ring:

```
INCLUDE Conductor-Core.ink

# title: My First Story
# author: gdfauxtrot
...
# modstart: Scene_StoryStart


LIST CustomInventory = chilidog, ring

# customitem_chilidog_name: Chili Dog
# customitem_chilidog_description: A tasty treat! Hey, didn't Sonic want one?

# customitem_ring_name: Ring
# customitem_ring_description: Everyone seems to carry at least one!


=== Scene_StoryStart ===
...
```

In the example above, you can see two inventory entries in ```CustomInventory```: "chilidog" and "ring". These inventory names will be what you use to refer to them when adding or removing from the player. There are also two tags for each inventory item that specify their in-game name and a short description. Neat!

From here, assigning images to custom inventory items is simple: create a folder called "Inventory" in your custom story folder, and in there, create a folder with the same name as the inventory item. From there, each folder should contain at least one image, and a second optional image:
  * "image.png" - Your main inventory item image. It can be of any size, but there are a few important things to note:
    1) **Keep the aspect ratio relatively square.** You can make your canvas mostly transparent and have any shaped object inside the canvas, as long as the final image maintains that square-ish size.
    2) **Keep your art cropped in at most 80% of the canvas.** *THIS IS CRUCIAL!* All in-game inventory items have some padding between the art and the border of the canvas, about 10% on each side. I recommend making some kind of guide square that is the same size as the image, but then shrunken down at most 80% of its original size in each direction.
  * "closeup.png" - The full-screen image shown when inspecting the item with the in-game Inspect (magnifying glass) button.
    1) **This image CAN be omitted!** If you don't make a "closeup.png" file, the original inventory item will be shown instead, but just larger on-screen. It's best to use this image as a way to show details of items, inspect the other side of it, and so on - get creative with it!

If you followed along and created a "chilidog" and "ring" in your custom inventory, your customs folder should contain something like this:

```
Inventory\
    chilidog\
        image.png
        closeup.png (OPTIONAL)
    ring\
        image.png
        closeup.png (OPTIONAL)
```

With this, you should be done! You can now give your player custom inventory items with the ```getItem``` Ink function. If you wanted to give your player the Chili Dog described above:

```
~ getItem(chilidog)
```

...and if you wanted to take it away:

```
~ removeItem(chilidog)
```

If you're familiar with Ink, you might be asking... how does this work? ```getItem``` and ```removeItem``` alters the main Inventory list and we didn't define these items in that list. Additionally, we can't change the Inventory definition after it's been defined. This should not be possible to do in Ink!

The way the ```CustomInventory``` interacts with Inventory is actually simple: upon loading the main story's Ink and our own custom Ink, Chaos Conductor looks for the ```CustomInventory``` list and adds each entry into the original Inventory's listDef, assigning new enum values to them as well that don't collide with the originals. Then, the combined Ink file is loaded up into the system and executed. When we use ```getItem``` and ```removeItem```, the names passed in will refer to the new custom entries we injected into Inventory!

One last thing to note: *Inventory items do not have a quantity!* You can either carry something, or not. If you wanted to signify carrying multiple of an item, you will have to be really creative in Ink and create custom inventory items that represent quantities of an item, and carefully manage how to add and subtract those items. (I would recommend tracking a variable for quantity of an item, and creating a function to "update" the quantity item: if player has 1 rock, give them "rock". if player has 2 rocks, remove all rocks and give them "2rocks". if player has 3 rocks, remove all rocks and give them "3rocks"... and so on)