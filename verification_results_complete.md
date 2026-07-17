# Verification Results

This file summarizes the UPPAAL verification results obtained for the Contract Net Protocol models developed for the thesis *Decentralized and Self-Organizing Coordination Models*. The initial minimal exploratory model `cnp_v0_minimal.xml` is intentionally excluded because the thesis focuses on timeout recovery, multi-task allocation, concurrent coordination, bounded unreliable completion reporting, and reservation-lifecycle management.

The results are model-relative: they establish properties of the formal UPPAAL models under the abstractions and bounds explicitly encoded in those models. They are not direct guarantees about a physical UAV deployment.

---

## Verification Environment

| Parameter | Value |
|---|---|
| Date | 2026-07-12 22:34:54 +02:00 |
| UPPAAL version | 5.0.0 (rev. 714BA9DB36F49691), June 2023 |
| OS | Microsoft Windows 11 Home (build 26200) |
| CPU | Intel Core i9-14900HX (24 physical / 32 logical cores) |
| RAM | 15.71 GB |
| Verifier invocation | `verifyta -u` |

---

## Models Considered

| Scenario | File | UAVs | Tasks | Communication | Main Mechanism | Purpose |
|---|---|---:|---:|---|---|---|
| S1 | `s1_hotspot_timeout_recovery.xml` | 3 | 1 | Ideal | Timeout and reallocation | Verify timeout-based recovery for a single task. |
| S2 | `s2_sequential_wildfire_tasks.xml` | 3 | 2 | Ideal | Sequential multi-task allocation | Verify multi-task safety and UAV mutual exclusion. |
| S3-naive | `s3_parallel_wildfire_naive.xml` | 3 | 2 | Ideal | Concurrent allocation without reservation | Expose assignment inconsistency under concurrent task allocation. |
| S3-verified | `s3_parallel_wildfire_verified.xml` | 3 | 2 | Ideal | Concurrent allocation with reservation | Correct the concurrent assignment inconsistency. |
| S4-naive | `s4_unreliable_done_naive.xml` | 3 | 2 | Bounded non-ideal `done` reporting | Loss/delay without robust reporting | Show that unreliable completion reporting can break progress. |
| S4-verified | `s4_unreliable_done_verified.xml` | 3 | 2 | Bounded non-ideal `done` reporting | Asynchronous completion reporting with bounded retry/abandon behavior | Preserve safety and deadlock freedom under bounded unreliable completion reporting. |
| S5-naive | `s5_reservation_leak_naive.xml` | 3 | 2 | Ideal | Reservation without lease/release management | Show that reservation can become a leaked coordination resource. |
| S5-verified | `s5_reservation_lease_verified.xml` | 3 | 2 | Ideal | Reservation with bounded lease and release confirmation | Preserve reservation safety while preventing stale reservation leakage. |

---

## Notes on Property Interpretation

Safety properties of the form `A[] p` hold in all reachable states of the UPPAAL model.

Reachability properties of the form `E<> p` show that there exists at least one execution reaching a state satisfying `p`. These demonstrate possibility, not inevitability. For example, `E<> timeoutCount >= 1 && completed` means that completion after timeout is reachable in at least one execution; it does not prove that every timeout is always followed by completion.

For the S4 models, communication loss is modeled nondeterministically. Universal delivery or universal liveness is not claimed unless explicit fairness assumptions are added.

For the S5 models, the bounded lease mechanism supports a bounded-waiting style analysis of reservation lifecycle management. It does not establish full starvation freedom or fairness in the general distributed-systems sense.

---

# S1: Hotspot Confirmation with Timeout Recovery

## Model Description

S1 models one task and three UAV contractor agents. The manager announces the task, collects proposals from available UAVs, awards the task, and waits for completion. If the assigned UAV does not complete the task within the timeout, it is marked as unavailable and the task is reannounced to the remaining available UAVs.

## Verified Properties

| Property | UPPAAL Query | Result | States Explored | CPU Time |
|---|---|---|---:|---:|
| Deadlock freedom | `A[] not deadlock` | Satisfied | 31 | 0 ms |
| Unique active assignment | `A[] assignedCount <= 1` | Satisfied | 31 | 0 ms |
| Completion reachability | `E<> completed` | Satisfied | 30 | 0 ms |
| Completion consistency | `A[] completed imply assignedTo >= 0` | Satisfied | 31 | 0 ms |
| Timeout bound | `A[] timeoutCount <= MAX_TIMEOUTS` | Satisfied | 31 | 0 ms |
| Recovery after timeout | `E<> timeoutCount >= 1 && completed` | Satisfied | 30 | 0 ms |

