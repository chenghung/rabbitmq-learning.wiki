# Install

## Arch linux

安裝RabbitMQ daemon
```shell
$ sudo pacman -S rabbitmq
```

安裝RabbitMQ admin plugin
```shell
$ sudo pacman -S rabbitmqadmin
```

啟用admin plugin (plugin安裝後還需要啟用才會生效)
```shell
$ sudo rabbitmq-plugins enable rabbitmq_management
$ sudo rabbitmq-plugins list       # 查看哪些plugin目前有啟用 
```


```shell
$ sudo systemctl start rabbitmq     # 啟動rabbitmq
$ sudo systemctl enable rabbitmq    # 設定開機自動啟動rabbitmq
```

## Docker

```shell
$ docker-compose up -d
```

```yml
version: '2' 
services:
  rabbitmq:
    image: rabbitmq:3.7.4-management
    ports: 
      - 5672:5672     # the default port of rabbitmq
      - 15672:15672   # the port of admin web UI
```