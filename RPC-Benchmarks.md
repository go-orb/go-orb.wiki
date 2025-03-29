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
  for i in "unix+drpc" "unix+grpc" "unix+http" "drpc" "grpc" "grpcs" "http" "https" "http3"; do \
    orb-rps-client --package_size=32 --threads=6 --transport=$i 2>&1 | grep "Summary"; \
    sleep 5; \
  done
  ```

- results (32byte):

  | Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) |
  |---------|---------------|-----|------------------|------------------|
  | unix+http | 979,596 | 65,306.40 | 3,917 | 17,557 |
  | unix+drpc | 946,792 | 63,119.47 | 4,052 | 18,784 |
  | unix+grpc | 730,984 | 48,732.27 | 5,251 | 18,219 |
  | http | 743,917 | 49,594.47 | 5,154 | 23,333 |
  | drpc | 656,259 | 43,750.60 | 5,841 | 25,190 |
  | https | 619,716 | 41,314.40 | 6,185 | 27,237 |
  | grpc | 575,381 | 38,358.73 | 6,671 | 23,251 |
  | grpcs | 565,439 | 37,695.93 | 6,788 | 23,396 |
  | http3 | 303,564 | 20,237.60 | 12,644 | 26,369 |
  
  You can clearly see the love HTTP/2 got from go1.24. We disabled "golang.org/x/net/http2" in this iteration and added some love for unix+http.

- results (1000byte):

  | Transport | Requests (OK) | QPS           | AVG Latency (μs) | P99 Latency (μs) |
  |---------|---------------|---------------|------------------|------------------|
  | unix+http | 751,131       | 50,075.40     | 5,108            | 21,659           |
  | unix+drpc | 857,592       | 57,172.80     | 4,475            | 17,873           |
  | unix+grpc | 641,329       | 42,755.27     | 5,981            | 23,798           |
  | drpc    | 570,520       | 38,034.67     | 6,721            | 25,595           |
  | grpc    | 562,727       | 37,515.13     | 6,817            | 27,822           |
  | http    | 547,933       | 36,528.87     | 7,002            | 30,433           |
  | https   | 517,623       | 34,508.20     | 7,412            | 31,418           |
  | grpcs   | 506,525       | 33,768.33     | 7,576            | 32,312           |
  | http3   | 231,715       | 15,447.67     | 16,567           | 32,242           |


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