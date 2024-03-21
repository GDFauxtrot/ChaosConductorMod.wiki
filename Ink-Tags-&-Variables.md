# Ink Variables

This section contains a list of pre-defined Ink variables, as well as what they do. These variables are tied to common game functions on the C# game code side. Their definitions have also been painstakingly re-created in "Conductor-Core.ink" in a way that is compiler-accurate to the original game's story Ink (minus comments), for your reference!

Some of these variables are one-off and very specific - you may never need (or want) to touch them! So, the variables are broken up into sections below.


## Common Globals

Variable Name                    | Type   | Usage
---------------------------------|--------|--------
PLAYER_NAME                      | string | The player's name (don't set in Ink! Use #forcedname or let player set it themselves!)
ALLOW_SAVE_LOAD                  | bool   | Toggle true/false to enable or disable saving


## Screen Effect States

Variable Name                    | Type   | Usage
---------------------------------|--------|--------
IN_INTERROGATION                 | bool   | Enables the "Interrogation" letterbox effect
POETRY_CURTAINS_ACTIVE           | bool   | Enables the delightful Chao curtains during Espio's poetry


## Inventory

Variable Name                    | Type   | Usage
---------------------------------|--------|--------
Inventory                        | LIST   | The LIST of Inventory items in the game. (See Managing Inventory for more information)
INVENTORY_SELECTED_ITEM          | string | The Inventory item name last selected in the UI


## One-off Story Variables

Variable Name                    | Type   | Usage
---------------------------------|--------|--------
ArcadeMachineIsBroken            | bool   | Tracks whether or not the arcade machine in the Saloon is busted
TAILS_HAS_TICKET                 | bool   | Tracks whether or not Tails is seen holding a ticket in the opening sequence
NAPKIN_HOLDER_HAS_TICKET         | bool   | Tracks whether or not a ticket is seen sitting inside the napkin holder in the opening sequence
PrintedImage                     | string | Can be either "SONIC_ROWING" or "SONIC_SINGING". Used when the player uses the printer to print out one of two possible images of Sonic (and who wouldn't?)
CONDUCTOR_CAR_TRASHCAN_CLICKABLE | bool   | Used to set whether or not the trash can in the Conductor's Room is interactable
WardrobeOpen                     | bool   | Tracks whether the wardrobe closet in the Lounge is open or closed
SafeDoorOpen                     | bool   | Tracks whether the safe room door during Rouge's heist is open or closed
SafeEggStolen                    | bool   | Tracks whether the egg inside the safe room during Rouge's heist is visible or not


## Unused Variables

These are Ink variables that are unused in-game, either on accident or because they were used for a playtesting demo test version still intact in the original Ink files (woah!). You will never need to use these, ever... but for documentation's sake, here they are:

Variable Name                    | Type   | Usage
---------------------------------|--------|--------
knucklesAngry                    | bool   | Knuckles angy? (Bool test)


ClosetDoorIsBlocked
LibraryDoorUnlocked
FoundPassage
IsLoungeExitOpen
LOCKDOWN_DINING_DOOR_OPEN
SCREEN_IN_LOCKDOWN_MODE
IN_LOCKDOWN