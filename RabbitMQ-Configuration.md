Links:

* [NLog.RabbitMQ](https://github.com/haf/NLog.RabbitMQ)
* [RabbitMQ and Logstash](http://dopey.io/tag/logstash.html)
* [Centralized logging system based on Logstash-forwarder+Logstash+RabbitMQ+ElasticSearch+Kibana](http://jakege.blogspot.com.tr/2014/04/centralized-logging-system-based-on.html)


Backup: 

rabbit lumberjack input

amqp {
    durable => true
    exchange => "app-logging"
    exclusive => false
    format => "json_event"
    host => "localhost"
    key => "#"
    name => ""
    passive => false
    password => "guest"
    port => 5672
    prefetch_count => 10
    ssl => false
    # tags => ... # array (optional)
    type => "nlog"
    user => "guest"
    verify_ssl => false
    vhost => "/"
  }