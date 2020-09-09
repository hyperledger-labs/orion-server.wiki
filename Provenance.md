### Provenance and Transactions Proofs

Provenance API give user access to 
- `key->value` history
- raw transaction data 
- block header data 
- transaction existence in block proof
- block(s) existence in ledger proof 
- specific state existence in specific block proof

```go
// Provenance access to historical data and data integrity proofs
type Provenance interface {
	// GetTxProof returns proof that tx with give id is part of blocks merkle tree (path to root)
	GetTxProof(txId []byte) (*types.TxProof, error)
	// GetBlocksProof returns proof that each block in list of blocks connected to another
	// by providing shortest path in skip list between blocks in list
	GetBlocksProof(blocks []uint64) (*types.BlockProof, error)
	// GetHistory return full history for given key in db
	GetHistory(dbName, key string) (HistoryIterator, error)
	// GetTransaction returns transaction envelope by its id
	GetTransaction(txId []byte) (*types.TransactionEnvelope, error)
	// GetBlockHeader returns block header
	GetBlockHeader(number uint64) (*types.BlockHeader, error)
	// GetLstBlockHeader returns block header of last known block in ledger
	GetLastBlockHeader() (*types.BlockHeader, error)
	// GetStateProof returns merkle-patricia trie path to given state in given block
	GetStateProof(size uint64, db, key string, value []byte) ([][]byte, error)
}

type HistoryIterator interface {
	Next() (*api.HistoricalData, error)
	Close()
}
```

Based on this API, we can check 
- ledger integrity by accessing block headers and validating consistency of ledger merkle list
- transaction existence proof composed of merkle tree path to transaction in block and block existence proof: `GetTxProof()` and `GetBlocksProof()`
- block existence proof algorithm described in [Transaction-Proofs-Skiplist](Transaction-Proofs-Skiplist), proof data accessed using GetBlockProof() API
- proof of active and past states can be done by `GetStateProof()` proving existence of all state changes
  - retrieve `key->value` history by using `GetHistory()` API and provide proofs for all transaction references returned
    - referenced blocks existence proof in this case can be done by single call to GetBlockProof() with (genesis, history referenced blocks, last block) argument


### Detailed proofs
```protobuf
message TxProof {
  BlockHeader header = 1;
  repeated bytes path = 2;
}

message StateProof {
  BlockHeader header = 1;
  repeated bytes path = 2;
}

message BlockProof {
  uint64 block_number = 1;
  repeated BlockHeader path = 2;
}
```
`GetHistory` API provides all values of specific keys over time, including references to transactions that change this key. 
It is possible form this data, using `GetTxProof`, `GetBlockProof` and `GetTransactions` API, to provide proof of change of specific key at specific time. 

As we can see here, the API is Blockchain DB installation level API, not single DB level API and it exposed by `DBConnector`, but this need to be discussed.

```go
// DBConnector handle connectivity between sdk and Blockchain Database cluster
type DBConnector interface {
	...
	// GetProvenance returns blockchain db provenance interface
	GetProvenance() Provenance
}
```

If not mentioned otherwise, this document describes skip list based proofs for ledger consistency and integrity. For more detailed explanation, see 
[Transaction-Proofs-Skiplist](Transaction-Proofs-Skiplist) 

### Historical data
As mentioned in [Transaction](Transaction) document, during provenance data creation phase,
```{Key, newValue, BlockTime, BlockNumber, TxTime, TxId, ClientId, IsDelete, IsOk}``` tuple stored as provenance data for each key in WSet.

`GetHistory` returns slice of history values based on data stored in provenance tuple

```protobuf
message HistoricalValue {
  // DB key
  string key = 1;
  // Historical value
  bytes value = 2;
  // Sequencer time when block was created
  google.protobuf.Timestamp blocktime = 3;
  // Transaction that did the change
  bytes txId = 4;
  // Block number that holds changing tx
  uint64 blocknumber = 5;
  // Is this tx deleted this key
  bool isDelete = 6;
}
```

#### World state - Patricia Merkle Trie
In addition to block existence proofs and transaction existence proofs, we need to prove db state at the specific time (block). For that we will build ethereum inspired 
Patricia-Merkle trie for all `key->value` pairs that exist - world state tree.
![PatriciaMerkleTrie](PatriciaMerkleTrie.png) 

Worth to mention that this tree should provide time travelling and only part of tree related to keys in tx wset actually stored with block.

### Use cases - Asset transfer
User wants to know whole asset history, specially asset transfers. 
To prove specific asset transfer took place between A and B, user should prove that in block X asset owner is A and in block X + 1 asset owner is B. 

Proof itself is block header for the block of asset transfer tx and header of previous block
Our assumption that asset owner written inside asset data entry
 
- To get the proof
  - User get whole asset history using GetHistory()
  - Block with required asset transfer tx located
  - User gets Block header for this block and previous one using GetBlockHeader()
- To validate the proof 
  - The proof of blocks X and X+1 existence generated using GetBlockProof()
  - The proof of new state for the specific asset generated using GetStateProof()
  - Proof of previous state generated by using GetStateProof() with the previous block and previous asset value
  - State proofs validated using path validation, block proof validation described above

#### Use cases - certificates management
User wants to provide proof he had specific certificate from some specific time
To prove existence of specific certificate at specific time, user has to locate ledger block (X) with the smallest time of all blocks with time bigger of specific time.
This will provide proof of certificate existence at block time.  

To validate the proof: 
- Proof of block X existence generated using GetBlockProof()
- Proof of certificate issuing generated using GetStateProof()
- State proofs validated using path validation, block proof valdation described above

If we generate proofs for latest block, for example, we can validate certificate existence until now 


#### Access to provenance data

For now, we go with the simplest approach - if user now have read access to given key, it can access its historical data as well, even if it didn't has 
access to this key in the past.

#### Transaction time

To eliminate difference between client clocks, Transaction time set to be equal to block time. We need to add time to block header.

# World state - Patricia Merkle Trie
In addition to block existence proofs and transaction existence proofs, we need to prove db state at specicfic time (block)
![PatriciaMerkleTrie](PatriciaMerkleTrie.png) 