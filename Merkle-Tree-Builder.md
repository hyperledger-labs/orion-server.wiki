## Block Merkle Tree Builder

Merkle tree builder used both to create static merkle tree inside block and create dynamic merkle tree that contains all blocks in ledger, similar to QLDB.

Because dynamic tree support, methods ```GetRoot()``` and ```GetProof()``` accept amount of leafs in tree at some point in time, and some recalculation of hashed required.  
```go
type content struct {
	hash Hash
	data interface{}
}

type merkleTree struct {
    root  *treeNode
    leafs []*treeNode
    mu    *sync.RWMutex
}
type treeNode struct {
    data   *content
    left   *treeNode
    right  *treeNode
    parent *treeNode
}

type merkleTree struct {
    tree  []*treeNode
    leafs []*treeNode
}

type MerkleTreeBuilder interface {
    AddContent(content *content)
    GetSize() uint64
    GetRoot(size uint64) (Hash, error)
    GetContent(index uint64) (*content, error)
    GetAllContent() []*content
    GetProof(size, index uint64) ([]Hash, error)
}
```
