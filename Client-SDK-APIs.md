## Go API for client

Client SDK expose multiple APIs

First and basic API is **KV data store API**.

All data access methods ```Get```, ```Put```, ```Delete``` can be executed only as part of transaction. As opposite to earlier design, there is no need in CAS method, because we moved back to full transaction support.
```go

// Basic KV Store API
type DB interface {
    // Initiate transaction context
    // TxOptions may override DBOptions:
    // 1. How many servers used to read data during Tx creation/execution
    // 2. How many responses should be collected by Client SDK during Commit() call
    //    to return success to Client
    Begin(options TxOptions) (TxContext, error)
    // Close connection to DB, no operations avaliable
    Close() error
}

// Represents single transaction context
// All inter transaction operations should be executes
// inside context
type TxContext interface {
    // Get current value for key
    Get(key string) ([]byte, error)
    // Update value for key
    Put(key string, value []byte) error
    // Delete key and value
    Delete(key string) error
    // Marks transaction context, collect all tx data
    // and send transaction to execution
    // Returns Merkle tree root and ledger height
    Commit() (*Digest, error)
    // Cancel transaction context, discard all transaction
    // data
    Abort() error
}
```
Invocation of ```Get```, ```Put```, ```Delete``` between ```Begin()``` and ```Commit()``` calls inside ```TxContex```, results in Transaction envelope created and sent to server. During Tx creation, all RWSets and Statements packed inside transaction envelope payload, client identity added to envelope payload header, payload signed and signature added to envelope. For full envelope structure, see [Transaction](Transaction) document.

```Commit()``` call returns only after required number of tx responses collected from db nodes. To understand how responses collected and what response structure, see [Server APIs](Server-APIs). Please note that ```Commit()``` returns ```Digest``` structure, contains root of merkle tree and ledger height.

Connection to Blockchain DB done by using ```Open()``` API, exposed by Client SDK as well
```go
// Opens connection to blockchain db instance
// DBOptions may specify:
// 1. Required transaction isolation level
// 2. How many servers used to read data during Tx creation/execution
// 3. How many responses should be collected by Client SDK during Commit() call
//    to return success to Client
func Open(options DBOptions) (BlockchainDB, error) {return nil, nil}
```
Part of ```DBOptions``` are client PKI certificate and Private key, that will be used to sign transactions, authenticate communication with server and so on 


Another, non transaction based API exposed by Client SDK, is **Provenance data access API**. 
```go
// API to access provenance data
type Proof struct {
    // Path to tx inside block
    blockpath []Hash
    // Path to block inside dynamic ledger merkle tree combined with ledger merkle list
    ledgerpath []Hash
    // tx signatures
    txsignature []Signature
    // block signature
    blocksignature []Signature
}
type Digest struct {
    root Hash
    uint64 height
}

type Provenance interface {
    // Get value for specific key at specific point of time
    // In no value existed, return nil 
    GetValueAtTime(key string, date time.Time) (HistoricalValue, error)
    // Get all values for specific key during period of time
    GetHistoricalIterator(key string, start, end time.Time) (HistoricalIterator, error)
    // Get all keys modified by client during period of time
    GetKeysModifiedByClientOverTime(clinetId string, start, end time.Time) (HistoricalIterator, error)
    // Return hashes to validate Tx again Merkle tree, for given ledger height
    // First block of signatures are Tx signatures, second block are Block signatures
    GetTxProof(txId []byte, height uint64)(*Proof, error) 
    // Return current Merkle tree root and ledger height
    GetMerkleRoot()(*Digest, error)
}

```
To make picture complete, we expose **Admin API** to DB as well.
It used by users with ```Admin``` role to create/update/delete users in DB. Call to this API are not part of DB transactions (Get/Put/Delete). 

To make sure all changes to user rights, etc distributed to all nodes in network, those calls will be stored as separate part of ledger block, not with transactions, and will be validated/committed only after all block transactions validated/committed. Actually, each such call will cause to Sequencer to cut the block.
This way all admin calls become part of consensus and will result in deterministic transaction validation results. 

Admin calls are not part of block transactions and will not affect transactions validation result if no block pipelining (inter block conflicts). It means all transaction failures caused by admin API call will happens on early stages.

**Important note** - admin API calls resemble Fabric config transactions and handled more or less in same way.
```go
// API to manage BlockchainDB users, accessible only to users with Admin role
type UserManager interface {
	// Get all users in DB
	GetUsers() []User
	// Get users with specific role
	GetUsersForRole(role Role) []User
	// Add new user to DB
	AddUser(user User) error
	// Modify existing user in DB
	UpdateUser(user User) error
	// Remove existing user
	DeleteUser(user User) error
}
```

Collecting transaction responses not exposed to Client and there is no API for that. Policy how many responses to collect defined during ```Open()``` or ```Begin()``` calls and 
Tx response structure described in [Server APIs](Server-APIs)