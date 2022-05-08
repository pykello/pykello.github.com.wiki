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


