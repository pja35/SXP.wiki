
## Role

With SXP users can publish what they have to offer, and find what meets their demands. At some point a deal may be found, and formalized into a contract. Hence the need for contract signing protocols. These are not an easy matter. They are described in [this Wiki](http://secure-exchange-protocols.org/index.php?title=Secure_Contract_Signing_Protocol). Currently, this package contains an implementation of the two-party version of this protocol. 

## api

* `EstablisherContract` allows to create, edit, and sign contracts. It uses a ContractEntity to store data in db.
* `Establisher` allows the signing of a contract
* `EstablisherListener` is triggered when a contract status is changed (used to inform user when signature cancelled or finalized)

## implementation

* `sigma` implements sigma basis. The main parts of the sigma protocol are located in `sigma.Sender`, `sigma.Receiver` and `Trent`. It uses entities stored in `model.entity.sigma`.
* `SigmaEstablisher` implements sigma protocols. 
TODO : change from synchrone to asynchrones messages (in SigmaEstablisher and sigma/Trent) and store necessary recuperation data in ContractEntity

