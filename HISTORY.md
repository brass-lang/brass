# History

Brass began in early September 2026 with a question: how could a programming language help AI models build context and reason about code more efficiently? By October 25, about 615 commits over seven weeks had brought the specification to v0.3, and on October 27 it was published.

This history follows the decisions, reviews and trials that shaped the language and its tooling, including the questions that remain open.

The author made the language decisions. AI models drafted most of the text, built the trial tooling and took part as trial subjects. The language was originally called Keel, so earlier sections and trial records retain that name.

## In brief

The design puts the facts a model needs in declarations, reducing the need to search for them or work them out from an implementation. Each function says what it needs, promises and may touch. `brass` finds those facts today; the full checker will reject edits that break them.

- **Fewer calls, less repeated context.** In the latest Sonnet trial, Brass took fewer than half as many model calls as Python and sent less than half as much text across them. The average bill was 14 to 24 percent lower.
- **More reasoning.** Sonnet used 1.4 to 1.8 times as many reasoning tokens in Brass. The working explanation is unfamiliarity; that remains to be tested.
- **Tooling matters.** Giving Python a similar tool and project map recovered most of the difference in total context in an earlier trial.

Here, Brass means the language and its tooling. Today, `brass` checks program structure, runs examples and helps models navigate the code. The full checker and a runtime are next.

## Week 1 — The report, the first review, the first trials

Work began with how a model would find its way around unfamiliar code. A broad `keelc info` query would return an index; naming one function would show its declaration, promises and callers.

The first review also settled much of the vocabulary. Authority became `access` and `allow`, promises became `before` and `after`, and a function that could fail had to say so in its return type.

v0.2 was meant to establish the language's essentials. The checker could come later; first, the code and its declarations had to make sense together.

The early trials passed their review checklists, but editing Keel cost more than Python. Reducing the back-and-forth became the tool's next priority. Outside feedback also caught errors in token accounting, which was corrected to count the input sent on every model call.

**Questions at the time**

- What does Brass offer that Python or Go doesn't?
- Will models still need programming languages at all?
- Can a model write an ordinary algorithm without piles of scaffolding?

## Week 2 — Less, not more

Version numbers moved out of source files, and imports settled on one form. The standing rule became: look for something to remove before adding another mechanism.

Contracts stayed optional. A function without a written promise is still checked for types, authority and legal state changes.

Shorter code is not necessarily cheaper to work with. Repeated fields or an explicit type may save a model from searching several files to understand a value. The principle became: judge the work a change requires, not just its token count.

**Questions at the time**

- Should connecting to an independently run system feel as easy as importing a module? How would the two establish trust?
- Does the language need events, independent of how they are delivered?
- Should Brass run on WebAssembly?

## Week 3 — The review closes, v0.2 comes together

Projection settled into its current form. A record explicitly declares which smaller records it can stand in for. The receiving code gets just the fields it needs, without following an inheritance tree, and projections never chain.

Seven blind review passes caught stale rules, duplication and gaps between documents. The list of reasons a call can stop came down to eight. The spec was reordered to introduce the language before its edge cases.

The v0.2 package came together around three complete programs: a refund, a paddock lockdown and a feeding. Outside readers could follow the language, but the READMEs needed to explain each program's promises and what they left unchecked.

**Questions at the time**

- Is projection polymorphism, inheritance, or neither?
- Should interfaces live in their own files, like C headers?

## Week 4 — Where the cost goes

The language adopted familiar spellings where their meanings fit: `?` to pass a failure to the caller, `in` for membership, `is` for type tests, and `Maybe` for a value that can be absent.

The main trial asked a model to add cash advances to an expense-report system. Batching reads, edits and checks reduced the number of calls. In the scale trial, the codebase grew to 2.5 times its size, but the total text sent to the model grew by only 8% for Brass.

One language question kept causing trouble: how should an audit record hold either a report's state or an advance's state? Sessions invented different representations, some of them wrong. The fix was one shared vocabulary with a converter from each machine. In the [follow-up trial](tools-and-testing/earlier-tests/16-settled/), reasoning fell by about 30% and cost came in below Python's. The pattern later became the rule for these fields.

Simple changes, such as a rename or a summing function, showed no extra reasoning cost.

The keyword review removed `partial`, which repeated what `Outcome<T>` already said, and an unused way of loading data. It also clarified `private`, `const` and fields that exist only in particular states. Brass was chosen as the new name.

**Questions at the time**

