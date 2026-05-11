# Verification Results

This file summarizes the UPPAAL verification results obtained so far for the retained Contract Net Protocol models. The initial minimal exploratory model `cnp_v0_minimal.xml` is intentionally excluded because the current thesis development focuses on timeout recovery, multi-task allocation, concurrent coordination, and unreliable communication.

## Models Considered

| Scenario | File | UAVs | Tasks | Communication | Main Mechanism | Purpose |
|---|---|---:|---:|---|---|---|
| S1 | `s1_hotspot_timeout_recovery.xml` | 3 | 1 | Ideal | Timeout and reallocation | Verify timeout-based recovery for a single task. |
| S2 | `s2_sequential_wildfire_tasks.xml` | 3 | 2 | Ideal | Sequential multi-task allocation | Verify multi-task safety and UAV mutual exclusion. |
| S3-naive | `s3_parallel_wildfire_naive.xml` | 3 | 2 | Ideal | Concurrent allocation without reservation | Expose assignment inconsistency under concurrent task allocation. |
| S3-verified | `s3_parallel_wildfire_verified.xml` | 3 | 2 | Ideal | Concurrent allocation with reservation | Correct the concurrent assignment inconsistency. |
| S4-naive | `s4_unreliable_done_naive.xml` | 3 | 2 | Non-ideal `done` reporting | Loss/delay without robust reporting | Show that unreliable completion reporting can break progress. |
| S4-verified | `s4_unreliable_done_verified.xml` | 3 | 2 | Non-ideal `done` reporting | Asynchronous completion reporting with bounded retry/abandon behavior | Preserve safety and deadlock freedom under bounded unreliable completion reporting. |

---

## Notes on Property Interpretation

The results distinguish between safety properties and reachability properties.

Safety properties of the form:

```uppaal
A[] p
```

mean that property `p` holds in all reachable states of the UPPAAL model.

Reachability properties of the form:

```uppaal
E<> p
```

mean that there exists at least one execution that reaches a state satisfying `p`. These properties demonstrate possibility, not inevitability. For example, `E<> timeoutCount >= 1 && completed` means that completion after timeout is reachable in at least one execution. It does not prove that every timeout is always followed by completion.

For the S4 models, communication loss is modeled nondeterministically. Therefore, universal delivery/liveness is not claimed unless explicit fairness assumptions are added.

---

# S1: Hotspot Confirmation with Timeout Recovery

## Model Description

S1 models one task and three UAV contractor agents. The manager announces the task, collects proposals from available UAVs, awards the task, and waits for completion. If the assigned UAV does not complete the task within the timeout, it is marked as unavailable and the task is reannounced to the remaining available UAVs.

## Verified Properties

| Property | UPPAAL Query | Result |
|---|---|---|
| Deadlock freedom | `A[] not deadlock` | Satisfied |
| Unique active assignment | `A[] assignedCount <= 1` | Satisfied |
| Completion reachability | `E<> completed` | Satisfied |
| Completion consistency | `A[] completed imply assignedTo >= 0` | Satisfied |
| Timeout bound | `A[] timeoutCount <= MAX_TIMEOUTS` | Satisfied |
| Recovery after timeout | `E<> timeoutCount >= 1 && completed` | Satisfied |

## Interpretation

The verification results show that the timeout-based model is deadlock-free and preserves uniqueness of active task assignment. The reachability property:

```uppaal
E<> timeoutCount >= 1 && completed
```

shows that there exists an execution in which the initially assigned UAV fails to complete before the timeout, the task is reallocated, and the protocol eventually reaches completion.

This should be interpreted as reachability of recovery, not as a universal liveness guarantee.

---

# S2: Sequential Wildfire Task Allocation

## Model Description

S2 extends S1 to two sequential wildfire-related tasks. The manager completes Task 0 before moving to Task 1. Timeout-based reallocation is preserved, and the model introduces task-indexed assignment variables and UAV execution counters.

## Verified Properties

| Property | UPPAAL Query | Result |
|---|---|---|
| Deadlock freedom | `A[] not deadlock` | Satisfied |
| Unique assignment per task | `A[] assignedCount[0] <= 1 && assignedCount[1] <= 1` | Satisfied |
| UAV mutual exclusion | `A[] activeTasks[0] <= 1 && activeTasks[1] <= 1 && activeTasks[2] <= 1` | Satisfied |
| Completion of both tasks | `E<> completedTask[0] && completedTask[1]` | Satisfied |
| Recovery after timeout | `E<> timeoutCount >= 1 && completedTask[0] && completedTask[1]` | Satisfied |
| Timeout bound | `A[] timeoutCount <= MAX_TIMEOUTS` | Satisfied |
| Task 0 completion consistency | `A[] completedTask[0] imply assignedToTask[0] >= 0` | Satisfied |
| Task 1 completion consistency | `A[] completedTask[1] imply assignedToTask[1] >= 0` | Satisfied |

