For a long time F* used timeouts for asking Z3 to stop looking for a proof at some point and instead just fail. That was very brittle though, since it was very much influenced by the speed of the machine, the current workload, power-saving features, etc, leading to very unpredictable outcomes.

We are now doing better by using Z3's support for machine-independent resource limits (rlimits). Instead of counting wall-clock time, rlimits count the number of certain basic operations in Z3 (like allocations). rlimits ensure fully deterministic execution irrespective of machine, workload, etc.

You can set the rlimit using the new `--z3rlimit n` F* flag, where `n` is a natural number intuitively counting the maximum number of seconds allowed for each query when running on a mythical powerful laptop (a quad core [Intel(R) Core(TM) i7-4700MQ CPU @ 2.40GHz](https://www.cpubenchmark.net/cpu.php?cpu=intel+core+i7-4700mq+%40+2.40ghz&id=1923) with 16GB RAM). On a strong workstation things will be much faster, on a smart watch much slower, but they will always be deterministic.

Please note that while the correspondance between rlimit and time is quite good, it's not perfect. The following graph plots time against raw Z3 rlimit, before the normalization we do to try to emulate "seconds on a mythical powerful laptop":
![Time vs RLimit](https://cloud.githubusercontent.com/assets/5850655/20737904/6b3a07be-b664-11e6-8294-33d097a77b6c.png)

In particular, if you're porting code from the old `--z3timeout n` to `--z3rlimit n`, things will work just fine most of the time, but some times you will need to increase the `n` quite a bit even if things don't take very long.