- Was the saving in the language or the tooling? Giving [Python a similar tool and map](tools-and-testing/earlier-tests/18-python-tool/) recovered most of the context saving.
- Is Keel functional or object-oriented? Its basic approach is functions and data, with projection for sharing fields.
- How much of the extra reasoning comes from the design, and how much from unfamiliarity?

## Week 5 — Keel becomes Brass

The rename happened in one pass: Keel became Brass, `keelc` became `brass`, and `.keel` files became `.brass`. Earlier trial records kept their original names so they would still describe what ran.

The label for unchecked promises changed from *trusted* to *assumed*. The new name makes clear that the program relies on something it cannot check. The rules also required a changed module to be checked again before the program could run.

A `learn` command offered short guides to language patterns. Sessions used it only when the list of guides was shown up front, and putting the guide straight in the prompt cost less. The command was left for later.

The publishing plan settled too: Apache-2.0 for code, CC BY 4.0 for prose, two introductory pages, a short README and detailed reference documents. The point of publishing was to put the design in front of people who had not helped build it.

**Questions at the time**

- How much of a codebase should one edit touch before a person has to look?

## Week 6 — The rerun

The public repository came together, and the trials were rebuilt on current Brass. `apply` began checking patches before writing them.

A new task asked models to manage trip budgets, amendments and reconciliation against actual spending. Its first trial put Brass and Python at similar cost. Python was cheaper on Opus.

The [October 19 rerun](tools-and-testing/snapshot-20261019/runs/sonnet5-20261019-d/REPORT.md) covered 40 Sonnet sessions: cash advances at two codebase sizes, plus trip plans. Brass used fewer calls and cost less, but needed more reasoning. Thirteen of fifteen Brass sessions passed every hidden test, against Python's fifteen. The ten language-only sessions also passed every test, but cost more than Python.

Eight reviewers read the programs without scores or setup labels. They found two language violations the tool had missed and an audit behavior the task had left ambiguous.

**Questions at the time**

- Is the extra reasoning the model working out proofs it cannot ask the tool to check yet?
- Would Python with the same tooling match Brass on trip plans?

## Week 7 — Writing it up

*The AI Token Efficiency of Brass* (first called Tokens in Plain Ink) was rebuilt around the rerun, with new charts and results. The comparison now used “Brass” for the language and tooling together, and “language only” for sessions using ordinary file tools.

Worked through *Welcome to Brass Language* (first called Brass in Plain Ink) line by line. The park examples became a connected story: update a paddock's record, give the code authority to close the door, then show which wrong edits the declarations catch. The page explains the design through code; the spec and grammar hold the detailed rules.

A cheat sheet put the forms in one place, with notes for Python and Rust programmers. The README became a shorter introduction, and the public repository was trimmed to the records behind the published results.

## Week 8 — Publication

The public repository took its final shape, with the language documents and the two reader pages under `docs/` and a site builder that renders them as GitHub Pages. The README gained two charts from the write-up, a short FAQ and a request for comments. Two outside reviews prompted the last corrections: licensing stated in one place, CC BY 4.0 for documents and Apache 2.0 for code, and references to private notes replaced. Checks now run on every push.

