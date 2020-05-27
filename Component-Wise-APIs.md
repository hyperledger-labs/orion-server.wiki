![Components](components.png)

## (1) APIs exposed by SDK to the application developers
```go

// Open opens an existing db associated with the dbName
// DBOptions may specify:
// 1. Required transaction isolation level
// 2. Number of servers used to read data
// 2. Number of responses should be collected by Client SDK during Commit() call
//    to return success to Client
func Open(dbName string, options DBOptions) (DB, error)

// Creates create a new database using the given dbName
func Create(dbName string, options DBOptions) (DB, error)

// DB provides APIs to begin a transaction context, to perform provenance queries, and close the db connection.
type DB interface {
    // Begin initializes a transaction context
    // TxOptions may override DBOptions:
    // 1. Required transaction isolation level
    // 2. Number of servers used to read data during Tx creation/execution
    // 3. Number of responses should be collected by Client SDK during Commit() call
    //    to return success to Client
    Begin(options TxOptions) (TxContext, error)
    // Close closes the connection to DB
    Close() error
    // DataQuerier provides APIs to query states from the database
    DataQueries
    // Provenance provides APIs to access historical data
    Provenance
    // UserQuerier provides APIs to query existing users
    UserQuerier
}

// DataQuerier provides API to query states from the DB
type DataQuerier interface {
    Get(key string) ([]byte, error)
}

// TxContext provides APIs to both query and modify states
type TxContext interface {
    DataQuerier
    // Put stores the given key and value
    Put(key string, value []byte) error
    // Delete deletes the given key
    Delete(key string) error
    // Users provides APIs for user management
    Users
    // Commit commits the transaction and return the
    // block merkel tree root and the block number at which
    // the transaction got added
    Commit() (*Digest, error)
    // Cancel transaction context, discard all transaction
    // data
    Abort() error
}

type Digest struct {
    rootHash []byte
    blockNum uint64
}

type Provenance interface {
    // GetValueAtTime returns the value of a key at a given time
    GetValueAtTime(key string, date time.Time) (*HistoricalValue, error)
    // GetHistoryIterator returns an iterator to iter over the historical
    // value of a given key.
    GetHistoryIterator(key string, opt QueryOption) (HistoryIterator, error)
    // GetTxProof return a proof for a given txId so that the caller can
    // validate the authenticity of the transaction.
    GetTxProof(txId string) (*Proof, error)
    // GetMerkleRoot returns the current block merkle root hash and the last committed
    // block number
    GetMerkleRoot() (*Digest, error)
}

type HistoryIterator interface {
    Next() (*HistoricalValue, error)
    Close()
}

type UserQuerier interface {
    // GetUsers returns all users in the DB
    GetUsers() []User
    // GetUsersForRole returns all users in the DB with a given role
    GetUsersForRole(role Role) []User
}

// API to manage BlockchainDB users, accessible only to users with Admin role
type User interface {
    UserQueries
    // AddUsers adds a new user to the DB
    AddUser(user User) error
    // UpdateUser updates an existing user in the DB
    UpdateUser(user User) error
    // DeleteUser deletes an existing user in the DB
    DeleteUser(user User) error
}
```