## Interpretation

The verification results show that the sequential multi-task extension remains deadlock-free and preserves uniqueness of assignment for each task. The UAV mutual exclusion property confirms that no UAV can execute more than one task at the same time. The reachability property:

```uppaal
E<> timeoutCount >= 1 && completedTask[0] && completedTask[1]
```

shows that both tasks can be completed in at least one execution that includes at least one timeout and subsequent recovery.

Again, this is a reachability result, not a guarantee that all executions with timeout inevitably complete.

---

# S3: Concurrent Task Allocation

S3 introduces two concurrent wildfire-related tasks and two task managers. This scenario is used to evaluate whether independent local task allocation episodes can create inconsistent global assignments.

## S3-naive: Concurrent Allocation without Reservation

### Model Description

In S3-naive, two task managers operate concurrently without any reservation mechanism. Each manager can select a UAV from its local perspective. Since the managers do not coordinate their choices, they may both select the same UAV for different active tasks.

### Verified Properties

| Property | UPPAAL Query | Result |
|---|---|---|
| Deadlock freedom | `A[] not deadlock` | Satisfied |
| Unique assignment per task | `A[] assignedCount[0] <= 1 && assignedCount[1] <= 1` | Satisfied |
| UAV mutual exclusion | `A[] activeTasks[0] <= 1 && activeTasks[1] <= 1 && activeTasks[2] <= 1` | Not satisfied |
| Concurrent assignment consistency | `A[] not (assignedToTask[0] == assignedToTask[1] && assignedToTask[0] >= 0 && !completedTask[0] && !completedTask[1])` | Not satisfied |
| Completion of both tasks | `E<> completedTask[0] && completedTask[1]` | Satisfied |

### Interpretation

S3-naive is deadlock-free and each task individually has at most one active assignment. However, the model violates UAV mutual exclusion and concurrent assignment consistency. This shows that local correctness of each task manager does not imply global correctness of the composed decentralized system.

The counterexample generated by UPPAAL shows that both managers can reach the awarding phase and assign different active tasks to the same UAV.

---

## S3-verified: Concurrent Allocation with Reservation

### Model Description

S3-verified introduces a reservation mechanism. When a manager selects a UAV, that UAV becomes reserved and cannot be selected by another concurrent task manager. This prevents the same UAV from being assigned to two active tasks.

### Verified Properties

| Property | UPPAAL Query | Result |
|---|---|---|
| Deadlock freedom | `A[] not deadlock` | Satisfied |
| Unique assignment per task | `A[] assignedCount[0] <= 1 && assignedCount[1] <= 1` | Satisfied |
| UAV mutual exclusion | `A[] activeTasks[0] <= 1 && activeTasks[1] <= 1 && activeTasks[2] <= 1` | Satisfied |
| Concurrent assignment consistency | `A[] not (assignedToTask[0] == assignedToTask[1] && assignedToTask[0] >= 0 && !completedTask[0] && !completedTask[1])` | Satisfied |
| Completion of both tasks | `E<> completedTask[0] && completedTask[1]` | Satisfied |

### Interpretation

The reservation mechanism removes the inconsistency exposed in S3-naive. The model remains deadlock-free and preserves assignment consistency under concurrent task allocation.

The comparison between S3-naive and S3-verified is one of the main verification-driven design results of the thesis: model checking exposes a global coordination error, and the protocol is refined to remove it.

---

# S4: Unreliable Completion Reporting

S4 addresses the ideal-communication assumption of the previous models. Instead of assuming that completion reporting is always immediately received by the manager, S4 models non-ideal communication for the `done` message.

The S4 models do not model packet loss or delay on every protocol message. The non-ideal communication abstraction is applied to completion reporting because this is directly connected to timeout recovery: a UAV may physically complete a task, while the manager may fail to receive or immediately process the completion notification.

The purpose is to analyze the impact of bounded unreliable communication on protocol-level safety and progress.

---

## S4-naive: Unreliable `done` Reporting without Robust Recovery

### Model Description

S4-naive introduces delay/loss on the `done` message without a robust reporting correction. The model separates:

