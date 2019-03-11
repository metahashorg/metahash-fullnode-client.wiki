# API List

* [generate](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#generate)
* [fetch-balance](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#fetch-balance)
* [fetch-history](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#fetch-history)
* [create-tx](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#create-tx)
* [send-tx](https://github.com/metahashorg/metahash-fullnode-client/wiki/Usage#send-tx)

# API Reference

## generate
Генерирует кошелек, в той сети, в которой запущен MHC клиент.
### Parameters
none
### Returns
`address` - wallet

`pub_key` - wallet public key

`prv_key` - wallet private key

Также создаются 2 файла в папке /opt/mhp/wallet.main/ (main - если сеть запущена в main сети. Виды сетей: main|dev|v8) c именем созданного кошелька и расширениями prv и pub для приватного и публичного ключей соответственно.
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
Возвращает текущее состояние баланса для указанного в запросе адреса в той сети, в которой запущен MHC клиент.
### Parameters
`address` - адрес кошелька в HEX-формате.
### Returns
`address` - wallet

`received` - получено

`spent` - потрачено

`count_received` - количество поступлений

`count_spent":0` - количество отправлений

`block_number` - номер блока в блокчейне

`currentBlock` - количество блоков в блокчейне на данный момент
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
Возвращает всю историю транзакций для указанного в запросе адреса в той сети, в которой запущен MHC клиент.
### Parameters
`address` - адрес кошелька в HEX-формате.
### Returns
`from` - с какого адреса совершен перевод

`to` - на какой адрес совершен перевод

`value` - сколько переведено

`transaction` - hash транзакции с данным переводом

`timestamp` - дата и время совершения транзакции в формате timestamp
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
Метод для создания транзакции.
### Parameters
`address` - адрес кошелька отправителя в HEX-формате.

`to` - адрес кошелька получателя в HEX-формате.
 
`value` - величина перевода

`nonce` - число исходящих транзакций с адреса на момент данной транзакции, т.е. = count_spent + 1
### Returns
`transaction` - hash транзакции

`to` - адрес кошелька получателя в HEX-формате

`value` - величина перевода

`fee` - размер комиссии

`nonce` - число исходящих транзакций с адреса на момент данной транзакции

`data` - данные, прикрепленные к транзакции в Hex-формате

`pubkey` - публичный ключ отправителя 

`sign` - сформированная подпись транзакции.

Подробнее о формировании и отправки транзакции читайте в [статье](https://developers.metahash.org/hc/en-us/articles/360003271694-Creating-transactions).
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
Метод для отправки транзакции.
### Parameters
`address` - адрес кошелька отправителя в HEX-формате.

`to` - адрес кошелька получателя в HEX-формате.
 
`value` - величина перевода

`nonce` - число исходящих транзакций с адреса на момент данной транзакции, т.е. = count_spent + 1
### Returns
`result` - hash транзакции

Подробнее о формировании и отправки транзакции читайте в [статье](https://developers.metahash.org/hc/en-us/articles/360003271694-Creating-transactions).
### Example
```shell
// Request
curl -s -X POST --data '{"id":1, "version":"1.0.0", "method":"send-tx", "params":{"address":"0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c", "to":"0x0004cd0ecb06e091efd2fc486d13c94eafd422486d0d3fc80c","value":1, "nonce":1}}' 0.0.0.0:9999

// Result
{"jsonrpc":"2.0","id":1,"result":"27857e9bf3e00c35cbfb0d09870250af7585dfdf7b946265e97c8c5f244beaa5"}
```

## Get block by hash

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"get-block-by-hash", 
  "params":{"hash":"hexstr", "type":decimal, "countTxs":decimal, "beginTx":decimal}
}
```

## Get block by number

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"get-block-by-number", 
  "params":{"number":decimal, "type":decimal, "countTxs":decimal, "beginTx": decimal}
}
```

## Get blocks count

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"get-count-blocks"
}
```

## Get block dump by hash

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"get-dump-block-by-hash", 
  "params":{"hash":"hexstr"}
}
```

## Get block dump by number

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"get-dump-block-by-number", 
  "params":{"number":decimal}
}
```

## Get transaction

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"get-tx", 
  "params":{"hash":"hexstr"}
}
```

## Get status

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"status"
}
```