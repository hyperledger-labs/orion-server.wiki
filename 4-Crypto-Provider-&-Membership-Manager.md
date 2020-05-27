## Crypto Provider
```go
type membership struct {
     verifier Verifier
     db       StateDBQuerier
}

type MembershipManager interface {
     Authenticate(txEnvelope *pb.Envelope) (bool, error)
}
```