- physical completion: the UAV has completed the task;
- manager completion: the manager has received and recognized the completion.

This distinction makes it possible to represent states where a UAV has completed a task, but the manager does not know it because the completion message was delayed or lost.

### Verified Properties

| Property | UPPAAL Query | Result |
|---|---|---|
| Deadlock freedom | `A[] not deadlock` | Not satisfied |
| Unique assignment per task | `A[] assignedCount[0] <= 1 && assignedCount[1] <= 1` | Satisfied |
| UAV mutual exclusion | `A[] activeTasks[0] <= 1 && activeTasks[1] <= 1 && activeTasks[2] <= 1` | Satisfied |
| Message loss reachable | `E<> doneLost` | Satisfied |
| Message delay reachable | `E<> doneDelayed` | Satisfied |
| Physical/manager mismatch reachable | `E<> physicallyCompleted[0] && !managerCompleted[0]` | Satisfied |
| Manager completion consistency | `A[] managerCompleted[0] imply physicallyCompleted[0]` | Satisfied |
| Timeout occurrence reachable | `E<> timeoutCount >= 1` | Satisfied |

### Interpretation

S4-naive preserves assignment safety and UAV mutual exclusion, but unreliable completion reporting can break progress. The failed deadlock freedom property shows that, under non-ideal completion reporting, the naive protocol may reach a state with no further progress.

The reachability property:

```uppaal
E<> physicallyCompleted[0] && !managerCompleted[0]
```

is particularly important. It shows that there exists an execution in which the UAV has physically completed the task, but the manager has not recognized the completion. This is the core communication-related problem introduced by unreliable `done` reporting.

This result motivates the corrected S4-verified model.

---

## S4-verified: Asynchronous Completion Reporting with Bounded Retry/Abandon Behavior

### Model Description

S4-verified refines S4-naive by introducing an asynchronous completion-reporting mechanism. Instead of blocking the UAV and channel on a direct synchronous `done` delivery, the model uses a pending completion flag and a separate unreliable completion channel.

The corrected model includes:

- bounded message delay;
- nondeterministic message loss;
- retry behavior;
- bounded reporting attempts;
- stale message discard;
- local report abandonment after bounded retries.

This does not guarantee universal delivery of completion messages, because loss is nondeterministic and no fairness assumption is imposed. However, it prevents the reporting mechanism itself from creating protocol deadlocks and preserves the relevant safety properties.

### Verified Properties

| Property | UPPAAL Query | Result |
|---|---|---|
| Deadlock freedom | `A[] not deadlock` | Satisfied |
| Unique assignment per task | `A[] assignedCount[0] <= 1 && assignedCount[1] <= 1` | Satisfied |
| UAV mutual exclusion | `A[] activeTasks[0] <= 1 && activeTasks[1] <= 1 && activeTasks[2] <= 1` | Satisfied |
| Message loss reachable | `E<> doneLost` | Satisfied |
| Message delay reachable | `E<> doneDelayed` | Satisfied |
| Retry reachable | `E<> retryUsed` | Satisfied |
| Stale message discard reachable | `E<> staleDoneDiscarded` | To be checked / optional |
| Report abandonment reachable | `E<> reportAbandoned` | To be checked / optional |
| Recovery after loss reachable | `E<> doneLost && managerCompleted[0]` | To be checked / optional |
| Task 0 completion consistency | `A[] managerCompleted[0] imply physicallyCompleted[0]` | Satisfied |
| Task 1 completion consistency | `A[] managerCompleted[1] imply physicallyCompleted[1]` | Satisfied |

### Interpretation

S4-verified shows that the protocol can preserve safety and deadlock freedom under bounded unreliable completion reporting. In contrast to S4-naive, the corrected model avoids blocking the whole protocol when a completion notification is delayed, lost, or no longer deliverable.

The model does not claim that every physical completion will always be recognized by the manager. Such a universal liveness claim would require additional assumptions, such as fairness of the communication layer or a bound on the number of consecutive message losses.

The main result is therefore:

- safety is preserved under unreliable completion reporting;
- deadlock freedom is recovered compared with S4-naive;
- completion recognition after loss is reachable;
- universal delivery is intentionally not claimed.

---

# Model Progression