## Interpretation

The verification results show that the timeout-based model is deadlock-free and preserves uniqueness of active task assignment. The reachability property `E<> timeoutCount >= 1 && completed` shows that there exists an execution in which the initially assigned UAV fails to complete before the timeout, the task is reallocated, and the protocol eventually reaches completion. This is a reachability result, not a universal liveness guarantee.

---

# S2: Sequential Wildfire Task Allocation

## Model Description

S2 extends S1 to two sequential wildfire-related tasks. The manager completes Task 0 before moving to Task 1. Timeout-based reallocation is preserved, and the model introduces task-indexed assignment variables and UAV execution counters.

## Verified Properties

| Property | UPPAAL Query | Result | States Explored | CPU Time |
|---|---|---|---:|---:|
| Deadlock freedom | `A[] not deadlock` | Satisfied | 80 | 0 ms |
| Unique assignment per task | `A[] assignedCount[0] <= 1 && assignedCount[1] <= 1` | Satisfied | 80 | 0 ms |
| UAV mutual exclusion | `A[] activeTasks[0] <= 1 && activeTasks[1] <= 1 && activeTasks[2] <= 1` | Satisfied | 80 | 0 ms |
| Completion of both tasks | `E<> completedTask[0] && completedTask[1]` | Satisfied | 54 | 0 ms |
| Recovery after timeout | `E<> timeoutCount >= 1 && completedTask[0] && completedTask[1]` | Satisfied | 54 | 0 ms |
| Timeout bound | `A[] timeoutCount <= MAX_TIMEOUTS` | Satisfied | 80 | 0 ms |
| Task 0 completion consistency | `A[] completedTask[0] imply assignedToTask[0] >= 0` | Satisfied | 80 | 0 ms |
| Task 1 completion consistency | `A[] completedTask[1] imply assignedToTask[1] >= 0` | Satisfied | 80 | 0 ms |

## Interpretation

The sequential multi-task extension remains deadlock-free and preserves uniqueness of assignment for each task. UAV mutual exclusion confirms that no UAV executes more than one task simultaneously. The reachability property `E<> timeoutCount >= 1 && completedTask[0] && completedTask[1]` shows that both tasks can be completed in at least one execution that includes at least one timeout and subsequent recovery. This is again a reachability result, not a guarantee that all executions with timeout inevitably complete.

---

# S3: Concurrent Task Allocation

S3 introduces two concurrent wildfire-related tasks and two task managers to evaluate whether independent local allocation episodes can create inconsistent global assignments.

## S3-naive: Concurrent Allocation without Reservation

### Model Description

In S3-naive, two task managers operate concurrently without any reservation mechanism. Since the managers do not coordinate their choices, they may both select the same UAV for different active tasks.

### Verified Properties

| Property | UPPAAL Query | Result | States Explored | CPU Time |
|---|---|---|---:|---:|
| Deadlock freedom | `A[] not deadlock` | Satisfied | 250 | 0 ms |
| Unique assignment per task | `A[] assignedCount[0] <= 1 && assignedCount[1] <= 1` | Satisfied | 233 | 0 ms |
| UAV mutual exclusion | `A[] activeTasks[0] <= 1 && activeTasks[1] <= 1 && activeTasks[2] <= 1` | **Not satisfied** | 224 | 0 ms |
| Concurrent assignment consistency | `A[] not (assignedToTask[0] == assignedToTask[1] && assignedToTask[0] >= 0 && !completedTask[0] && !completedTask[1])` | **Not satisfied** | 201 | 0 ms |
| Completion of both tasks | `E<> completedTask[0] && completedTask[1]` | Satisfied | 231 | 15 ms |

### Interpretation

S3-naive is deadlock-free and each task individually has at most one active assignment. However, the model violates UAV mutual exclusion and concurrent assignment consistency. This shows that local correctness of each task manager does not imply global correctness of the composed decentralized system. The counterexample generated by UPPAAL shows that both managers can reach the awarding phase and assign different active tasks to the same UAV — an example of unsafe coordination-level emergence.

---

## S3-verified: Concurrent Allocation with Reservation

### Model Description

