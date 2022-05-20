# Contents
* [The Stimulation Gauge](#The-Stimulation-Gauge:)
* [The NPCs](#The-NPCs:)
* [Stuff I'm Struggling With](#The-Tricky-Stuff:)

***

## The Stimulation Gauge:
- [X] Set up a pause Boolean so it doesn't fill up during cutscenes
- [ ] Implement a cooldown feature for the different Wind-Down features
- [ ] Possibly put new requirements for when certain features can be used.
- [ ] **BUG: The gauge doesn't reset to the base after talking to an NPC.**
    - Maybe put a bool or something there??
    - Worst case just Remove the stimulation sources from the NPCs entirely.

***

## The NPCs:
- [ ] Implement their sprites
- [ ] Have them walk around
- [X] Make the encounter mechanic ("battles" where you have to successfully talk to people)
  - STORE encounter Sprites:
    - [ ] Player
    - [ ] Cashier (Boss: 3 sprites?)
    - [ ] Marco (Butcher)
    - [ ] Polo (Alt Butcher)
    - [ ] Jeremy (Friend #1)
    - [ ] Marcus (Friend #2)
    - [ ] Adam (Alt friend)
    - [ ] Store stocker
    
## The Tricky Stuff:
- [X] Make the stimulants adjust their modifier based off how close the player is to the center. 
    - *Because of how the Modifier currently works, having two dynamic ones next to each other causes problems.*
- [ ] Add sounds to stimulants that dynamically work based off source. If I can get the modifier to work, sound should work, too.
- [X] Add a randomizer for the different tasks in the level
- [ ] Make it so that if someone spots you during an "unusual" wind down, the gauge rises instead of falls.