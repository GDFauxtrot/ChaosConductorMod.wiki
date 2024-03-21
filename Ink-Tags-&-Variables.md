# Ink Variables

This section contains a list of pre-defined Ink variables, as well as what they do. These variables are tied to common game functions on the C# game code side. Their definitions have also been painstakingly re-created in "Conductor-Core.ink" in a way that is compiler-accurate to the original game's story Ink (minus comments), for your reference!

Some of these variables are one-off and very specific - you may never need (or want) to touch them! So, the variables are broken up into sections below.


## Common Globals

Variable Name                    | Type   | Usage
---------------------------------|--------|--------
PLAYER_NAME                      | string | The player's name (don't set in Ink! Use "# playername" or let player set it themselves!)
ALLOW_SAVE_LOAD                  | bool   | Toggle true/false to enable or disable saving in the pause menu


## Screen Effect States

Variable Name                    | Type   | Usage
---------------------------------|--------|--------
IN_INTERROGATION                 | bool   | Enables the "Interrogation" letterbox effect
POETRY_CURTAINS_ACTIVE           | bool   | Enables the delightful Chao curtains during Espio's poetry


## Inventory

See the section Managing Inventory (TODO WRITE THIS SECTION) for more information on the in-game inventory, as well as how to make your own Inventory items.

Variable Name                    | Type   | Usage
---------------------------------|--------|--------
Inventory                        | LIST   | The LIST of built-in Inventory items in the game
INVENTORY_SELECTED_ITEM          | string | The Inventory item name last selected in the UI


## One-off Story Variables

Variable Name                    | Type   | Usage
---------------------------------|--------|--------
ArcadeMachineIsBroken            | bool   | Tracks whether or not the arcade machine in the Saloon is busted
TAILS_HAS_TICKET                 | bool   | Tracks whether or not Tails is seen holding a ticket in the opening sequence
NAPKIN_HOLDER_HAS_TICKET         | bool   | Tracks whether or not a ticket is seen sitting inside the napkin holder in the opening sequence
PrintedImage                     | string | Can be either "SONIC_ROWING" or "SONIC_SINGING". Used when the player uses the printer to print out one of two possible images of Sonic (and who wouldn't want to do the same?)
CONDUCTOR_CAR_TRASHCAN_CLICKABLE | bool   | Used to set whether or not the trash can in the Conductor's car is interactable
WardrobeOpen                     | bool   | Tracks whether the wardrobe closet in the Lounge is open or closed
SafeDoorOpen                     | bool   | Tracks whether the safe room door during Rouge's heist is open or closed
SafeEggStolen                    | bool   | Tracks whether the egg inside the safe room during Rouge's heist is visible or not
ClosetDoorIsBlocked              | bool   | Tracks whether the shelf inside the Closet is blocking the exit door or not
LibraryDoorUnlocked              | bool   | Tracks whether the Library door to the Casino is locked or unlocked
FoundPassage                     | bool   | Tracks whether the secret passage in the Lounge wardrobe to the Library is accessible or not
IsLoungeExitOpen                 | bool   | Tracks whether the Lounge door to the Conductor's car is accessible or not
IN_LOCKDOWN                      | bool   | Controls the background image in the Conductor's car to be the "lockdown" background or not
LOCKDOWN_DINING_DOOR_OPEN        | bool   | Tracks where the door in the Dining room during lockdown is open or barred shut
SCREENS_IN_LOCKDOWN_MODE         | bool   | Controls the screens in the Dining room whether they show the Eggman lockdown graphic or not


## Unused Variables

These are Ink variables that are unused in-game, either on accident or because they were used for a playtesting demo test version still intact in the original Ink files (woah!). You will never need to use these, ever... but for documentation's sake, here they are:

Variable Name                    | Type   | Usage
---------------------------------|--------|--------
knucklesAngry                    | bool   | Knuckles angy? (Bool test)