S3-verified introduces a reservation mechanism. When a manager selects a UAV, that UAV becomes reserved and cannot be selected by another concurrent task manager.

### Verified Properties

| Property | UPPAAL Query | Result | States Explored | CPU Time |
|---|---|---|---:|---:|
| Deadlock freedom | `A[] not deadlock` | Satisfied | 265 | 0 ms |
| Unique assignment per task | `A[] assignedCount[0] <= 1 && assignedCount[1] <= 1` | Satisfied | 247 | 0 ms |
| UAV mutual exclusion | `A[] activeTasks[0] <= 1 && activeTasks[1] <= 1 && activeTasks[2] <= 1` | Satisfied | 247 | 0 ms |
| Concurrent assignment consistency | `A[] not (assignedToTask[0] == assignedToTask[1] && assignedToTask[0] >= 0 && !completedTask[0] && !completedTask[1])` | Satisfied | 247 | 16 ms |
| Completion of both tasks | `E<> completedTask[0] && completedTask[1]` | Satisfied | 239 | 0 ms |

### Interpretation

The reservation mechanism removes the inconsistency exposed in S3-naive. The model remains deadlock-free and preserves assignment consistency under concurrent task allocation. The comparison between S3-naive and S3-verified is one of the main verification-driven design results of the thesis: model checking exposes a global coordination error, and the protocol is refined to remove it.

---

# S4: Unreliable Completion Reporting

S4 addresses the ideal-communication assumption of the previous models by introducing bounded non-ideal communication for the `done` message. The non-ideal abstraction is applied to completion reporting because this event is directly connected to task progress: a UAV may physically complete a task while the manager fails to receive the completion notification.

## S4-naive: Unreliable `done` Reporting without Robust Recovery

### Model Description

S4-naive introduces delay/loss on the `done` message without a robust reporting correction. The model separates `physicallyCompleted[t]` (UAV has completed task `t`) from `managerCompleted[t]` (manager has recognized the completion), making it possible to represent states where completion has occurred but the manager is unaware of it.

### Verified Properties

| Property | UPPAAL Query | Result | States Explored | CPU Time |
|---|---|---|---:|---:|
| Deadlock freedom | `A[] not deadlock` | **Not satisfied** | 62 | 0 ms |
| Unique assignment per task | `A[] assignedCount[0] <= 1 && assignedCount[1] <= 1` | Satisfied | 557 | 0 ms |
| UAV mutual exclusion | `A[] activeTasks[0] <= 1 && activeTasks[1] <= 1 && activeTasks[2] <= 1` | Satisfied | 557 | 0 ms |
| Message loss reachable | `E<> doneLost` | Satisfied | 6 | 0 ms |
| Message delay reachable | `E<> doneDelayed` | Satisfied | 6 | 0 ms |
| Physical/manager mismatch reachable | `E<> physicallyCompleted[0] && !managerCompleted[0]` | Satisfied | 2 | 0 ms |
| Manager completion consistency | `A[] managerCompleted[0] imply physicallyCompleted[0]` | Satisfied | 557 | 0 ms |

### Interpretation

S4-naive preserves assignment safety and UAV mutual exclusion, but unreliable completion reporting breaks progress. The failed deadlock freedom property shows that the naive protocol can reach a state with no further progress. The reachability of `E<> physicallyCompleted[0] && !managerCompleted[0]` is particularly significant: it shows that there exists an execution in which the UAV has physically completed the task but the manager has not recognized the completion. This motivates the corrected S4-verified model.

---

## S4-verified: Asynchronous Completion Reporting with Bounded Retry/Abandon Behavior

### Model Description

S4-verified refines S4-naive by introducing an asynchronous completion-reporting mechanism with bounded message delay, nondeterministic message loss, retry behavior, bounded reporting attempts, stale completion-report handling, and local report abandonment after bounded retries.

### Reduced Parameters Used in the Final Model

```c
EXEC_TIME       = 2
MANAGER_TIMEOUT = 5
MAX_NET_DELAY   = 2
RETRY_DELAY     = 1
MAX_RETRIES     = 1
MAX_TIMEOUTS    = 2
```

These reduced bounds keep verification tractable. An earlier version with larger bounds caused UPPAAL to explore more than two million states for the deadlock freedom query before the verification was stopped manually.

### Verified Properties

