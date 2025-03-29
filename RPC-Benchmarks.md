# Requests per Second

The [rps](https://github.com/go-orb/examples/tree/main/benchmarks) benchmark sends X bytes to the server which echoes it back to the client, it does that for 15 seconds.

Please note that HTTPx transports do not support Streaming, yet.

## 2025-03-29 @jochumdev - ARM64 VM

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

### Results

![20250329-rps-benchmarks-qps](20250329-rps-benchmarks-qps.png)
![20250329-rps-benchmarks-latency](20250329-rps-benchmarks-latency.png)

You can clearly see the love HTTP/2 got from go1.24 if you compare with previous results. We disabled "golang.org/x/net/http2" in this iteration and added some love for unix+http.

#### 32 byte + 32 connections

  | Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) |
  |---------|---------------|-----|------------------|------------------|
  | unix+http | 1,006,249 | 67,083.27 | 476 | 2,734 |
  | unix+drpc | 896,714 | 59,780.93 | 534 | 2,835 |
  | http | 686,755 | 45,783.67 | 697 | 3,766 |
  | drpc | 666,128 | 44,408.53 | 719 | 3,250 |
  | https | 646,840 | 43,122.67 | 741 | 3,871 |
  | unix+grpc | 459,383 | 30,625.53 | 1,043 | 5,049 |
  | grpc | 362,956 | 24,197.07 | 1,321 | 5,113 |
  | grpcs | 316,871 | 21,124.73 | 1,513 | 6,002 |

#### 32 byte + 64 connections

  | Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) |
  |---------|---------------|-----|------------------|------------------|
  | unix+drpc | 976,659 | 65,110.60 | 982 | 4,652 |
  | unix+http | 953,574 | 63,571.60 | 1,005 | 5,417 |
  | http | 735,677 | 49,045.13 | 1,303 | 6,774 |
  | https | 633,060 | 42,204.00 | 1,515 | 7,942 |
  | drpc | 622,560 | 41,504.00 | 1,540 | 6,639 |
  | unix+grpc | 487,835 | 32,522.33 | 1,966 | 8,601 |
  | grpc | 417,042 | 27,802.80 | 2,301 | 8,921 |
  | grpcs | 374,977 | 24,998.47 | 2,558 | 9,822 |
  | http3 | 261,992 | 17,466.13 | 3,662 | 10,170 |

#### 32 byte + 128 connections

  | Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) |
  |---------|---------------|-----|------------------|------------------|
  | unix+drpc | 905,688 | 60,379.20 | 2,118 | 9,002 |
  | unix+http | 903,812 | 60,254.13 | 2,121 | 10,497 |
  | http | 731,232 | 48,748.80 | 2,623 | 12,509 |
  | https | 638,526 | 42,568.40 | 3,004 | 14,460 |
  | unix+grpc | 542,513 | 36,167.53 | 3,536 | 14,013 |
  | drpc | 589,943 | 39,329.53 | 3,252 | 13,249 |
  | grpc | 443,075 | 29,538.33 | 4,330 | 15,320 |
  | grpcs | 420,854 | 28,056.93 | 4,560 | 15,968 |
  | http3 | 294,697 | 19,646.47 | 6,509 | 16,898 |

#### 32 byte + 256 connections

  | Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) |
  |---------|---------------|-----|------------------|------------------|
  | unix+drpc | 1,022,273 | 68,151.53 | 3,754 | 15,774 |
  | unix+http | 986,639 | 65,775.93 | 3,888 | 16,973 |
  | unix+grpc | 707,683 | 47,178.87 | 5,422 | 19,218 |
  | http | 745,460 | 49,697.33 | 5,147 | 22,718 |
  | drpc | 655,098 | 43,673.20 | 5,857 | 23,305 |
  | grpc | 585,828 | 39,055.20 | 6,550 | 22,515 |
  | https | 637,439 | 42,495.93 | 6,017 | 26,573 |
  | grpcs | 528,264 | 35,217.60 | 7,262 | 25,054 |
  | http3 | 293,029 | 19,535.27 | 13,101 | 28,520 |

#### 32 byte + 512 connections

  | Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) |
  |---------|---------------|-----|------------------|------------------|
  | unix+http | 934,871 | 62,324.73 | 8,210 | 21,943 |
  | unix+drpc | 840,705 | 56,047.00 | 9,130 | 23,119 |
  | unix+grpc | 604,744 | 40,316.27 | 12,686 | 30,168 |
  | http | 759,301 | 50,620.07 | 10,110 | 38,069 |
  | drpc | 537,459 | 35,830.60 | 14,280 | 33,640 |
  | grpc | 527,089 | 35,139.27 | 14,561 | 33,071 |
  | grpcs | 483,140 | 32,209.33 | 15,885 | 36,080 |
  | https | 644,230 | 42,948.67 | 11,909 | 43,616 |
  | http3 | 254,174 | 16,944.93 | 30,182 | 48,477 |

#### 32 byte + 1024 connections

  | Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) |
  |---------|---------------|-----|------------------|------------------|
  | unix+http | 904,253 | 60,283.53 | 16,960 | 33,670 |
  | unix+drpc | 861,357 | 57,423.80 | 17,818 | 32,765 |
  | http | 746,287 | 49,752.47 | 20,538 | 51,427 |
  | https | 698,832 | 46,588.80 | 21,944 | 57,446 |
  | unix+grpc | 630,675 | 42,045.00 | 24,335 | 46,603 |
  | drpc | 538,488 | 35,899.20 | 28,471 | 50,432 |
  | grpc | 517,374 | 34,491.60 | 29,662 | 52,366 |
  | grpcs | 502,474 | 33,498.27 | 30,526 | 52,995 |
  | http3 | 272,590 | 18,172.67 | 56,228 | 76,388 |

#### 32 bytes + 2048 connections

  | Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) |
  |---------|---------------|-----|------------------|------------------|
  | unix+drpc | 793,253 | 52,883.53 | 38,642 | 61,206 |
  | unix+http | 877,596 | 58,506.40 | 34,933 | 56,095 |
  | unix+grpc | 612,980 | 40,865.33 | 49,999 | 77,720 |
  | drpc | 569,699 | 37,979.93 | 53,801 | 78,261 |
  | grpc | 470,871 | 31,391.40 | 65,022 | 95,936 |
  | grpcs | 413,222 | 27,515.13 | 73,212 | 101,921 |
  | http | 688,265 | 45,884.33 | 44,506 | 80,405 |
  | https | 677,359 | 45,157.27 | 45,205 | 82,281 |
  | http3 | 257,162 | 17,144.13 | 118,854 | 143,303 |

#### 1000 bytes + 256 connections

  | Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) |
  |---------|---------------|-----|------------------|------------------|
  | unix+drpc | 817,098 | 54,473.20 | 4,695 | 19,249 |
  | unix+http | 810,090 | 54,006.00 | 4,735 | 20,289 |
  | unix+grpc | 663,708 | 44,247.20 | 5,781 | 23,677 |
  | http | 615,677 | 41,045.13 | 6,233 | 26,996 |
  | drpc | 535,819 | 35,721.27 | 7,162 | 28,886 |
  | grpc | 552,830 | 36,855.33 | 6,944 | 29,992 |
  | https | 529,241 | 35,282.73 | 7,250 | 31,570 |
  | grpcs | 481,525 | 32,101.67 | 7,970 | 32,323 |
  | http3 | 227,208 | 15,147.20 | 16,880 | 34,565 |

## 2025-03-27 @jochumdev - ARM64 VM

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