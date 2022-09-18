## Start web server
```
$./mvnw spring-boot:run
```

## Performance testing with [wrk](https://github.com/wg/wrk)
```
$ wrk -t 5 -c 100 -d 10s http://localhost:8080/demo
```

## Profiling tool with [VisualVM](https://visualvm.github.io/)