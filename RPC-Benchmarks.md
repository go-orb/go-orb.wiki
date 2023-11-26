These are benchmark results from @jochumdev.

They have been running with the very slow MDNS registry.

My workstation:
- CPU: AMD Ryzen 5900X 12-Core @ 3.7 - 4.8GHz
- Memory: 32GiB DDR4-5200

The first number on each result is the number of requests X 16 that went trough.

## 2023-11-26

### HTTP

**Command:**
```
go-task test.sh -- bench client/orb/transport/http
```

**Result:**
```
BenchmarkHTTPProto16 	   2932	   393708 ns/op	 113045 B/op	   1605 allocs/op
BenchmarkHTTPJSON16  	   2900	   401063 ns/op	 116556 B/op	   1669 allocs/op
```

### GRPC

**Command:**
```
go-task test.sh -- bench client/orb/transport/grpc
```

**Result:**
```
BenchmarkGRPC16 	   1905	   637344 ns/op	 126424 B/op	   2202 allocs/op
```

### H2C

**Command:**
```
go-task test.sh -- bench client/orb/transport/h2c
```

**Result:**
```
BenchmarkH2CProto16 	   2427	   518109 ns/op	 120976 B/op	   1483 allocs/op
BenchmarkH2CJSON16  	   1929	   605470 ns/op	 124701 B/op	   1547 allocs/op
```

### HTTP3

**Command:**
```
go-task test.sh -- bench client/orb/transport/http3
```

**Result:**
```
BenchmarkHTTP3Proto16 	   1639	   705433 ns/op	 288439 B/op	   2472 allocs/op
BenchmarkHTTP3JSON16  	   1342	   843962 ns/op	 291766 B/op	   2584 allocs/op
```

### HTTPS


**Command:**
```
go-task test.sh -- bench client/orb/transport/https
```

**Result:**
```
BenchmarkHTTPSProto16 	   2776	   407757 ns/op	 113662 B/op	   1624 allocs/op
BenchmarkHTTPSJSON16  	   2628	   423619 ns/op	 117185 B/op	   1688 allocs/op
```