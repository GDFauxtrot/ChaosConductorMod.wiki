In order to add custom characters to your game, you will first need to follow the guide for "[Writing Your First Custom Story](https://github.com/GDFauxtrot/ChaosConductorMod/wiki/Writing-Your-First-Custom-Story)" up to the "[Starting Off Your Story](https://github.com/GDFauxtrot/ChaosConductorMod/wiki/Starting-Off-Your-Story)" section. (tl;dr you will just need a custom story folder in the "customs" folder you placed from your Chaos Conductor download!)

***

Inside your custom story folder, create a folder titled "Characters" (case insensitive!), then inside the "Characters" folder, create a folder whose name matches the name of the character you're adding to the game. (This does mean some symbols will not be supported! If needed, I could revise this approach later on.)

Inside this new character folder you created, you can simply drop your portrait PNG's in here, give the PNG's a special name, and... that's it! You're able to use your character portraits in your custom story using Ink.

The naming convention for character portraits is as follows:

```
charname-expression.png
```

  * "charname" is the name of your character, but lowercase
  * "expression" is the name of this expression

Now, one thing I'd like to bring up before we start diving into the Ink side of things -- *how big is your character going to look in-game? And which way are they facing?*

Well, for the first question, this is something that is going to come down to the size of your character portraits. **For reference:** The default expression for Tails is 687 pixels tall! I chose Tails as a reference instead of Sonic, because Tails can be visible for much of the game and stands next to nearly everyone else, and also the hat Tails wears does not affect the overall height of the portrait unlike Sonic.

Unless you really want to go and make exact canonical sizing decisions for your custom characters, I'd say simply *shoot for the 700-800 pixel height range* for your own portraits, or somewhere thereabouts. (I would recommend drawing your characters at least double your intended in-game size, and then scaling the exported portraits down, in case you want to change your character's height later!) If you intend to make a large character, go around or above 850 pixels, and if you want to make a small character, aim for somewhere around 650 pixels or lower!

For the second question, just remember that **all** character portraits must be drawn facing **left**! And try to avoid writing any sort of text, since if the character ever faces the other direction, the portrait (and subsequently, the text) will be horizontally mirrored!

***

Once you've created your custom character portraits and they're properly sized, you'll be able to reference them in your Ink story just like built-in characters would!

Let's use an example: we want to import our totally original character, Blonic, into a custom story.

Once we've created our "Blonic" folder under the "Characters" folder in your custom story directory, we can import all of our expressions for Blonic:

```
blonic-default.png
blonic-surprised.png
blonic-upset.png
blonic-puzzled.png
...
```

Now, let's put Blonic into the story somewhere:

```
Tails:: Hey Sonic! Do you have the time? #stage:left #face:right #expression:excited #animatein
Blonic:: I'm not Sonic! #stage:right #face:left #expression:surprised #animatein
Blonic:: I'm my original character, Blonic! #expression: default
Tails:: Wait... what..? #expression:worried
Blonic:: People keep confusing me with that other guy -- they need to get their facts straight! #expression:upset
Tails:: (How embarrassing!) #expression:speechless
```

It's really that simple, just like using any other in-game character!

***

One last thing to note about custom characters: if your custom character's name and expression matches any in-game character name and expression, then it's the *custom character* portrait that will be shown instead!

So, say you wanted to make all new art for an in-game character, like Knuckles. All you would need to do is create a "Knuckles" character folder, and make your own portraits with the same expression names as the ones used for Knuckles:

```
knuckles-angry.png
knuckles-awkward.png
knuckles-default.png
knuckles-determined.png
...
```

A full list of in-game character names and expressions are listed in the Documentation!! (TODO ADD THIS)

(Also -- you may *add* new expressions to in-game characters with this method, but by simply making sure your expression names don't match any of theirs!)