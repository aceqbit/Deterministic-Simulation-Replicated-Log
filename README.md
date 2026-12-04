# SeedLog

**A Raft-style replicated log in Go, tested inside a deterministic simulator. Every failure replays exactly from a seed, and 10 out of 10 injected Raft bugs were caught.**

One pure state machine runs unchanged in two places: a deterministic simulator and a real UDP/HTTP runtime. The simulator injects network, disk and process faults, checks correctness after every run, and shrinks any failure down to a minimal reproduction.

`Go` `Raft` `Distributed Systems` `Deterministic Simulation` `Porcupine` `Fuzzing` `UDP/HTTP` `Protobuf` `OpenTelemetry`

---

## Results at a glance

| What | Result |
|---|---|
| Injected Raft bugs caught | **10 / 10**, with no false alarms on the correct build |
| All-fault seeds with zero violations | **10,000 / 10,000** |
| Fault coverage | All 9 fault kinds fire; **46 / 46** coverage points hit in 10,000 seeds |
| Replay determinism | Identical trace hashes across runs and across `GOMAXPROCS` 1 and 8 |
| Linearizability checker | Porcupine and a brute-force oracle **agree on 10,000 histories** |
| Test coverage | `core` **97.6%**, `kv` **100%**, `wal` **100%** |
| WAL fuzzing | **7.2 million** executions, no failure |
| Simulator speed | **1,624 simulated seconds per core-second** (target: 1,000) |
| Shrinking | Best case **98.8%** smaller (17,786 to 217 events); median **85.8%**; shrunk schedules replay 100% |

---

## Why deterministic simulation?

Distributed-systems bugs usually need a precise, unlucky sequence of events: a message dropped at the wrong moment, a crash right before an fsync, a leader elected during a partition. Real tests hit those sequences rarely and can't repeat them. SeedLog runs the whole cluster inside a simulator, where **time, the network, disks and randomness are all controlled by one seed**. Any failure is just a seed number: rerun it and you get the identical execution, event for event.

---

## System architecture

```mermaid
flowchart TB
    subgraph pure [Pure code: no clock, no I/O, no randomness]
        core["core/<br/>Raft state machine<br/>Step(Event) -> effects"]
        kv["kv/<br/>sessions, PUT/GET/CAS/INCR"]
        wal["wal/<br/>CRC32C records, recovery"]
        core --- kv
        core --- wal
    end

    subgraph simhost [Host 1: deterministic simulator]
        seed(["seed"]) --> pcg["PCG choice source"]
        pcg --> sched["event heap +<br/>virtual clock"]
        nem["nemesis:<br/>9 fault kinds"]
        disk["disk model<br/>512 B sectors:<br/>keep / drop / tear"]
        sched --> nem
    end

    subgraph rt [Host 2: real runtime]
        udp["UDP + protobuf wire"]
        fs["file storage + fsync"]
        http["HTTP API<br/>/kv/{key} /healthz /readyz"]
    end

    sched <--> pure
    disk <--> wal
    udp <--> pure
    fs <--> wal
    http --> pure

    subgraph check [check/]
        inv["online invariants"]
        lin["Porcupine<br/>linearizability"]
        oracle["brute-force oracle"]
        live["liveness"]
        ledger["acknowledged-write ledger"]
    end

    simhost -- "history + observations" --> check
    check -- "violation: seed N" --> shrink["shrink/<br/>choice-sequence minimizer"]
    shrink --> schedule[("schedule-N.json<br/>minimal replay")]
```

The same `core/` code runs under both hosts. The simulator replaces the clock, network and disk with deterministic models; the runtime plugs in real UDP sockets and fsync'd files. A linter (`depguard`) forbids pure packages from importing `time`, `math/rand`, `os`, `net`, `sync` or `telemetry`, so the guarantee can't erode.

---

## Design in detail

