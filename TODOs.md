Bugs should be tracked as issues. This is for functionalities.

# Current

* Finalize tests and cross-read CryptManagerDecorator. (AR)

* Random key generator. (AR)

* Check systematic use of Decorator Pattern and Façade. (AR)

* Check systematic use of UserManagerInterface instead of EntityManager, and so on. (AR)

* Messaging across network. Search for a user across network. See attempt in branch NetworkUpdate. (AR)

* Protocols: this contains a two-party contract signing protocol; generalize to multi-party; make a mini-controller for signing; plug it to have it run using **network** multi-server single-machine. Via Sigma protocols and via Blockchain.

* Protocol.SigmaEstablisher : change the choice of TTP (cf protocols page)

* Contracts and GUI : if a contract has been modified by other users, show former contract as well as the one proposed by other signers. You may have to change contractEntity.

* Contracts : create an authentication system (signature ?) when modifying contractEntity in DB (using cryptoDecorator ?)

# Normal

* Validation of data : done by model and gui. Should be done by model and shown by GUI ? Or at least in the same way. Make sure it does not conflict with crypto, eg if the field is encrypted it may seem invalid.

* Dealing with advertisement pile. Example: one peer advertizes; other searches; finds; both disconnect; the other connects; and cannot find it. Solutions: backend keeps in running in background? regular republishing of advertisements? buffer advertisements? Dealing with advertisement pile in general: limit to its size? Add written: _refresh()_ method for managers; to republish advertisements for instance. 



* How to test the DB across different sessions? See Tests/Notes on persistence. 

* How to test the network features through unit testing? See Tests/Notes on network tests.

# Long 

* Improved logging/exception handling. See files src/main/java/ressources log4j2 and jettylogin, as well as controller/tools/loggerutilities. At the moment jetty has its own way to log independent of the rest. Many exceptions are just qualified as RunTime. The logs are unprioritized, hard to understand. Exceptions need to be: declared; made informative; centralized. Logging needs be clarified: have different priority levels; where does the message come from: what session caused it; by doing what; does it need fixing? Some of it needs to be displayed to the user, and more even in a developer mode. (AR)

* Resilience.

* Protocols (continue).

* Make P2P robust one way or another. See student projects ideas below. (AR)

* Make client-GUI not have to trust the backend-Peer.

# Student Projects

## Upgrade to Angular2 / Typescript

## Network

* uPNP, JXTA en dehors du réseau

* Switch everything to TomP2P

* Look for P2P solutions on Android


