TODO: add sub requirements for every app

## Functional

- 2D World
- Organisms editor as separate app
- Have a visualizer with zoom as separate app
    - Ability to load organisms to the world
    - Save/load state
    - Ability to interact with a world by mouse (add/remove molecules/atoms, pause/play, get/set atoms info)
- Have a terminal to control the process as separate app
- VM for 4 atom types

## Non functional

- Maximum possible speed
- Huge amount of Green threads
- Unlimited scalability to increase world size. No central control. World should be totally distributed
- As simple/small as possible
- Atoms should run very stable and without errors (stable VM)
- Should be stable. At least should save its state from time to time