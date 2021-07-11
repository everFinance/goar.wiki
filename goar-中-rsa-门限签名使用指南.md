## 门限签名使用方法
### 导入 package
```
go get github.com/everFinance/goar
go get github.com/everFinance/ttcrsa
```
### 生成门限签名秘钥对
```
import "github.com/everFinance/goar

func main() {
	// 生成的秘钥长度，生产环境上的rsa 秘钥长度一般为 4096
	bitSize := 1024 
	// l 为签名者数量，k 为门限阈值，
	l := 5
	k := 3
	
	keyShares, keyMeta, err := goar.CreateTcKeyPair(bitSize, k, l)
	if err != nil {
		panic(err)
	}
}
```
- keyShares 为5个门限秘钥对的私钥分片，通常需要通过加密分发给对应的签名者
- keyMeta 为门限秘钥对的公钥信息
### 分布式签名
```
import "github.com/everFinance/goar"

func main() {
    data := []byte("aaaaaaabbbbbbbccccccc") 
    signer01 := keyShares[0]
    signer02 := keyShares[1]
    signer03 := keyShares[2]
    signer04 := keyShares[3]
    signer05 := keyShares[4]
    
    // 创建签名实例
    ts := goar.NewTcSign(keyMeta, data)
    
    // signer 分别签名
    signedData01, err := ts.ThresholdSign(signer01)
    signedData02, err := ts.ThresholdSign(signer02)
    signedData03, err := ts.ThresholdSign(signer03)
    signedData04, err := ts.ThresholdSign(signer04)
    signedData05, err := ts.ThresholdSign(signer05)
}
```
### 组装签名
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
signature 为门限秘钥对 data 的签名。




