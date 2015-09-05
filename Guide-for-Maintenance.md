* How to see listening ports?
```bash
netstat -tulpn
netstat -napt | grep -i LISTEN
```

* How to check elasticsearch?
```bash
curl http://localhost:9200
```

* How to check Logstash config file?
```bash
java -jar logstash-1.1.9-monolithic.jar agent -f /etc/logstash/conf.d/ -- test
#does not support [folder-config]
```
[http://koendc.github.io/2013/10/11/logstash-test-configuration.html](http://koendc.github.io/2013/10/11/logstash-test-configuration.html)


* How to send a test gelf-http message
```bash
curl -XPOST http://graylog.example.org:12202/gelf -p0 -d '{"short_message":"Hello there", "host":"example.org", "facility":"test", "_foo":"bar"}'
```

* How to send a test gel-tcp message
```bash
echo -e '{"version": "1.1","host":"example.org","short_message":"Short message","full_message":"Backtrace here\n\nmore stuff","level":1,"_user_id":9001,"_some_info":"foo","_some_env_var":"bar"}\0' | nc -w 1 my.graylog.server 12202
```