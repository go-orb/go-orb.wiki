These are our benchmark results:

The first number on each result is the number of requests **x16** that went trough.

## 2023-11-27 @jochumdev

### HTTP-5+hertz server/client

**Command:**
```
GOMAXPROCS=5 go-task test.sh -- bench client/orb/transport/hertzhttp
```

**Result:**
```
BenchmarkHTTPProto16-5   	   6540	   155864 ns/op	  83034 B/op	   1473 allocs/op
BenchmarkHTTPJSON16-5    	   6106	   165412 ns/op	  92863 B/op	   1569 allocs/op
```

### HTTP+hertz server/client

**Command:**
```
GOMAXPROCS=1 go-task test.sh -- bench client/orb/transport/hertzhttp
```

**Result:**
```
BenchmarkHTTPProto16 	   3193	   364264 ns/op	  82745 B/op	   1473 allocs/op
BenchmarkHTTPJSON16  	   2638	   402658 ns/op	  92599 B/op	   1569 allocs/op
```

### HTTP-5+hertz server+golang client

**Command:**
```
GOMAXPROCS=5 go-task test.sh -- bench client/orb/transport/http
```

**Result:**
```
BenchmarkHTTPProto16-5   	   5406	   197909 ns/op	 122941 B/op	   1745 allocs/op
BenchmarkHTTPJSON16-5    	   5089	   206302 ns/op	 132469 B/op	   1985 allocs/op
```


### HTTP+hertz server+golang client

**Command:**
```
GOMAXPROCS=1 go-task test.sh -- bench client/orb/transport/http
```

**Result:**
```
BenchmarkHTTPProto16 	   2665	   409583 ns/op	 123089 B/op	   1749 allocs/op
BenchmarkHTTPJSON16  	   2605	   466727 ns/op	 132567 B/op	   1989 allocs/op
```

### H2C+hertz server+golang client

**Command:**
```
GOMAXPROCS=1 go-task test.sh -- bench client/orb/transport/h2c
```

**Result:**
```
BenchmarkH2CProto16 	   2116	   554286 ns/op	 147385 B/op	   1644 allocs/op
BenchmarkH2CJSON16  	   1810	   660931 ns/op	 156741 B/op	   1884 allocs/op
```

## 2023-11-26 @jochumdev

- **My workstation:**
  - OS: Arch GNU/Linux
  - CPU: AMD Ryzen 5900X 12-Core @ 3.7 - 4.8GHz
  - Memory: 32GiB DDR4-5200

- **consul version:**
  ```
  Consul v1.17.0
  Revision 4e3f428b
  Build Date 2023-11-03T14:56:56Z
  Protocol 2 spoken by default, understands 2 to 3 (agent will automatically use protocol >2 when speaking to compatible agents)
  ```

- **consul cmdline:**
  ```
  ./consul agent --bind=127.0.0.1 --data-dir=/tmp/consul2 --server --bootstrap-expect=1 --ui
  ```


- go version go1.21.4 linux/amd64

### HTTP - 5 cores (consul)

**Command:**
```
GOMAXPROCS=5 go-task test.sh -- bench client/orb/transport/http
```

**Result:**
```
BenchmarkHTTPProto16-5   	   6348	   195249 ns/op	 112931 B/op	   1601 allocs/op
BenchmarkHTTPJSON16-5    	   5906	   203930 ns/op	 116474 B/op	   1665 allocs/op
```

### HTTP (consul)

**Command:**
```
GOMAXPROCS=1 go-task test.sh -- bench client/orb/transport/http
```

**Result:**
```
BenchmarkHTTPProto16 	   3213	   363423 ns/op	 113044 B/op	   1605 allocs/op
BenchmarkHTTPJSON16  	   2880	   396696 ns/op	 116560 B/op	   1669 allocs/op
```

### HTTP (mdns)

**Command:**
```
GOMAXPROCS=1 go-task test.sh -- bench client/orb/transport/http
```

**Result:**
```
BenchmarkHTTPProto16 	   3032	   356031 ns/op	 113046 B/op	   1605 allocs/op
BenchmarkHTTPJSON16  	   2767	   383350 ns/op	 116562 B/op	   1669 allocs/op
```

### GRPC (mdns)

**Command:**
```
GOMAXPROCS=1 go-task test.sh -- bench client/orb/transport/grpc
```

**Result:**
```
BenchmarkGRPC16 	   1795	   575753 ns/op	 129311 B/op	   2299 allocs/op
```

### H2C (mdns)

**Command:**
```
GOMAXPROCS=1 go-task test.sh -- bench client/orb/transport/h2c
```

**Result:**
```
BenchmarkH2CProto16 	   2344	   514805 ns/op	 120968 B/op	   1483 allocs/op
BenchmarkH2CJSON16  	   2016	   596679 ns/op	 124690 B/op	   1547 allocs/op
```

### HTTP3 (mdns)

**Command:**
```
GOMAXPROCS=1 go-task test.sh -- bench client/orb/transport/http3
```

**Result:**
```
BenchmarkHTTP3Proto16 	   1639	   705433 ns/op	 288439 B/op	   2472 allocs/op
BenchmarkHTTP3JSON16  	   1342	   843962 ns/op	 291766 B/op	   2584 allocs/op
```

### HTTPS (mdns)

**Command:**
```
GOMAXPROCS=1 go-task test.sh -- bench client/orb/transport/https
```

**Result:**
```
BenchmarkHTTPSProto16 	   2715	   393956 ns/op	 113667 B/op	   1624 allocs/op
BenchmarkHTTPSJSON16  	   2578	   417640 ns/op	 117191 B/op	   1688 allocs/op
```