Links

* [Installing on Debian / Ubuntu](https://www.rabbitmq.com/install-debian.html)
* [Installing RabbitMQ on Ubuntu 14.04](http://monkeyhacks.com/post/installing-rabbitmq-on-ubuntu-14-04)


How to Install?
```bash
sudo -s
sudo echo "deb http://www.rabbitmq.com/debian testing main" >> /etc/apt/sources.list
wget https://www.rabbitmq.com/rabbitmq-signing-key-public.asc
sudo apt-key add rabbitmq-signing-key-public.asc
sudo apt-get update
sudo apt-get install rabbitmq-server
```

How to check rabbitmq status?
```bash
rabbitmqctl status
```

How to enable web interface?
```bash
rabbitmq-plugins enable rabbitmq_management
```