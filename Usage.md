# API List

* [generate](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#generate)
* [fetch-balance](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#fetch-balance)
* [fetch-history](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#fetch-history)
* [create-tx](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#create-tx)
* [send-tx](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#send-tx)
* [get-block-by-hash](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#get-block-by-hash)
* [get-block-by-number](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#get-block-by-number)
* [get-count-blocks](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#get-count-blocks)
* [get-dump-block-by-hash](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#get-dump-block-by-hash)
* [get-dump-block-by-number](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#get-dump-block-by-number)
* [get-tx](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#get-tx)

# API Reference

## generate
It generates wallet in the network where MHC client runs.
### Parameters
none
### Returns
`address` - wallet

`pub_key` - wallet public key

`prv_key` - wallet private key

Besides, 2 files are created in the folder: /opt/mhp/wallet.main/ (main means that the network runs in the main network. There are several types of networks: main|dev|v8) with the name of a created wallet and prv and pub extensions for private and public keys, respectively. 
### Example
```shell
// Request
curl -s -X POST --data '{"id":1, "version":"1.0.0", "method":"generate"}' 0.0.0.0:9999

// Result
{
  "jsonrpc":"2.0",
  "id":1,
  "result": 
  {
    "address":"0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c",
    "pub_key":"30563...d0af",
    "prv_key":"307402...ed0af"
  }
}

// And files:
/opt/mhp/wallet.main/0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c.raw.prv
/opt/mhp/wallet.main/0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c.raw.pub
```

## fetch-balance
It returns current balance for the specified in the request address in the network where MHC client runs.  
### Parameters
`address` - wallet address in HEX format.
### Returns
`address` - wallet

`received` - amount received

`spent` - amount spent

`count_received` - number of receipts

`count_spent":0` - number of sendings

`block_number` - number of block where the last balance change was made

`currentBlock` - number of blocks in the blockchain currently
### Example
```shell
// Request
curl -s -X POST --data '{"id":1, "version":"1.0.0", "method":"fetch-balance", "params": {"address":"0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c"}}' 0.0.0.0:9999

// Result
{
  "jsonrpc":"2.0",
  "id":1,
  "result": 
  {
    "address":"0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c",
    "received":1000000,
    "spent":0,
    "count_received":1,
    "count_spent":0,
    "block_number":7969,
    "currentBlock":7970
  }
}
```

## fetch-history
It returns all transaction history for the specified in the request address in the network where the MHC client runs.  
### Parameters
`address` - wallet address in HEX format.
### Returns
`from` - address amount was transferred from 

`to` - address amount was transferred to

`value` - amount of transfer

`transaction` - transaction hash 

`timestamp` - date and time of the transaction in timestamp format
### Example
```shell
// Request
curl -s -X POST --data '{"id":1, "version":"1.0.0", "method":"fetch-history", "params": {"address":"0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c"}}' 0.0.0.0:9999

// Result
{
  "jsonrpc":"2.0",
  "id":1,
  "result":
  [
    {
      "from":"0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c",
      "to":"0x0004cd0ecb06e091efd2fc486d13c94eafd422486d0d3fc80c",
      "value":1,
      "transaction":"27857e9bf3e00c35cbfb0d09870250af7585dfdf7b946265e97c8c5f244beaa5",
      "timestamp":1545308555
    }, 
    {
      "from":"0x0059147ce71de3f3e74c74b6f8e4135cbec80ee3ec2f52914a",
      "to":"0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c",
      "value":1000000,
      "transaction":"4ccac941fc83edced9514969ed86925f60d618d2cd773789b01790935e2a08b5",
      "timestamp":1545306639
    }
  ]
}
```

## create-tx
Method for creating transactions.
### Parameters
`address` - sender wallet address in HEX format

`to` - recipient wallet address in HEX format
 
`value` - amount of transfer

`nonce` - (optional) number of outgoing transactions from the address at the time of this transaction, i.e. = count_spent + 1
### Returns
`transaction` - transaction hash 

`to` - recipient wallet address in HEX format

`value` - amount of transfer

`fee` - fee rate

`nonce` - number of outgoing transactions from the address at the time of this transaction

`data` - transaction-related data in HEX format

`pubkey` - sender public key 

`sign` - generated transaction signature

To find out more about creating and sending transactions read the [article](https://developers.metahash.org/hc/en-us/articles/360003271694-Creating-transactions).
### Example
```shell
// Request
curl -s -X POST --data '{"id":1, "version":"1.0.0", "method":"create-tx", "params":{"address":"0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c", "to":"0x0004cd0ecb06e091efd2fc486d13c94eafd422486d0d3fc80c","value":1, "nonce":1}}' 0.0.0.0:9999

// Result
{
  "jsonrpc":"2.0",
  "id":1,
  "method":"mhc_send",
  "params":
  {
    "transaction":"0004cd0ecb06e091efd2fc486d13c94eafd422486d0d3fc80c01000100",
    "to":"0x0004cd0ecb06e091efd2fc486d13c94eafd422486d0d3fc80c",
    "value":"1",
    "fee":"",
    "nonce":"1",
    "data":"",
    "pubkey":"30563...1ed0af",
    "sign":"304502...adf804"
  }
}
```

## send-tx
Method for sending transactions.
### Parameters
`address` - sender wallet address in HEX format

`to` - recipient wallet address in HEX format
 
`value` - amount of transfer

`nonce` - (optional) number of outgoing transactions from the address at the time of this transaction, i.e. = count_spent + 1
### Returns
`result` - transaction hash

To find out more about creating and sending transactions read the [article](https://developers.metahash.org/hc/en-us/articles/360003271694-Creating-transactions).
### Example
```shell
// Request
curl -s -X POST --data '{"id":1, "version":"1.0.0", "method":"send-tx", "params":{"address":"0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c", "to":"0x0004cd0ecb06e091efd2fc486d13c94eafd422486d0d3fc80c","value":1, "nonce":1}}' 0.0.0.0:9999

// Result
{"jsonrpc":"2.0","id":1,"result":"27857e9bf3e00c35cbfb0d09870250af7585dfdf7b946265e97c8c5f244beaa5"}
```

## get-block-by-hash
Просмотр информации о конкретном блоке из блокчейна по его хэшу.
### Parameters
`hash` - hash блока

`type` - тип запрашиваемой информации: 2 - полный дамп блока, 1 - только хэши, 0 или отсутствует - только заголовок блока.
### Returns
`hash` - hash блока

`prev_hash` - hash предыдущего блока

`tx_hash` - hash транзакции

`number` - номер блока

`timestamp` - момент создания блока в формате timestamp

`size` - размер блока

`fileName` - имя файла с сохраненной о блоке информацией.
### Example
```shell
// Request
curl -s -X POST --data '{"id":1, "version":"1.0.0", "method":"get-block-by-hash", "params":{"hash":"1172121c30fa86757a193170966903ef7a3dbb9dcdbad906040730f90465fb82", "type":0}}' 0.0.0.0:9999

// Result
{
  "jsonrpc":"2.0",
  "id":1,
  "result":
  {
    "hash":"1172121c30fa86757a193170966903ef7a3dbb9dcdbad906040730f90465fb82",
    "prev_hash":"5d21042bc72ccdef03e27881375668abb3be33579714db3dfec101eba1521646",
    "tx_hash":"45df25ee86ae2245bde6bdc05e5b9910e45518b8825e361f5848ceae5bbd66a6",
    "number":7907,
    "timestamp":1545252302,
    "size":275,
    "fileName":"/data/metahash/20181219.blk"
  }
}
```

## get-block-by-number
Просмотр информации о конкретном блоке из блокчейна по его номеру.
### Parameters
`number` - номер блока

`type` - тип запрашиваемой информации: 2 - полный дамп блока, 1 - только хэши, 0 или отсутствует - только заголовок блока.
### Returns
`hash` - hash блока

`prev_hash` - hash предыдущего блока

`tx_hash` - hash транзакции

`number` - номер блока

`timestamp` - момент создания блока в формате timestamp

`size` - размер блока

`fileName` - имя файла с сохраненной о блоке информацией.
### Example
```shell
// Request
curl -s -X POST --data '{"id":1, "version":"1.0.0", "method":"get-block-by-number", "params":{"number":7907, "type":0}}' 0.0.0.0:9999

// Result
{
  "jsonrpc":"2.0",
  "id":1,
  "result":
  {
    "hash":"1172121c30fa86757a193170966903ef7a3dbb9dcdbad906040730f90465fb82",
    "prev_hash":"5d21042bc72ccdef03e27881375668abb3be33579714db3dfec101eba1521646",
    "tx_hash":"45df25ee86ae2245bde6bdc05e5b9910e45518b8825e361f5848ceae5bbd66a6",
    "number":7907,
    "timestamp":1545252302,
    "size":275,
    "fileName":"/data/metahash/20181219.blk"
  }
}
```

## get-count-blocks
Получение информации об общем числе блоков в блокчейн (длина цепочки блоков)
### Parameters
none
### Returns
`count_blocks` - длина цепочки блоков
### Example
```shell
// Request
curl -s -X POST --data '{"id":1, "version":"1.0.0", "method":"get-count-blocks"}' 0.0.0.0:9999

// Result
{
  "jsonrpc":"2.0",
  "id":1,
  "result":
  {
    "count_blocks":7907
  }
}
```

## get-dump-block-by-hash

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"get-dump-block-by-hash", 
  "params":{"hash":"hexstr"}
}
```

## get-dump-block-by-number

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"get-dump-block-by-number", 
  "params":{"number":decimal}
}
```

## get-tx

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"get-tx", 
  "params":{"hash":"hexstr"}
}
```