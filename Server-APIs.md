Communication between SDK Client and server done over RESTFul service, using two sides TLS encryption.

Server expose 4 sets of APIs to SDK
- Transaction API
- Database access API for RSets
- Provenance data access API 
- Admin API
- Tx responses access API

#### Transaction API
```
// Used to submit newly tx to server for validation/commit
// Transaction data stored inside post request, including tx signature, client id, tx payload
POST /tx
// Used to retrieve transaction content from ledger by id
GET /tx/{txId}
//Used to retrieve all block tx
GET /tx?block='blockNum'
```

#### Database access API for RSets
```
// Used to read data from DB both for RSet creation and Get operation
// Returns JSON {key, value, version}
GET /data/{key}
```

#### Provenance data access API

This API consist from two parts - accessing historical data and providing cryptographic proofs for data related transactions

*Historical data*

Historical data queries returns changes of database values over time. Basic data structure for specific key packed in JSon object
```
{
// DB key
"key": key,
// Historical value
"value": value,
// Client time for client who submitted transaction
"txTime": txTime,
// Sequencer time when block was created
"blockTime": blocktime,
// Transaction that did the change
"txId": txId,
// Block number that holds changing tx
"blockNumber": blocknumber,
// Client who submitted changing tx
"clientId": clientId,
// Is this tx deleted this key
"isDelete": isDelete
}
``` 
This data structure used in all historical data access calls
```
// To iterate over history values for given key
// Used to implement GetHistoricalIterator operation
// Can be invoked without index parameter
// At the end of results page link to next page added
// Returns JSON Array [{value, txTime, blockTime, txId, blockNumber, clientId, isDelete},...,{value, txTime, blockTime, txId, blockNumber, clientId, isDelete},...]
GET /history/{key}/{startTime}/{endTime}/{index}

// Used to implement GetValueAtTime operation
// Returns JSON {value, txTime, blockTime, txId, blockNumber, clientId, isDelete}
GET /history/{key}/{time}

// To iterate over history of modifications done by specific client
// Used to implement GetKeysModifiedByClientOverTime operation
// Can be invoked without index parameter
// At the end of results page link to next page added
// Returns JSON Array [{key, value, txTime, blockTime, txId, blockNumber, isDelete},...,{key, value, txTime, blockTime, txId, blockNumber, isDelete},...]
GET /historyforclient/{clientId}/{startTime}/{endTime}/{index}
```
*Transaction proof data*

To understand how proofs generated and validated, see [Transaction Poofs](Transactions-Proofs.md) 
```
// Return hashes to validate Tx again Merkle tree, for given ledger height
// First block of signatures are Tx signature(s), second block are Block signature(s)
// {[hash,..,hash], [signatures,..,signature], [signatures,..,signature]}
GET /merkle/{txId}/{height} 
// Return current Merkle tree root and ledger height
// {hash, height}
GET /merkle
``` 

**Admin API**

This server API invoked by Client SDK *Admin API*, to manage users on BlockchainDB.
Each server node should keep full list of DB users, including their id, role(s) and certificates, but not private keys.

User data used during multiple stages in transaction flow:
- Before early transaction reordering, to check transaction validity (are user roles sufficient to execute transaction) and this way fail tx early, before forming block 
- During validation/commit phase in each db node

To make sure all admin commands replicated to all nodes in same order, we will add those commands to ledger block,
but not to tx merkle tree. Upon block receiving from consensus, all admin updates executed before any tx validation, in same order they ordered inside block,
and only after that, based on updated users data, block transactions validated/committed.
```
// Get all users in DB
GET /user
// Get specific user
GET /user/{id}
// Add new user to DB
// User data send inside json object
POST /user
// Modify existing user in DB
// User data send inside json object
PUT /user	
// Remove existing user
DELETE /user/{id}
```
**Tx Response API**
Each client SDK can register to tx responses for each transaction on multiple server nodes
To do that, it should send POST request to TX Response API endpoint with all relevant data
```json
{
  "txId": txId,
  "sdkendpoint": endpoint
}
``` 
Once server have response ready, it will send it to endpoint specified in registration request. In addition, regenerated response can be sent on SDK request
```
POST /txresponse/
GET /txresponse/{txid}
```
Transaction response looks like this:
```json
{
  "txId": txId,
  "status": status,
  "signature": serversignature
}
```
