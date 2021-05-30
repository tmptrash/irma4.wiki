## Intro
This document describes an architecture of irma4 applicaion. It is a virtual particles 2D simulator with a goal of creating Artificial Life forms. This is actually fourth ([first](https://github.com/tmptrash/jevo), [second](https://github.com/tmptrash/construct), [third](https://github.com/tmptrash/irma)) attempt to create such simulator, so we have some experience in this area. General idea is very similar to all other application of the area: there is a 2D world of particles (atoms). There are four types of atoms in this world: 0 - move, 1 - fix\unfix, 2 - if and 3 - job. They mean: 0 - move atom(s), 1 - join or split nearest atoms, 2 - run nearest atom according to condition and 3 - create new instance of Virtual Machine to start new thread. These four types are the basis for all physics and matter in a world. Every molecule, cell or organism may be created using them. To run these atoms (you may understand them as simple language operators) we use Virtual Machine. One such VM serves one thread in a system. We use green and not system threads to achive parallelism. 

## Physics engine
There is a 2d world

## Virtual Machine
