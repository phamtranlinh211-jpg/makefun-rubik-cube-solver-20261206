# Deterministic Rubik's Cube solver

This entry uses a self-contained ES-module port of the kit's MIT-licensed two-phase cubie search. It searches for a
shorter solution rather than stopping at the first one, with a fixed 20,000,000-node budget per cube and no clock-based
cutoff. It writes one `solution.txt` for each input instance.

Measured with the published kit on the public practice set using `grade-local --driver process`:

- score: **667,388**
- house two-phase baseline: **585,405**
- all 10 instances valid; repeated execution reproduced byte-for-byte
- solution lengths: 20, 20, 20, 20, 19, 20, 21, 18, 19, 20
- wall time: about 16.7 s per execution on this machine (60 s kit limit)
- repository size reported by the grader: 17,869 bytes (1 MiB limit)

Docker was unavailable locally, so the published process-driver grade was used. The final hidden set was not accessed.

