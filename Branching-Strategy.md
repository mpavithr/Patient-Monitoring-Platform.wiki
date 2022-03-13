## Welcome to the Patient-Monitoring-Platform wiki about this repository's branching strategy!

This project will be managed in this repository.

src
  - device
  - calendar
  - chat
  - other modules, etc.
Each module will have it's own directory.

This project follows **feature branching** for **continuous delivery and continuous integration**. Each module to be developed in this project is considered a feature.

### The following are the branches:

**Main Branch** - Everything in this branch is ready for production. Anyone can use the code and files contained in this branch.

**Device Branch** - Everything in this branch is for the development stage of the Device Module. Contains all the code and files needed for the device module.

**Calendar Branch** - Everything in this branch is for the development stage of the Calendar Module. Contains all the code and files needed for the calendar module.

**Similarly, each module gets it's own branch where development occurs.**

Branches are not deleted and left as is even after the code is test and developed. If you want to see the updated code that is ready for production, everything will be on the main branch. 

Once developed and tested, each module's files are merged into the main branch. 