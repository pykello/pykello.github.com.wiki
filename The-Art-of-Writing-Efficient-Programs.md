# Chapter 2, Performance Measurements
## Tools
* perf profiler
  * `sudo apt install linux-perf`
  * `sudo yum install perf`
* google-perftools
  * `sudo apt install google-perftools`
  * `sudo yum install google-perftools`
* Google benchmark
  * https://github.com/google/benchmark

```
sudo ln -s /lib64/libprofiler.so.0.4.16 /lib64/libprofiler.so
```

## Examples
Repo: https://github.com/PacktPublishing/The-Art-of-Writing-Efficient-Programs

First example:

```
$ clang++ -g -O3 -mavx2 -Wall -pedantic 01_substring_sort_a.C 01_substring_sort.C -o example && ./example
```

Compile & run with profiling data:

```
$ clang++ -g -O3 -mavx2 -Wall -pedantic 01_substring_sort_a.C 01_substring_sort.C -lprofiler -o example
$ CPUPROFILE=prof.data ./example
$ pprof --text ./example prof.data
```

## Performance Benchmarking

### Chrono timers
```cpp
#include <chrono>
using std::chrono::duration_cast;
using std::chrono::milliseconds;
using std::chrono::system_clock;
  …
auto t0 = system_clock::now();
  … do some work …
auto t1 = system_clock::now();
auto delta_t = duration_cast<milliseconds>(t1 – t0);
cout << "Time: " << delta_t.count() << endl;
```

### High resolution timers
```cpp
double duration(timespec a, timespec b) {
  return a.tv_sec - b.tv_sec + 1e-9*(a.tv_nsec - b.tv_nsec);
}
   …
{
  timespec rt0, ct0, tt0;
  clock_gettime(CLOCK_REALTIME, &rt0);
  clock_gettime(CLOCK_PROCESS_CPUTIME_ID, &ct0);
  clock_gettime(CLOCK_THREAD_CPUTIME_ID, &tt0);
  constexpr double X = 1e6;
  double s = 0;
  for (double x = 0; x < X; x += 0.1) s += sin(x);
  timespec rt1, ct1, tt1;
  clock_gettime(CLOCK_REALTIME, &rt1);
  clock_gettime(CLOCK_PROCESS_CPUTIME_ID, &ct1);
  clock_gettime(CLOCK_THREAD_CPUTIME_ID, &tt1);
  cout << "Real time: " << duration(rt1, rt0) << "s, "
            "CPU time: " << duration(ct1, ct0) << "s, "
            "Thread time: " << duration(tt1, tt0) << "s" <<
              endl;
}
```

## Profilers

### Linux perf profiler
Uses hardware performance counters & time-based sampling. It doesn't require any instrumentation of the code.

```
$ perf stat ./example
Sort time: 87ms (292894 comparisons)

 Performance counter stats for './example':

             89.66 msec task-clock:u              #    0.995 CPUs utilized
                 0      context-switches:u        #    0.000 K/sec
                 0      cpu-migrations:u          #    0.000 K/sec
               210      page-faults:u             #    0.002 M/sec
         282136715      cycles:u                  #    3.147 GHz
        1279044290      instructions:u            #    4.53  insn per cycle
         255987321      branches:u                # 2855.090 M/sec
            361680      branch-misses:u           #    0.14% of all branches

       0.090112799 seconds time elapsed

       0.088907000 seconds user
       0.001001000 seconds sys
```

To get a list of events that can be counted:

```
$ perf list
```

To collect specific events:

```
$ perf stat -e cycles,instructions,branches,branch-misses,cache-references,cache-misses ./example
```

Detailed report:
```
$ perf record -c 10000 ./example
Sort time: 103ms (292894 comparisons)
[ perf record: Woken up 2 times to write data ]
[ perf record: Captured and wrote 0.334 MB perf.data (10583 samples) ]

$ perf report
```

### The Google Performance profiler

Uses hardware performance counters. Requires link-time instrumentation.

```
$ clang++ -g -O3 -mavx2 -Wall -pedantic 01_substring_sort_a.C 01_substring_sort.C -lprofiler -o example
$ CPUPROFILE=prof.data CPUPROFILE_FREQUENCY=1000 ./example
$ pprof --text ./example prof.data
```

Produce call graph:

```
$ google-pprof --pdf ./example prof.data > prof.pdf
```
