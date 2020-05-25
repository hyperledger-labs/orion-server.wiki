Communication between SDK Client and server done over gRPC service, using two sides TLS encryption.

Server expose 4 sets of APIs to SDK
- Transaction API
- Database access API for RSets
- Provenance data access API 
- Admin API
- Tx responses access API

#### Transaction API
```proto
message Envelope{}
message Block{}
message Response{}
message Envelopes {
    repeated Envelope envelopes = 1,
}
service Transaction {
    // Used to submit newly tx to server for validation/commit
    rpc SubmitTx(stream Envelope) returns (stream Response)
    // Used to retrieve transaction content from ledger by id
    rpc GetTx(bytes) returns (Envelope)
    //Used to retrieve all block tx
    rpc GetBlock(uint64) returns (Envelopes)
}
```

#### Database access API for RSets
```proto
message Version {
    uint64 block = 1,
    uint64 position = 2
}
message Value {
    bytes value = 1,
    Version version = 2
}
// Used to read data from DB both for RSet creation and Get operation
// Returns {key, value, version}
service Data {
    rpc Get(string) returns (Value)
}
```

#### Provenance data access API

This API consists from two parts - accessing historical data and providing cryptographic proofs for data related transactions

*Historical data*

Historical data queries returns changes of database values over time. Basic data structure for specific key packed in following proto message
```proto
message HistoricalData {
    // DB key
    string key = 1,
    // Historical value
    bytes value = 2,
    // Client time for client who submitted transaction
    Timestamp txTime = 3,
    // Sequencer time when block was created
    Timestamp blocktime = 4,
    // Transaction that did the change
    bytes txId = 5,
    // Block number that holds changing tx
    uint64 blocknumber = 6,
    // Client who submitted changing tx
    bytes clientId = 7,
    // Is this tx deleted this key
    bool isDelete = 8
}
``` 
This data structure used in all historical data access calls
```proto
message HistoryQuery {
    string key = 1,
    Timestamp starttime = 2,
    Timestamp endtime = 3
}
message ClientHistoryQuery {
    bytes clientId = 1,
    Timestamp starttime = 2,
    Timestamp endtime = 3
}
message HistoryDataSet{
    repeated HistoryData historydata = 1
}

service Provenance {
    // To iterate over history values for given key
    // Used to implement GetHistoricalIterator operation
    // Used to implement GetValueAtTime operation, then starttime and endtime in query are equal
    // Returns stream of HistoryData    
    rpc getHistory(HistoryQuery) returns (HistoryDataSet)

    // To iterate over history of modifications done by specific client
    // Used to implement GetKeysModifiedByClientOverTime operation
    // Returns stream of HistoryData    
    rpc getHistoryForClient(ClientHistoryQuery) returns (HistoryDataSet)
}
```
*Transaction proof data*

To understand how proofs generated and validated, see [Transaction Poofs](Transaction-Proofs) 
```proto
message Proof {
    // Path to tx inside blocks merkle tree 
    repeated bytes blockpath = 1;
    // Path to block inside dynamic ledger merkle treee 
    repeated bytes ledgerpath = 2;
    // Transaction signatures
    repeated bytes txsignatures = 3;
    // Block signatures
    repeated bytes blocksignatures = 4;
} 
message Digest {
    // Ledger merkle tree root
    bytes root = 1,
    // Ledger height
    uint64 height = 2
}
message Empty {}


service DataIntegriry {
    // Return Proof (hashes, signatures) to validate Tx again Merkle tree, for given ledger height
    rpc GetProof(Digest) returns (Proof)
    // Return current Merkle tree root and ledger height
    rpc GetRoot(Empty) returns (Digest)
}
``` 

**Admin API**

This server API invoked by Client SDK *Admin API*, to manage users on BlockchainDB.
Each server node should keep full list of DB users, including their id, role(s) and certificates, but not private keys.

User data used during multiple stages in transaction flow:
- Before early transaction reordering, to check transaction validity (are user roles sufficient to execute transaction) and this way fail tx early, before forming block. 
- During validation/commit phase in each db node.

To make sure all admin commands replicated to all nodes in same order, we will add those commands to ledger block,
but not to tx merkle tree. Upon block receiving from consensus, all admin updates will be executed after all transactions validation/commit. Actually, as it already mentioned in [Client SDK APIs](Client-SDK-APIs) document, only one such configuration change can be in one block executed before any tx validation, in same order they ordered inside block,
this way such call cause to Sequencer to cut the block.
```proto
message Empty {}
message Response {}
message User {
    bytes userId = 1,
    bytes userCetificate = 2,
    repeated string roles = 3
}
message Users {
    repeated User users = 1
}

service UserManagment {
    // Get specific user
    rpc GetUser(bytes) returns (User)
    // Get all users in DB
    rpc GetUsers(Empty) returns(Users)
    // Add new user to DB
    // User data send inside User object
    rpc AddUser(User) returns (Response)
    // Modify existing user in DB
    // User data send inside User object
    rpc UpdateUser(User) returns (Response)
// Remove existing user
    rpc DeleteUser(bytes) returns (Response)
} 
```
**Tx Response API**

Each client SDK can register to tx responses for each transaction on multiple server nodes.
To do that, it calls responses service on node with tx id and will get response once server finished to commit tx, including status and servser signature.
This API can be used to request responses for old transactions as well.
```proto
message Response {
    bytes txid = 1,
    bool status = 2,
    bytes signature = 3
}
service TxResponse {
    rpc GetTxResponse(stream bytes) returns (stream Response)
} 
``` 
