# Requests per Second

The [rps](https://github.com/go-orb/examples/tree/main/benchmarks) benchmark sends X bytes to the server which echoes it back to the client, it does that for 15 seconds.

Please note that HTTPx transports do not support Streaming, yet.

## 2025-03-29 @jochumdev - Workstation go1.24.1

- **My VM:**
  - OS: Manjaro Linux - Linux archpro 6.12.17-1-MANJARO #1 SMP PREEMPT_DYNAMIC Thu, 27 Feb 2025 13:04:33 +0000 x86_64 GNU/Linux
  - CPU: AMD Ryzen 9 5900X 12-Core Processor
  - Memory: 64GiB

- Go Orb: v0.3.0-develop
- Go Version: go1.24.1 linux/amd64

- server cmd:
  ```bash
  go install github.com/go-orb/examples/benchmarks/rps/cmd/orb-rps-server@main
  GOMAXPROCS=4 orb-rps-server
  ```

- client cmd: 
  ```bash
  go install github.com/go-orb/examples/benchmarks/rps/cmd/orb-rps-client@main
  for c in "32" "64" "128" "256" "512" "1024" "2048"; do
    for i in "unix+drpc" "unix+grpc" "unix+http" "drpc" "grpc" "grpcs" "http" "h2c" "https" "http3"; do
      orb-rps-client --package_size=32 --threads=6 --connections=$c --transport=$i 2>&1 | grep "Summary"; 
      sleep 5; 
    done;
  done
  ```

### Results

![20250329-workstation-rps-benchmarks-qps](20250329-workstation-rps-benchmarks-qps.png)
![20250329-workstation-rps-benchmarks-latency](20250329-workstation-rps-benchmarks-latency.png)


#### 32 bytes + 32 connections

| Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) |
|-----------|---------------|-----|------------------|------------------| 
| unix+http | 2,647,998 | 176,533.20 | 181 | 843 | 
| unix+drpc | 2,701,075 | 180,071.67 | 177 | 660 | 
| http | 2,111,470 | 140,764.67 | 227 | 980 | 
| drpc | 1,795,472 | 119,698.13 | 267 | 844 | 
| https | 1,890,796 | 126,053.07 | 253 | 1,058 | 
| unix+grpc | 1,458,974 | 97,264.93 | 328 | 1,193 | 
| grpc | 1,203,705 | 80,247.00 | 398 | 1,270 | 
| grpcs | 1,143,911 | 76,260.73 | 419 | 1,343 | 
| http3 | 1,019,131 | 67,942.07 | 470 | 1,061 |

#### 32 bytes + 64 connections

| Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) |
|-----------|---------------|-----|------------------|------------------| 
| unix+http | 2,766,686 | 184,445.73 | 346 | 1,448 | 
| unix+drpc | 2,745,892 | 183,059.47 | 349 | 1,320 | 
| http | 2,185,338 | 145,689.20 | 439 | 1,761 | 
| drpc | 1,813,490 | 120,899.33 | 529 | 1,748 | 
| https | 1,958,183 | 130,545.53 | 490 | 1,957 | 
| unix+grpc | 1,508,645 | 100,576.33 | 636 | 2,521 | 
| grpc | 1,272,630 | 84,842.00 | 754 | 2,704 | 
| grpcs | 1,209,589 | 80,639.27 | 793 | 2,893 | 
| http3 | 1,130,213 | 75,347.53 | 849 | 1,899 |

#### 32 bytes + 128 connections

| Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) | 
|-----------|---------------|-----|------------------|------------------| 
| unix+http | 2,878,827 | 191,921.80 | 666 | 2,646 | 
| unix+drpc | 2,810,798 | 187,386.53 | 682 | 2,158 | 
| http | 2,232,255 | 148,817.00 | 859 | 3,316 | 
| drpc | 1,837,815 | 122,521.00 | 1,044 | 3,092 | 
| https | 1,983,284 | 132,218.93 | 967 | 3,740 | 
| unix+grpc | 1,599,918 | 106,661.20 | 1,199 | 3,780 | 
| grpc | 1,351,764 | 90,117.60 | 1,419 | 4,114 | 
| grpcs | 1,287,864 | 85,857.60 | 1,490 | 4,405 | 
| http3 | 1,138,267 | 75,884.47 | 1,686 | 3,518 |

#### 32 bytes + 256 connections

| Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) | 
|-----------|---------------|-----|------------------|------------------| 
| unix+http | 2,881,466 | 192,097.73 | 1,332 | 4,911 | 
| unix+drpc | 3,087,602 | 205,840.13 | 1,243 | 3,526 | 
| http | 2,319,439 | 154,629.27 | 1,655 | 5,750 | 
| drpc | 1,986,147 | 132,409.80 | 1,932 | 5,283 | 
| https | 2,027,987 | 135,199.13 | 1,892 | 6,499 | 
| unix+grpc | 1,968,775 | 131,251.67 | 1,949 | 5,667 | 
| grpc | 1,743,198 | 116,213.20 | 2,202 | 5,959 | 
| grpcs | 1,705,883 | 113,725.53 | 2,250 | 6,175 | 
| http3 | 1,107,533 | 73,835.53 | 3,466 | 6,642 |

