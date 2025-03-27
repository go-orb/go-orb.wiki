# Requests per Second

The [rps](https://github.com/go-orb/examples/tree/main/benchmarks) benchmark sends X bytes (default `1000`) to server which echoes it to the client, it does that for 15 seconds.

Please note that HTTPx transports do not support Streaming.

## 2025-03-27 @jochumdev - ARM64 4byte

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
    orb-rps-client --package_size=4 --threads=6 --transport=$i 2>&1 | grep "Summary"
    sleep 5
  done
  ```
- results (4byte):

  | Transport   | Requests (OK) | QPS           |
  |-------------|---------------|---------------|
  | unix+drpc   | 903,702       | 60,246.80     |
  | unix+grpc   | 684,900       | 45,660.00     |
  | http        | 680,124       | 45,341.60     |
  | h2c         | 659,306       | 43,953.73     |
  | drpc        | 640,625       | 42,708.33     |
  | grpc        | 557,383       | 37,158.87     |
  | grpcs       | 523,681       | 34,912.07     |
  | unix+http   | 359,270       | 23,951.33     |
  | http3       | 228,768       | 15,251.20     |
  | https       | 72,379        | 4,825.27      |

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

## 2025-03-11 @jochumdev - ARM64 32byte

- **My VM:**
  - OS: Debian 12
  - CPU: ARM64 10-Core
  - Memory: 16GiB

- Go Version: go1.24.1 linux/arm64

- server cmd:
  ```bash
  go install github.com/go-orb/examples/benchmarks/rps/cmd/orb-rps-server
  GOMAXPROCS=4 orb-rps-server
  ```

- client cmd: 
  ```bash
  go install github.com/go-orb/examples/benchmarks/rps/cmd/orb-rps-client
  for i in "drpc" "grpc" "grpcs" "h2c" "http" "https" "http3"; do
    orb-rps-client --package_size=32 --threads=12 --transport=$i 2>&1 | grep "Summary"
    sleep 5
  done
  ```

- results (32byte):

  | Transport | Requests (OK)| QPS |
  |-----------|--------------|-----|
  | drpc      | 2,459,713    | 40,995.22 |
  | grpc      | 2,138,699    | 35,644.98 |
  | grpcs     | 2,087,045    | 34,784.08 |
  | h2c       | 2,479,144    | 41,319.07 |
  | http      | 2,501,311    | 41,688.52 |
  | https     | 126,422      | 2,107.03  |
  | http3     | 911,757      | 15,195.95 |

## 2025-03-11 @jochumdev - ARM64 1000byte

- **My VM:**
  - OS: Debian 12
  - CPU: ARM64 10-Core
  - Memory: 16GiB

- Go Version: go1.24.1 linux/arm64

- server cmd:
  ```bash
  go install github.com/go-orb/examples/benchmarks/rps/cmd/orb-rps-server
  GOMAXPROCS=4 orb-rps-server
  ```

- client cmd: 
  ```bash
  go install github.com/go-orb/examples/benchmarks/rps/cmd/orb-rps-client
  for i in "drpc" "grpc" "grpcs" "h2c" "http" "https" "http3"; do
    orb-rps-client --threads=12 --transport=$i 2>&1 | grep "Summary"
    sleep 5
  done
  ```

- results (1000 byte):

  | Transport | Requests (OK) | Requests (Error) | QPS |
  |-----------|--------------|-----------------|-----|
  | drpc      | 473,619      | 0               | 31,574.60
  | grpc      | 503,722      | 0               | 33,581.47
  | grpcs     | 437,478      | 0               | 29,165.20
  | h2c       | 428,220      | 0               | 28,548.00
  | http      | 421,393      | 0               | 28,092.87
  | https     | 30,906       | 0               | 2,060.40 
  | http3     | 173,813      | 14              | 11,587.53

## 2024-08-09 @jochumdev

- **My workstation:**
  - OS: Arch GNU/Linux
  - CPU: AMD Ryzen 5900X 12-Core @ 3.7 - 4.8GHz
  - Memory: 32GiB DDR4-5200

- go version go1.22.5 linux/amd64

- server cmd:
  ```bash
  go install github.com/go-orb/examples/benchmarks/rps/cmd/orb-rps-server
  GOMAXPROCS=4 orb-rps-server
  ```

- client cmd: 
  ```bash
  go install github.com/go-orb/examples/benchmarks/rps/cmd/orb-rps-client
  for i in "hertzhttp" "drpc" "grpc" "h2c" "http" "https" "http3" "hertzh2c"; do
    orb-rps-client --threads=12 --transport=$i 2>&1 | grep "Summary"
    sleep 5
  done
  ```

- results:

  | Transport | reqs      |  w/o hertz     |
  | --------- | ---------:| -------------: |
  | hertzhttp | 3.666.399 |              - |
  | drpc      | 2.360.953 | 2.456.236      |
  | grpc      | 1.575.307 | 1.700.390      |
  | h2c       | 1.952.676 |   883.479      |
  | http      | 1.927.007 | 2.011.478      |
  | https     | 1.481.516 | 1.247.329      |
  | http3     |   793.358 |   731.002      |
  | hertzh2c  |   777.631 |              - |


## 2023-12-05 @jochumdev

- **My workstation:**
  - OS: Arch GNU/Linux
  - CPU: AMD Ryzen 5900X 12-Core @ 3.7 - 4.8GHz
  - Memory: 32GiB DDR4-5200

- go version go1.21.4 linux/amd64

- consul cmd:
  ```bash
  ./registry/consul/test/bin/linux_amd64/consul agent --bind=127.0.0.1 --data-dir=/tmp/consul --server --bootstrap-expect=1 --ui
  ```

- server cmd:
  ```bash
  cd benchmarks/rps/server; go generate; GOMAXPROCS=4 go run . --registry=consul
  ```

- client cmd: 
  ```bash
  cd benchmarks/rps/client; \
  go generate; \
  go build -ldflags="-s -w" .; \
  for i in "hertzhttp" "herzth2c" "drpc" "grpc" "h2c" "http" "https" "http3"; do \
    ./client --threads=12 --registry=consul --transport=$i 2>&1 | grep "Summary"; \
    sleep 5; \
  done
  ```

- wrk:
  ```bash
   cd benchmarks/rps; wrk -H 'Host: 127.0.0.1' -H 'Connection: keep-alive' --latency -d 15 -c 256 --timeout 8 -t 4 http://127.0.0.1:31002/echo.Echo/Echo -s wrk_1000bytes_post.lua -- 16 
  ```


- results:

  reqs: Number of requests done in 15 seconds using 1000 byte packages.

  reqs wo/o hertz: Same as above but hertz commented out everywhere.

  Except a few thousand (up to 10k) requests these numbers are stable here.


  | Transport | reqs      |  w/o hertz     |
  | --------- | ---------:| -------------: |
  | hertzhttp | 4.319.340 |              - |
  | hertzh2c  |   946.851 |              - |
  | drpc      | 2.124.218 |      1.999.886 |
  | grpc      | 2.098.188 |      2.195.153 |
  | h2c       | 1.810.498 |      1.170.675 |
  | http      | 1.828.053 |      1.201.229 |
  | https     | 1.688.699 |      1.118.347 |
  | http3     |   727.034 |        688.720 |
