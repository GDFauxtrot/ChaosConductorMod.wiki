Before we begin with any sort of characters or dialogue writing, we'll need to set up our custom story environment. This will be the place where you'll do all your work, including any assets you might want to bring into the game.

Start by creating a folder for your custom story. It's best to do so by navigating to the "customs" folder you copied from this mod's release contents, and creating your new folder inside of "customs" with a unique name. Any valid folder name is okay, but take note that once you decide to share your custom story, this name must remain locked in place if you wish for save files to work properly! (It's best to use different folders for updated versions of custom stories to avoid crashes -- I haven't tested this stuff out yet very much!)

For example: I created a custom story folder named "MyFirstMod" and placed it in the customs folder on my drive. The file path should look something like this:

```
C:\Users\{Your Windows Username}\AppData\LocalLow\Sonic Social\The Murder of Sonic The Hedgehog\customs\MyFirstMod
```

One thing I'd 100% recommend is to create a shortcut link to this folder and place it somewhere you can quickly access!

Now, from here, create a new **empty** Ink file inside your new folder using Inky. From your Chaos Conductor download, take the file titled "Conductor-Core.ink", and place it in your own custom stories folder. Then, write the following line at the top of the empty Ink file you created:

```
INCLUDE Conductor-Core.ink
```

This will ensure that your custom Ink story will be formatted exactly the way the game expects it to. You won't have to do anything else with "Conductor-Core.ink"! (In fact, refrain from making any changes to it! It's simply there to help Inky export your story, as well as be a bit of a reference guide for more advanced usage.)

After this, you'll want to include a few special lines of Ink, called "Tags", underneath the ```INCLUDE``` line from before. These tags will be used by Chaos Conductor to populate information about your story in the Custom stories menu, as well as affect a few other things about your story (refer to the section "Ink Tags" for a full list of supported tags). An example listing of tags might look something like this:

```
# title: My First Mod
# author: gdfauxtrot
# version: 1.0.0
# description: My first mod!
# playername: Sonic
# modstart: Scene_MyFirstMod
```

You don't have to include all of these tags - the only required one is the ```modstart``` line, which should match the name of the knot you're beginning your custom story with. If you're unfamiliar with the concept of "Knots" in Ink, [refer to this guide](https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md) for Ink terminology and features, but in short, you can think of these like "chapters" or "rooms" in your story, or they can also be used as branching paths for dialogue.

Go ahead and save your Ink file in the folder you created. (Remember to save often!) The file name can be anything, but it's best practice to keep it simple. My advice is to simply make it the same as the folder name you created -- in this case, I'd call it "MyFirstMod.ink".

Now that we've gotten this far, if you're following along, you should have a folder inside the "customs" folder which you placed (or created) inside of TMoStH's AppData folder, with two files inside: Your custom story Ink (ie. "MyFirstMod.ink"), and "ChaosConductor-Core.ink".