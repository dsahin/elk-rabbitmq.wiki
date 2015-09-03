How to see listening ports?
```bash
netstat -tulpn
netstat -napt | grep -i LISTEN
```

How to check elasticsearch?
```bash
curl http://localhost:9200
```

How to check Logstash config file?
```bash
java -jar logstash-1.1.9-monolithic.jar agent -f /etc/logstash/conf.d/ -- test
#does not support [folder-config]
```
[http://koendc.github.io/2013/10/11/logstash-test-configuration.html](http://koendc.github.io/2013/10/11/logstash-test-configuration.html)
