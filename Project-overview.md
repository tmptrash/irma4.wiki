## High level overview

irma4 is 2D simulator of virtual particles with a goal of creating Artificial Life forms. Because our universe is very complex and requires enormous amount of computational resources, creation of realistic virtual world is almost impossible task. So we are trying to find most similar and also simple model, which is computable for modern systems. In a literature, there is an idea of Open Ended [Evolution](https://royalsocietypublishing.org/doi/10.1098/rsif.2018.0395#:~:text=10.1098%2Frsif.2018.0395-,Abstract,characterize%20evolution%20on%20multiple%20scales.) which refers to the unbounded increase in complexity that seems to characterize evolution on multiple scales. The system starts from very simple elements and their interactions and increases it's complexity almost infinitly.
This is actually fourth ([first](https://github.com/tmptrash/jevo), [second](https://github.com/tmptrash/construct), [third](https://github.com/tmptrash/irma)) attempt to create such simulator, so we have some experience in the area. General idea is very similar to our world, but with many restrictions: there is a 2D world of atoms (colored pixels). They may join together to create molecules and simple organisms. There are few interactions and atoms types, which give all the variety of forms in this virtual world. To run such interactions (we also call it "run atoms") we use special Virtual Machines. Running works very similar to two dimensional [languages](https://esolangs.org/wiki/Befunge). Our VM works in the same way.

## Atoms

There are four types of them: 0 - move, 1 - fix\unfix, 2 - if and 3 - job. You may think about these types like operators of a very simple language. The analogs in our world are fundamental [interactions](https://en.wikipedia.org/wiki/Fundamental_interaction). They work in real time without delays for all atoms in a universe. So, in some sense there is an engine, which run these interactions. In our application, we call it Atomic Virtual Machine or simply VM. It does the same thing - runs atoms (their interactions). Let's describe these four types in a details: 0 - means move current and all linked atoms using specific direction, 1 - means join or split nearest atoms, 2 - means switch to specified (top, right, down,...) atom according to condition and 3 - means create new instance of VM to start a new thread. These four types are the basis for all physics and matter in a world. Every molecule, cell or organism may be created using them. As a first approximation it look very similar to image below. The big difference is in a form of organisms. They more like simple cells and consist of many atoms and molecules linked together. ![2D world](https://raw.githubusercontent.com/tmptrash/irma/master/images/irma.png)

## Molecules

## Atomic Virtual Machines

To run atoms we use many Virtual Machines. One such VM serves one thread. We use green and not system threads to achive parallelism. One molecule, cell or organism may use many VMs (threads) inside to montain it's life. "Run atom" means run a command, associated with it. For example, "move" atom moves entire molecule in some specified direction (eg: up or right).

## System start

When we start the system it consists of huge amount of atoms, rectangular 2D world and some amount of VMs.