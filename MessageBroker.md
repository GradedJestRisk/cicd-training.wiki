# Message brokers

## ActiveMQ
https://activemq.apache.org/

### Classic

> Long established, endlessly pluggable architecture

### Artemis

> High-performance, non-blocking architecture

https://activemq.apache.org/components/artemis/documentation/

Start
```shell
docker run --detach --name mycontainer -p 61616:61616 -p 8161:8161 --rm apache/activemq-artemis:latest-alpine
```

Connect

```shell
docker exec -it mycontainer /var/lib/artemis-instance/bin/artemis shell --user artemis --password artemis
```
