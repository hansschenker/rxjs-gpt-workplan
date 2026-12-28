# RxJS ideas backlog

[Return to the current workplan](README.md#where-to-resume)

The [video course](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/main/video-workplan.md) has first priority. Collect ideas here while we finish it and the five research tracks. An entry has no deadline and does not change the next session, the order of work or the completion counts.

## Ideas for later

**Review of 20–27 December 2026.** These ideas came from our RxJS discussions and the follow-ups they prompted. The references point to proposals or existing work we can build on. Where part of an idea already works, the entry describes what remains.

[Finding and learning operators](#finding-and-learning-operators) · [Observing a running workflow](#observing-a-running-workflow) · [Operator Toolbox](#operator-toolbox) · [Operator design and verification](#operator-design-and-verification) · [Functional reactive programming](#functional-reactive-programming) · [Deep Dive book and course](#deep-dive-book-and-course) · [Construction Engine and knowledge units](#construction-engine-and-knowledge-units)

### Finding and learning operators

| ID | Added | Idea | What it would help us understand | Reference |
| --- | --- | --- | --- | --- |
| IDEA-001 | 2026-12-27 | Link examples in the third column of the RxJS Vocabulary table to runnable experiments. | With inputs 1–10, compare `bufferCount(5, 2)` with `bufferCount(5, 5)`. The second batch starts at 3 in the first case and at 6 in the second. | [Family · Strategy · Parameter table](https://github.com/hansschenker/rxjs-vocabulary/blob/main/family-strategy-parameter/RxJS-Family-Strategy-Parameter.html#L125-L127) |
| IDEA-002 | 2026-12-27 | Extend the Decision Tree to cover more operators, starting with `expand` and `bufferToggle`. | Can a page supply the address of the next page? Can two groups stay open at once? Each answer should lead to a runnable example. | [Tree coverage](https://github.com/hansschenker/rxjs-decision-tree/blob/17bddd4d8e6c3857633052f842d47c8a4a512ca1/README.md?plain=1#L11-L20) |
| IDEA-003 | 2026-12-27 | Check the 55 Strategy–Parameter mappings against the RxJS 7.8.2 overloads. | For `bufferTime`, vary the opening interval and maximum size separately. Record which change starts a Batch and which closes it. | [Table scope](https://github.com/hansschenker/rxjs-vocabulary/blob/c8e8f589cbe43d83e65f9f3d5c95ade2953753ba/family-strategy-parameter/README.md?plain=1#L68-L72) · [55 strategies](https://github.com/hansschenker/rxjs-vocabulary/blob/c8e8f589cbe43d83e65f9f3d5c95ade2953753ba/README.md?plain=1#L36-L40) |
| IDEA-004 | 2026-12-27 | Choose 10–15 core Essential Statements and test how well they help learners reason. | Group statements by fundamentals, architecture, behavior and teaching. Ask a learner to recall one, explain it and predict a new example. | [Essential Statements](https://github.com/hansschenker/rxjs-cse-glossary/blob/15e36b32c2ae84525101689b85827c84b50e07bd/ESSENTIAL-STATEMENTS.md) |

### Observing a running workflow

| ID | Added | Idea | What it would help us understand | Reference |
| --- | --- | --- | --- | --- |
| IDEA-005 | 2026-12-27 | Continue RxJS Fiddle with FID-04 through FID-06 after verifying the first three milestones. | Connect twice to one Observable. Give each execution its own ID, identify what `lift` misses and check that tracing preserves notification order. | [Fiddle roadmap](https://github.com/hansschenker/rxjs-fiddle/blob/320e9abcebab6928898d151355f4fca0ed53fdd7/ROADMAP.md?plain=1#L9-L15) |
| IDEA-006 | 2026-12-27 | Link the dependency graph to a timeline and distinguish data paths from control paths. | Select `takeUntil` and follow the stop signal to the connection it closes. Keep control values out of the displayed output. | [Graph and timeline](https://github.com/hansschenker/rxjs-fiddle/blob/320e9abcebab6928898d151355f4fca0ed53fdd7/research/herman-banken-thesis-inspirations.md?plain=1#L11-L17) |
| IDEA-007 | 2026-12-27 | Record a watchpoint without pausing the producer. | Save a short trace around a cancellation. Replay the recorded events without reconnecting to the live source. | [Observation ideas](https://github.com/hansschenker/rxjs-fiddle/blob/320e9abcebab6928898d151355f4fca0ed53fdd7/research/herman-banken-thesis-inspirations.md?plain=1#L18-L20) |
| IDEA-008 | 2026-12-27 | Make the semantic debugger explain a `switchMap` cancellation from recorded evidence. | Link the cancelled Branch to the input event and the reviewed operator rule. If the cause was never recorded, show it as unknown. | [Debugger design](https://github.com/hansschenker/rxjs-debugger-782/blob/05e1b68ec3259c237b0c29df2a4d7d841237c5a4/docs/design.md?plain=1#L90-L100) |

### Operator Toolbox

| ID | Added | Idea | What it would help us understand | Reference |
| --- | --- | --- | --- | --- |
| IDEA-009 | 2026-12-27 | Add explanations and repeatable runtime tests for the three custom operators. | For inputs 1 through 8 and for `[1, 3]`, compare the Builder, handwritten code and exported TypeScript. Check values, timing, completion and teardown. | [Three operators](https://github.com/hansschenker/rxjs-operator-toolbox/blob/cfc8fbdf5ccad35aa717185b98cbf3151e4ce71f/src/custom-operators.ts#L6-L13) · [Compile checks](https://github.com/hansschenker/rxjs-operator-toolbox/blob/cfc8fbdf5ccad35aa717185b98cbf3151e4ce71f/numeric.test.mjs#L97-L117) |
| IDEA-010 | 2026-12-27 | Turn the five-ball animation into a guided stop-and-restart exercise. | Predict which balls start in sequence, together or staggered. Stop midway, check pending starts, then repeat with reduced motion. | [Animation controls](https://github.com/hansschenker/rxjs-operator-toolbox/blob/cfc8fbdf5ccad35aa717185b98cbf3151e4ce71f/web-animations/README.md?plain=1#L5-L18) |
| IDEA-011 | 2026-12-27 | Show the first stage where two pipelines disagree. | Compare taking three even numbers with finding evens among the first three. Highlight what happens to 1 at 100 ms without adding a subscription. | [Debugging](https://github.com/hansschenker/rxjs-operator-toolbox/blob/cfc8fbdf5ccad35aa717185b98cbf3151e4ce71f/debugging/README.md) |
| IDEA-012 | 2026-12-27 | Show Branch start times, queue positions and reasons for closing in the Toolbox. | Start searches A and B at 0 and 100 ms. Each needs 250 ms. Show A closing at 100 ms with `switchMap`, then compare queueing B with ignoring it. | [Tracing](https://github.com/hansschenker/rxjs-operator-toolbox/blob/cfc8fbdf5ccad35aa717185b98cbf3151e4ce71f/tracing/README.md) · [CF-20](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-20.md?plain=1#L189-L193) |
| IDEA-013 | 2026-12-27 | Compare recovery inside a search Branch with recovery around the entire search. | Fail A before B arrives. Move `catchError` inside and outside `switchMap`. Check whether B runs and whether cancellation stops a pending retry. | [Recovery strategies](https://github.com/hansschenker/rxjs-operator-toolbox/blob/cfc8fbdf5ccad35aa717185b98cbf3151e4ce71f/error-handling-strategies/README.md?plain=1#L5-L13) |
| IDEA-014 | 2026-12-27 | Link V03, V04 and T14 in a “Finish the total” exercise. | After 2 and 3, send Stop. Move `takeUntil` across `reduce`. One display prints 5. The other completes without a value. | [Finish experiment](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-20.md?plain=1#L92-L105) · [Toolbox proposal](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-20.md?plain=1#L187-L193) |
| IDEA-015 | 2026-12-27 | Test whether crate counts and bicycle returns both need a reusable `sumPerBatch(n)`. | Group 1–5 in pairs. Both uses should produce 3 and 7. Only normal completion should release the final 5. | [Short Batch](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-20.md?plain=1#L150-L158) |
| IDEA-016 | 2026-12-27 | Try `foldWith`, `scanWith` and `foldMap` as reusable Toolbox compositions. | Use one addition rule and a starting value for a live display and a final report. Try empty input and a source that never completes. | [Existing folds](https://github.com/hansschenker/rxjs-operator-toolbox/blob/cfc8fbdf5ccad35aa717185b98cbf3151e4ce71f/src/intention-examples.ts#L41-L57) |
| IDEA-017 | 2026-12-27 | Compare exclusive and inclusive `takeWhile` with the same type guard in the Builder. | On `["A", 7]`, show which version also sends 7 and why only the exclusive version can promise strings. | [RD-06 selection](https://github.com/hansschenker/rxjs-operator-redesign/blob/a07d74e9720cb25f4ef24a0fec6a5764825c5827/research/RD-06-FAMILY-STRATEGY-PARAMETER-AND-INVARIANTS.md?plain=1#L332-L336) |
| IDEA-018 | 2026-12-27 | Bring the offline Batch and Chunk size and stride controls into the Toolbox. | For four inputs with size and stride both 2, show two completed Batches and a third, empty Chunk. Then vary the stride. | [RD-06 comparison](https://github.com/hansschenker/rxjs-operator-redesign/blob/a07d74e9720cb25f4ef24a0fec6a5764825c5827/research/RD-06-FAMILY-STRATEGY-PARAMETER-AND-INVARIANTS.md?plain=1#L162-L168) |

### Operator design and verification

| ID | Added | Idea | What it would help us understand | Reference |
| --- | --- | --- | --- | --- |
| IDEA-019 | 2026-12-27 | Give the legacy `shareD('refCount')` policy a type that requires a connectable source. | Have TypeScript reject a plain Observable before it can fail at runtime. Check a valid connection through the last reader’s departure. | [Type gap](https://github.com/hansschenker/rxjs-operator-redesign/blob/a07d74e9720cb25f4ef24a0fec6a5764825c5827/research/RD-06-FAMILY-STRATEGY-PARAMETER-AND-INVARIANTS.md?plain=1#L216-L220) |
| IDEA-020 | 2026-12-27 | Let a caller supply a typed Take policy without editing the core. | Run two independent connections with the same policy. Check which boundary value gets through and who releases the source. | [Open policy sketch](https://github.com/hansschenker/rxjs-operator-redesign/blob/a07d74e9720cb25f4ef24a0fec6a5764825c5827/docs/DESIGN-PHILOSOPHY.md?plain=1#L24-L46) |
| IDEA-021 | 2026-12-27 | Extend RD-06 property tests beyond the 12 families already covered. | Try F16, keyed grouping. Predict which keys open groups and when the groups close, then check those predictions against RxJS 7.8.2. | [Coverage](https://github.com/hansschenker/rxjs-operator-redesign/blob/a07d74e9720cb25f4ef24a0fec6a5764825c5827/README.md?plain=1#L75-L89) · [F16](https://github.com/hansschenker/rxjs-operator-redesign/blob/a07d74e9720cb25f4ef24a0fec6a5764825c5827/research/RD-04-FUNDAMENTAL-FAMILIES.md?plain=1#L244-L250) |
| IDEA-022 | 2026-12-27 | Generate an executable reference model from structured operator rules. | Start with one selection rule. Compare its predictions with handwritten tests and RxJS. Change one boundary to see whether the checks detect it. | [Specification limits](https://github.com/hansschenker/rxjs-operator-specs/blob/d07e9e89e6bece29003186f533e8c98ae271d6ad/docs/VERIFICATION.md?plain=1#L26-L31) |

### Functional reactive programming

| ID | Added | Idea | What it would help us understand | Reference |
| --- | --- | --- | --- | --- |
| IDEA-023 | 2026-12-27 | Add and remove players while a team display is running. | Connect a Branch for A and one for B. Remove A while its source is still live. Verify that B continues until the display closes. | [Dynamic Branches](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-21.md?plain=1#L495-L508) |
| IDEA-024 | 2026-12-27 | Estimate velocity from position samples taken at irregular times. | Compare equal movements over unequal durations. Define what happens at the first sample and when two timestamps coincide, then compare with `integral`. | [Elapsed time](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-21.md?plain=1#L218-L243) |
| IDEA-025 | 2026-12-27 | Compare ordinary `merge` with an explicit rule for combining events in one logical step. | Deliver a move and a click in both orders at the same clock time. Specify the step boundary and which position the click should capture. | [Event ordering](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-23.md?plain=1#L103-L124) · [Shared readings](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-21.md?plain=1#L561-L579) |
| IDEA-026 | 2026-12-27 | Test whether six event operations, memory and feedback can express a range of FRP behaviors. | Use `map`, `filter`, `merge`, `coalesce`, `snapshot` and `switchS` with `hold` and feedback. Start with a counter. Which timing or lifetime rules are still needed? | [Minimal operations](https://github.com/hansschenker/rxjs-minimal/blob/f18247bc705d6c10e439af94b02d5f7c9e4ced1b/docs/ROADMAP.md?plain=1#L5-L9) |
| IDEA-027 | 2026-12-27 | Compare Elerea and RxJS with an original paddle-and-ball exercise based on the World and Engine example. | Add collisions, scoring and a stop condition in small steps. Replay the same inputs with a virtual clock and check that the display and tests agree. | [Elerea and the RxJS model](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-22.md?plain=1#L118-L135) |

### Deep Dive book and course

| ID | Added | Idea | What it would help us understand | Reference |
| --- | --- | --- | --- | --- |
| IDEA-028 | 2026-12-27 | Develop “From folds to RxJS” as Chapter 5 and a companion lesson. | Start with eight bikes and changes of +3, −2 and +1. Compare the running counts with the final total. What happens if the station never closes? | [Chapter plan](https://github.com/hansschenker/rxjs-deep-dive-book-gpt/blob/be522516a2a4fcac91d75aa4900fbc3125e3a1b1/journey.md?plain=1#L26-L28) |
| IDEA-029 | 2026-12-27 | Use the existing Observable class diagram and responsibilities guide in both the book and the course. | Follow one value from producer to observer, then trace cancellation back to the resource that gets released. | [Connection lesson](https://github.com/hansschenker/rxjs-deep-dive-book-gpt/blob/be522516a2a4fcac91d75aa4900fbc3125e3a1b1/journey.md?plain=1#L34-L36) · [Protocol](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-16.md?plain=1#L159-L177) |
| IDEA-030 | 2026-12-27 | Extend the Mouse Drag lesson to handle loss of focus before mouse release. | Move to B, lose focus, move to C, then press again and move to D. Check that only B and D reach the display. | [Current drag rule](https://github.com/hansschenker/rxjs-deep-dive-book-gpt/blob/be522516a2a4fcac91d75aa4900fbc3125e3a1b1/src/podcast.ts#L7-L20) |
| IDEA-031 | 2026-12-27 | Compare fixed batches of five with five concurrent lookups in the seven-request lab. | Disconnect at 250 ms. Did request six wait for the slowest member of the batch or start when the first slot opened? | [Batch timing](https://github.com/hansschenker/rxjs-deep-dive-book-gpt/blob/be522516a2a4fcac91d75aa4900fbc3125e3a1b1/test/coordination.test.mjs#L85-L103) |
| IDEA-032 | 2026-12-27 | Add a clear-on-refresh option beside the existing replay behavior. | Refresh at 15 ms and connect a display at 18 ms. It should see either the two old results or an empty list before the new result arrives at 25 ms. | [Current replay test](https://github.com/hansschenker/rxjs-deep-dive-book-gpt/blob/be522516a2a4fcac91d75aa4900fbc3125e3a1b1/test/pagination.test.mjs#L101-L110) |
| IDEA-033 | 2026-12-27 | Combine autocomplete, pagination and recovery in one station finder. | Share each page request between the list and count. Replace a search while a page is loading, then check that a failed page leaves the next query usable. | [Application proposal](https://github.com/hansschenker/rxjs-examples/blob/7f03671b43c2fe8985481342d33f9c407060ee6d/README.md?plain=1#L104-L108) |
| IDEA-034 | 2026-12-27 | Give the offline Ticket Lab and Trace Lab direct browser links alongside the Motion Lab. | Open each experiment from its lesson without downloading a file. Keep the offline copies and check that the same controls produce the same traces. | [Ticket Lab](https://github.com/hansschenker/rxjs-deep-dive-course-gpt/blob/a99da41e8b3b970f8854b5f5c73e150cb9ae70d1/README.md?plain=1#L64-L76) · [Deployment](https://github.com/hansschenker/hansschenker.github.io/blob/59f759ff42c5fe28e06aa3c15ba329e45f4b53b2/.github/workflows/pages.yml#L166-L176) |

### Construction Engine and knowledge units

| ID | Added | Idea | What it would help us understand | Reference |
| --- | --- | --- | --- | --- |
| IDEA-035 | 2026-12-27 | Use one workflow description for execution, explanation, visualization and verification. | Start with live search. Trace “only the latest” from the learner’s wording to the selected operator, diagram and cancellation test. Keep the expected trace independent. | [Live Search](https://github.com/hansschenker/rxjs-cse/blob/1917fcfdc3d73f1b8442b2a5cc4932a5b431b620/examples/live-search.md?plain=1#L103-L113) · [Workflow plan](https://github.com/hansschenker/rxjs-deep-dive-book-gpt/blob/be522516a2a4fcac91d75aa4900fbc3125e3a1b1/journey.md?plain=1#L108-L118) |
| IDEA-036 | 2026-12-27 | Have the Construction Engine check when a proposed pipeline change is safe. | Move `take(1)` across a delay. If one display still sees A at 30 ms, can a second display tell the difference? Check both displays and the shared reader. | [CF-28 decision](https://github.com/hansschenker/rxjs-cf/blob/6b2a68c6c19e9edc4b8485d506e540aa62da72be/docs/CF-28.md?plain=1#L217-L231) |
| IDEA-037 | 2026-12-27 | Pair machine records with teaching cards for the 13 remaining source and static APIs in SRC-05 through SRC-07. | Start with `race`, `partition`, `onErrorResumeNext`, `connectable` and `throwError`. Verify each root export independently of any similarly named pipeable operator. | [Source plan](https://github.com/hansschenker/rxjs-rag/blob/adf3cc50a8c3719ce2932fe2782fbc39ec39eac6/docs/operator-implementation-plan.md?plain=1#L103-L119) · [Teaching cards](https://github.com/hansschenker/rxjs-rku/blob/d006e28d09589f9659de8fc85db65569bb7e1795/README.md?plain=1#L19-L25) |

## Adding an idea

1. Check the workplan and this list first. If the idea is already here, add any useful detail or reference to its row.
2. Add a row under the closest topic. Use the next unused ID across all topics and the date added. Keep existing IDs when moving a row.
3. Describe the idea in one sentence, give a concrete example of its benefit and link a relevant source when available.

```markdown
| IDEA-NNN | YYYY-MM-DD | What could we try? | What could a learner see or do? | [Reference](URL) |
```

## After the current workplan is complete

Once every row in [Where to resume](README.md#where-to-resume) is marked **Yes** with supporting evidence, review the ideas together. Check what has already been done, choose which ideas belong in the next workplan and keep the rest here. Record each decision against the original ID and link any new workplan item.
