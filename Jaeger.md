# Setup
## Basic 
The easiest way to setup Jaeger is through a Docker image created by the Jaeger team. This image will contain everything needed to start a Jaeger server. However, you are given less control over the system, and it can also be hard to retrieve your data in the event that docker crashes unexpectedly. 

The Docker command to create this basic Jaeger server is like so: 
```bash
docker run -d -e COLLECTOR_ZIPKIN_HTTP_PORT=9411 -p5775:5775/udp -p6831:6831/udp -p6832:6832/udp \
  -p5778:5778 -p16686:16686 -p14268:14268 -p9411:9411 jaegertracing/all-in-one:latest
```
The COLLECTOR_ZIPKIN_HTTP_PORT argument specified in the command specifies the primary open port that will receive traces from clients. 

## Advanced
The jaegertracing/all-in-one Docker image has everything required to start a Jaeger collector. However, is is possible to create your own Jaeger collector setup using either a combination of other precompiled Docker images, as well as none at all. 

Below we will show an example setup that allows you to specify your own database to use, while using other precompiled Docker images to host the Jaeger website and collector. The following docker-compose file provides a template that can be built off 

```yml
version: '2'

services:
    jaeger-collector:
      image: jaegertracing/jaeger-collector
      command: ["/go/bin/collector-linux", "--collector.zipkin.http-port=9411", "--es.server-urls=http://67.205.189.85:9200", "--span-storage.type=elasticsearch", "--cassandra.servers=67.205.189.85", "--cassandra.port=9042"]
      ports:
        - "14269"
        - "14268:14268"
        - "14267"
        - "9411:9411"
      restart: on-failure
      depends_on: []
      network_mode: "host"

    jaeger-query:
      image: jaegertracing/jaeger-query
      command: ["/go/bin/query-linux", "--query.static-files=/go/jaeger-ui/", "--es.server-urls=http://67.205.189.85:9200", "--span-storage.type=elasticsearch", "--cassandra.servers=67.205.189.85", "--cassandra.port=9042"]
      ports:
        - "16686:16686"
        - "16687"
      restart: on-failure
      depends_on: []
      network_mode: "host"

    jaeger-agent:
      image: jaegertracing/jaeger-agent
      command: ["/go/bin/agent-linux", "--collector.host-port=jaeger-collector:14267"]
      ports:
        - "5775:5775/udp"
        - "6831:6831/udp"
        - "6832:6832/udp"
        - "5778:5778"
      restart: on-failure
      depends_on:
        - jaeger-collector
      network_mode: "host"
```



For both of these setups, if you are running your Jaeger collector on a separate server from where you are running your CUDA code you must connect the Docker ports to your computer's primary network interface.