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

`allow_state_blocks` - если false: state блоки игнорируются, если true: state блоки поддерживаются

`jrpc_timeout` - таймаут выполнения json rpc

`jrpc_conn_timeout` - таймаут подключения json-rpc 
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
    "git_hash":"90d216e0206908d80aeaee34b2c1502507e85d21",
    "network_tor_name":"tor.net-main.metahashnetwork.com:5795",
    "network_proxy_name":"proxy.net-main.metahashnetwork.com:9999",
    "network_tor":"139.162.190.134:5795",
    "network_proxy":"139.162.157.232:9999",
    "allow_state_blocks":false,
    "jrpc_timeout":60000,
    "jrpc_conn_timeout":1000
  }
}
```

# Файл конфигурации
Для настройки работы MetaHash FullNode Client используются конфигурационные файлы. Для каждой сети свой конфигурационный файл:
* [Общая структура конфигов]()
* [net-dev](https://github.com/metahashorg/metahash-fullnode-client/wiki/Debug#net-dev)
* [net-main](https://github.com/metahashorg/metahash-fullnode-client/wiki/Debug#net-main)
* [net-v8](https://github.com/metahashorg/metahash-fullnode-client/wiki/Debug#net-v8)

## Общая структура конфигов
```shell
{
  "service":
  {
    "threads": 4, // Количество тредов
    "port": 9999 // Порт, на котором сервис будет принимать запросы
  },
  "server":
  {
    "tor": "tor.net-*.metahash.org:5795", // сеть для чтения и отправки транзакций
    "proxy": "proxy.net-*.metahash.org:9999" // сеть для чтения и отправки транзакций
  },
  "system":
  {
    "wallets-storage": "./wallets", // Папка, куда будут складываться кошельки
    "blocks_folder": "./blocks/", // Папки для хранения базы данных блоков
    "leveldb_folder": "./leveldb/",  // Папки для хранения базы данных блоков
    "validate_blocks": false, // Валидировать ли блоки
    "use_local_database": true, // Выкачивать базу данных или посылать запросы каждый раз на сервера tor.
    "jrpc_conn_timeout": 1000, // таймаут подключения json-rpc
    "jrpc_timeout": 60000, // таймаут выполнения json rpc
    "allow_state_blocks": false // разрешать возвращать стейт блоки
  }
}
```

## net-dev
```shell
{
 "service":
 {
  "threads": 4,
  "port": 9999
 },
 "server":
 {
  "tor": "tor.net-dev.metahash.org:5795",
  "proxy": "proxy.net-dev.metahash.org:9999"
 },
 "system":
 {
  "torrent_server": "tor.net-dev.metahash.org:5795",
  "wallets-storage": "/opt/mhservice/wallet",
  "blocks_folder": "./blocks/",
  "leveldb_folder": "./leveldb/",
  "validate_blocks": false,
  "use_local_database": false,
  "jrpc_conn_timeout": 1000,
  "jrpc_timeout": 60000,
  "allow_state_blocks": false
 }
}
```
Актуальная на текущий момент версия файла конфигурации: [dev-config](https://github.com/metahashorg/metahash-fullnode-client/blob/master/pre_compiled/settings.json.dev)

## net-main
```shell
{
 "service":
 {
  "threads": 4,
  "port": 9999
 },
 "server":
 {
  "tor": "tor.net-main.metahashnetwork.com:5795",
  "proxy": "proxy.net-main.metahashnetwork.com:9999"
 },
 "system":
 {
   "torrent_server": "tor.net-main.metahashnetwork.com:5795",
  "wallets-storage": "/opt/mhservice/wallet",
  "blocks_folder": "./blocks/",
  "leveldb_folder": "./leveldb/",
  "validate_blocks": false,
  "use_local_database": false,
  "jrpc_conn_timeout": 1000,
  "jrpc_timeout": 60000,
  "allow_state_blocks": false
 }
}
```
Актуальная на текущий момент версия файла конфигурации: [main-config](https://github.com/metahashorg/metahash-fullnode-client/blob/master/pre_compiled/settings.json.main)

## net-v8
```shell
{
 "service":
 {
  "threads": 4,
  "port": 9999
 },
 "server":
 {
  "tor": "tor.net-v8.metahashnetwork.com:5795",
  "proxy": "proxy.net-v8.metahashnetwork.com:9999"
 },
 "system":
 {
   "torrent_server": "tor.net-v8.metahashnetwork.com:5795",
  "wallets-storage": "/opt/mhservice/wallet",
  "blocks_folder": "./blocks/",
  "leveldb_folder": "./leveldb/",
  "validate_blocks": false,
  "use_local_database": false
 }
}
```
Актуальная на текущий момент версия файла конфигурации: [v8-config](https://github.com/metahashorg/metahash-fullnode-client/blob/master/pre_compiled/settings.json.v8)

# Логгирование и хранение информации
При создании кошельков в любой из сети main|dev|v8 для каждого адреса создается пара ключей: приватный и публичный, они создаются автоматически при генерации адреса в сети и хранятся в каталогах:
* net-main

  Каталог: `/opt/mhp/wallet.main/`

  Файлы вида: 

    `0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c.raw.prv` - приватный ключ для адреса 0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c

    `0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c.raw.pub` - публичный ключ для адреса 0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c

* net-dev

  Каталог: `/opt/mhp/wallet.dev/`

  Файлы вида: 

    `0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c.raw.prv` - приватный ключ для адреса 0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c

    `0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c.raw.pub` - публичный ключ для адреса 0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c

* net-v8

  Каталог: `/opt/mhp/wallet.v8/`

  Файлы вида: 
    `0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c.raw.prv` - приватный ключ для адреса 0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c

    `0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c.raw.pub` - публичный ключ для адреса 0x002382e6e78e4f97ee636ba6ff42e80a34c076c118cb288e3c

