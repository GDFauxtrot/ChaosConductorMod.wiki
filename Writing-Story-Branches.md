Let's continue our example from before by prompting the player to choose their response to Tails:

```
Barry:: I'm thinking about...

    *   [thos beans]
        Barry:: them mofuckin beans, yo.
    *   [How cool this is!]
        Barry:: ...how cool these modding tools are!
        
- Tails:: Haha that's great! (what a weirdo!)
>>>>FadeToBlack(3)
```

They're pretty silly responses, but this example demonstrates how the player can be prompted to respond in conversations! This is called "[branching](https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md#5-branching-the-flow)" in Ink, and alongside Knots and Diverts, make up the majority of what you'll be writing in your custom story. Once again, breaking this snippet down:

  * The player's responses are listed in the form of indented bullet points, with brackets around the option text. This is the text that shows up on the option.
  * Each decision leads into a single line of text from the player. This is by no means the only way of handling branching, but is one of the simplest. Common ways of utilizing branches is by either bunching all of the dialogue into that response (ie. a short branching path), utilizing a divert (->) to send the player to another knot, or using a variable to mark that the player chose a certain option with the intent of checking that variable later.
  * It appears that each response in this example doesn't actually go anywhere, but instead lead to the same puzzled response from Tails at the end. The line starting with a dash (-) is called a "gather", and is one option of finishing a branch. (It is also the easiest to make but also the least consequential - try to give your branches some reason for being there!)
  * The last line ```FadeToBlack``` is a C# function that fades the screen to black, with a 3-second timer as the duration.