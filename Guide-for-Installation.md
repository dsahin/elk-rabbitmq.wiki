How to install Elasticsearch?
[Elasticsearch Reference [1.7] » Setup » Repositories]
(https://www.elastic.co/guide/en/elasticsearch/reference/current/setup-repositories.html)
```bash
wget -qO - https://packages.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb http://packages.elastic.co/elasticsearch/1.7/debian stable main" | sudo tee -a /etc/apt/sources.list.d/el
sudo apt-get update && sudo apt-get install elasticsearch
```

How to configura Elasticsearch?
```bash
sudo gedit /etc/elasticsearch/elasticsearch.yml
```

How to configure ngnix?
```bash
sudo gedit /etc/nginx/sites-available/default
sudo service nginx restart
```

How to configure Kibana?
```bash
sudo gedit /opt/kibana/config/kibana.yml
sudo service kibana4 restart
```

How to configure Logstash Forwarder?
```bash
sudo gedit /etc/logstash-forwarder.conf
sudo service logstash-forwarder restart
```