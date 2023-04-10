# Contents
* [The Stimulation Gauge](#The-Stimulation-Gauge)
* [The Art](#Art-and-Sounds)
* [The NPCs](#The-NPCs)
* [Known Issues](#Known-Issues)
* [Stuff I'm Struggling With](#The-Tricky-Stuff)

***

## The Stimulation Gauge
- [X] Set up a pause Boolean so it doesn't fill up during cutscenes
- [X] Implement a cooldown feature for the different Wind-Down features
- [ ] Figure out if the Hide function is worth the potential reworking of code.
- [ ] Possibly put new requirements for when certain features can be used.
    - [ ] The hide mechanic is only available in certain spots on the map.

- [X] **BUG: The gauge doesn't reset to the base after talking to an NPC.**
    - Maybe put a bool or something there??
    - Worst case just Remove the stimulation sources from the NPCs entirely.

***

## Art and Sounds
Art:
- [ ] Backgrounds:
  - [X] A Logo!
  - [X] Title Screen
  - [X] Settings Screen
  - [X] Level Select Screen
  - [X] End Screen
    - [X] Level Won Screen??
    - [X] Level Lost Screen??
  - [X] Grocery Store:
    - [X] Butcher Aisle
    - [X] Aisles
    - [X] Entrance
  - [X] Player's House:
    - [X] Bedroom
    - [X] Hallways
    - [X] Kitchen
    - [X] Entrance
- [ ] Sprites:
  - [X] Level select sprites
  - [X] Wind-Down buttons
  - [X] Stimulation Sprites for the particle Effects
  - [X] (Optional): Encounter reaction buttons
  - [ ] Player sprites
    - [X] Idle animation
        - [X] "Cheery"
        - [X] "nervous"
    - [X] Walking animation
        - [X] "happy"
        - [X] "stressed"
    - [ ] an animation for each wind down.
        - [X] The first half of the wind Downs
        - [ ] Button 1
        - [ ] Button 2
        - [ ] Button 3
        - [ ] Hiding: enter
        - [ ] Hiding: stay
        - [ ] Hiding: leave (good)
        - [ ] Hiding: leave (bad)
    - [X] the meltdown sprites
        - [X] "looking around"
        - [X] "Anxious Idle"
        - [X] "falling"
        - [X] "Crying"
  - [X] Collection task sprites
    - [X] Grocery Store
    - [X] Player's House

Sounds:
- [ ] Music:
  - [X] Theme song??
  - [X] A different track for each level
  - [X] Game Over Song
  - [ ] Battle themes (for each level?)
  - [X] Victory song?? Idk
- [ ] Sound effects:
  - [ ] Conversation sounds of different people.

I need to learn what I want from the remaining levels before I add their assets to the list.

***

## The NPCs
- [X] Implement their sprites
- [ ] Have them walk around (If I decide to)
- [ ] Dynamic NPCs? (non-interactable sprites that change depending on your gauge, location, and even run in-front of the screen sometimes)
- [X] Have boss Sprites change over the course of the battle.
- [X] Make the encounter mechanic ("battles" where you have to successfully talk to people)
  - STORE encounter Sprites:
    - [X] Player
    - [X] Cashier "Karen" (Boss: 3 sprites?)
    - [X] Marco (Butcher)
    - [X] Polo (Alt Butcher)
    - [X] Jeremy (Friend #1)
    - [X] Marcus (Friend #2)
    - [X] Adam (Alt friend)
    - [X] Store stocker
  - HOME encounter Sprites:
    - [X] Player in Mirror (Boss: 4 Sprites)
    - [X] Moo-Moo (Dog)
    - [X] Mia (Alt pet: Cat)
    
***

## Known Issues
- [X] Player can walk around while in the battle mode.
- [X] As Dev Mode is still on, player can speed up or slow down gauge with arrow keys
- [X] HOW THE HECK DO I MAKE THE MAIN MENU MUSIC WORK?!
- [X] Sound effects still play when you're close to them or in a battle. Either lower their volume or change the reverb.
- [ ] Pressing the wind-down before entering an encounter causes the gauge to rise during the encounter.
    - [ ] Trouble leaving the following encounter.
    - [ ] Crying sound effect plays during the "Game Won" screen.
- [ ] DEBATE: The wind-down buttons don't pause whenever you are in an encounter.

***

## The Tricky Stuff
- [X] Make the stimulants adjust their modifier based off how close the player is to the center. 
    - *Because of how the Modifier currently works, having two dynamic ones next to each other causes problems.*
- [X] Add sounds to stimulants that dynamically work based off source. If I can get the modifier to work, sound should work, too.
- [X] Add a randomizer for the different tasks in the level
- [X] Change the volume/rendering of the NPCs depending on their state (See [Known Issues](#Known-Issues) above)
- [ ] Make it so that if someone spots you during an "unusual" wind down, the gauge rises instead of falls.
- [ ] Rework the code for the Encounter tasks so that I can add a feedback page after someone presses a button.