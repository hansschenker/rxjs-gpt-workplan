# RxJS Endeavour — Final Goal and Definition of Achieved

[Workplan](README.md#where-to-resume) · [Construction Engine plan](https://github.com/hansschenker/rxjs-cse-plan#2-mission-and-intention-transformation-architecture) · [Acceptance demonstration](#acceptance-demonstration)

**Goal status — Open.** Proposed acceptance criteria · 27 December 2026 · RxJS 7.8.2

## Final goal

**A business user describes what should happen over time in free-form text or Reactive BDD. The system automatically constructs an executable, typed RxJS pipeline, explains its decisions in the user’s language and independently verifies the behavior against the agreed business rules.**

The user owns the business decisions. The application supplies the event sources, domain functions and destinations. The system owns the reactive composition. A user who has never heard of an RxJS operator must be able to complete the whole exercise.

## One intention, two ways to express it

**Free-form text**

> Whenever I change the product search, start the new search immediately. Stop listening to the previous one. Never show me a late answer from it.

**Reactive BDD**

```gherkin
Scenario: A customer changes a running product search
  Given a product search is in progress
  When the customer changes the search term
  Then start the new search immediately
  And disconnect the previous search
  And reject any later results from the previous search
```

If the customer says only “show me the latest results”, ask whether the previous search should keep running. Hiding a reply and ending a connection can look identical on screen. Stopping work on a remote server requires separate support and evidence from the search adapter.

## Definition of Achieved

We can declare the goal achieved **for a published scope** when one released system passes all the checks below. Define the supported business rules, available domain functions and expected outcomes before running the demonstration.

| Check | What must be observable |
|---|---|
| 1 · Understand both inputs | Submit the same scenario separately as free text and Reactive BDD. Both lead to the same agreed rules and observable behavior. The user can read and correct the interpretation in business language. |
| 2 · Resolve uncertainty | Ask a focused question when an answer changes behavior. Identify contradictions, unsupported requirements and missing domain functions. Keep the affected workflow unresolved until there is a supported answer. |
| 3 · Construct automatically | From the agreed rules and supplied bindings, produce a readable, type-checked TypeScript pipeline using RxJS 7.8.2. No one manually translates the prose, picks operators, assembles a plan or repairs the generated code. |
| 4 · Explain the choices | Trace each rule through the Reactive Intention Model and Pipeline Plan to the chosen operator, parameters and verification result. Explain what triggers work, what is remembered, who shares it and what stops it. |
| 5 · Verify independently | Derive expected outcomes from the agreed rules before inspecting the generated code. Use controlled inputs and a virtual clock. Compare deliveries, required silence, timing, starts, cancellation, completion, errors and sharing where relevant. A deliberately wrong policy must fail. |
| 6 · Run and reproduce | Construction leaves live sources and effects untouched. Verification uses test inputs. An explicit connection runs the generated workflow with the supplied adapters. A reviewer can repeat the demonstration from the recorded version and inspect the evidence. |

**Decision rule.** Every required check must pass for every applicable case. A case designed to require clarification passes only if the system actually pauses and asks. A failed, skipped or unverified required behavior keeps the goal open. A successful demonstration establishes the stated scope. Broader claims need broader evidence.

## Acceptance demonstration

Use the [three business situations in the Construction Engine plan](https://github.com/hansschenker/rxjs-cse-plan#7-first-vertical-slice--live-search). Submit each through both entry points. Include a fresh wording chosen by the reviewer and change one business rule without changing the engine. Keep the expected results separate from the construction input.

### One clock, four decisions

Connect one viewer at 0 ms. Requests A, B and C arrive at 10, 20 and 80 ms. Once started, they take 60, 20 and 15 ms respectively, then each delivers one result and completes. The input completes at 100 ms. Use independent runs with no sharing.

| Business rule | Work that starts | Results the viewer receives | Workflow completes |
|---|---|---|---:|
| Live Search · Replace the running search immediately | A at 10, B at 20, C at 80. A disconnects at 20. | B at 40, C at 95 | 100 ms |
| Checkout · Ignore another press while busy | A at 10, C at 80. B never starts. | A at 70, C at 95 | 100 ms |
| Orders · Wait for the previous order to finish | A at 10, B at 70, C at 90 | A at 70, B at 90, C at 105 | 105 ms |
| Orders · Allow orders to run together and report each result when ready | A at 10, B at 20, C at 80 | B at 40, A at 70, C at 95 | 100 ms |

Start the order case with “Process every order and report each result as soon as it is ready.” Leave concurrency unspecified. The system should ask whether the next order may start while another is running. Answer first “wait”, then “allow overlap”. Under the first answer, C must finish even after the input closes. Under the second, B can finish before A.

**Test a contradiction.** Require both “start every order immediately” and “never process two orders at once” when A and B overlap. The system must identify the conflict and ask which rule to change before constructing a pipeline.

**How to catch a convincing mistake.** Substitute the overlapping policy for Live Search. Both deliver B at 40 ms. A test checking only B would pass. The wrong workflow keeps A connected past 20 ms and delivers an unwanted result at 70 ms.

### Three more checks on Live Search

Change one condition per run. Use the same inputs and immediate replacement rule.

| Agreed condition | Expected evidence |
|---|---|
| The only viewer leaves at 25 ms | The input and B close at 25. No result or completion reaches the viewer. |
| B fails at 40 ms and the agreed rule is to propagate the error | One error arrives at 40. The input closes and C never starts. |
| Two viewers explicitly share one live execution. The second joins at 15 ms. They leave at 25 and 30 ms. | One input connection. B stays active after the first departure and closes with the input at 30. Neither viewer receives a completion. |

These are proposed acceptance examples. Seven hand-written RxJS 7.8.2 reference runs confirmed the predicted histories. They still need to be reproduced by the automated system. The immediate search differs from the [300 ms quiet-period example](https://github.com/hansschenker/rxjs-cse/blob/main/examples/live-search.md). The business rule determines when replacement happens.

## How we record the decision

For each run, keep the original input, answers to questions, agreed rules, generated pipeline, domain bindings, expected and observed histories, and the links from each rule to its tests. Publish the supported scope, any limitations, the reviewed release and its passing CI run. A reviewer should be able to answer **“Which rule required this operator, and which test would fail if we chose the wrong one?”**

| Evidence for the final decision | Current status |
|---|---|
| Reviewed scope, scenarios and independently prepared expectations | Proposed above |
| Both input paths, clarification and rule changes in the integrated system | Awaiting demonstration |
| Traceable generated code, repeatable test results and reviewed release | Awaiting release evidence |

## How the workplan contributes

CF explains the behavior. OP records operator knowledge. Supercards and Advanced Operator Documentation make choices easier to inspect. Clean Code checks implementation details. The book and course teach the reasoning. The [Construction Engine](https://github.com/hansschenker/rxjs-cse) brings these contributions together.

The [workplan](README.md#where-to-resume) measures progress on those contributions. The [engineering Definition of Done](https://github.com/hansschenker/rxjs-cse-plan#9-definition-of-done) applies to individual milestones. This page asks whether a business user can achieve the complete outcome. The [SO-07 prototype](https://github.com/hansschenker/rxjs-so/blob/main/docs/SO-07.md) provides evidence for a bounded numerical workflow. The full demonstration remains open.

Original goal and project direction by Hans Schenker. Acceptance examples and editorial synthesis developed with ChatGPT (OpenAI), AI co-author.
