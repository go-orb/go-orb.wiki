# Requests per Second

The [rps](https://github.com/go-orb/examples/tree/main/benchmarks) benchmark sends X bytes to the server which echoes it back to the client, it does that for 15 seconds.

Please note that HTTPx transports do not support Streaming.

## 2025-03-29 @jochumdev - ARM64 32byte

- **My VM:**
  - OS: Debian 12
  - CPU: ARM64 10-Core
  - Memory: 16GiB

- Go Orb: v0.3.0
- Go Version: go1.24.1 linux/arm64

- server cmd:
  ```bash
  go install github.com/go-orb/examples/benchmarks/rps/cmd/orb-rps-server@main
  GOMAXPROCS=4 orb-rps-server
  ```

- client cmd: 
  ```bash
  go install github.com/go-orb/examples/benchmarks/rps/cmd/orb-rps-client@main
  for i in "unix+drpc" "unix+grpc" "unix+http" "drpc" "grpc" "grpcs" "h2c" "http" "https" "http3"; do
    orb-rps-client --package_size=32 --threads=6 --transport=$i 2>&1 | grep "Summary"
    sleep 5
  done
  ```

- results (32byte):

  | Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) |
  |---------|---------------|-----|------------------|------------------|
  | unix+drpc | 956,698 | 63,779.87 | 4,011 | 16,923 |
  | http | 780,982 | 52,065.47 | 4,915 | 21,064 |
  | h2c | 758,074 | 50,538.27 | 5,060 | 22,012 |
  | drpc | 736,812 | 49,120.80 | 5,208 | 21,590 |
  | unix+grpc | 703,430 | 46,895.33 | 5,452 | 19,329 |
  | https | 650,971 | 43,398.07 | 5,893 | 24,899 |
  | grpc | 562,847 | 37,523.13 | 6,814 | 27,431 |
  | grpcs | 553,521 | 36,901.40 | 6,932 | 27,489 |
  | unix+h2c | 306,981 | 20,465.40 | 12,495 | 60,571 |
  | http3 | 306,128 | 20,408.53 | 12,537 | 31,247 |
  
  
  You can clearly see the love HTTP/2 got from go1.24. We disabled "golang.org/x/net/http2" in this iteration.


## 2025-03-27 @jochumdev - ARM64 32byte

- **My VM:**
  - OS: Debian 12
  - CPU: ARM64 10-Core
  - Memory: 16GiB

- Go Orb: v0.3.0
- Go Version: go1.24.1 linux/arm64

- server cmd:
  ```bash
  go install github.com/go-orb/examples/benchmarks/rps/cmd/orb-rps-server@main
  GOMAXPROCS=4 orb-rps-server
  ```

- client cmd: 
  ```bash
  go install github.com/go-orb/examples/benchmarks/rps/cmd/orb-rps-client@main
  for i in "unix+drpc" "unix+grpc" "unix+http" "drpc" "grpc" "grpcs" "h2c" "http" "https" "http3"; do
    orb-rps-client --package_size=32 --threads=6 --transport=$i 2>&1 | grep "Summary"
    sleep 5
  done
  ```

- results (32byte):

  | Transport   | Requests (OK) | QPS           |
  |-------------|---------------|---------------|
  | unix+drpc   | 979,467       | 65,297.80     |
  | http        | 725,383       | 48,358.87     |
  | unix+grpc   | 698,929       | 46,595.27     |
  | h2c         | 693,402       | 46,226.80     |
  | drpc        | 684,378       | 45,625.20     |
  | grpc        | 590,168       | 39,344.53     |
  | grpcs       | 548,769       | 36,584.60     |
  | unix+http   | 305,609       | 20,373.93     |
  | http3       | 253,318       | 16,887.87     |
  | https       | 67,253        | 4,483.53      |

## 2025-03-27 @jochumdev - ARM64 1000byte

- **My VM:**
  - OS: Debian 12
  - CPU: ARM64 10-Core
  - Memory: 16GiB

- Go Orb: v0.3.0
- Go Version: go1.24.1 linux/arm64

- server cmd:
  ```bash
  go install github.com/go-orb/examples/benchmarks/rps/cmd/orb-rps-server@main
  GOMAXPROCS=4 orb-rps-server
  ```

- client cmd: 
  ```bash
  go install github.com/go-orb/examples/benchmarks/rps/cmd/orb-rps-client@main
  for i in "unix+drpc" "unix+grpc" "unix+http" "drpc" "grpc" "grpcs" "h2c" "http" "https" "http3"; do
    orb-rps-client --package_size=1000 --threads=6 --transport=$i 2>&1 | grep "Summary"
    sleep 5
  done
  ```

- results (1000byte):

  | Transport   | Requests (OK) | QPS           |
  |-------------|---------------|---------------|
  | unix+drpc   | 718,960       | 47,930.67     |
  | unix+grpc   | 579,417       | 38,627.80     |
  | drpc        | 549,029       | 36,601.93     |
  | h2c         | 521,971       | 34,798.07     |
  | http        | 496,095       | 33,073.00     |
  | grpc        | 495,505       | 33,033.67     |
  | grpcs       | 471,500       | 31,433.33     |
  | unix+http   | 293,181       | 19,545.40     |
  | http3       | 178,566       | 11,904.40     |
  | https       | 66,141        | 4,409.40      |