| Property | UPPAAL Query | Result | States Explored | CPU Time |
|---|---|---|---:|---:|
| Deadlock freedom | `A[] not deadlock` | Satisfied | 1,247,542 | 38,421 ms |
| Unique assignment per task | `A[] assignedCount[0] <= 1 && assignedCount[1] <= 1` | Satisfied | 123,587 | 1,125 ms |
| UAV mutual exclusion | `A[] activeTasks[0] <= 1 && activeTasks[1] <= 1 && activeTasks[2] <= 1` | Satisfied | 123,587 | 985 ms |
| Message loss reachable | `E<> doneLost` | Satisfied | 13 | 0 ms |
| Message delay reachable | `E<> doneDelayed` | Satisfied | 13 | 0 ms |
| Retry reachable | `E<> retryUsed` | Satisfied | 5 | 0 ms |
| Task 0 completion consistency | `A[] managerCompleted[0] imply physicallyCompleted[0]` | Satisfied | 123,587 | 969 ms |
| Task 1 completion consistency | `A[] managerCompleted[1] imply physicallyCompleted[1]` | Satisfied | 123,587 | 968 ms |
| Recovery after loss reachable | `E<> doneLost && managerCompleted[0]` | Satisfied | 219 | 0 ms |

### Interpretation

S4-verified shows that the protocol preserves safety and deadlock freedom under bounded unreliable completion reporting. The model does not claim that every physical completion will always be recognized by the manager — such a universal liveness claim would require additional fairness assumptions. The main results are: safety is preserved; deadlock freedom is recovered compared with S4-naive; retry behavior and recovery after at least one lost completion notification are reachable; universal delivery is intentionally not claimed.

The deadlock freedom query explored 1,247,542 states and required approximately 38 seconds, reflecting the significant state-space growth introduced by bounded non-ideal communication.

---

# S5: Reservation Lease and Bounded Waiting

S5 studies a side effect of the reservation mechanism introduced in S3-verified. Reservation prevents conflicting concurrent assignments but also introduces additional protocol state. If the reservation lifecycle is not explicitly controlled, a reservation may outlive the negotiation that created it and reduce UAV availability.

## S5-naive: Reservation without Lease Management

### Model Description

S5-naive models reservation without a robust release rule for abandoned reservations. This creates a scenario in which the UAV remains reserved even though the corresponding negotiation no longer proceeds toward useful execution. The purpose is diagnostic: it shows that reservation cannot be treated only as a safety guard.

### Verified Properties

| Property | UPPAAL Query | Result | States Explored | CPU Time |
|---|---|---|---:|---:|
| Deadlock freedom | `A[] not deadlock` | Satisfied | 323 | 0 ms |
| Unique assignment per task | `A[] assignedCount[0] <= 1 && assignedCount[1] <= 1` | Satisfied | 301 | 0 ms |
| UAV mutual exclusion | `A[] activeTasks[0] <= 1 && activeTasks[1] <= 1 && activeTasks[2] <= 1` | Satisfied | 301 | 0 ms |
| Concurrent assignment consistency | `A[] not (assignedToTask[0] == assignedToTask[1] && assignedToTask[0] >= 0 && !completedTask[0] && !completedTask[1])` | Satisfied | — | — |
| Reservation leak reachable | `E<> reservationLeak` | Satisfied | 81 | 0 ms |
| Absence of reservation leak | `A[] not reservationLeak` | **Not satisfied** | 81 | 0 ms |
| Completion of both tasks | `E<> completedTask[0] && completedTask[1]` | Satisfied | 289 | 0 ms |

### Interpretation

S5-naive preserves the assignment-safety properties inherited from S3-verified. However, UPPAAL finds a counterexample to `A[] not reservationLeak`: a manager announces a task, reserves a UAV, and then abandons the negotiation without releasing the reservation. The reserved UAV remains unavailable even though no useful task execution is associated with that reservation. This shows that reservation is not only a correctness mechanism but also a protocol resource whose lifecycle must be explicitly controlled.

---

## S5-verified: Reservation with Bounded Lease and Release Confirmation

### Model Description

S5-verified refines S5-naive by introducing a bounded reservation lease. If the negotiation does not progress before the lease expires, the reservation is explicitly released and recorded through a confirmation flag. The model includes bounded reservation lifetime, explicit lease expiration, release of stale reservations, a lease expiration counter, and a release confirmation flag.

### Verified Properties

