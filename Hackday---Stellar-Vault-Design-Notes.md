# Stellar Vault API

## POST /transactions - starts a new transaction
```
{
  tx: "TRANSACTION_HEX",
  signatures: ["SIG1", "SIG2"]
}
```

This action looks at what signatures are needed for the transaction. Challenges will be issued for any addresses in the key database that are needed for this transaction.

## POST /transactions/HEX/retry - reissues any pending challenges

increments the currentAttempt, and if allowed, reissues any challenges


## PATCH /transactions/HEX - add signature
```
{
  signatures: ["NEWSIG1", "NEWSIG2"]
}
```


## PATCH /transactions/HEX - add verifications to challenges to add signatures
```
{
  verifications: [{}, {}]
}
```

The server will validate the verifications provided.  If valid, the server will
sign the transaction with the needed key.


## GET /transactions/HEX - get transaction data
```
{
  tx: "TRANSACTION_HEX",
  signatures: ["SIG1", "SIG2"],
  challenges: [{id: 12345}]
}
```


## POST /keys - add a new key
```
{
  seed: "SOME_SEED",
  email: "SOME_EMAIL"
}
```

# Models

- Transaction
  - hash
  - hex
  - signatures
- Key
  - address
  - encrypted seed value
  - email
- Challenge
  - transaction_id
  - key_id
  - code
  - state (pending, success, failure)


# Milestones

1.  Can submit transactions, with signatures:  an envelope gets created and sent to stellar-core
2.  Can submit transactions sans signatures: they get saved to db
3.  Can contribute signatures to a transaction, an envelope gets puts when signatures are complete
4.  Can add keys, which get encrypted. signatures are automatically applied without challenge
5.  Add email-based challenges to keys

# What we won't be doing

- No facility for rotating encryption keys.
