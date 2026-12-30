# RxJS workplan

**Priority 1 · [RxJS Deep Dive video course](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/main/video-workplan.md)**  
RxJS 7.8.2 · Last updated 30 December 2026

**Next production session** · [Module 04, How Rx reached JavaScript](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/main/video-course-outline.md#module-04--how-rx-reached-javascript). Start with 04.1. Trace the mouse positions 10, 16 and 13, then release the button and check that the next move is ignored. [Modules 01–03 are ready offline](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/main/video-workplan.md#review-log) with nine captioned videos and nine tested samples. The [original web introduction](https://netxpert.ch/rxjs-deep-dive-course-gpt/) remains the one public video. Hans will test the local editions on YouTube.

**Target** · 29 December 2026 to 17 January 2027. Plan one module each calendar day, including weekends and New Year’s Day. [20-day calendar](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/main/video-workplan.md#production-calendar) · [All 60 video and sample pairs](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/main/video-course-outline.md) · [Latest production review](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/main/video-workplan.md#review-log)

The video course comes first in the weekly agenda and daily standup until all 20 modules pass review. Start production at the first unfinished local pair. Track public playback separately while uploads are pending. A missed date leaves that pair at the front. The five research tracks retain their order and completion records.

**[Video storage](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/main/video-workplan.md#browser-delivery)** · Keep videos and bundles in the [local course folder](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/main/video-workplan.md#local-course-folder), under `videos/Module-01/` through `videos/Module-20/`. Keep them outside GitHub. Arrange external playback for Lesson 00 before retiring its existing copy. Track production and publication separately while hosting is pending.

**First research session after the course** · [CF-11](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-11.md), [CF-12](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-12.md) and [CF-13](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-13.md), followed by a final review. [Last research review](#session-review--27-december-2026) · [Session format](#session-format)

**[Final goal and Definition of Achieved](GOAL.md)** · Open

A business user describes a scenario in free-form text or Reactive BDD. The system automatically constructs a typed RxJS pipeline, explains each decision and independently checks the behavior against the agreed rules. The [acceptance demonstration](GOAL.md#acceptance-demonstration) defines how we will know we have achieved this.

**[Ideas backlog](BACKLOG.md)** — Collect new ideas here. We’ll choose what to pursue once the course and all five research tracks are complete.

## Where to resume

| Series | Current position | Next step | Complete |
| --- | --- | --- | :---: |
| [Video course · Priority 1](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/main/video-workplan.md) | [Production review](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/main/video-workplan.md#review-log) records published videos, tested samples and accepted modules. | Prepare 04.1–04.3. Check public links for Modules 01–03 when available. | No |
| [CF · Original foundations](#conceptual-foundations) | CF-01 through CF-06 accepted within scope. | [Final acceptance record](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-SYNTHESIS.md#acceptance-record) | **Yes** |
| [CF · Extensions](#conceptual-foundations) | CF-07 through CF-10 accepted within scope. CF-11 through CF-15 await review. | Review four search policies, two apple counters and a queue of deliveries in CF-11 through CF-13. | No |
| [OP · Pipeable operator catalogue](#operator-knowledge) | All 22 sessions reviewed. All 114 public names mapped. | No further OP session is scheduled. | **Yes** |
| [OP · Behavioral verification](#operator-knowledge) | 113 of 114 names verified within scope. | Review the OP-04 exception for `sequenceEqual`. | No |
| [B · Supercards](#supercard-buckets) | B01 has 5 cards written, 0 verified. B02 through B17 are planned. | Test B01 and review the four remaining designs. | No |
| [B · Clean Code](#clean-code-batches) | B-01 through B-04 verified, covering 12 operators. | Prepare B-05 on `skip`, `skipWhile` and `skipUntil`. | No |
| [AD · Advanced Operator Documentation](#advanced-operator-documentation) | `withLatestFrom` reference complete; 0 of 20 AD pages complete. | [AD-01](https://github.com/hansschenker/rxjs-docs/blob/main/ROADMAP.md#next-session) — `combineLatestWith`. | No |

**Complete** applies to the work named in each row. Change it to **Yes** when the linked project records the required review or verification. Keep finished rows so the next session can start where the last one ended.

The two B lists use similar numbers. **B01** identifies a Supercard bucket. **B-01** identifies an implementation batch shared by RxJS Explained and Clean Code.

## Conceptual Foundations

[Chapter index](https://github.com/hansschenker/rxjs-cf) · [Original acceptance record](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-SYNTHESIS.md#acceptance-record) · [CF-01 through CF-15 synthesis](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-01-15-INSIGHTS.md)

**10 of 15 accepted in this plan.** CF-01 through CF-06 form the original agreement. CF-07 through CF-10 are accepted extensions. The count covers the fifteen chapters listed here. In this table **Complete** means the chapter has passed its conceptual review within the stated scope.

| ID | Foundation | Evidence or remaining work | Complete |
| --- | --- | --- | :---: |
| [CF-01](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-01.md) | Causality and Consistency | Accepted within scope. | Yes |
| [CF-02](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-02.md) | Reactive Composition Algebra | Accepted within scope. | Yes |
| [CF-03](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-03.md) | Global Workflow Semantics | Accepted within scope. | Yes |
| [CF-04](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-04.md) | Feedback and Control Theory | Accepted within scope. | Yes |
| [CF-05](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-05.md) | Semantic Equivalence | Accepted within scope. | Yes |
| [CF-06](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-06.md) | Semantic Correctness and Verification | [Accepted](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-06-evidence.md#final-review-and-acceptance). All 36 obligations pass. The late-viewer test detects unwanted replay. | Yes |
| [CF-07](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-07.md) | The Reactive Lifetime Model | [Accepted within scope](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-07-evidence.md). 20 tests cover activation, ownership and dependency. | Yes |
| [CF-08](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-08.md) | Reactive Responsibility Model (RRM) | [Accepted within scope](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-08-evidence.md). Eight tests cover all seven areas in a drawing tool and four ways to stop reading. | Yes |
| [CF-09](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-09.md) | Reactive Parametricity Model (RPM) | [Accepted within scope](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-09-evidence.md). Eleven tests include 1,575 comparisons of seven guarded laws and four counterexamples. | Yes |
| [CF-10](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-10.md) | Reactive Operation Model (ROM) | [Accepted within scope](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-10-evidence.md). Twelve tests cover input roles, trigger and memory, Branch lifetimes, sharing and type preservation. | Yes |
| [CF-11](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-11.md) | The Five Levels of Reactive Computation | Compare the four search policies. Check when each request starts and ends, including cancellation at 35 ms. | No |
| [CF-12](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-12.md) | The Discrete Mathematical Foundations of Reactive Computation | Compare both counters at 100 ms, then check cancellation at 200 ms and failure at 300 ms. | No |
| [CF-13](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-13.md) | The Fundamental Dimensions of Computation | Introduce a fourth apple while three are travelling. Check its start time and cancellation while queued. | No |
| [CF-14](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-14.md) | First-Class Functions and First-Class Event Sources | Examples available. Independent review pending. | No |
| [CF-15](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-15.md) | The Five Dimensions of Reactive Computation | Apple Conveyor and Live Search examples available. Independent review pending. | No |

## Operator knowledge

[Session plan](https://github.com/hansschenker/rxjs-rag/blob/main/docs/operator-implementation-plan.md) · [Verification records](https://github.com/hansschenker/rxjs-rag/blob/main/docs/operator-implementation-plan.json) · [Operator cards](https://github.com/hansschenker/rxjs-rku/blob/main/cards/README.md) · [Final test run](https://github.com/hansschenker/rxjs-rag/actions/runs/49118689556)

All 114 pipeable names have been reviewed. They map to [110 canonical records](https://github.com/hansschenker/rxjs-rag/blob/main/knowledge/rkus.json) and four aliases. The six starting names count once. OP-22 revisited `scan` and `reduce` and added three new names.

**One verification exception remains.** In [OP-04](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-04.md#known-implementation-discrepancy--sequenceequal), RxJS 7.8.2 can return `true` for unequal sequences when the longer input finishes last with unmatched values waiting. The [regression test](https://github.com/hansschenker/rxjs-rag/blob/main/test/reactive.test.ts) reproduces that result. The project excludes it from the verified count.

For the next review, compare both completion orders and check when the [`sequenceEqual` card](https://github.com/hansschenker/rxjs-rku/blob/main/cards/sequenceEqual.md) requires an independent length check.

<details>
<summary>Show the six starting names and all 22 OP sessions</summary>

**Complete** in this table requires review and scoped verification of every name in the row. Counts cover new names only.

| Session | Pipeable names | Reviewed | Verified | Complete |
| --- | --- | ---: | ---: | :---: |
| [Baseline](https://github.com/hansschenker/rxjs-rag/blob/main/docs/operator-implementation-plan.md) | `mergeMap`, `switchMap`, `concatMap`, `exhaustMap`, `scan`, `reduce` | 6/6 | 6/6 | Yes |
| [OP-01](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-01.md) | `map`, `filter`, `tap`, `ignoreElements`, `finalize` | 5/5 | 5/5 | Yes |
| [OP-02](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-02.md) | `take`, `takeLast`, `takeUntil`, `takeWhile`, `first` | 5/5 | 5/5 | Yes |
| [OP-03](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-03.md) | `skip`, `skipLast`, `skipUntil`, `skipWhile`, `elementAt` | 5/5 | 5/5 | Yes |
| [OP-04](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-04.md) | `distinct`, `distinctUntilChanged`, `distinctUntilKeyChanged`, `pairwise`, `sequenceEqual` | 5/5 | 4/5 | **No** |
| [OP-05](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-05.md) | `find`, `findIndex`, `last`, `single`, `isEmpty` | 5/5 | 5/5 | Yes |
| [OP-06](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-06.md) | `count`, `min`, `max`, `every`, `toArray` | 5/5 | 5/5 | Yes |
| [OP-07](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-07.md) | `defaultIfEmpty`, `throwIfEmpty`, `startWith`, `endWith`, `timeout` | 5/5 | 5/5 | Yes |
| [OP-08](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-08.md) | `mergeAll`, `switchAll`, `concatAll`, `exhaustAll`, `combineLatestAll` | 5/5 | 5/5 | Yes |
| [OP-09](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-09.md) | `combineLatestWith`, `withLatestFrom`, `zipWith`, `mergeWith`, `concatWith` | 5/5 | 5/5 | Yes |
| [OP-10](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-10.md) | `mergeScan`, `switchScan`, `expand`, `groupBy`, `zipAll` | 5/5 | 5/5 | Yes |
| [OP-11](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-11.md) | `buffer`, `bufferCount`, `bufferTime`, `bufferToggle`, `bufferWhen` | 5/5 | 5/5 | Yes |
| [OP-12](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-12.md) | `window`, `windowCount`, `windowTime`, `windowToggle`, `windowWhen` | 5/5 | 5/5 | Yes |
| [OP-13](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-13.md) | `debounce`, `debounceTime`, `throttle`, `throttleTime`, `audit` | 5/5 | 5/5 | Yes |
| [OP-14](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-14.md) | `auditTime`, `sample`, `sampleTime`, `delay`, `delayWhen` | 5/5 | 5/5 | Yes |
| [OP-15](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-15.md) | `timeInterval`, `timestamp`, `observeOn`, `subscribeOn`, `raceWith` | 5/5 | 5/5 | Yes |
| [OP-16](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-16.md) | `catchError`, `retry`, `repeat`, `onErrorResumeNextWith`, `retryWhen` | 5/5 | 5/5 | Yes |
| [OP-17](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-17.md) | `share`, `shareReplay`, `connect`, `materialize`, `dematerialize` | 5/5 | 5/5 | Yes |
| [OP-18](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-18.md) | `mapTo`, `pluck`, `concatMapTo`, `mergeMapTo`, `switchMapTo` | 5/5 | 5/5 | Yes |
| [OP-19](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-19.md) | `combineAll`, `exhaust`, `flatMap`, `repeatWhen`, `timeoutWith` | 5/5 | 5/5 | Yes |
| [OP-20](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-20.md) | `multicast`, `publish`, `publishBehavior`, `publishLast`, `publishReplay` | 5/5 | 5/5 | Yes |
| [OP-21](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-21.md) | `combineLatest`, `concat`, `merge`, `race`, `zip` | 5/5 | 5/5 | Yes |
| [OP-22](https://github.com/hansschenker/rxjs-rag/blob/main/docs/OP-22.md) | `refCount`, `onErrorResumeNext`, `partition` | 3/3 | 3/3 | Yes |
| **Total** | **114 distinct names** | **114/114** | **113/114** | **No** |

The [API index](https://github.com/hansschenker/rxjs-rag/blob/main/knowledge/api-index.json) still labels `mergeMap`, `switchMap`, `concatMap` and `exhaustMap` as `unclassified` at both entry points. Their OP records are verified. Check those eight API labels separately when updating the index.

</details>

## Supercard buckets

[Production roadmap](https://github.com/hansschenker/rxjs-operator-supercard) · [Card inventory](https://github.com/hansschenker/rxjs-operator-supercard/blob/main/manifest/operators.json)

**B01 remains open.** All five cards are written. Run the [behavioral tests](https://github.com/hansschenker/rxjs-operator-supercard/blob/main/package.json) for all five and review the four designs awaiting approval. The next bucket, B02, covers `scan`, `pairwise`, `distinct`, `distinctUntilChanged` and `distinctUntilKeyChanged`.

| Item | Card | Design | Runtime tests | Complete |
| --- | --- | --- | --- | :---: |
| B01.1 | [`map`](https://github.com/hansschenker/rxjs-operator-supercard/blob/main/cards/B01-projection-selection/map/README.md) | Approved | Pending | No |
| B01.2 | [`filter`](https://github.com/hansschenker/rxjs-operator-supercard/blob/main/cards/B01-projection-selection/filter/README.md) | Pending | Pending | No |
| B01.3 | [`partition`](https://github.com/hansschenker/rxjs-operator-supercard/blob/main/cards/B01-projection-selection/partition/README.md) | Pending | Pending | No |
| B01.4 | [`mapTo`](https://github.com/hansschenker/rxjs-operator-supercard/blob/main/cards/B01-projection-selection/mapTo/README.md) | Pending | Pending | No |
| B01.5 | [`pluck`](https://github.com/hansschenker/rxjs-operator-supercard/blob/main/cards/B01-projection-selection/pluck/README.md) | Pending | Pending | No |

<details>
<summary>Show all 17 Supercard buckets</summary>

The inventory counts cards by operator source file. The `onErrorResumeNextWith` card also covers the legacy pipeable alias `onErrorResumeNext`. That accounts for the difference between 113 cards and 114 OP names.

| Bucket | Behavior | Written | Verified | Complete |
| --- | --- | ---: | ---: | :---: |
| B01 | Projection and selection | 5/5 | 0/5 | No |
| B02 | State and history | 0/5 | 0/5 | No |
| B03 | Take and skip | 0/8 | 0/8 | No |
| B04 | Search and quantification | 0/9 | 0/9 | No |
| B05 | Reduction and aggregation | 0/5 | 0/5 | No |
| B06 | Sequence construction and combination | 0/6 | 0/6 | No |
| B07 | Multi-source coordination | 0/7 | 0/7 | No |
| B08 | Flattening — merge and concat | 0/7 | 0/7 | No |
| B09 | Flattening — switch and exhaust | 0/6 | 0/6 | No |
| B10 | Higher-order coordination and recursion | 0/6 | 0/6 | No |
| B11 | Time-based gating and sampling | 0/8 | 0/8 | No |
| B12 | Time shifting, scheduling and measurement | 0/6 | 0/6 | No |
| B13 | Buffering | 0/5 | 0/5 | No |
| B14 | Windowing and grouping | 0/6 | 0/6 | No |
| B15 | Lifetime, recovery and repetition | 0/10 | 0/10 | No |
| B16 | Connection and sharing | 0/9 | 0/9 | No |
| B17 | Observation and protocol | 0/5 | 0/5 | No |
| **Total** | **17 buckets** | **5/113** | **0/113** | **No** |

</details>

## Clean Code batches

[RxJS Explained](https://github.com/hansschenker/rxjs-explained) · [RxJS Clean Code](https://github.com/hansschenker/rxjs-clean-code) · [Batch reports](https://github.com/hansschenker/rxjs-clean-code#collaboration-with-rxjs-explained)

**B-05 is the next proposed batch.** Compare three ways to start passing values. `skip` drops a fixed count, `skipWhile` passes the first value that fails the predicate and all later values, and `skipUntil` opens when its control source emits. Then implement each operator and check its values, subscription lifetime and cancellation against RxJS 7.8.2.

| Batch | Operators | Evidence or next step | Complete |
| --- | --- | --- | :---: |
| [B-01](https://github.com/hansschenker/rxjs-clean-code/blob/main/docs/CC-02-operator-batch-01.md) | `map`, `filter`, `tap` | 30 tests passed | Yes |
| [B-02](https://github.com/hansschenker/rxjs-clean-code/blob/main/docs/CC-02-operator-batch-02.md) | `mapTo`, `pluck`, `pairwise` | 57 tests passed | Yes |
| [B-03](https://github.com/hansschenker/rxjs-clean-code/blob/main/docs/CC-02-operator-batch-03.md) | `distinct`, `distinctUntilChanged`, `distinctUntilKeyChanged` | 103 tests passed | Yes |
| [B-04](https://github.com/hansschenker/rxjs-clean-code/blob/main/docs/CC-02-operator-batch-04.md) | `take`, `takeWhile`, `takeUntil` | 150 tests passed | Yes |
| [B-05](https://github.com/hansschenker/rxjs-clean-code/blob/main/docs/CC-02-operator-batch-04.md#batch-outcome) | `skip`, `skipWhile`, `skipUntil` | Proposed. Start with the explanations. | No |

The test counts are cumulative. Four batches cover 12 verified operators. Add later batches as their scope is agreed.

## Advanced Operator Documentation

[AD-01–AD-20 roadmap](https://github.com/hansschenker/rxjs-docs/blob/main/ROADMAP.md) · [Common operator template](https://github.com/hansschenker/rxjs-docs/blob/main/templates/operator.md) · [Completed reference: withLatestFrom](https://github.com/hansschenker/rxjs-docs/blob/main/operators/withLatestFrom.md) · [A4 print validator](https://github.com/hansschenker/rxjs-docs/blob/main/scripts/print_operator.py)

**0 of 20 AD pages complete according to the roadmap.** The completed `withLatestFrom` reference is the baseline, not an AD milestone. **Next AD session: AD-01 — `combineLatestWith`.** Compare its trigger policy with `withLatestFrom`: after readiness, any input can trigger the former, while only the primary input triggers the latter. Their tuple output types alone cannot reveal this behavior.

**One operator. One mental model. One A4 page.** The common template makes operators comparable by keeping the same ten behavior dimensions in the same order:

1. Intention
2. Family / topology
3. Type (succinct Operator Type Notation)
4. Parameters
5. Trigger / time
6. Selection / cardinality
7. State
8. Output
9. Termination
10. Lifetime / sharing

The AD series is the concise, human-facing documentation layer, distinct from the OP semantic inventory, Supercard visual design, and Clean Code implementation series. It reuses their evidence where relevant without conflating their completion statuses.

### Six semantic groups

| Range | Semantic group |
| --- | --- |
| AD-01–AD-04 | Source Coordination |
| AD-05–AD-08 | Higher-Order Computation |
| AD-09–AD-10 | Reactive State & Recursion |
| AD-11–AD-14 | Temporal Gating |
| AD-15–AD-17 | Batching, Chunking & Grouping |
| AD-18–AD-20 | Recovery & Distribution |

<details>
<summary>Show all 20 AD milestones</summary>

| ID | Operator | Semantic behavior | Status | Complete |
| --- | --- | --- | --- | :---: |
| AD-01 | `combineLatestWith` | Combine latest values on any input emission after readiness | Next | No |
| AD-02 | `zipWith` | Combine values by corresponding sequence positions | Planned | No |
| AD-03 | `forkJoin` | Combine final values after all sources complete, if each emitted | Planned | No |
| AD-04 | `raceWith` | Select the first emitting source; early termination can end the race | Planned | No |
| AD-05 | `mergeMap` | Allow overlapping inner executions | Planned | No |
| AD-06 | `switchMap` | Retain only the latest inner execution | Planned | No |
| AD-07 | `concatMap` | Queue inner executions | Planned | No |
| AD-08 | `exhaustMap` | Ignore new inputs while busy | Planned | No |
| AD-09 | `mergeScan` | Accumulate state through potentially concurrent inner executions | Planned | No |
| AD-10 | `expand` | Recursively generate reactive values | Planned | No |
| AD-11 | `debounce` | Retain the latest value after a dynamically controlled quiet period | Planned | No |
| AD-12 | `throttle` | Gate values using a dynamic duration | Planned | No |
| AD-13 | `audit` | Emit the latest value when a dynamic duration emits | Planned | No |
| AD-14 | `sample` | Select the latest new value on an external trigger | Planned | No |
| AD-15 | `bufferToggle` | Collect values into dynamically opened and closed batches | Planned | No |
| AD-16 | `windowToggle` | Distribute values into dynamically opened and closed chunks | Planned | No |
| AD-17 | `groupBy` | Partition values into keyed Observables | Planned | No |
| AD-18 | `retry` | Reconnect after an error, subject to its retry policy | Planned | No |
| AD-19 | `share` | Share an execution through a configurable connection policy | Planned | No |
| AD-20 | `shareReplay` | Share an execution and replay retained values | Planned | No |
| **Total** | **20 operators** | | **0/20 complete** | **No** |

</details>

### AD definition of done

- Ten concise behavior statements in the common order, including compact type notation.
- One focused marble diagram and one minimal, explicitly typed TypeScript example with meaningful output.
- Essential boundary conditions and a comparison with a closely related operator.
- Verify the behavior against the pinned RxJS 7.8.2 implementation and relevant tests; distinguish executed tests from expected properties.
- Use the print validator to check that the rendered documentation occupies exactly one A4 page.
- Commit the Markdown page in [rxjs-docs](https://github.com/hansschenker/rxjs-docs), link the evidence and update the original AD roadmap and this workplan.

The roadmap specifies **one operator per session**, originally aiming for one per day with adaptable pace. Preserve that cadence as an exception to the general three-item research-session format. Follow Intuition → Specification → Verification → Final Review for each AD page. The AD roadmap remains the authority for its status.

## Session format

**Video course** · One module per session. Each video is followed by a runnable TypeScript sample. Follow Intuition → Specification → Verification. Apply the [session checklist](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/main/video-workplan.md#session-checklist), review playback and English captions, run the sample tests and record the next open pair. Mark the video course complete when all 60 pairs are published, the final index has been checked and all 20 module reviews are recorded. Then resume CF-11 through CF-13.

**Research sessions** · Work on **three numbered items, then hold a final review**. For AD, follow its original one-operator-per-session roadmap and review that page before proceeding. Keep the original series IDs. Choose three consecutive items where possible. If one requires more evidence, leave it open and record what would settle it.

1. **Intuition** — explain each item with a concrete example and predict the outcome.
2. **Specification** — state the expected behavior, the assumptions and a case that would contradict it.
3. **Verification** — check each prediction independently and link the evidence in the corresponding row.

**Final review** — summarize what the three items taught us, what remains open and which items come next (three by default, one for AD). Update the date, summary and **Complete** column. Keep OP review separate from behavioral verification. Identify the project for each B item.

## Session review — 30 December 2026

### Module 03 · From pull to push at Microsoft

[Module 03](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/commit/3a08188c4b8df4ac73d4ce48b0e31a0f83ebdce4) is ready offline a day ahead of its calendar target. The three videos run for 8 min 7 s with 21 chapters and 105 English cues. All [13 new tests](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/3a08188c4b8df4ac73d4ce48b0e31a0f83ebdce4/labs/video-course/03/module.test.mts) and the 16 earlier tests passed. [Offline review](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/3a08188c4b8df4ac73d4ce48b0e31a0f83ebdce4/videos/03/README.md#local-review) covered the extracted player, English captions, eight lab settings and the rebuild from source. The MP4s and bundle remain private.

Nine of 60 videos are ready locally. One original edition is public. There are 17 more modules to produce before the target of 17 January. Continue with [04.1 · How far did the mouse move?](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/main/video-course-outline.md#module-04--how-rx-reached-javascript). Confirm public playback separately once links are available. The research priorities are unchanged.

### Module 02 · How LINQ made queries composable

[Module 02, How LINQ made queries composable](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/commit/a0ebdd556000d9172c456f3b73d98bfe543187e7) is ready offline. The three new videos run for 8 min 2.5 s with 21 chapters and 105 English cues. All [12 new checks](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/a0ebdd556000d9172c456f3b73d98bfe543187e7/labs/video-course/02/module.test.mts) and the four earlier checks passed. [Local playback review](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/a0ebdd556000d9172c456f3b73d98bfe543187e7/videos/02/README.md#local-review) covered caption controls, seeking and the three interactive examples. No video masters or bundles were added to GitHub.

After Module 02, six of 60 videos were ready locally. One original edition was public. The 17 January target still fit the 18 remaining sessions. The publication date depends on hosting and playback review. The next pair was [03.1](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/main/video-course-outline.md#module-03--from-pull-to-push-at-microsoft). Research priorities stay in place.

## Session review — 28 December 2026

The [video course outline and Module 01 samples](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/commit/028892e0ca05cbd087555dd7a37601f4a0871f91) are ready. Three of the 60 videos are ready locally. One original edition is published. All four checks for the first three samples passed. The [20-day production plan](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/main/video-workplan.md) takes priority over the research batch proposed on 27 December. No research acceptance status changed.

The first full test of the pace is Module 02 on 30 December. Check whether we can publish three new videos with their samples and English captions in one session. Use the [production review log](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/main/video-workplan.md#review-log) to revise the forecast if necessary.

## Session review — 27 December 2026

We accepted the three models within the examples and limits recorded below. The [foundation review](https://github.com/hansschenker/rxjs-cf/commit/6b2a68c6c19e9edc4b8485d506e540aa62da72be) added 31 tests to the 173 already running against RxJS 7.8.2. [GitHub Actions passed all 204](https://github.com/hansschenker/rxjs-cf/actions/runs/52045479591) with no failures or skips. Run `npm run test:cf08-10` in `rxjs-cf` to repeat this batch.

| Item | What exposed the difference? | Complete |
| --- | --- | :---: |
| [CF-08 · Responsibility](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-08-evidence.md) | A display joins at 22 ms, just after a press. At 25 ms it sees the displacement of 6 only if it shares the active drag. The last viewer leaving releases all four listeners. | Yes |
| [CF-09 · Parametricity](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-09-evidence.md) | A display can label readings before or after taking two. If it suppresses repeats instead, labeling 1 and 3 as odd first removes a delivery. The same clock and three payload forms let us check what each rule depends on. | Yes |
| [CF-10 · Operation](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-10-evidence.md) | Add a click before the first position. All three candidates deliver the right pair at 30 ms. Only `withLatestFrom` stays silent on every pointer movement. | Yes |

**What we learned.** Name the decision, vary one thing and find the moment that would expose a wrong choice. A test that checks the right value at the right time can still miss an extra delivery, a repeated calculation or a connection that should have closed.

The [Chapter 11 companion](https://github.com/hansschenker/rxjs-deep-dive-book-gpt/blob/be522516a2a4fcac91d75aa4900fbc3125e3a1b1/chapters/receipts.md) applies that lesson to a printer. Which receipts appear while nobody touches the button?

**What remains open.** The seven responsibilities guide the worked examples. Exhaustive operator classification and automatic selection remain open. The law checks cover finite schedules with explicit guards. The operation checks cover the tested overloads and subscription patterns. The other workplan series keep their previous status.

**Next three items** — Start with [CF-11](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-11.md) and record which requests actually run when searches compete. In [CF-12](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-12.md), compare complete message histories when both counters finish at three. In [CF-13](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-13.md), make a fourth trip compete for three places. Finish with a review of all three.

## Session review — 21 December 2026

This session covered two named foundations and the workplan update. The next session starts a group of three consecutive CF chapters.

| Item | Result | Complete |
| --- | --- | :---: |
| [CF-06 · Final review and acceptance](https://github.com/hansschenker/rxjs-cf/commit/fa96d018cdef373a6a65958d42aa08eea29dcf70) | A viewer who joined after the first value exposed a difference between live sharing and replay. [153 tests passed](https://github.com/hansschenker/rxjs-cf/actions/runs/50765991623). | Yes |
| [CF-07 · Reactive Lifetime Model](https://github.com/hansschenker/rxjs-cf/commit/0053668c28e57f9a19c30049ddd413165a037fc1) | Closing admission at 35 ms still lets B start at 90 ms. Ending the workflow at 35 ms prevents that start. [173 tests passed in total](https://github.com/hansschenker/rxjs-cf/actions/runs/50767224930), including 444 timing comparisons inside one test. | Yes |
| [Workplan](#where-to-resume) | Linked both decisions and recorded the three-item session format. | Yes |

**What we learned.** To verify a lifetime requirement, check who received each value and which connections remained open. An extra delivery can occur with identical upstream lifetimes. A queue can start a request after its input has closed.

**Planned at that session** — review how [CF-08](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-08.md) assigns responsibilities, which laws [CF-09](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-09.md) preserves when payloads change, and how [CF-10](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-10.md) distinguishes operations with similar types. Finish with a review of those three findings.

Maintained by Hans Schenker with ChatGPT (OpenAI).
