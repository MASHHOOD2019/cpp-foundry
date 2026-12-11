# cpp-foundry

One small C++ program every day.
Author: Mashhood Ali

This is the C++ half of a daily coding streak. The odd days
(1, 3, 5, 7, 9, 11, 13) live here; the even days (2, 4, 6, 8, 10,
12, 14) live in py-foundry, and the streak continues from Day 14
in code-foundry, where five of these programs return in a harder
form (templated headers with self-check demos). Each program here
is one self-contained `.cpp` file: one classic problem or systems
piece, solved, with a `main()` that runs it and prints the result.
No outside libraries, no build system.

## Screenshots

All five screenshots below are real terminal output, captured
11 Dec 2026 by running the programs on this Linux VM. None is
a mockup. Every build was clean, with no warnings.

![Grade calculator](screenshots/grade-calculator.png)
The Day 1 grade calculator working through three courses
(Math 3 credits / 88 marks, Physics 4 credits / 76, English
2 credits / 92) to a semester GPA of 3.44556.

![Two sum](screenshots/two-sum.png)
The Day 3 two-sum answer for `[2, 7, 11, 15]`, target 9:
positions 0 and 1, 2 + 7 = 9.

![LRU cache](screenshots/lru-cache.png)
The Day 5 LRU cache get/put sequence (capacity 2):
get(1) 1, get(2) -1, get(1) -1, get(3) 3, get(4) 4.

![Thread pool](screenshots/thread-pool.png)
The Day 9 thread pool checks passing: parallel sum
1..1,000,000, sum of squares, exception test, shutdown drain.

![Bloom filter](screenshots/bloom-filter.png)
The Day 13 Bloom filter checks passing: 10,000 keys, 110
false positives out of 10,000 absent keys (1.1%).

## What is real, and what is not

Real: all seven programs listed below are in the repo, each a
single `.cpp` file with the path shown. They are real
implementations of the problems they name: the two-sum search
really is one pass with a hash map, the LRU cache really is a
doubly linked list plus a hash map, the rate limiter really does
lazy refill from elapsed wall-clock time, and the Bloom filter
really does size itself from the expected count and the target
false-positive rate. The `main()` in each file runs the code and
prints the result, so the output shown in this README is what the
program prints, not a description of what it should print. The
complexity claims (O(n) two-sum, O(1) cache operations, O(k)
Bloom filter membership) describe the algorithms as written, and
each file is short enough to check by reading it.

Not real: there are no measured performance numbers in this
README, because none were measured. "O(1)" is the algorithm's
complexity, not a timed result, and no program here was timed
against anything else. The demo inputs are fixed and small (the
two-sum array is `[2, 7, 11, 15]` with target 9, the thread pool
sums 1 to 1,000,000, the Bloom filter inserts 10,000 keys), so a
passing demo means the code works on those inputs, not on every
input. The example outputs in this README were re-run for this
draft on 11 Dec 2026 and match what the programs printed: the
two-sum demo printed positions 0 and 1, the thread pool demo
printed all four checks OK, and the Bloom filter demo printed
110 false positives out of 10,000 absent keys (1.1%). The grade scale is the one written in the code (90
marks = 4.0, 85 = 3.67, 80 = 3.33, 75 = 3.0, 70 = 2.67,
65 = 2.33, 60 = 2.0, 55 = 1.67, 50 = 1.0, below 50 = 0.0); it is
one common 4.0 scale, not every institution's scale.

## Programs

| Day | Program | What it does | Run it |
|---|---|---|---|
| 1 | Grade calculator | Enter courses with credits and marks; prints each course with its grade points and your semester GPA | `g++ grade_calculator.cpp -o grade_calculator && ./grade_calculator` |
| 3 | Two sum | Given an array of numbers and a target, finds the two numbers that add up to the target and returns their positions | `g++ two_sum.cpp -o two_sum && ./two_sum` |
| 5 | LRU cache | Fixed-capacity cache that evicts the least recently used item; `get` and `put` both run in O(1) time | `g++ lru_cache.cpp -o lru_cache && ./lru_cache` |
| 7 | Token bucket rate limiter | Limits how many requests a caller may make in a time window; the bucket holds tokens, refills at a fixed rate, and each request spends one token; requests with an empty bucket are rejected instead of queued | `g++ -std=c++17 -pthread rate_limiter.cpp -o rate_limiter && ./rate_limiter` |
| 9 | Thread pool | Fixed pool of worker threads that runs submitted tasks in parallel; `submit()` returns a `std::future`, so the caller collects the result (or the exception) later | `g++ -std=c++17 -pthread thread_pool.cpp -o thread_pool && ./thread_pool` |
| 11 | Memory pool | Fixed-size block allocator: grabs memory in big chunks and hands out blocks from a free list, instead of calling new/delete for thousands of small, same-sized objects | `g++ -std=c++17 -pthread memory_pool.cpp -o memory_pool && ./memory_pool` |
| 13 | Bloom filter | Answers "definitely not in the set" or "probably in the set" using only a few bits per element; never produces a false negative, only a small, tunable false-positive rate | `g++ -std=c++17 -pthread bloom_filter.cpp -o bloom_filter && ./bloom_filter` |

## How it works

