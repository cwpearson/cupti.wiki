# Setup
## Basic & Quick
The easiest way to setup Jaeger is through a Docker image created by the Jaeger team. This image will contain everything needed to start a Jaeger server. However, you are given less control over the system, and it can also be hard to retrieve your data in the event that docker crashes unexpectedly. 

`docker run -d -e COLLECTOR_ZIPKIN_HTTP_PORT=9411 -p5775:5775/udp -p6831:6831/udp -p6832:6832/udp \
  -p5778:5778 -p16686:16686 -p14268:14268 -p9411:9411 jaegertracing/all-in-one:latest`