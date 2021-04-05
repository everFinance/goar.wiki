## ANS-102: Bundled Data -JSON Serialization

#### 摘要
捆绑数据 <bunlded data> 是通过固定格式的形式把多个 data transaction 序列化到顶层 transaction 的 data 中，然后发送到链上。

#### 优点
1. 实现了一种代付交易 fee 的功能，bundled data 中的交易是不需要额外支付交易 fee, 所以的交易 fee 都是外层交易所支付。
2. 增加了 ar network 的吞吐量，因为每个区块对打包的交易笔数是有限制的，通过这种方式发送交易可以忽视区块交易笔数的限制，但是还是不能忽视区块总交易 size 的限制。

#### 不足
1. 目前的 bundled data 交易中只支持 data tx, 还没有普通转账交易。
2. 注：这里有一个疑惑是不知道这种交易打包上链之后ar chain 会进一步去解析执行 bundled data 中的交易吗，需要测试发送一笔这种交易才知道。如果是不能，那这个bunlded tx 和我们自己的 dapp-tool 是完全一样的逻辑。

#### 交易格式
1. 顶层交易中的data 格式如下：
```
{
    items: [
        {DataItem},
        {DataItem}
    ]
}
```
注：`DataItem` 就是每一个 bundled data 数据
2. bundle data 数据格式
```
{
    owner: string,
    target: string,
    nonce: string, // 可选字段
    tags: []tag{name:string; value:string},
    data: string,
    signature: string,
    id: string
}
```

#### bundled data 签名
bundled data 中的签名数据使用的是deepHash 算法来生成，签名内容如下：
```
[
  utf8Encoded("dataitem"),
  utf8Encoded("1"),
  owner,
  target,
  nonce,
  [
    ... [ tag.name, tag.value ],
    ... [ tag.name, tag.value ],
    ...
  ],
  data
]
```
---