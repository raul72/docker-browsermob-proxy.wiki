## quick test with curl
```
# curl -X POST localhost:8080/proxy
{"port":8081}
# curl localhost:8080/proxy
{"proxyList":[{"port":8081}]}
# curl -X PUT localhost:8080/proxy/8081/har
# curl google.com --proxy localhost:8081
...
# curl localhost:8080/proxy/8081/har
{"log":{"version":"1.2","creator":{"name":"BrowserMob Proxy","version":"2.1.4"...
# curl -X DELETE localhost:8080/proxy/8081
```