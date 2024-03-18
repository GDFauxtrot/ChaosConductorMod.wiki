All of the work done for your custom story will be done in Inky. Make sure you're using the version of Inky provided in the "Getting Started" section of the wiki!

Firstly, create a new, empty Ink file using Inky. Take the included .ink file (TODO NAME) and place it in the same folder as the new Ink file you created, and write the following line at the top:

```
#include (TODO NAME).ink
```

This will ensure that your custom Ink story will be formatted exactly the way the game expects it to. You won't have to do anything with this other Ink file! (In fact, refrain from making any changes to it! You'll never need to.)

After this, you'll want to include a few special comments called "sections" underneath the ```#include``` from before! These sections will appear in the Custom stories menu, as well as affect a few other things about your story (refer to the section INK SECTIONS for a full list of supported sections). An example listing of sections might look something like this:

```
//name: My Date With Amy Rose
//author: Meeeeee
//version: v1.0
//customname: Karry
//description: You go out on a surprise date with Amy Rose on a high-tech train! Though not everything goes according to plan... make sure Dr. Eggman doesn't mess up your date!
//entrypoint: Custom_MyStartingKnot
```

You won't have to fully complete these sections - the only required one will be the "entrypoint" which should match the name of the Knot you're beginning your custom story with. If you're unfamiliar with the concept of Knots in Ink, refer to the guide listed in the GETTING STARTED section, but in short, you can think of these like "chapters" or "rooms" in your story.

Let's start by creating a Knot for the ```entrypoint`` we wrote before:

```
(TODO EMPTY KNOT)
```

(TODO Create a back-and-forth of Tails and Amy in the train talking to each other - basically explain the entire demo story, how to make branching paths, variables)

CUSTOM CHARACTERS

You'll want to refer to ADDING ART ASSETS subsection on CHARACTERS as a prerequisite for this section - I promise it's not long!

Once you've created your custom character portraits and they're properly sized, you'll be able to reference them in your Ink story just like the built-in characters, no extra steps added!

Double-check and make sure in your custom story folder, you've created the character folder according to the steps provided in CHARACTERS, and each portrait is correctly named. From there, simply address your character in Ink like any other:

```
(TODO CREATE CUSTOM CHARACTER DIALOGUE)
```

The above example would be referring to a character named Blonic

CUSTOM BACKGROUNDS

You'll want to refer to ADDING ART ASSETS subsection on BACKGROUNDS as a prerequisite for this section - I promise it's not long!

ADDING ART ASSETS

ADDING AUDIO ASSETS