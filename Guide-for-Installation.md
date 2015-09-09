How to install Elasticsearch?
[Elasticsearch Reference [1.7] » Setup » Repositories]
(https://www.elastic.co/guide/en/elasticsearch/reference/current/setup-repositories.html)
```bash
wget -qO - https://packages.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb http://packages.elastic.co/elasticsearch/1.7/debian stable main" | sudo tee -a /etc/apt/sources.list.d/el
sudo apt-get update && sudo apt-get install elasticsearch
```

How to configure Elasticsearch?
```bash
sudo gedit /etc/elasticsearch/elasticsearch.yml
```

How to configure ngnix?
```bash
sudo gedit /etc/nginx/sites-available/default
sudo service nginx restart
```
How to install Kibana?
```bash
cd ~; wget https://download.elasticsearch.org/kibana/kibana/kibana-4.1.2-linux-x64.tar.gz
tar xvf kibana-*.tar.gz
sudo gedit ~/kibana-4*/config/kibana.yml

sudo mkdir -p /opt/kibana
sudo cp -R ~/kibana-4*/* /opt/kibana/

cd /etc/init.d && sudo wget https://gist.githubusercontent.com/thisismitch/8b15ac909aed214ad04a/raw/bce61d85643c2dcdfbc2728c55a41dab444dca20/kibana4

sudo chmod +x /etc/init.d/kibana4
sudo update-rc.d kibana4 defaults 96 9
sudo service kibana4 start
```

How to configure Kibana?
```bash
sudo gedit /opt/kibana/config/kibana.yml
sudo service kibana4 restart
```
How to create ssl certificates
```bash
openssl req -x509 -nodes -newkey rsa:2048 -keyout logstash-forwarder.key -out logstash-forwarder.crt
```

How to configure Logstash Forwarder?
```bash
sudo gedit /etc/logstash-forwarder.conf
sudo service logstash-forwarder restart
```