## Merkle-Patricia Trie

Merkle-Patricia trie is combination of two tree data structures:
* Merkle tree – tree that uses child hash instead pointer
* Patricia trie – optimized dictionary tree

### Patricia trie
Main difference between Patricia trie and regular dictionary tree is algorithm to compress long one-child branches into single node.

Different implementations contain between 2 and 3 types of different nodes, but there are 2 important types:
* Branch node – has more that 1 child – contains Children[ALPHABEIT_SIZE] list of children pointers.
* Extension node – non leaf node represent sequence of nodes that has only one child, contains Key that represents all these nodes as one.
* _Optional third type_ is Value node - leaf node, similar to Extension node, but instead pointer to next node, it contains value.
  * Some implementations combine Extension and Value nodes into one node type.

![Trie Node Types](MPT-Node-Types.png)

#### Trie example 

Following figure shows most possible of inter-trie connections, and it contains following data:
* 5        -> A
* A123     -> B
* FAB23    -> C
* DA1F     -> D
* DA1F4    -> E
* DA1F111  -> F
* 50FF1    -> G
* 50FFC561 -> H
* DA1F48A  -> I

![Sample Trie](MPT-Sample-Trie.png)