## (2) APIs exposed by the DB server to the SDK
```go
service Query {
    rpc Get(DataQuery) returns (Value)
    rpc GetHistory(HistoryQuery) returns (stream HistoryDataSet)
    rpc GetProof(ProofQuery) returns (Proof)
    rpc GetMerkleRoot() returns (Digest)
    rpc GetTx(TxID) returns (Envelope)
    rpc GetBlock(BlockNumber) returns (Block)
    rpc GetUsers(UserQuery) returns(Users)
}


service Transaction {
    rpc SubmitTransaction(stream Envelope) returns (stream Response)
}

message DataQuery {
    User   user      = 1;
    bytes  signature = 2;
    string dbName    = 3;
    string key       = 4;
}

message Value {
    bytes   value   = 1;
    Version version = 2;
}

message Version {
    uint64 block_num = 1;
    uint64 tx_num    = 2;
}

message HistoryQuery {
    User      user       = 1;
    bytes     signature  = 2;
    string    dbName     = 3;
    string    key        = 4;
    Timestamp start_time = 5;
    Timestamp end_time   = 6;
    string    user_id    = 7;
    uint64    page_size  = 8;
}

message HistoryDataSet{
    repeated HistoryData historydata = 2;
}

message HistoricalData {
    string    key         = 1;
    bytes     value       = 2;
    Timestamp txTime      = 3;
    Timestamp blocktime   = 4;
    bytes     txID        = 5;
    uint64    blocknumber = 6;
    bytes     userID      = 7;
    bool      isDelete    = 8;
}

message ProofQuery {
    User   user      = 1;
    bytes  signature = 2;
    string txID      = 3;
}

message Proof {
    // Path to tx inside blocks merkle tree
    repeated bytes blockpath = 1;
    // Path to block inside dynamic ledger merkle tree
    repeated bytes ledgerpath = 2;
    // Transaction signatures
    repeated bytes txsignatures = 3;
    // Block signatures
    repeated bytes blocksignatures = 4;
}

message Digest {
    // Ledger merkle tree root
    bytes root_hash = 1,
    // Ledger height
    uint64 height = 2
}

message TxID {
    User   user      = 1;
    bytes  signature = 2;
    string txID      = 3;
}

message BlockNumber {
    User   user         = 1;
    bytes  signature    = 2;
    uint64 block_number = 3;
}

message Block {
    BlockHeader header = 1,
    repeated Envelope envelopes = 2,
    TxMerkleTree tx_merkle_tree = 3;
}

message Envelope {

}

message Response {

}

message UserQuery {
    User   user      = 1;
    bytes  signature = 2;
    string dbName    = 3;
    repeated string user_ids = 4;
    string role = 5;
}

message User {
    bytes userID = 1;
    bytes user_cetificate = 2;
    repeated string roles = 3;
}
```

## (3) Transaction Service

```go
type transactionService struct {
     cryptoProvider CryptoProvider
     txQueue        TransactionQueue
}

type TransactionService interface {
     SubmitTransaction(txEnvelope *pb.Envelope) error
}
```

## (4) Crypto Provider and Membership Manager
```go
type cryptoProvider struct {
     verifier Verifier
     db       DB
}

type CryptoProvider interface {
     Authenticate(txEnvelope *pb.Envelope) (bool, error)
}
```

## (5) Transaction Batch Selector
```go
type transactionBatchSelector struct {
     txQueue          TransactionQueue
     dependencyGraph  DependencyGraph
     treeBuilder      TxMerkelTreeBuilder
     nextTxBatchQueue NextTxBatchQueue
}

type transactionQueue struct {
     Queue []*pb.Transaction
     mu    sync.RWMutex
}

type TransactionQueue interface {
     Enqueue(tx *pb.Transaction) error
     Dequeue() (tx *pb.Transaction, error)
     Peek() (tx *pb.Transaction, error)
     Size() uint64
}

type dependencyGraph struct {
     txWithNoInEdges []*transactionNode
     reads           map[string][]*transactionNode
     writes          map[string][]*transactionNode
}

type transactionNode struct {
     txID   string
     inEdges  []*transactionNode
     outEdges []*transactionNode
}

type DependencyGraph interface {
     AddTransaction(txs []*pb.Transaction) error
     RemoveTransactions(txs []*pb.Transaction) error
     TopologicalSort() []*pb.Transaction
	 GetTransactionsFromLevel(level int) []*pb.Transaction
}

type nextTxBatchQueue struct {
     queue [][BLOCK_SIZE]*pb.Transaction
     mu    sync.RWMutex
}

type NextTxBatchQueue interface {
     Enqueue(txs []*pb.Transaction) error
     Dequeue() (txs []*pb.Transaction, error)
     Size() uint64
}
```

