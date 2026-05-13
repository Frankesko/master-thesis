# Master Thesis
UPPAAL models developed for the master thesis Decentralized and Self-Organizing Coordination Models.

## Models
- `s1_hotspot_timeout_recovery.xml`: single task with timeout-based reallocation.
- `s2_sequential_wildfire_tasks.xml`: two sequential tasks with UAV mutual exclusion.
- `s3_parallel_wildfire_naive.xml`: concurrent task allocation without reservation.
- `s3_parallel_wildfire_verified.xml`: concurrent task allocation with reservation.
- `s4_unreliable_done_naive.xml`: unreliable completion reporting with possible deadlock.
- `s4_unreliable_done_verified.xml`: asynchronous completion reporting with bounded retry/abandon behavior.
- `s5_reservation_leak_naive.xml`: reservation without lease management, exposing a reachable reservation leak.
- `s5_reservation_lease_verified.xml`: reservation with bounded lease and explicit release of stale reservations.

## Verification Results
The file `verification_results_complete.md` summarizes the UPPAAL queries and verification results.
