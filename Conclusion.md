Now that we've exhaustively covered the information in this guide, we're left with an Ink file that should look something like this:

```
INCLUDE Conductor-Core.ink

# title: My First Mod
# author: gdfauxtrot
# version: 1.0.0
# description: My first mod!
# playername: Sonic
# modstart: Scene_MyFirstMod


=== Scene_MyFirstMod ===
# inherit_environment: Library

>>>>ParseTags() # exit: allinstant

~ emptyInventory()

>>>>PlayMusic(diningcar1)

>>>>EstablishingShot(Title Shot!)

~ ALLOW_SAVE_LOAD = true

Tails:: This is a test scene! #stage:left #face:right #expression:supportive #animatein
Amy:: The possibilities are endless! #stage:right #face:left #expression:happy #animatein
Tails:: What are you thinking, {PLAYER_NAME}? #expression:explaining
Barry:: <style=Thought>I can express my thoughts like this...</style>
Barry:: <style=Thought>...and show key items</style> <style=CarName>like this!</style>
Barry:: I'm thinking about...

    *   [thos beans]
        Barry:: them mofuckin beans, yo.
    *   [How cool this is!]
        Barry:: ...how cool these modding tools are!
        
- Tails:: Haha that's great! (what a weirdo!)
>>>>FadeToBlack(3)
-> DONE
```

Feel free to copy-paste this snippet to use as a jumping off point for your own custom story!

Now that we've covered all of this, you're ready to write your own characters, pose them in-game and apply expressions, and create branching narratives using Ink's many features.

Remember: Don't forget to save often, and always export your Ink to JSON before testing!