### Out of Band notification on Ethereum

**Use Case:** 

As an owner of an Ethereum contract, I would like to get an out-of-band notification (SMS) before the contract spends Ether, for security.

**Implementation:**
* The spending contract (Wallet) is initialized with the address of an Oracle contract, and the owner's phone number.
* When the Wallet contract is required to spend, the Oracle contract is notified with the phone # and transaction amount.
* The Oracle Contract generates an event that is captured by the Oracle Server
* The Oracle Server contacts the SMS Gateway with the proper SMS message, receives the SMS response and relays it to the Oracle Contract.
* The Oracle Contract sends the reply to the Wallet Contract.  In case of a confirmation, the transaction is completed.  In case of a denial, the wallet is locked.

**Decentralization:**

A centralized service like 'Oraclize.it' would be a single point of failure for both privacy and security, passing through phone # and transaction amounts.   Instead, a privately-owned lightweight oracle should be deployed in multiple locations, similar to the Ethereum Alarm Clock.

**Enhancements**
* The oracle list and phone number can be set on construction and remain immutable, for security.
* Multiple Oracle Contract/Server pairs should be independently running.  The Wallet will contact a random Oracle for each spend, to reduce the risk of compromise.

**Sequence diagram**
![Seq Diag](http://i.imgur.com/fHMJPSx.png)