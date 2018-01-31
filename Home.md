Welcome to the Stock wiki!

# TIPS

## Emulate X-Forwareded-Proto on CLI

```
% curl -v -H "X-Forwarded-Proto: http" http://localhost:8080                                                   (git)-[master]
* Rebuilt URL to: http://localhost:8080/
*   Trying 127.0.0.1...
* TCP_NODELAY set
* Connected to localhost (127.0.0.1) port 8080 (#0)
> GET / HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.54.0
> Accept: */*
> X-Forwarded-Proto: http
>
< HTTP/1.1 303 See Other
< Content-Length: 0
< Location: https://localhost:8080/
<
* Connection #0 to host localhost left intact
```