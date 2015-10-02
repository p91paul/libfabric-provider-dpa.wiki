The libfabric dpa provider is capable of reaching near-native performance using DPALIB. Here you can see the results of a latency benchmark, using the RMA mode and implementing a pingpong (time/iters/2 = latency, size*iters = total, total/time = bandwidth).

name      size   iters   total       time    bandwidth (MB/s)    latency(us)
4_lat     4       100k    781k        0.17s      4.62               0.87
8_lat     8       100k    1.5m        0.18s      9.10               0.88
16_lat    16      100k    3m          0.17s     18.45               0.87
32_lat    32      100k    6.1m        0.17s     36.78               0.87
64_lat    64      100k    12m         0.17s     76.06               0.84
128_lat   128     100k    24m         0.17s    151.70               0.84
256_lat   256     100k    48m         0.17s    299.30               0.86
512_lat   512     100k    97m         0.19s    539.02               0.95
1k_lat    1024    10k     19m         0.02s    898.99               1.14
2k_lat    2048    10k     39m         0.03s   1357.87               1.51
4k_lat    4096    10k     78m         0.04s   1855.91               2.21
8k_lat    8192    10k     156m        0.07s   2245.00               3.65

Here are the latency results of native DPALIB on which the dpa provider is based with an A3Cube provided benchmark:

size            RTT (usec)      latency (usec)
     0             2.24             1.12
     4             2.24             1.12
     8             2.25             1.13
    16             2.28             1.14
    32             2.29             1.15
    64             2.35             1.18
   128             2.34             1.17
   256             2.48             1.24
   512             2.84             1.42
  1024             3.55             1.78
  2048             5.06             2.53
  4096             7.90             3.95
  8192            13.54             6.77
