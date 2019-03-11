# API List

* [status](https://github.com/metahashorg/metahash-fullnode-client/wiki/Debug#status)

# API Reference

## status
Получение информации о состоянии сети, в которой запущен MHC клиент.
### Parameters
none
### Returns
`version` - версия MHC-клиента

`git_hash` - hash последнего коммита репозитория, из которого собрана текущая версия MHC клиента

`network_tor_name` - имя и PORT торрента, который использует MHC клиент

`network_proxy_name` - имя и PORT proxy, который использует MHC клиент

`network_tor` - IP-адрес и PORT торрента, который использует MHC клиент

`network_proxy` - IP-адрес и PORT proxy, который использует MHC клиент
### Example
```shell
// Request
curl -s -X POST --data '{"id":1, "version":"1.0.0", "method":"status"}' 0.0.0.0:9999

//Result
{
  "jsonrpc":"2.0",
  "id":1,
  "result":
  {
    "version":"v0",
    "git_hash":"fc8f80653e3ca16a3f8a60153b3d1984d2996851",
    "network_tor_name":"tor.net-main.metahashnetwork.com:5795",
    "network_proxy_name":"proxy.net-main.metahashnetwork.com:9999",
    "network_tor":"95.179.141.140:5795",
    "network_proxy":"206.189.13.155:9999"
  }
}
```