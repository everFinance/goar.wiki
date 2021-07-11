## How to use threshold signature
### Import package
```
go get github.com/everFinance/goar
go get github.com/everFinance/ttcrsa
```
### Generate threshold signature secret key pairs
```
import "github.com/everFinance/goar

func main() {
	// Secret key length
	bitSize := 4096 
	// l is number of signatories，k is the threshold value
	l := 5
	k := 3
	
	keyShares, keyMeta, err := goar.CreateTcKeyPair(bitSize, k, l)
	if err != nil {
		panic(err)
	}
}
```
- keyShares is private key partitioning for 5 gated secret key pairs
- keyMeta is public key information for the gated secret key pair
### Distributed Signature
```
import "github.com/everFinance/goar"

func main() {
    data := []byte("aaaaaaabbbbbbbccccccc") 
    signer01 := keyShares[0]
    signer02 := keyShares[1]
    signer03 := keyShares[2]
    signer04 := keyShares[3]
    signer05 := keyShares[4]
    
    // Creating signature instances
    ts := goar.NewTcSign(keyMeta, data)
    
    // sign
    signedData01, err := ts.ThresholdSign(signer01)
    signedData02, err := ts.ThresholdSign(signer02)
    signedData03, err := ts.ThresholdSign(signer03)
    signedData04, err := ts.ThresholdSign(signer04)
    signedData05, err := ts.ThresholdSign(signer05)
}
```
### Assembled Signature
```
import "github.com/everFinance/ttcrsa"

func main() {
   signedShares := ttcrsa.SigShareList{									 
                      signedData01,								 
                      signedData02,									 
                      signedData03,								
                      signedData04,
                      signedData05,
			}								
   signature, err := ts.AssembleSigShares(signedShares)
}
```
The signature of the data for the threshold secret key.