| Property | UPPAAL Query | Result | States Explored | CPU Time |
|---|---|---|---:|---:|
| Deadlock freedom | `A[] not deadlock` | Satisfied | 326 | 0 ms |
| Unique assignment per task | `A[] assignedCount[0] <= 1 && assignedCount[1] <= 1` | Satisfied | 326 | 0 ms |
| UAV mutual exclusion | `A[] activeTasks[0] <= 1 && activeTasks[1] <= 1 && activeTasks[2] <= 1` | Satisfied | 326 | 0 ms |
| Concurrent assignment consistency | `A[] not (assignedToTask[0] == assignedToTask[1] && assignedToTask[0] >= 0 && !completedTask[0] && !completedTask[1])` | Satisfied | 326 | 15 ms |
| Expired reservation release | `A[] (reservationExpired[0] imply expiredReservationReleaseConfirmed[0]) && (reservationExpired[1] imply expiredReservationReleaseConfirmed[1])` | Satisfied | 326 | 0 ms |
| Lease expiration bound | `A[] leaseExpirations[0] <= MAX_LEASE_EXPIRATIONS && leaseExpirations[1] <= MAX_LEASE_EXPIRATIONS` | Satisfied | 326 | 0 ms |
| Reservation expiration reachable | `E<> reservationExpired[0] \|\| reservationExpired[1]` | Satisfied | 81 | 0 ms |
| Completion of both tasks | `E<> completedTask[0] && completedTask[1]` | Satisfied | 314 | 16 ms |

### Interpretation

S5-verified shows that the reservation leak exposed in S5-naive can be addressed by a bounded lease mechanism. The model remains deadlock-free and preserves the safety properties already recovered in S3-verified. The reachability of `E<> reservationExpired[0] || reservationExpired[1]` confirms that the lease-expiration branch is actually exercised by the model checker. The universal property `A[] (reservationExpired[0] imply expiredReservationReleaseConfirmed[0]) && ...` confirms that whenever the model marks a reservation as expired, the associated release confirmation is also recorded.

S5-verified provides bounded reservation-lifecycle management in the formal model. It should not be described as a proof of full fairness, starvation freedom, or real-world resource availability.

---

# State-Space Summary

| Model | Query | States Explored | CPU Time | Result |
|---|---|---:|---:|---|
| S1 | `A[] not deadlock` | 31 | 0 ms | Satisfied |
| S2 | `A[] not deadlock` | 80 | 0 ms | Satisfied |
| S3-naive | `A[] not deadlock` | 250 | 0 ms | Satisfied |
| S3-verified | `A[] not deadlock` | 265 | 0 ms | Satisfied |
| S4-naive | `A[] not deadlock` | 62 | 0 ms | Not satisfied |
| S4-verified | `A[] not deadlock` | 1,247,542 | 38,421 ms | Satisfied |
| S5-naive | `A[] not deadlock` | 323 | 0 ms | Satisfied |
| S5-verified | `A[] not deadlock` | 326 | 0 ms | Satisfied |

The introduction of bounded unreliable communication in S4 is responsible for the largest state-space growth. An earlier version of S4-verified with larger timing bounds and retry limits caused UPPAAL to explore more than two million states before the verification was stopped manually. The final model uses reduced bounds to keep verification tractable while still demonstrating the key safety and progress results.

---

# Model Progression

| Scenario | UAVs | Tasks | Communication | Main Mechanism | Main Verified Aspect |
|---|---:|---:|---|---|---|
| S1 | 3 | 1 | Ideal | Timeout and reallocation | Recovery after timeout for a single task. |
| S2 | 3 | 2 | Ideal | Sequential multi-task allocation | Multi-task safety and UAV mutual exclusion. |
| S3-naive | 3 | 2 | Ideal | Concurrent allocation without reservation | Exposes assignment inconsistency. |
| S3-verified | 3 | 2 | Ideal | Reservation | Corrects concurrent assignment inconsistency. |
| S4-naive | 3 | 2 | Bounded non-ideal `done` | Loss/delay without robust reporting | Exposes progress failure under unreliable completion reporting. |
| S4-verified | 3 | 2 | Bounded non-ideal `done` | Asynchronous reporting with bounded retry/abandon behavior | Recovers deadlock freedom and preserves safety under non-ideal completion reporting. |
| S5-naive | 3 | 2 | Ideal | Reservation without lease | Exposes stale reservation leakage. |
| S5-verified | 3 | 2 | Ideal | Bounded reservation lease | Releases stale reservations and preserves safety/deadlock freedom. |
