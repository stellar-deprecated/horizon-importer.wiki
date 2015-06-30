###About this page

Please edit and collaborate freely, this page is open and it belongs to everyone. The purpose of this page is to foster ideation in advance (and during) the hack day, and to help form teams and flesh out project ideas.  Above all, have fun!

Create new project-specific pages as needed.

###Theme

Make users more secure - new methods to prevent phishing attacks and account theft.

####Teams

Use this section to form teams.  Write your name and what you'd like to work on. Include a way for others to reach you, such as on IRC or Slack. 

Scott Fleckenstein - [Stellar Vault](https://github.com/stellar/hackday-stellar-vault) (server side) - scott@stellar.org

Bartek Nowotarski - [SMS Client](https://github.com/stellar/stellar-sms-client) - @bartek in Stellar #dev chat (slack.stellar.org)

Andrew Rogers - Java Library ([base](https://github.com/stellar/java-stellar-base) and [wallet](https://github.com/stellar/stellar-wallet-java-sdk)) - @andrew in Stellar #dev chat (slack.stellar.org)

###Project Ideas

_Add your project ideas here_

####Stellar Vault
An account that only requires a single signature to make a payment is at risk due to theft of the key.  We can spread the risk by having accounts require signatures from multiple keys to post a transaction.  The stellar vault uses multi-sig payments to add additional verification steps to each payment.

A user creates a Vault account, which provisions a new secret key held by the server and never provided to the user.  The user configures their account so that it’s current key plus the new key are required to sign every transaction.  When making a payment, the user must validate themselves against the vault to convince the vault to sign their transaction.

[Design Notes](https://github.com/stellar/horizon/wiki/Hackday---Stellar-Vault-Design-Notes)

####Rough registration process
1. User logs into Vault-compliant client
2. User clicks “enable vault”, provides phone number
3. Client registers an account with the vault server, providing the phone number 
Vault provides a public key for the newly minted account
4. Client submits transaction that configures 2 of 2 signatures needed to make payment: adds new public key with weight 1, sets weight of master key to weight 1, moves all thresholds to weight 1
5. Done.

####Rough payment process

1. User logs into a stellar client, configures a payment signs payment with locally held key.
Rather than forwarding the transaction directly to the stellar network, the client forwards the signed transaction to a vault server.
2. Vault server holds transaction in storage, awaiting the user to hit the challenge web page.
Stellar client redirects user to the challenge webpage hosted on vault server.
3. Vault server sends random pin to user’s phone and presents a webpage that provides details about the proposed transaction
4. User enters correct pin
Vault signs the stored transaction and forwards it to the stellar network for processing.
5. Done.


####Further enhancements
The vault server could automatically sign low-value transactions, perhaps with a daily spending limit
Geolocation support.  trust transactions more if user is at a location we’ve previously seen them make a good transaction

FIDO U2F integration, where user must successfully validate they hold the U2F token

TOTP per transaction?

####Crypto Accelerator
Scrypt in javascript is slow. Scrypt in javascript on a phone is even slower.  So slow, that we must reduce the work factor in our wallet server such that native scrypt implementations can try candidate passwords in a dictionary attack much faster than I would wish.  

The crypto accelerator is a hackday project to offload the scrypt process to native code running on trusted servers.

Having this would make it more feasible for people to use our wallet server from their low end smartphones. 

####Rough process

User enter username, retrieves kdf params from wallet server
User enters password, and encrypts a message using the accelerator’s public key, of the username, password, kdf params, and public key to send response to
Accelerator crunches some scrypt, takes the result and encrypts it using the response public key, and sends that encrypted message in response
User decrypts message, obtaining the master key for the account and proceeds as normal through login.

####Phish-fighting UI

Note: By integrating U2F into the stellar vault we would be phish-proof for payments (provided browser are not compromised)

Not something that I have fleshed-out, but I recall Bekki suggesting a while back that we could bake phish-fighting elements into the client. Since the majority of Stellar security issues seem to be caused by phishing, this could be really helpful for users.

Here is some research that Jared put together about Phish-fighting:

TL;DR

**User education is key**.  One hack day project could be about adding user “tips” to the client interface that help them recognize spoofs and navigate safely.

Another tactic is to **heighten awareness of threats**.  “Low threat awareness drives fraud.” If users are more threat aware, they are less likely to be defrauded. This could be achieved with email messaging or client text.

**Stronger authentication at web sites**: make it more difficult for phishers to extract sensitive information, such as a password, from the consumer. Ex: multi-step authentication process where password is entered last.

**Strengthen the security controls of the websites**, applications and email systems of the organisation e.g. using technological solutions such as SSL, two-factor authentication, digital certificates, firewalls, anti-virus solutions, enhancing fraud monitoring or reporting mechanisms and so on.  We could add an EV Certificate for the client.

Strengthen the operational controls such as setting a lower limit on the maximum amount of transaction or fund transfer per day or pre-registration before authorized to perform certain types of online transactions via Internet. Require a pin to delete/merge an account or drain its balance to the minimum.




