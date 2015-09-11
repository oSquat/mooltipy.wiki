# Mooltipy Todo List
Interested in contributing? Take a look at our list of current utilities, their statuses, goals and our ideas. See if you can tick off a todo item or start a whole new utility. Tag an item and I'll avoid mangling that area. Please add here or suggest to us ideas, propose solutions, and even test & generate tickets.

## Utilities
Most utilities follow a similar interface: get, set, del, list and the statuses of these actions are listed in each utility below.

### Login Contexts
Owner: Vic S. [VS] [oSquat](https://github.com/oSquat)

* get - Password get to be implemented in the next upcoming release
* set - Fully implemented
* del - TODO: You could do damage if you get this one wrong (will work on this next VS 2015-09-10)
* list - Listing all data contexts to be implemented in the next upcoming release

### Data Contexts
Owner: Vic S. [VS] [oSquat](https://github.com/oSquat)

* get - Implemented as "export"
* set - Implemented as "import" 
* del - TODO: You could do damage if you get this one wrong (will work on this next VS 2015-09-10)
* list - TODO

TODO: 
* Swap optparse for argparse 
* Use uniform interface: get|set instead of import|export
* Support stdin & stdout

### Favorites
Owner: Mike [M] [mremallin](https://github.com/mremallin)

Just committed, but it looks like get|set|del are implemented and working. This will be tested and possibly included in the next release.

TODO:
* List all favorites

### Options
Owner: NONE

The list|set and probably even get interface would work well for the few options that can be toggled in the Mooltipass firmware. 

### Synch
Owner: NONE

Could we get and set encrypted credential sets for backup & synchronization between Mooltipasses?