**Day 1 - Grade calculator.** A `Course` class holds a name,
credits and marks, and converts marks to grade points on the
4.0 scale above. `main()` reads the number of courses, then each
course's name, credits and marks, prints each course with its
points, and prints the credit-weighted semester GPA. Course names
are read as a single word (the code reads with `cin >> name`), so
a name with a space in it is read as two separate words. If no
credits are entered it prints "No credits entered." instead of
dividing by zero.

**Day 3 - Two sum.** One pass with a hash map: for each number,
check whether (target - number) was already seen. If yes, that
is the pair; if no, store the number and move on. Time O(n),
space O(n). The brute-force double loop is O(n^2). The demo uses
`nums = [2, 7, 11, 15]` and target 9, and prints:

```
Positions: 0 and 1
Numbers: 2 + 7 = 9
```

**Day 5 - LRU cache.** A doubly linked list holds keys in use
order (most recent at the front) and a hash map points at each
list node, so `get` and `put` both run in O(1) time and the cache
uses O(capacity) space. `get` moves the key to the front and
returns -1 on a miss; `put` of a new key into a full cache evicts
the back of the list. The demo (capacity 2) prints:

```
get(1): 1
get(2): -1
get(1): -1
get(3): 3
get(4): 4
```

**Day 7 - Rate limiter.** The bucket holds tokens and refills
lazily on every call from the elapsed wall-clock time, so there
is no background thread and no timer. A mutex guards the token
count, so the limiter is safe to share across threads. Time O(1)
per request, space O(1). The demo shows a burst of 8 requests
against a capacity of 5 (the 6th is rejected), 2 tokens back
after waiting 1 second at a refill rate of 2 per second, and 10
of 40 concurrent requests allowed on a 10-token bucket.

**Day 9 - Thread pool.** Workers wait on a condition variable
and wake when a task arrives. `submit()` wraps any callable in a
packaged task and returns a `std::future`, so the caller collects
the result later, and an exception thrown by a task is rethrown
to the caller instead of killing the worker. The destructor stops
the queue, drains the remaining tasks and joins every worker, so
no task is dropped and no thread is left running. The pool
defaults to one worker per CPU core and rejects 0 workers. The
demo prints:

```
Parallel sum 1..1000000: 500000500000 (expected 500000500000) -> OK
Sum of squares 0..99: 328350 (expected 328350) -> OK
Exception test: caught "task failed on purpose" -> OK
Shutdown drain: 5 queued tasks completed, sum 15 (expected 15) -> OK
All checks passed.
```

**Day 11 - Memory pool.** Each chunk holds blocks of the same
size, aligned for any type. Free blocks form an intrusive linked
list, so `allocate()` pops the head and `deallocate()` pushes a
block back, both in O(1) time with no extra bookkeeping memory.
When the free list is empty, a new chunk is added. A mutex guards
the free list, so the pool is safe to share across threads, and
`deallocate()` ignores foreign or null pointers instead of
corrupting the list. The demo verifies 100 allocations, growth
past one chunk, reuse of freed blocks, and 256-byte blocks over 3
chunks, and prints "All checks passed."

**Day 13 - Bloom filter.** The k bit positions for an item come
from double hashing, `h(i) = (h1 + i*h2) mod m`, so only two real
hashes are needed (FNV-1a plus SplitMix64 of it). Given the
expected element count n and a target false-positive rate p, the
filter sizes itself with the optimal `m = -(n ln p) / (ln 2)^2`
bits and `k = (m / n) ln 2` hashes. It also supports union
(bitwise OR of two filters with the same shape) and serialisation
to bytes, so it can be saved to disk or sent over the network, and
a mutex makes it safe to share across threads. Time O(k) add /
contains, space O(m) bits (about 10 bits per element at a 1%
false-positive rate). The demo prints:

```
filter for 10000 items at 1% fp rate: 95851 bits (11981 bytes), 7 hashes
no false negatives on 10000 inserted keys: OK
false positives on 10000 absent keys: 110 (1.1%)
false-positive rate under 3%: OK
estimated false-positive rate: 1.0039%
estimated rate under 3%: OK
absent key reported absent: OK
some bits set, not all: OK
serialise/deserialise round-trip keeps membership: OK
union contains both sets: OK
merging mismatched filters throws: OK
All checks passed.
```

The 110 false positives out of 10,000 absent keys (1.1%) is a
measured result of that one demo run against its own random keys,
not a guarantee: the rate varies from run to run, and the only
guarantee the structure makes is zero false negatives.

## Build and run

No build system, no dependencies to install. Clone the repo, go
into one day's folder, compile that one file, and run it.

```
cd day-03-two-sum
g++ two_sum.cpp -o two_sum
./two_sum

cd ../day-09-thread-pool
g++ -std=c++17 -pthread thread_pool.cpp -o thread_pool
./thread_pool
```

The exact command for each program is in its row of the table
above. Days 7, 9, 11 and 13 need `-std=c++17 -pthread`; days 1,
3 and 5 compile with plain `g++`. The compiled binaries are not
checked into the repo; build them where you run them, and delete
them when you are done.

## Requirements

- g++ with C++17 support (for days 7, 9, 11 and 13; days 1, 3
  and 5 compile with plain `g++`)
- A terminal. There is no GUI, no network use and nothing to
  configure. Every program runs fully offline.
