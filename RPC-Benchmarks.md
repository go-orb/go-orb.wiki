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

time=2025-03-29T02:08:28.634+01:00 level=INFO msg=Summary requests_ok=1048968 requests_error=0 qps=69931.2 avg_latency_us=3658 p99_latency_us=15752 connections=256 duration_seconds=15 package_size=32 transport=unix+drpc
time=2025-03-29T02:08:53.816+01:00 level=INFO msg=Summary requests_ok=716242 requests_error=0 qps=47749.46666666667 avg_latency_us=5360 p99_latency_us=19258 connections=256 duration_seconds=15 package_size=32 transport=unix+grpc
time=2025-03-29T02:09:18.922+01:00 level=INFO msg=Summary requests_ok=279705 requests_error=0 qps=18647 avg_latency_us=13697 p99_latency_us=53671 connections=256 duration_seconds=15 package_size=32 transport=unix+http
time=2025-03-29T02:09:44.837+01:00 level=INFO msg=Summary requests_ok=797125 requests_error=0 qps=53141.666666666664 avg_latency_us=4814 p99_latency_us=20860 connections=256 duration_seconds=15 package_size=32 transport=drpc
time=2025-03-29T02:10:10.005+01:00 level=INFO msg=Summary requests_ok=589574 requests_error=0 qps=39304.933333333334 avg_latency_us=6510 p99_latency_us=26135 connections=256 duration_seconds=15 package_size=32 transport=grpc
time=2025-03-29T02:10:35.172+01:00 level=INFO msg=Summary requests_ok=561675 requests_error=0 qps=37445 avg_latency_us=6832 p99_latency_us=26292 connections=256 duration_seconds=15 package_size=32 transport=grpcs
time=2025-03-29T02:11:00.386+01:00 level=INFO msg=Summary requests_ok=778407 requests_error=0 qps=51893.8 avg_latency_us=4926 p99_latency_us=21807 connections=256 duration_seconds=15 package_size=32 transport=h2c
time=2025-03-29T02:11:25.587+01:00 level=INFO msg=Summary requests_ok=727049 requests_error=0 qps=48469.933333333334 avg_latency_us=5277 p99_latency_us=22812 connections=256 duration_seconds=15 package_size=32 transport=http
time=2025-03-29T02:11:50.698+01:00 level=INFO msg=Summary requests_ok=323888 requests_error=0 qps=21592.533333333333 avg_latency_us=11844 p99_latency_us=41414 connections=256 duration_seconds=15 package_size=32 transport=https
time=2025-03-29T02:12:15.830+01:00 level=INFO msg=Summary requests_ok=313862 requests_error=0 qps=20924.133333333335 avg_latency_us=12230 p99_latency_us=29000 connections=256 duration_seconds=15 package_size=32 transport=http3

- results (32byte):

  | Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) |
  |---------|---------------|-----|------------------|------------------|
  | unix+drpc | 1,048,968 | 69,931.20 | 3,658 | 15,752 |
  | unix+grpc | 716,242 | 47,749.47 | 5,360 | 19,258 |
  | unix+http | 279,705 | 18,647.00 | 13,697 | 53,671 |
  | drpc | 797,125 | 53,141.67 | 4,814 | 20,860 |
  | grpc | 589,574 | 39,304.93 | 6,510 | 26,135 |
  | grpcs | 561,675 | 37,445.00 | 6,832 | 26,292 |
  | h2c | 778,407 | 51,893.80 | 4,926 | 21,807 |
  | http | 727,049 | 48,469.93 | 5,277 | 22,812 |
  | https | 323,888 | 21,592.53 | 11,844 | 41,414 |
  | http3 | 313,862 | 20,924.13 | 12,230 | 29,000 |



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