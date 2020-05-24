## Example how to validate all changes to marble
Based on [Marbles](example/marbles.go) example

For BlockchainDB methods see [SDK API document](SDK-APIs.md)

```go
func (t *Marbles) checkOwnershipChange(key string) error {
	start := time.Date(0,0,0,0,0,0,0, time.Now().Location())
	end := time.Now()
	iter, _ := t.db.GetHistoricalIterator(key, start, end)

	merkleRoot, ledgerHeight, _ := t.db.GetMerkleRoot()

	for iter.Next() {
		tx, _ := t.db.GetTx(iter.Value().txId)
		hashes, txSignatures, _, _ := t.db.GetTxProof(tx.GetTxId(), ledgerHeight)
		if len(txSignatures) != 1 {
			return fmt.Errorf("Wrong tx signatures number")
		}

		if ValidateTransaction(tx, txSignatures[0], iter.Value().key, iter.Value().value) != nil {
			return fmt.Errorf("Wrong tx")
		}

		currHash := GetTxHash(tx)

		for _, hash := range hashes {
			currHash = CatHashes(currHash, hash)
		}

		if bytes.Compare(merkleRoot, currHash) != 0 {
			return fmt.Errorf("Validation fails, no matched Merkle tree root")
		}

		marble := marble{}
		json.Unmarshal(iter.Value().value, &marble) //unmarshal it aka JSON.parse()
		fmt.Printf("Marble owner change %s at %s was validated", marble.Owner, iter.Value().txTime.String())

	}
	return nil
}

// Function that should validate transaction integrity - signature, it contains WSet that writes given value to given key
func ValidateTransaction(tx Transaction, sig Signature, key string, value []byte) error {
	if bytes.Compare(tx.GetSignature(), sig) != 0 {
		return fmt.Errorf("Signature validation failed")
	}
	if bytes.Compare(tx.GetWSet().GetKeyValue(key), value) != 0 {
		return fmt.Errorf("WSet validation failed")
	}
	return nil
}

```

#### Explanation

Lets see how thing executed
- First, we query DB for all changes that happens to ```key``` - ```t.db.GetHistoricalIterator(key, start, end)```
- Second, we ask DB for current Merkle Tree Root and current Ledger Height - ```merkleRoot, ledgerHeight, _ := t.db.GetMerkleRoot()```
- Third, we pass over all changes that happens to value associated with ```key``` and provide proof this change really exist in ledger - ```for iter.Next() {...}```
  - We pull transaction by txId stored in provenance data - ```tx, _ := t.db.GetTx(iter.Value().txId)```
  - We ask DB to provide hashes and signatures to check ```tx``` legitimacy
    - Please notice that we asked DB for Merkle Tree Root before we decide what transaction we plan to check, so it can't be altered
  - We validate that transaction contains WSet that actually change value associated with ```key``` if what returned by provenance query and that transaction signature is correct - ```ValidateTransaction(tx, txSignatures[0], iter.Value().key, iter.Value().value)``` 
  - We check hashes all the way to root 
  ```go
  currHash := GetTxHash(tx)
  for _, hash := range hashes {
      currHash = CatHashes(currHash, hash)
  }
  if bytes.Compare(merkleRoot, currHash) != 0 {
  // Validation fails
  }
  ```
  - For example, if we use tree from pic below and want to validate ```Tx3```, hashes list should contain following hashes ```{78.., A2.., F5.., 33.., C3.., 15.., 76..}```, to finish calculation with correct Merkle Root ```C5..```


![Ledger Merkle tree](LedgerMerkleTree.gif)