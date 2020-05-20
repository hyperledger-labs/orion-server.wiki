## Go API for client 

```go

type KVBasic interface {
}

// Basic KV Store API
type DB interface {
    // Get current value for key
    Get(key string) ([]byte, error)
    // Update value for key
    Put(key string, value []byte) error
    // Delete key and value
    Delete(key string) error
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
    Commit() (Hash, uint64, error)
    // Cancel transaction context, discard all transaction
    // data
    Abort() error
}

// Historical data for value
type HistoricalValue struct {
    key string
    value []byte
    txTime time.Time
    blockTime time.Time
    txId []byte
    blockNumber uint64
    clientId string
    isDelete bool
}

// API to access provenance data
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
    GetTxProof(txId []byte, height uint64)([]Hash, []Signature, []Signature, error) 
    // Return current Merkle tree root and ledger height
    GetMerkleRoot()(Hash, uint64, error)
}

// Opens connection to blockchain db instance
// DBOptions may specify:
// 1. Required transaction isolation level
// 2. How many servers used to read data during Tx creation/execution
// 3. How many responses should be collected by Client SDK during Commit() call
//    to return success to Client
func Open(options DBOptions) (BlockchainDB, error) {return nil, nil}
