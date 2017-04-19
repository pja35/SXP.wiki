(B): Bugs  
(F): Functionnalities


# En cours

* Move crypto stuff from Controller to CryptManagerDecorator (F).Check signature of retrieved data systematically.

* Protocols: this contains a two-party contract signing protocol;generalize to multi-party;make a mini-controller for signing;plug it to have it run using **network** multi-server single-machine

# Small

* Systematize use of UserManagerInterface instead of EntityManager, and so on (F).

* Validation of data : done by model and gui. Should be done by model and shown by GUI ? Or at least in the same way. 

* One peer advertizes. The other searches, finds, both disconnect, the other connects, and cannot find it.
Solutions: resilience? backend keeps in running in background? regular republishing? buffer advertisements? Dealing with advertisement pile in general (limit to its size). Had written: _refresh()_ method for managers. To republish advertisements for instance. (F).


* Messaging across network (F).

# Long 


* Resilience (F).

* Protocols (F).

* Upgrade to Angular2 / Typescript (F)


# Student Projects

## Network

* uPNP, JXTA en dehors du réseau

* Switch everything to TomP2P

* Look for P2P solutions on Android


