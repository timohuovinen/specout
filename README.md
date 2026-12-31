# Specout

**Spec out what matters.**

Keep the decisions. Replace the code.

Specout is a convention for expressing and organizing engineering decisions in pseudocode.

Every implementation contains countless decisions. Some are essential to the behaviour of the system. Others are incidental consequences of how it was implemented.

Code must contain both. Specout lets you specify only what matters.

```text
func Sort(values) -> ascending:
    stable
    in place
    preserve every value and its multiplicity
    prefer speed
```

The sorting algorithm is deliberately unspecified. An implementation can change tomorrow without losing any of these decisions.

[Why Specout?](#why-specout) · [Start with one file](#start-with-one-file) · [Review a change](#review-a-change) · [Managing complexity](#managing-complexity) · [Conventions](#conventions) · [Evidence](#evidence) · [Working with AI agents](#working-with-ai-agents)

## Why Specout?

Software engineering has spent decades developing techniques for managing complexity.

Abstraction lets us ignore details. Encapsulation limits what we need to understand. Modules group related responsibilities. Interfaces let us depend on behaviour without understanding its implementation.

Specout applies these same techniques to engineering specifications.

As AI agents take on more implementation work, humans can spend more time deciding what software should do and reviewing those decisions. Those decisions need somewhere to live, independently of any particular implementation, conversation or agent.

Specout sits between product requirements and executable code.

| Layer | Responsibility |
| --- | --- |
| Product requirements | What users need and why |
| Specout | Engineering decisions worth preserving |
| Implementation | Everything required to make it work |

Humans decide what matters. AI agents can maintain the specifications, implement them and independently verify the results.

Specifications live alongside your code, under version control. Review them, refactor them and follow their dependencies just as you would with source code.

There is no compiler, mandatory grammar or list of reserved words. The conventions give familiar structure to otherwise unrestricted pseudocode.

## Start with one file

Save this as `bookmarks.spec`.

```text
#bookmarks

requires sign-in

pub struct Bookmark:
    url
    title
    savedAt

pub func Save(url, newTitle) -> Bookmark:
    writes current user's bookmarks

    when the exact URL already exists:
        title = newTitle
        savedAt = original savedAt
    otherwise create a bookmark:
        title = newTitle
        savedAt = current time

    failure -> SaveFailed, bookmarks unchanged

pub func List() -> []Bookmark:
    reads current user's bookmarks

    newest first by savedAt
    break ties by URL in ascending byte order
```

Here `pub` marks the public interface. Sign-in applies to both operations. The first line under each function tells you whose data it touches.

The specification makes decisions about identity, ordering, ownership and failure behaviour.

It leaves the database, indexing strategy, programming language, API framework and storage layout open.

Any of those could become important later. Add them when they do.

You can also start much smaller.

```text
func Login:
    never reveal whether an account exists
```

A single decision is enough. An entire project can adopt Specout without specifying every part of it.

## Review a change

A user asks for an existing bookmark to move to the top when they save it again.

Would you approve this diff?

```diff
     when the exact URL already exists:
         title = newTitle
-        savedAt = original savedAt
+        savedAt = current time
```

**Two saves can share a timestamp.**

Save `/a` and then `/z` in the same clock tick. The URL tie-breaker still puts `/a` first.

State the required behaviour in both operations.

```diff
 pub func Save(url, newTitle) -> Bookmark:
     writes current user's bookmarks
+    every successful save moves the bookmark to first place

 pub func List() -> []Bookmark:
     reads current user's bookmarks

-    newest first by savedAt
-    break ties by URL in ascending byte order
+    most recently saved first, even when timestamps match
```

The original timestamp can stay intact. The implementation is free to choose how to track save order.

A reviewer can now evaluate the engineering decision without first understanding how the database stores bookmarks or how the application constructs its queries.

The implementation might change across several files. The decision fits in two lines.

## What belongs in Specout?

Ask yourself one question.

**If the implementation were replaced tomorrow, which decisions would you want to survive?**

Those decisions belong in Specout.

They might include:

- Public interfaces and data relationships.
- Business rules and edge cases.
- Permissions and security boundaries.
- Algorithms and architectural choices.
- Failure behaviour and recovery.
- Performance and resource constraints.
- Compatibility and migration requirements.
- Guarantees and the evidence required to establish them.

The appropriate level of abstraction depends on the decision.

```text
func Search(query) -> []Result:
    most relevant results first
```

Perhaps relevance needs a more precise definition.

```text
func Search(query) -> []Result:
    exact title matches first
    then title prefix matches
    then content matches
    break ties by publication date, newest first
```

Perhaps the implementation technology itself is an engineering decision.

```text
func Search(query) -> []Result:
    use PostgreSQL full-text search
    use the English dictionary
    rank by ts_rank_cd
    break ties by publication date, newest first
```

All three are valid specifications. They preserve different decisions.

### Deliberate omission

Every decision you specify constrains future implementations and creates something to maintain.

Leave details open when several implementations would be equally acceptable. Remove decisions when they no longer matter.

A specification can become more valuable by getting shorter.

## Managing complexity

A specification for an entire system can become as difficult to navigate as the system itself.

Organize it using the same principles that make large programs understandable.

### Progressive disclosure

Start with the highest level of abstraction. Follow dependencies when you need more detail.

Consider an online shop.

`shop.main.spec`

```text
#shop

import "catalog.spec"
import "checkout.spec"
import "orders.spec"

func Run:
    customers can:
        browse products through catalog.Browse
        purchase products through checkout.Purchase
        view previous purchases through orders.List
```

Someone reviewing the overall capabilities of the shop can stop here.

Someone interested in purchasing can follow `checkout.Purchase`.

`checkout.spec`

```text
#checkout

import "inventory.spec"
import "payments.spec"
import "orders.spec"

pub func Purchase(customer, cart) -> Order or Failure:
    requires signed-in customer
    requires non-empty cart

    reserve items through inventory.Reserve
    collect payment through payments.Charge
    create order through orders.Create

    reservation fails:
        return OutOfStock
        do not charge customer

    payment fails:
        release reservation
        return PaymentFailed

    order creation fails after successful payment:
        initiate refund
        release reservation
        return OrderFailed
```

Someone reviewing payment behaviour can continue into `payments.spec`. Someone reviewing inventory can follow `inventory.Reserve`.

`inventory.spec`

```text
#inventory

pub func Reserve(items) -> Reservation or OutOfStock:
    writes inventory

    reserve all requested items or none
    never reserve more stock than is available
    preserve these guarantees under concurrent requests

    insufficient stock -> OutOfStock, inventory unchanged

pub func Release(reservation):
    return reserved items to available stock
    repeated releases have no additional effect
```

Each file answers a different set of questions.

A reader can understand the purchase flow without knowing how inventory handles concurrency. An engineer can change the inventory implementation without reconsidering the entire purchase flow.

The same applies to AI agents. They can follow relevant dependencies and work against public contracts without loading every implementation detail into context.

### Abstraction

Give a group of decisions a name whenever readers benefit from understanding them as a single operation.

```text
func Publish(article):
    Validate(article)
    Save(article)
    NotifySubscribers(article)
```

Each operation can expand into further decisions, in the same file or another.

Continue until the remaining details can safely be left to the implementation.

### Encapsulation

Expose the decisions consumers need to rely on. Keep internal decisions close to the operations they govern.

```text
#payments

pub func Charge(customer, amount, idempotencyKey):
    repeated requests with the same key and arguments
        return the original result
        never charge the customer twice

pkg func FindPreviousCharge(idempotencyKey):
    look up the original payment attempt
```

A consumer needs to understand the duplicate-charge guarantee. It doesn't need to understand how previous attempts are found.

### Dependencies

Make dependencies explicit so readers can follow them and identify the consequences of a change.

```text
import "payments.spec"

func Renew(subscription):
    call payments.Charge
    payment fails -> keep existing expiry date
```

If the public contract of `Charge` changes, its consumers are discoverable from the specifications themselves.

Apply the same judgment you would use in code when deciding whether to extract, share or repeat a rule.

### Independent structure

The specification and implementation can have different directory structures.

```text
specs/
    shop.main.spec
    catalog.spec
    checkout.spec
    inventory.spec
    payments.spec
    orders.spec
```

A single specification might govern dozens of implementation files. Several specifications might contribute to one executable.

Organize specifications around the decisions humans need to understand and maintain.

## Conventions

Programming languages give readers predictable places to find familiar information. Specout borrows these visual conventions so that knowledge transfers between files, projects and teams.

Use the following conventions as a common starting point.

### Visual landmarks

| To express | Use |
| --- | --- |
| A package | #orders |
| A dependency | import "`payments.spec`" |
| A data structure | struct Order |
| An operation and its result | func Total(order) -> cents |
| A public declaration | `pub` func Save() |
| A package-internal declaration | `pkg` func Validate() |
| A value or setting | savedAt = current time |
| A decision for one case | empty order -> 0 |
| A precondition | requires signed-in user |
| A guarantee | ensures no duplicate charges |
| A preference | prefer speed |
| A group of related rules | A heading ending in : with indented lines |
| A rationale | // followed by the explanation |

Keep independent decisions on separate lines so a diff shows exactly what changed.

Use consistent vocabulary and formatting throughout a project. Prefer familiar conventions when they communicate the decision clearly.

Function bodies can contain arbitrary pseudocode, ordinary language, mathematical expressions or whichever representation makes a decision easiest to understand.

### Data and results

Use as much detail as the reader needs to distinguish correct behaviour.

```text
struct Order:
    itemPricesCents
    discountCents
    totalCents = sum(itemPricesCents) - discountCents

    submitted orders keep their original prices
```

Here the unit matters. Storage layout and the choice to cache the total are left to the implementation.

A result can be a type, a description, several possible outcomes or simply clear from the body.

```text
func Total(order) -> cents
func Find(id) -> User or NotFound
func Sort(values) -> ascending
```

### Scope and exceptions

Put shared rules at the top of the file. Indent a smaller group when only some operations share a rule. Make exceptions visible where they apply.

```text
timezone = UTC

Shop reports:
    override timezone = Europe/Amsterdam

    func DailySales(day) -> sales on that local day
    func DailyReturns(day) -> returns on that local day

func AuditLog(day) -> events recorded on that day
```

A sale at 23:30 UTC on 31 December appears in the shop's 1 January sales report and the 31 December audit log.

The indentation shows where the exception ends.

### Effects and failures

Put permissions, external calls and irreversible changes near the top. On failure, say what the caller sees and what stays changed.

```text
func Move(document, source, destination):
    requires edit access to both folders
    writes both folders
    sends a notification to the document owner after the move

    atomic:
        remove document from source
        add document to destination

    move fails -> leave both folders unchanged, send nothing
    notification fails -> keep the move, return a warning
```

Here `atomic` tells the reader the two changes become visible together. The notification sits outside that boundary.

Where order matters, say so with words like before or after.

### Guarantees and preferences

Distinguish requirements from preferences.

```text
pub func SortByTime(events):
    modifies events only, in place
    requires a valid timestamp on every event

    ensures:
        timestamps are in nondecreasing order
        every original event occurs exactly as many times as before
        events with equal timestamps keep their original relative order
        only the order of the events may change

    prefer speed
```

The first guarantee alone would accept an empty list. The second catches lost or duplicated events. The third rules out a subtle reordering of ties.

All four leave the algorithm open.

If invalid timestamps are expected input, give them an outcome.

```text
invalid timestamp -> InvalidTime, input unchanged
```

That changes who handles the error.

Preferences can also be ranked.

```text
func Compress(data):
    lossless
    prefer size > speed
```

A measurable goal calls for a measurement.

```text
target under 2s on the CI benchmark
```

If missing the target should block a release, say so explicitly.

### Rationale

Record the reason for a decision when losing that context could lead someone to reverse it accidentally.

```text
func ExportInvoices:
    use UTF-8 with BOM
    // Required by the accounting team's legacy import software.
```

Keep open questions, rejected alternatives and ongoing discussions in the review process.

### Packages and visibility

A heading such as `#booking` names a package. Files with the same heading can share package-internal declarations. Behavioural defaults stay local to each file.

`reservations.spec`

```text
#booking

pub struct Reservation:
    room
    date

pub func Reserve(room, date) -> Reservation or Unavailable:
    ensure at most one reservation per room and date
    preserve this guarantee when requests overlap

pkg func CheckAvailability(room, date) -> bool:
    true when no reservation exists for that room and date
```

Use `pub` for declarations other packages may rely on and `pkg` for those kept within the package.

When this distinction matters, mark each declaration so a change in visibility stands out in a diff.

### Imports

Name the file explicitly and use its filename as a prefix at the point of use.

`checkout.spec`

```text
#checkout

import "reservations.spec"

pub func Confirm(room, date):
    call reservations.Reserve(room, date)
    Unavailable -> ask the customer to choose another room
    success -> show the reservation
```

Here checkout can use `reservations.Reserve`. The availability check stays inside booking.

If filenames collide, give one a local name.

```text
import hotel "rooms/reservations.spec"
```

Then use `hotel.Reserve`.

### Entry points

Use `<name>.main.spec` to identify each independently started program. Several can live in the same folder.

| File | Starting point |
| --- | --- |
| `api.main.spec` | func Serve(address) |
| `lookup.main.spec` | func Lookup(args) -> exit code |
| `reservations.spec` | Shared booking behaviour |

The filename tells a reader where to start, so the opening operation can have any name.

### File format

`.spec` is the recommended extension. Markdown and other text formats work too.

The convention is independent of the file format. Use predictable structure for navigation and whatever syntax best communicates the decisions within it.

A reader should be able to move between Specout projects without learning an entirely new way to read each one.

## Evidence

Some decisions deserve stronger evidence than others.

A straightforward rule might be verified through review. A concurrency guarantee might require a model checker. A critical invariant might warrant a formal proof.

Specify the required evidence when its strength is itself an engineering decision.

```text
func Reserve(room, date) -> Reservation or Unavailable:
    writes reservations
    already booked -> Unavailable, no changes
    otherwise create and return the reservation

    ensures at most one reservation per room and date,
        even when requests overlap

    evidence:
        model check two callers competing for one free room on one date
        explore every overlap allowed by the model
        assume both calls complete and storage succeeds
        exactly one succeeds and the other returns Unavailable
```

Check that the model includes the steps between checking availability and recording the booking. Combining them into one step could hide the race.

For a proof, name the guarantee and what the proof must cover.

```text
evidence:
    prove SortByTime preserves the count of every input event
    for all valid inputs
```

Review the assumptions and whether the proof covers the model, the implementation or the emitted code.

Keep tests, models and proofs alongside the implementation. Keep the decisions they establish understandable from the specification.

## Working with AI agents

Specout gives agents a durable record of engineering intent that survives conversations, context windows, model changes and implementation replacements.

An agent reading existing code can discover what the system currently does. It cannot always determine which behaviours were deliberately chosen and which emerged incidentally.

Specout makes that distinction explicit.

### Making a change

A typical workflow involves four steps.

1. **Propose.** An agent translates a requested change into a Specout diff, follows dependencies and identifies affected decisions.
2. **Review.** A human reviews the proposed decisions, resolves ambiguities and approves the change.
3. **Implement.** An agent updates the implementation and produces the required evidence.
4. **Verify.** An independent agent checks the implementation against the approved specifications and reports discrepancies.

Humans can focus their review on engineering decisions and inspect implementation details wherever the risk or verification quality warrants it.

An implementation-only change that preserves every specified decision requires no specification change.

### Maintaining specifications

Agents can maintain Specout files as part of their normal development work.

When implementation reveals an overlooked constraint, the agent can propose a new decision. When a decision becomes unnecessary, the agent can propose removing it.

Changes to engineering intent remain subject to human approval.

If the implementation contradicts an approved specification, treat the discrepancy as an implementation defect unless the specification itself needs revision. If a product requirement proves impossible or inconsistent, resolve the conflict at the appropriate level.

### Independent verification

Give a reviewing agent fresh context, the approved specifications and the implementation.

Ask it to account for every relevant decision.

| Result | Meaning |
| --- | --- |
| Satisfied | Available evidence supports the decision |
| Violated | The implementation contradicts the decision |
| Unverified | Available evidence is insufficient |

A reviewer should also identify missing dependencies, contradictory requirements and assumptions that deserve human attention.

Choose verification methods according to the consequences of being wrong.

Specout doesn't require a particular agent, model, development workflow or verification tool.

### Adopting Specout in an existing project

Start with the next change.

Ask an agent to examine the relevant implementation and propose a specification containing the decisions worth preserving.

Review what it extracted. Remove incidental details. Add missing intent. Resolve ambiguities.

Repeat when another part of the system needs attention.

There is no need to specify the entire codebase before benefiting from Specout.

## Replacing an implementation

Imagine replacing a Python service with a Go service.

The new implementation might use a different architecture, different libraries, different algorithms and an entirely different directory structure.

Which decisions must survive?

- Existing customers can still authenticate.
- Previously issued identifiers remain valid.
- Duplicate payment requests never produce duplicate charges.
- Existing data remains accessible.
- Public API contracts remain compatible.
- Migration preserves every confirmed order.

If these decisions matter, capture them in the specifications.

Two implementations can be radically different and equally correct with respect to the same specification. Their differences are acceptable wherever the specification deliberately leaves room for them.

Replacement is also a useful way to discover missing decisions. If a new implementation satisfies the specification but loses behaviour you care about, you have found something worth specifying.

The goal is to preserve engineering intent across implementations while keeping the freedom to improve them.

**Spec out what matters. Leave the rest replaceable.**

## Contributing

To suggest a change to Specout, see [Contributing to Specout](https://github.com/timohuovinen/specout/blob/main/CONTRIBUTING.md).

## Attribution and licence

The Specout documentation and examples are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

When sharing or adapting them, credit the creators, link to the [original](https://github.com/timohuovinen/specout) and the licence, and indicate any changes.

You can use the convention in your own software without adopting this licence for that software.