On October 27 the repository went public at [github.com/brass-lang/brass](https://github.com/brass-lang/brass), with a fresh history, and the site went live at [brass-lang.github.io/brass](https://brass-lang.github.io/brass/). Brass v0.3 is out for comment.

## Week 9 — After publication

The README and introductory pages were simplified, and the site gained consistent navigation and a page listing all the documentation. The tool design notes now distinguish current behavior from planned checks.

The security proposals addressed two risks: a model using an allowed operation for the wrong task, and sensitive information escaping through logs. They explored restricting permissions to the current task and controlling which data a log may contain.

Sealed functions became a proposal for protecting reviewed code from unapproved changes. A model could prepare an edit, but the changed function would need approval before passing the build. The idea is open for comment as [issue #1](https://github.com/brass-lang/brass/issues/1).

WebAssembly was chosen as the execution target. The remaining question is whether Brass should compile through Rust or directly to WebAssembly.

## Week 10 — Choosing the route

Decided that Brass should first compile to Rust, with compiling straight to WebAssembly as the eventual target. Rust reduces the initial complexity: its tools already handle optimization and correct code generation, so the effort can go to the language and its syntax.

Mapped out the build in five milestones, each ending in something that runs. The parser comes first.

Worked through the open questions and answered many of them. One real conflict surfaced: [the spec](docs/brass-core-spec.md#6-contracts-are-proved-or-the-program-is-rejected) and [the checker design](docs/design/brass-checker-design.md#2-what-a-proof-may-use) disagree about helper functions with no written promises.

**Questions at the time**

- If a helper function makes no promises, should the checker read its code or refuse to rely on it?
- Will building through Rust be fast enough to run after every edit?

## Week 11 — MIA

MIA for most of the week, so nothing was built or decided. Kept thinking about the route: compile to Rust first, with a WebAssembly runtime as the target.

A conversation with a friend raised an idea. Some promises are too hard to prove. Instead of taking them on trust, write the rule in plain words, such as "a customer never gets back more than they paid," and have a model turn it into tests.

**Questions at the time**

- Should a rule that is tested, but not proved, get its own label?

## Week 12 — Answering the questions

Seven questions needed answers before the compiler could start. Took them one at a time. Outside reviewers checked each answer and changed two. None of this is in the spec yet.

One rule shaped every answer: Brass runs on WebAssembly, so each answer has to work with what WebAssembly offers.

- **When one function relies on another.** If the function it calls states no promise, the checker reads that function's code. Across modules, a stated promise is required.
- **Text length.** `length` counts Unicode scalar values. The same stored text always gives the same count.
- **The memory limit.** It caps the WebAssembly memory a task may hold.
- **The time limit.** It counts time while the program's own code runs. Waiting on an outside service is not counted.
- **Reading a result.** Once code has checked that a result succeeded, it may read the value inside. Reading why a result failed comes later.

**Questions at the time**

- Should a function list the ways it can fail, so a caller can react to each one safely?
- Should the time limit keep the name `cpu_ms` if it does not measure CPU time?

## Week 13 — The first program

Finished the remaining open questions. Most answers were "not yet": no new constructs, and contracts stay simple. Three small fixes went into the spec.

Picked the first program the compiler must run: add two numbers. It is tiny, but it exercises every stage, from reading the source to running the result.

Starting the parser exposed a gap. The spec left the finer points of source text unstated: casing, indentation, character use, Unicode specifics. Settled them in twenty-one small rules, checked against the existing code and by outside reviewers, who changed several.

The rules are strict wherever a difference changes what a reviewer sees or what runs. Types and states begin uppercase and everything else is lowercase with underscores, so `refund_limit` and `refundLimit` cannot both exist. Invisible Unicode characters that reorder text on screen are rejected.

The rules are in the spec. The parser is not written yet.

**Questions at the time**

- When a save fails because the record changed underneath it, is that a failure or a normal answer?
- Will models stumble on strict rules more often than the rules prevent a misreading?

## Week 14 — Compiling to WebAssembly

Completed the first Brass-to-WebAssembly compiler. It can write, compile and run a program that adds two numbers: the host called `add(2, 3)` and got `Ok(5)`. The compiler generates Rust, which builds to a WebAssembly component that a host runs.

Built input checking. A function the host calls first checks its inputs against its declared types and `before` conditions. Text passed to `add` gets `InvalidInput`.

Built the first `access`, the only way a program reaches the outside world. A simulated cash drawer was granted payouts of up to 500. The host refused a request for 501 and recorded it.

Added `program.lock`. Each build records its sources and tools, and the host refuses a program that no longer matches.

Decided two things. A gap in the spec is settled by the author and written into the spec, never by the compiler. An outside audit comes before the compiler is published.

**Questions at the time**

- Can the checker prove a function's promises quickly enough to run after every edit?

## Week 15 — What the checker can prove

Added checked examples. A function can carry a test like `example double(4) == 8`, and a wrong answer rejects the program.

Built contracts and proof. The checker proves that every caller meets a function's `before` conditions and that every return meets its `after` conditions. Both are checked again at run time.

Labelled each promise by what supports it. In the [feeding example](examples/feeding/), the checker proves the record carries the keeper's badge number, and the host checks that the registry returned the right paddock. The first is *proven*, the second *enforced*.

The compiler now runs real programs. It runs all three public examples and passes about 600 tests. On December 13 it ran three of four new systems, written by fresh model sessions from only a brief, the spec and the grammar: a link shortener, a meter-reading pipeline and hospital medication orders. The fourth, a payment workflow, needed one form the compiler did not yet build.

Decided to add a ninth milestone: make the compiler readable enough for a person to verify.

**Questions at the time**

- Which gaps were in the language and which were in the compiler?

## Up next

Brass today bounds what a program may ever do. Two failures remain, and the work after v0.3 goes at them.

- **An allowed operation, for the wrong task.** A program granted refunds up to $500 each can refund the wrong order, or the right order twice. The plan: the boundary hands an entry point a narrower access for one task, with a fixed order, a lower ceiling, a call count and an expiry. The model proposes; it does not choose the order, the recipient or the ceiling. Enforced by the host, no proof obligation.
- **An allowed destination, the wrong information.** A program allowed to read a database and allowed to call a support service can copy one into the other. The first step costs nothing: outbound operations take typed payloads, so an operation that takes contact details cannot be handed a network map. Where a type is not enough, the five-system exercise will show it.

## Still to decide

- **How Brass runs.** The route is through Rust to a WebAssembly component. Open: whether the first experiment confirms it, including how long a build takes after each edit.
- **Memory.** Values do not change in place, and each task has a memory limit. The implementation still needs to decide how those values are stored, shared and freed.
- **The full checker.** How to prove the declared promises quickly enough to support repeated edits.
- **What the transcript records.** Every access call and its outcome, and the values of a failed runtime check, are written without any grant. Identifiers and decisions by default, with payloads only under a grant, is the leading design.
- **Python with tooling like `brass`.** Early tests included some preliminary testing of Python with context tooling similar to `brass`. Not investigated further due to time constraints; worth revisiting.

## Ideas from other languages

When ideating Brass, a bunch of languages were looked at through the lens of what might work well in an AI context. A few ideas were borrowed from this research.

### Rust

`?` passes a failure to the caller. Rust's typestate pattern also offers a way to make a value's state part of its type; Brass makes states and their allowed moves explicit through `machine` and `enters`.

### Kotlin and Swift

Kotlin's `in` and `is` separate membership from type tests. Swift's `!` and Kotlin's `!!` suggest “fail if absent,” which made `!` a poor choice for passing an ordinary error to a caller.

Brass's `Maybe<T>` keeps absence in the type: a value is either a `T` or `None`. The caller checks before using it.

### Python

Open brackets let a declaration continue across lines, and `any` and `all` express questions about a collection. Brass keeps missing arguments explicit: a caller supplies `None` rather than relying on a default.

### Java and C#

Brass leaves out classes, inheritance and dynamic dispatch. A record declares its fields in full, and projection lets it supply a smaller record without inheriting behavior. Integers are signed only; “never negative” is a condition on the type, not an unsigned type.

### C

C and Python give `a < b < c` different meanings. Brass requires both comparisons to be written out rather than guess which meaning was intended.

### Dafny, SPARK and Eiffel

Dafny and SPARK prove contracts; Eiffel checks them while the program runs. Brass's design uses both proof and runtime checks, with a label showing what supports each promise. `before` and `after` put the conditions at the two ends of a call.

### OCaml and Ada

Separating an interface from its implementation lets callers work from a declaration. Brass keeps both in one file, with each function's types and promises together above its body.

### Object-capability languages (E, Pony)

Authority travels through a value a function holds. In Brass, it arrives as a parameter: no database connection or door controller is available just because the function knows its name.

### WebAssembly

The Component Model is a candidate for connecting Brass programs to the software around them. Not yet part of Brass, but a strong directional consideration as a runtime platform.

## What's unique to Brass

Most of these ideas exist somewhere else. What's unique is the combination, and who it's for: a model writing the code and a person reviewing it.

- **Every rule pays two costs.** Each one is judged by what it costs a model to make a change, and what it costs a person to check that change.
- **One line does two jobs.** On an access operation, the part of a `before` that names one of its bounds is the authority check, enforced when the program runs. Everything else in a `before` is a promise the checker must prove. Same form, read the same way.
- **Every promise says how far to trust it.** Proven by the checker, enforced when the program runs, or assumed with nothing checking it. The reviewer sees the label and knows what to trust.
- **A field can exist only in some states.** A delivered feeding has a signer. A planned feeding has no such field, and the checker refuses any code that reads it there.
- **Projection instead of inheritance.** A record lists the smaller records it can stand in for. Passing it copies those fields and nothing else: no behavior comes along, and a projection never chains. To understand a type, you read one declaration, not a chain of parents.
- **The interface is what gets reviewed.** A body can be rewritten as long as its promises hold. Behavior the promises don't cover still needs a test or a look.
- **The tool is part of the language.** `brass` answers the questions a model would otherwise search for: what a function may reach, who calls it, what an edit breaks.
- **An `example` is a built-in test.** One call and the answer it must give. It runs at every check and is reported as tested, never as proven.