### 1. Pure Raft state machine
`core/` is a single function: `Step(Event) -> (effects, observations)`. Events are things like "message arrived", "timer fired" and "disk write finished"; effects are "send this message", "write this record" and "set this timer". Because the core never touches the outside world, the host decides **when** everything happens, which is what makes replay exact. It implements leader election, log replication, commit, and client sessions for exactly-once client operations (PUT, GET, CAS, INCR).

### 2. Write-ahead log with crash recovery
`wal/` frames each record with a CRC32C checksum. On restart, it recovers up to the last valid record and discards a torn tail. It's fuzzed (`FuzzRecover`, 7.2M executions) and has 100% statement coverage.

### 3. Fault injection: 9 kinds
| Layer | Faults |
|---|---|
| Network | drop, duplicate, reorder, partition |
| Process | crash (lose volatile state), pause |
| Disk | lost fsync, torn write (512-byte sector granularity) |
| Time | clock skew |

Reference workload per seed: 5 nodes, 60 simulated seconds, 100 ops per simulated second (40% PUT, 40% GET, 10% CAS, 10% INCR over 16 keys), 50 ms heartbeats, 150–300 ms election timeouts, with a different fault mix chosen per seed.

### 4. Checking correctness
- **Online invariants**, checked as the run happens: at most one leader per term, commit index ≤ last log index, log matching, state-machine safety.
- **Linearizability:** the client history is checked with **Porcupine**, and cross-checked against a **brute-force oracle**. The two agree on 10,000 histories.
- **Acknowledged-write ledger:** any write the cluster acknowledged must survive crashes.
- **Liveness:** the cluster must make progress once faults stop.

### 5. Ten injected bugs, ten detections
Each bug is a flag (`--bug K`) that reintroduces a classic Raft mistake:

| # | Bug | Caught by |
|---|---|---|
| 1 | vote before persisting | election safety: two leaders in one term after a crash |
| 2 | skip the up-to-date check | leader completeness; committed-entry ledger |
| 3 | Figure 8 commit (old-term entry) | state-machine safety: a committed entry is replaced |
| 4 | always truncate the log | log matching; acknowledged write lost |
| 5 | leader never steps down | bounded liveness; stale reads |
| 6 | commit past end of log | invariant: commit ≤ last log index |
| 7 | leader serves stale reads | linearizability |
| 8 | ack before fsync | acknowledged-write ledger after a crash |
| 9 | double-apply a retried op | linearizability on CAS and INCR |
| 10 | accept a torn WAL tail | WAL recovery check; log matching |

**All 10 were caught**, and the correct build passed 10,000 of 10,000 all-fault seeds with no false alarm.

### 6. Shrinking failures
A failing run can be tens of thousands of events long, which is useless for debugging. The shrinker records every random choice the simulator made (the "choice sequence"), then repeatedly removes and simplifies choices while the failure still reproduces. The result is a small `schedule-N.json` that replays the bug directly. Best case: 17,786 events down to **217** (98.8% smaller). Median across bugs: 85.8%.

### 7. Speed
The simulator runs **1,624 simulated seconds per core-second**, about 27 minutes of cluster time per second of CPU, so 10,000 seeds of 60 simulated seconds each are practical on a laptop.

---

## Reproduce a failing seed

```bash
go build -o seedlog ./cmd/seedlog
./seedlog explore --seeds 10000            # any failure prints: seedlog replay --seed N
./seedlog replay --seed N                  # reruns and verifies an identical trace hash
./seedlog shrink --seed N --bug K          # minimizes the run, writes a schedule file
./seedlog replay --schedule schedule-N.json
./seedlog explore --bug 6 --seeds 5000     # inject bug 6; stops at the first failure
```

Other targets: `make test`, `make lint`, `make golden`, `make bench`, `make gate-p1`, `make study`.

---

## Credits

Ideas from TigerBeetle's VOPR, FoundationDB's simulation testing, and Porcupine (Anish Athalye). Measured numbers: [`docs/RESULTS.md`](docs/RESULTS.md). Plan and bug list: [`docs/PLAN.md`](docs/PLAN.md).