## (6) Block Creation and Replication
```go

type blockCreator struct {
    nextTxBatchQueue NextTxBatchQueue
}

// Creates new blocks, using data from blockCreator
type BlockCreator interface {
    CreateNextBlock(messages []*pb.Envelope) *pb.Block
}

// BlockPuller is used to pull blocks from other OSN
type BlockPuller interface {
	PullBlock(seq uint64) *common.Block
	HeightsByEndpoints() (map[string]uint64, error)
	Close()
}

type consenter struct {
    queue BlockQueue
}

type blockQueue struct {
     Queue []*pb.Block
     mu    sync.RWMutex
}

type BlockQueue interface {
     Enqueue(tx *pb.Block) error
     Dequeue() (tx *pb.Block, error)
     Peek() (tx *pb.Block, error)
     Size() uint64
}

type Consenter interface {
    identity.Signer
    // AcceptBlock adds a block to the block queue.
    AcceptBlock(block Block) error
    // Send block to network
    SendBlock(block Block) error
    // Incoming block handler
    OnBlock(block Block) error
}

```

## (7) Query Service
```go
type transactionService struct {
     stateDB      StateDB
     provenanceDB ProvenanceDB
     blockStore   BlockStore
}

type QueryService interface {
     Get(query *pb.DataQuery) (*pb.Value, error)
     GetHistory(query *pb.HistoryQuery) (*pb.HistoryDataSet, error)
     GetProof(query *pb.ProofQuery) (*pb.Proof, error)
     GetMerkleRoot() *pb.Digest
     GetTx(txID *pb.TxID) returns (Envelope)
     GetBlock(blkNum *pb.BlockNumber) *pb.Block
     GetUsers(query *pb.UserQuery) *pb.Users
}
```

## (8) Validator and Committer 
```go
type ValidatorAndCommitter struct {
     blockQueue        BlockQueue
     validator         Validator
     stateDB           StateDB
	 provenanceDB      ProvenanceDB
	 blockStore        BlockStore
	 merkleTreeBuilder MerkleTreeBuilder
}

type validator struct {
     dependencyGraph DependencyGraph
	 stateDB         StateDB
}

type Validator interface {
     ConstructDependencyGraph(block *pb.Block)
     ValidTransactionWrites(txs []*pb.Transaction) ([]*Writes, error)
}
```

## StateDB
```go
type stateDB sturct {
     db *leveldb
}

type StateDB interface {
     Get(key string) ([]byte, error)
	 GetVersion(key string) (version, error)
	 WriteBatch(batch *leveldb.Batch, sync bool) error
}
```

## Provenance DB
```go
type provenanceDB sturct {
     db *leveldb
}

type ProvenanceDB interface {
     GetHistory(key string, option pb.HistoryQuery) ([]byte, error)
     GetProof(query *pb.ProofQuery) (*pb.Proof, error)
     GetMerkleRoot() *pb.Digest
	 PutMerkleTree(tree MerkleTree) error
	 WriteBatch(batch *leveldb.Batch, sync bool) error
}
```

## Block Store
```go
type blockStore sturct {
     fileBasedStore FileStore
}

type BlockStore interface {
     AddBlock(block *pb.Block) error
	 GetBlock(blockNumber uint64) (*pb.Block, error)
	 GetTx(txID string) (*pb.Envelope, error)
}
```

## Block Merkle Tree Builder
```go
type merkleTree struct {
    root  *treeNode
    leafs []*treeNode
    mu    *sync.RWMutex
}
type treeNode struct {
    data   *Content
    left   *treeNode
    right  *treeNode
    parent *treeNode
}

type merkleTree struct {
    tree  []*treeNode
    leafs []*treeNode
}

type MerkleTreeBuilder interface {
    AddContent(content *Content)
    GetSize() uint64
    GetRoot(size uint64) (Hash, error)
    GetContent(index uint64) (*Content, error)
    GetAllContent() []*Content
    GetProof(size, index uint64) ([]Hash, error)
}
```
