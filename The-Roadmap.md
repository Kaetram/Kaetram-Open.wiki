Our roadmap is an outline of the work we plan to accomplish. The aim of it is to help developers prioritize tasks and share intentions with the community.

### Pre-MVP Phase

Finishing MVP:
- working all doors, buildings
- Finishing Lakesworld
- adding more monsters with a variety of levels on the map to make gameplay encouraging and involving at any level of the player
- testing gameplay balance

### MVP Phase

Gameplay cleanup:
- testing gameplay balance continuation
- making the game even more balanced by modifying/adding/removing items, monsters, npcs (entities already implemented in the game, no new features) - quickly address uses issues and deliver value,
- gathering feedback from the players, fixing bugs and adjusting gameplay

Gameplay improvements:
- have a consistent storyline that goes with the game
- polish mob attributes

Documentation: 
- write contribution guidelines
- start writing documentation outlining the entirety of the source code.
- start writing documentation for the players

Codebase:
- start updating typescript types
- increase test coverage - add unit tests
- implement continuous delivery and deployment (automatic checks before merge, releases, automatic deployments, ...)

Other:
- there is a lot of requests for leaderboard so maybe it can be included in this phase or moved at the top of the next one

### Features Phase

The order of tasks will depend on users' feedback and observations.

Continuation of tasks from previous phases:
- writing documentation for developers and players
- adding typescript types
- all the rest of unfinished work from the previous phase

Features:
- implement special abilities and weapon perks.
- add PvP
- add minigames (PvP, Capture the Flag, Hold the Base)
- add player trading abilities
- add friends list
- multi-language support

Functional improvements

- improve the enchanting system
- make bosses more responsive
- all trees in the world must be cuttable
- add (continue) to NPC talking -- spacebar when talking

Non-functional improvements

- improve anti-cheating detections.
- improve client/server synchronization for all players
- Improvements on code sharing now server/client will be using the same syntax
- improvements and optimizations to the lighting system
- 
Architecture:
- discuss the application architecture and possible changes/improvements like modules decoupling

Performance:
- improve the game loading time
- Improvements on the size of the package

### Future phases

- extract a game engine and other generic, reusable modules?
- mechanisms for easy game modifications - plugin/mod system?