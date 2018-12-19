## Create wallet

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"generate"
}
```

## Balance

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"fetch-balance", 
  "params": {"address":"hexstr"}
}
```

## History

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"fetch-history", 
  "params": {"address":"hexstr"}
}
```

## Create transaction

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"create-tx", 
  "params":{"address":"hexstr", "to":"hexstr", "value":decimal, "nonce":decimal}
}
```

## Send transaction

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"send-tx", 
  "params":{"address":"hexstr", "to":"hexstr", "value":decimal, "nonce":decimal}
}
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

## Get blocks

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"get-blocks", 
  "params":{"countBlocks":decimal, "beginBlock":decimal}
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

## Get last transactions

```shell
{
  "id":decimal, 
  "version":"1.0.0",
  "method":"get-last-txs"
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