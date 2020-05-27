## Transaction Batch Selector
```go
type transactionBatchSelector struct {
     txQueue          TransactionQueue
     dependencyGraph  DependencyGraph
     treeBuilder      TxMerkelTreeBuilder
     nextTxBatchQueue NextTxBatchQueue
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
