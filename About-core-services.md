Spring cloud and Netflix OSS

Giftly uses Spring cloud and Netflix OSS components as core services. [Eureka](https://github.com/Netflix/eureka) server enables instance discovery. [Zuul](https://github.com/Netflix/zuul) acts as gateway for main service instances that process requests in backend. [Ribbon](https://github.com/Netflix/ribbon) performs round-robin balancing of GET requests between service instances.

Monitoring and tracing:

Check if all instances are properly registered and displayed in Eureka on port 8761.
Check Hystrix dashboard in browser to track stream from gateway to service instances:

```
http://localhost:8010/hystrix/monitor?stream=http://localhost:8080/hystrix.stream
```

Use Zipkin web to trace spans that are sent by Sleuth to the Zipkin collector using Thrift.