| Scenario | UAVs | Tasks | Communication | Main Mechanism | Main Verified Aspect |
|---|---:|---:|---|---|---|
| S1 | 3 | 1 | Ideal | Timeout and reallocation | Recovery after timeout for a single task. |
| S2 | 3 | 2 | Ideal | Sequential multi-task allocation | Multi-task safety and UAV mutual exclusion. |
| S3-naive | 3 | 2 | Ideal | Concurrent allocation without reservation | Exposes assignment inconsistency. |
| S3-verified | 3 | 2 | Ideal | Reservation | Corrects concurrent assignment inconsistency. |
| S4-naive | 3 | 2 | Non-ideal `done` | Loss/delay without robust reporting | Exposes progress failure under unreliable completion reporting. |
| S4-verified | 3 | 2 | Non-ideal `done` | Asynchronous reporting with bounded retry/abandon behavior | Recovers deadlock freedom and preserves safety under non-ideal completion reporting. |

---

# Figures to Include in the Thesis

## S1

| Figure File | Description |
|---|---|
| `fig_s1_manager_state_machine.png` | Abstract state machine of the S1 manager. |
| `fig_s1_contractor_template.png` | UPPAAL contractor template for a UAV agent in S1. |
| `fig_s1_verification_results.png` | UPPAAL verification results for S1. |
| `fig_s1_timeout_trace.png` | Simulation trace showing timeout-based reallocation in S1. |

## S2

| Figure File | Description |
|---|---|
| `fig_s2_manager_state_machine.png` | Abstract state machine of the S2 manager. |
| `fig_s2_verification_results.png` | UPPAAL verification results for S2. |
| `fig_s2_multitask_trace.png` | Simulation trace showing timeout recovery and sequential task progression in S2. |

## S3

| Figure File | Description |
|---|---|
| `fig_s3_naive_verifier_results.png` | UPPAAL verification results for S3-naive. |
| `fig_s3_naive_counterexample_trace.png` | Counterexample trace showing conflicting concurrent assignment in S3-naive. |
| `fig_s3_verified_verifier_results.png` | UPPAAL verification results for S3-verified. |

## S4

| Figure File | Description |
|---|---|
| `fig_s4_naive_verifier_results.png` | UPPAAL verification results for S4-naive, showing failed deadlock freedom. |
| `fig_s4_naive_deadlock_trace.png` | Diagnostic trace showing deadlock caused by unreliable completion reporting in S4-naive. |
| `fig_s4_verified_verifier_results.png` | UPPAAL verification results for S4-verified. |
| `fig_s4_verified_recovery_after_loss_trace.png` | Optional trace showing completion recognition after at least one lost `done` message. |

---

# State-Space and Complexity Notes

The introduction of unreliable communication in S4 significantly increases the explored state space. In an initial version of S4-verified with larger timing bounds and retry limits, UPPAAL explored more than two million states for the deadlock freedom query before the verification was stopped manually.

To keep verification tractable, the final S4-verified model uses reduced bounded parameters, such as smaller values for execution time, network delay, retry delay, maximum retries, and maximum timeout count.

This should be reported as a methodological observation:

> Non-ideal communication increases the state space substantially. The S4 model is therefore used as a bounded verification scenario that demonstrates the effect of unreliable completion reporting while keeping the analysis tractable.

If precise UPPAAL statistics are available, they can be added here:

| Model | Query | States Explored | CPU Time | Memory | Result |
|---|---|---:|---:|---:|---|
| S3-verified | `A[] not deadlock` | TBD | TBD | TBD | Satisfied |
| S4-verified initial | `A[] not deadlock` | > 2,000,000 before manual stop | > 6 min | > 700 MB | Not completed |
| S4-verified reduced | `A[] not deadlock` | TBD | TBD | TBD | Satisfied |

---

# Thesis Writing Notes

The verification results should be described as guarantees over the formal model, not as direct guarantees over a real UAV deployment. The models abstract from continuous flight dynamics, low-level control, physical communication, packet-level networking, sensing uncertainty, and environmental dynamics.

The S4 models reduce one important abstraction by introducing bounded unreliable completion reporting. However, they still do not represent a full communication stack. The contribution lies in showing how non-ideal communication can be incorporated into the protocol model and how model checking can reveal and guide the correction of progress-related issues.

Important phrasing:

- For S1/S2 recovery properties, use “completion remains reachable after timeout,” not “completion is always guaranteed after timeout.”
- For S4, use “bounded unreliable completion reporting,” not “full packet-loss network model.”
- For S4-verified, use “deadlock freedom and safety are recovered,” not “all liveness properties are guaranteed.”
- For physical UAV deployment, state clearly that simulation and real-world validation remain future work.

