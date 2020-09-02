### Provenance and Transactions Proofs

Provenance API give user access to `key->value` history, raw transaction data access and transactions existence proofs, 
that provide cryptographic proof of transaction existence in ledger.

```go
// Provenance access to historical data and data integrity proofs
type Provenance interface {
	// GetProof returns two paths imn Merkle tree - one for transaction in block and one for block in ledger
	GetProof(txId []byte, height uint64) (*types.Proof, error)
	// GetHistory return full history for given key in db
	GetHistory(dbName, key string) ([]*types.HistoricalValue, error)
	// GetTransaction returns transaction envelope by its id
	GetTransaction(txId []byte) (*types.TransactionEnvelope, error)
}
```

As we can see here, the API is Blockchain DB installation level API, not single DB level API and it exposed by `DBConnector`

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
Type of cryptographic data integrity proofs,
based on QLDB like two level Merkle tree - one tree is for transactions inside block and another tree is for all blocks in ledger, described in [Transaction-Proofs](Transaction-Proofs) 


  