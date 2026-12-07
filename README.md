# HPC optimization: contiguous storage vs. linked traversal

A single-threaded C++17 microbenchmark inspired by Azad et al. (2023), specifically
the TileDB forward_list vs. vector case. It is not a reproduction of TileDB.

## Run on macOS or Linux
```sh
mkdir -p results
g++ -O3 -std=c++17 -Wall -Wextra -pedantic benchmark.cpp -o benchmark
./benchmark > results/trials.csv 2> results/console.txt
cat results/console.txt
```
On macOS, clang++ can replace g++. No external libraries are required.
Both versions sum identical unsigned 32-bit values to a 64-bit checksum.
Construction/warm-up are outside timing. Nine paired trials per size, alternating
order. Every timed output is checked. Median times and speedup go to stderr.
Raw trial times go to CSV. Expect different timings on other machines.
This measures traversal only, not insertions, memory footprint, or cache misses.
# hpc-optimization
