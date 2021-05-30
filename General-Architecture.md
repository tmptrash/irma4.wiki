## Intro
This document describes an architecture of irma4 application. It is a virtual particles 2D simulator with a goal of creating Artificial Life forms. This is actually fourth ([first](https://github.com/tmptrash/jevo), [second](https://github.com/tmptrash/construct), [third](https://github.com/tmptrash/irma)) attempt to create such simulator, so we have some experience in the area. General idea is very simple: there is a 2D world of atoms. There are four types of them: 0 - move, 1 - fix\unfix, 2 - if and 3 - job. They mean: 0 - move atom(s), 1 - join or split nearest atoms, 2 - run nearest atom according to condition and 3 - create new instance of Virtual Machine to start new thread. These four types are the basis for all physics and matter in a world. Every molecule, cell or organism may be created using them. As a first approximation it look very similar to [this](https://raw.githubusercontent.com/tmptrash/irma/master/images/irma.png). The big difference will be in a form of organisms. They going to be more like simple cells and consist of many atoms and molecules.
To run these atoms (you may understand them as simple language operators) we use Virtual Machine. One such VM serves one thread. We use green and not system threads to achive parallelism. 

## Physics engine
There is a 2d world

## Virtual Machine
