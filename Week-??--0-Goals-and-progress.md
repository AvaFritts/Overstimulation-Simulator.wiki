## Goals for the week:
- [ ] Polish the Wiki
  - [ ] Add a page for concept art
  - [ ] Add a page describing the basic mechanics.
  - [ ] Add a page describing the House/Tutorial Level.
  - [ ] Refine the page describing the Store Level.
- [ ] Draft a basic questionnaire for playtesting.
- [ ] get a plan for the battle system
  - Implementing the changes for the encounters will be impossible since I do not know _how_ I'm changing it.
## Ideas for the Battle system
* Get a database.
  * Pros: It is the method most people suggest when I explain the issues I have with the 
  * Cons: The database, if it works, only solves half of the problem. Yes, it would declutter the NPC/Encounter script, but how are all of the variables getting into the fight? Would it make the dependency issues better or worse?
* Make a new scene for the fight and implement a "turn-based" battle system for 
  * Pros: The conversations are actually designed to parody a Pokémon battle, with 4 "attack" buttons and inner code referring to the tasks as "fights". Making the fights function the way they appear to function could solve a lot of problems, like the "random" enemies with their own unique stats.
  * Cons: Making a new scene, which a lot of people recommend for this type of fight, could cause issues with the Stimulation meter. However, this could be solved by giving the meter a stat to refer back to whenever you re-enter the scene.