#### 32 bytes + 512 connections

| Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) |
|-----------|---------------|-----|------------------|------------------| 
| unix+http | 2,857,567 | 190,504.47 | 2,685 | 6,017 | 
| unix+drpc | 3,033,733 | 202,248.87 | 2,530 | 5,114 | 
| http | 2,335,632 | 155,708.80 | 3,287 | 9,342 | 
| drpc | 1,977,604 | 131,840.27 | 3,882 | 7,460 | 
| https | 1,997,903 | 133,193.53 | 3,842 | 10,547 | 
| unix+grpc | 1,978,128 | 131,875.20 | 3,881 | 7,951 | 
| grpc | 1,738,516 | 115,901.07 | 4,416 | 8,694 | 
| grpcs | 1,707,466 | 113,831.07 | 4,496 | 9,028 | 
| http3 | 1,089,418 | 72,627.87 | 7,046 | 10,296 |

#### 32 bytes + 1024 connections

| Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) |
|-----------|---------------|-----|------------------|------------------| 
| unix+http | 2,737,402 | 182,493.47 | 5,609 | 9,664 | 
| unix+drpc | 3,005,798 | 200,386.53 | 5,108 | 7,974 | 
| http | 2,213,167 | 147,544.47 | 6,932 | 13,483 | 
| drpc | 1,961,012 | 130,734.13 | 7,829 | 11,609 | 
| https | 1,932,234 | 128,815.60 | 7,944 | 14,971 | 
| unix+grpc | 1,942,380 | 129,492.00 | 7,904 | 12,658 | 
| grpc | 1,762,537 | 117,502.47 | 8,711 | 13,448 | 
| grpcs | 1,688,463 | 112,564.20 | 9,093 | 14,447 | 
| http3 | 1,032,245 | 68,816.33 | 14,870 | 18,534 |

#### 32 bytes + 2048 connections

| Transport | Requests (OK) | QPS | AVG Latency (μs) | P99 Latency (μs) |
|-----------|---------------|-----|------------------|------------------| 
| unix+http | 2,598,140 | 173,209.33 | 11,815 | 17,230 | 
| unix+drpc | 2,949,200 | 196,613.33 | 10,410 | 14,607 | 
| http | 2,079,809 | 138,653.93 | 14,754 | 23,605 | 
| drpc | 1,933,507 | 128,900.47 | 15,876 | 20,422 | 
| https | 1,849,748 | 123,316.53 | 16,597 | 25,758 | 
| unix+grpc | 1,927,376 | 128,491.73 | 15,923 | 21,678 | 
| grpc | 1,691,204 | 112,746.93 | 18,146 | 24,000 | 
| grpcs | 1,679,425 | 111,961.67 | 18,279 | 24,556 | 
| http3 | 986,728 | 65,781.87 | 31,087 | 37,317 | 


## 2025-03-29 @jochumdev - ARM64 VM go1.24.1

- **My VM:**
  - OS: Debian 12
  - CPU: ARM64 10-Core
  - Memory: 16GiB

- Go Orb: v0.3.0-develop
- Go Version: go1.24.1 linux/arm64

- server cmd:
  ```bash
  go install github.com/go-orb/examples/benchmarks/rps/cmd/orb-rps-server@main
  GOMAXPROCS=4 orb-rps-server
  ```

- client cmd: 
  ```bash
  go install github.com/go-orb/examples/benchmarks/rps/cmd/orb-rps-client@main
  for c in "32" "64" "128" "256" "512" "1024" "2048"; do
    for i in "unix+drpc" "unix+grpc" "unix+http" "drpc" "grpc" "grpcs" "http" "https" "http3"; do
      orb-rps-client --package_size=32 --threads=6 --connections=$c --transport=$i 2>&1 | grep "Summary"; 
      sleep 5; 
    done;
  done
  ```

### Results

![20250329-rps-benchmarks-qps](20250329-rps-benchmarks-qps.png)
![20250329-rps-benchmarks-latency](20250329-rps-benchmarks-latency.png)

You can clearly see the love HTTP/2 got from go1.24 if you compare with previous results. We disabled "golang.org/x/net/http2" in this iteration and added some love for unix+http.

#### 32 bytes + 32 connections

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

## 2025-03-29 @jochumdev - ARM64 VM go1.23.7

- **My VM:**
  - OS: Debian 12
  - CPU: ARM64 10-Core
  - Memory: 16GiB

- Go Orb: v0.3.0
- Go Version: go1.23.7 linux/arm64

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

### Results

#### 32 bytes + 256 connections

  | Transport   | Requests (OK) | QPS           |
  |-------------|---------------|---------------|
  | unix+drpc   | 1,027,004     | 68,466.93     |
  | unix+grpc   | 675,512       | 45,034.13     |
  | drpc        | 763,070       | 50,871.33     |
  | grpc        | 568,040       | 37,869.33     |
  | grpcs       | 553,513       | 36,900.87     |
  | http        | 664,540       | 44,302.67     |
  | h2c         | 689,485       | 45,965.67     |
  | https       | 332,511       | 22,167.40     |
  | unix+http   | 304,766       | 20,317,74     |
  | http3       | 258,564       | 17,237.60     |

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

### Results

#### 32 bytes + 256 connections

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