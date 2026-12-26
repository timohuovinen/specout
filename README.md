# Specout

**Spec out what matters.**

Specout combines familiar programming syntax with plain language so humans can review software behaviour quickly and AI agents can choose how to implement it.

```text
#reports

timezone UTC

pub func DailySales(day) -> report:
    override timezone Europe/Amsterdam
    include sales made on that local calendar day
```

Reports use UTC by default. Daily sales follow the Amsterdam shop’s calendar. A sale at 23:30 UTC on 31 December 2026 counts towards **1 January 2027** in the daily sales report.

**Optimise for human review speed.** Write specs as plain text in `.speco` files. Specout is a convention you can use with any editor or coding agent.

[Quick start](#start-with-one-file) · [Review a change](#review-a-change) · [Specification](#specification) · [Notation](#notation)

## Start with one file

Save this example as `bookmarks.speco`. Copy the text directly, starting with `#bookmarks`.

```text
#bookmarks

requires sign-in

pub struct Bookmark:
    url
    title
    savedAt

pub func Save(url, title) -> Bookmark:
    writes current user's bookmarks

    when the exact URL already exists:
        update the title
        keep the original savedAt
    otherwise:
        create a bookmark with the current time

    on failure:
        leave bookmarks unchanged
        report SaveFailed

pub func List() -> []Bookmark:
    reads current user's bookmarks

    newest first by savedAt
    break ties by URL in ascending byte order
```

Scan `pub struct` and `pub func` to see the public interface. The file-level `access` rule covers both operations. Read `writes` and `reads` to see what each one touches.

## Review a change

A user asks for an existing bookmark to move to the top when they save it again. Would you approve this diff?

```diff
     when the exact URL already exists:
         update the title
-        keep the original savedAt
+        set savedAt to the current time
```

**Two saves can share a timestamp.** Save `/a` and then `/z` in the same clock tick. The URL tie-breaker still puts `/a` first.

A better change states the behaviour directly and updates both operations.

```diff
 pub func Save(url, title) -> Bookmark:
     writes current user's bookmarks
+    every successful save moves the bookmark to first place

 pub func List() -> []Bookmark:
     reads current user's bookmarks

-    newest first by savedAt
-    break ties by URL in ascending byte order
+    most recently saved first, even when timestamps match
```

The original timestamp can stay intact. The implementation is free to choose how to track save order.

## Use it with a coding agent

Give the agent the feature file and [specification below](#specification). Try this prompt.

> Summarise the observable changes. Flag conflicting rules and unresolved choices that affect users, data or permissions. Keep your proposals separate from approved requirements. Implement the agreed behaviour using the project's conventions. For each changed rule, report the evidence, its scope and anything still unchecked.

A useful review asks whether the timestamp collision is covered. A passing test for two different timestamps would miss the point.

## Specification

**Draft 0.5**

[Files](#files) · [Visibility](#packages-and-visibility) · [Entry points](#entry-points) · [Imports](#file-imports) · [Notation](#notation) · [Functions](#functions) · [Data models](#data-models) · [Scope](#context-and-scope)

[Guarantees](#guarantees) · [Effects and failures](#effects-and-failures) · [Concurrency](#concurrency) · [Order](#order-and-alternatives) · [Preferences](#requirements-and-freedom) · [Evidence](#evidence) · [Review](#reviewing-an-implementation)

Complete files start with a package heading. Short excerpts omit it. The examples use English and four spaces per level. The rules below help two readers recognise when they disagree.

### Files

Use `.speco` for every Specout file. Each file contains plain text with indentation for scope.

| Filename | Purpose |
| --- | --- |
| `catalog.speco` | Shared structures, functions and rules |
| `api.main.speco` | Entry point for the API service |
| `lookup.main.speco` | Entry point for a command-line lookup |

Keep related rules together. Use [imports](#file-imports) to refer to another file. Files in the same directory do not automatically share rules.

### Packages and visibility

Start each file with a package heading such as `#booking`. Files with the same heading belong to the same package within a project, even in different folders. The package determines who can use `pkg` declarations. Each file keeps its own [behavioural scope](#context-and-scope).

**Put visibility on every structure and function**, including those inside a named group. There are two choices.

| Prefix | Who can reference the declaration? |
| --- | --- |
| `pub` | Any package that imports the file, plus the defining file itself |
| `pkg` | Only files in the same package |

**`reservations.speco`**

```text
#booking

pub struct Reservation:
    room
    date

pub func Reserve(room, date) -> Reservation or Unavailable:
    reads reservations for this room and date
    writes reservations

    atomic:
        when CheckAvailability(room, date) is false -> Unavailable
        otherwise create and return the reservation

    ensures:
        at most one reservation exists per room and date
        a call returning Unavailable makes no changes

pkg func CheckAvailability(room, date) -> bool:
    reads reservations for this room and date
    true exactly when no reservation exists for that room and date
```

A second file headed `#booking` can import `"reservations.speco"` and use `reservations.CheckAvailability`. A file headed `#billing` can use `reservations.Reserve` and `reservations.Reservation` through the same import. The availability check stays inside booking.

- A missing prefix is a review question. Capitalisation, folders and enclosing blocks never supply a default.
- Keep the types exposed by a public signature public too. A change from `pkg` to `pub` expands the interface that other packages can rely on.
- Visibility describes dependencies between specifications. User permissions and runtime access checks need their own rules.
- Omit implementation helpers unless their behaviour matters to the reviewer.

### Entry points

Use **`<name>.main.speco`** for each independently started program. Put one top-level **`pkg func Main(...)`** after the package heading and any imports. Starting a program by its file path requires no public function. The filename tells a reviewer where to start reading. The signature tells them what starts the work and what comes back.

**`api.main.speco`**

```text
#api

import "catalog.speco"

pkg func Main(port):
    listen for HTTP requests on port

    GET /products/{id}:
        use catalog.Lookup(id)
        found -> 200 with product as JSON
        missing -> 404
```

**`lookup.main.speco`**

```text
#lookup

import "catalog.speco"

pkg func Main(id) -> exit code:
    use catalog.Lookup(id)
    found -> print product as JSON, exit 0
    missing -> print NotFound to stderr, exit 1
```

Both entry points use the same [catalogue rules](#file-imports). The command runs without starting the server. An HTTP route belongs to the running service and needs no separate entry file.

- Select an entry point by its path, for example `shop/lookup.main.speco`. Each file has its own `Main`, so names never compete across files.
- If several entry points are present, there is no implicit default. Name the one you want in the task or document a project default.
- Imports never imply startup. Put shared definitions in ordinary files so their behaviour is easy to review in one place.

Like imports, this is a convention for readers and agents. It needs no launcher or compiler.

### File imports

When a feature spans files, use an explicit `import` to show where a name comes from. This is an optional reading convention. No resolver or compiler enforces it.

**`catalog.speco`**

```text
#catalog

pub struct Product:
    id
    name
    priceCents integer >= 0

pub func Lookup(id) -> Product or NotFound:
    reads published products only
```

**`cart.speco`**

```text
#cart

import "catalog.speco"

pub struct CartItem:
    product catalog.Product
    quantity integer >= 1

pub func Add(id) -> CartItem or NotFound:
    writes current user's cart

    use catalog.Lookup(id)
    when missing -> NotFound, cart unchanged
    otherwise:
        add one unit to the cart
        return the updated item
```

The prefix answers a review question at the point of use. To check which products can enter a cart, follow `catalog.Lookup` to the rule in `catalog.speco`.

- Put imports immediately below the package heading, one per line. Use a quoted path relative to the importing file.
- By default, drop the directory and the `.speco` suffix. For example, `import "shop/catalog.speco"` gives the prefix `catalog`.
- For a shorter name or a collision, put an alias before the path. With `import stock "shop/catalog.speco"`, write `stock.Product` and `stock.Lookup(id)`.
- Use the file prefix and declaration name. Even inside a `Seasonal:` group, the function is still `catalog.Lookup(id)`.
- An import prefix is local to the importing file. Aliases never change visibility. Import each file you reference directly. Referenced declarations keep their own enclosing rules. Those rules do not spread to unrelated declarations in the importing file.

### Notation

| Form | Read as |
| --- | --- |
| `#booking` | Package shared by files with this heading |
| `pkg func Main(...)` in `<name>.main.speco` | Entry point for the named program |
| `import "catalog.speco"` | Refer to another file through `catalog.` |
| `import stock "catalog.speco"` | Use `stock.` as the local prefix |
| `pub struct Name:` | Public data model |
| `pkg struct Name:` | Package-internal data model |
| `pub func Name(inputs) -> output:` | Public operation with a stated result |
| `pkg func Name(inputs):` | Package-internal operation with an inferred result |
| `Heading:` | An optional group of related rules within the current scope |
| `timezone UTC` | A single-line setting |
| `writes reservations` | An observable effect |
| `total = sum of subtotals` | A derived value |
| `condition -> outcome` | The required result in this case |
| `field Type` | A field with an explicit type |
| `[]Type`, `Type?`, `A \| B` | A collection, an optional value, alternatives |
| `// comment` | A note for readers with no behavioural force |

Specout has five structural keywords. `import` names a dependency, `pub` and `pkg` set visibility, and `struct` and `func` describe data and behaviour. Labels such as `requires`, `ensures` and `reads` are optional writing conventions. Use them when they make a decision easier to spot.

#### Layout

- Use a colon only to introduce an indented block. Write single-line rules directly, such as `reads published products` or `requires sign-in`.
- Indent children consistently. A return to the previous indentation closes a block.
- Use blank lines to separate concerns. They never change scope.
- Use `//` for notes on their own line or after whitespace at the end of a rule. The slashes in `https://` are part of the URL.
- Keep one decision per line when it might change independently.

```text
pub func IsEven(n) -> true if n is divisible by 2

pub func Reverse(items) -> reversed copy:
    preserve the original order of the input
```

### Functions

Read the signature as the caller's view. Inputs name what the caller supplies. The output may be a type, a description or a set of alternatives. Include units, precision or representation when a different choice would surprise a caller.

```text
pub func Distance(a, b Point) -> metres:
    straight-line distance in the plane
    absolute error at most 1 mm

pub func ClearHistory() -> void:
    deletes current user's search history
    requires confirmation
```

An omitted output leaves the result open. Use `-> void` to explicitly promise no result value. Failure behaviour can still be described in the body. An omitted type also leaves a choice open. Once other code depends on a particular interface, record it before changing it.

#### Reading order

Start with the immediate consequences. Use only the sections that earn their space.

1. State the purpose if the name leaves it unclear.
2. Surface effects, permissions and irreversible actions.
3. Describe conditions, behaviour and guarantees.
4. Explain failures, recovery and what remains changed.
5. Add preferences and examples where useful.

A short operation may need just one sentence. If several lines share a qualifier, give them a parent block.

### Data models

A `struct` describes information and relationships. An implementation can store the same data in rows, separate arrays or registers. Specify a physical layout only when another system depends on it.

```text
pub struct OrderItem:
    productID
    quantity integer >= 1
    unitPriceCents integer >= 0

    subtotalCents = quantity * unitPriceCents

pub struct Order:
    id UUID
    items []OrderItem
    note string?
    status draft | submitted | cancelled

    totalCents = sum of item subtotals in cents

    invariants:
        submitted orders contain at least one item
        submitted item prices never change
```

Bare field names leave the representation open. A derived field defines a relationship. It may be calculated, cached or stored as long as the relationship holds. An invariant must hold in every externally visible state, including states left by a failed operation.

### Context and scope

**The file is the default scope.** Put shared rules at the top, after the package heading and imports. They apply throughout that file, including inside groups. Other files in the same package keep their own rules.

Use a named group when a few declarations share a rule that would be wrong for the rest of the file. Keep groups shallow. The [quick start](#start-with-one-file) needs none.

For example, `bookmarks.speco` could grow to support shared bookmarks.

```text
#bookmarks

requires sign-in

Personal:
    requires bookmark ownership

    pub func Save(url, title) -> Bookmark
    pub func Delete(id)

Shared:
    requires editor access to the current workspace

    pub func Publish(bookmark)
    pub func Unpublish(id)

pub func Search(query) -> []Bookmark:
    include only bookmarks visible to the caller
```

All five operations require sign-in. Only the owner can delete a personal bookmark. Publishing requires workspace editor access. Returning to the left margin puts `Search` outside both groups, so neither group's extra restriction applies to it.

**Groups share rules without creating namespaces.** After `import "bookmarks.speco"`, callers use `bookmarks.Save(url, title)` and `bookmarks.Publish(bookmark)`. Renaming a group leaves those references intact. Moving a function between groups can change who may use it, so review the inherited rules whenever indentation changes.

- Give declarations distinct names within a file. If two groups need a `Save` operation, use more specific names or separate files with distinct import prefixes.
- A child adds to the rules it inherits. To replace a rule, name it explicitly, for example `override timezone Europe/Amsterdam` under a file-level `timezone UTC`. Flag conflicting rules and review any relaxation of access, privacy or correctness guarantees.
- Use parameters for values the caller chooses. State where contextual values such as the current workspace come from when that affects behaviour.

### Guarantees

State what a caller may rely on. For a simple operation, a single sentence can be enough. For a critical one, make the assumptions, allowed changes and result easy to compare.

```text
pub func SortByTime(events):
    modifies events only, in place
    requires a valid timestamp on every event

    ensures:
        timestamps are in nondecreasing order
        every original event occurs exactly as many times as before
        events with equal timestamps keep their original relative order
        only the order of the events may change
```

The first guarantee alone would accept an empty list. The second catches lost or duplicated events. The third rules out a subtle reordering of ties. All four leave the algorithm open.

| Phrase | Question it answers |
| --- | --- |
| `requires` | What may the operation assume on entry? |
| `ensures` | What must hold on success or on a named outcome? |
| `preserve` | Which properties must survive the operation? |
| `invariants` | What must hold in every externally visible state? |

A precondition describes the caller's responsibility. If invalid timestamps must produce an error, replace the precondition with an explicit rule such as `invalid timestamp -> InvalidTime, input unchanged`. Specify termination or resource limits separately when they matter.

### Effects and failures

Put observable interactions near the top. Name the resource and its scope. Useful verbs include `reads`, `writes`, `deletes`, `sends` and `calls`.

```text
pub func Move(item, destination) -> item and notification status or error:
    writes source and destination folders
    sends a move notification to the item owner after commit

    before revealing or moving the item:
        check that caller can edit both folders

    when already in destination:
        return unchanged with status skipped

    otherwise:
        atomic:
            remove item from source
            add item to destination

        after commit:
            notify owner and report sent on success

    errors:
        missing permission -> AccessDenied, no changes
        move fails -> MoveFailed, no changes
        notification fails -> keep move, return item with status pending
```

Check permissions before returning an existing item. The atomic block covers the two folder changes. A later notification failure cannot undo the move. The effects summary and the body describe the same notification.

Omission leaves effects unspecified. Write `pure` to require a result determined only by the inputs with no observable side effects or external reads. An agent should flag any consequential effect absent from the approved intent before introducing it.

For a failure, state what the caller observes and what persists. If retries matter, specify their limit and whether a repeat may duplicate an effect.

#### Dependencies and allowed effects

Name services by what they provide. Use `only` to make the list exhaustive, including indirect calls. Distinguish reading external state from changing an input in place.

```text
pub func IsExpired(session) -> bool:
    needs a clock
    reads only the clock

    true when current time >= session.expiresAt

    examples:
        clock one second before expiry -> false
        clock exactly at expiry -> true
```

A test can supply a fixed clock. Writing a log through a helper would violate the effect limit. The implementation can choose how to supply the clock.

### Concurrency

Describe what callers can observe when work overlaps. State which changes happen together, what happens to unfinished work and when the operation may return.

```text
pub func LoadPreviews(ids) -> previews or error:
    reads preview store only
    preserve input order, including repeated IDs

    on first failure:
        request cancellation of outstanding reads
        return LoadFailed without partial results

    before returning on any outcome:
        all reads started by this call have finished or stopped
```

This permits sequential reads, batches and concurrent tasks. The lifetime rule prevents a failed call from leaving work running. Require parallel execution only when it is itself a requirement.

### Order and alternatives

Sibling requirements apply together. Their position on the page alone does not prescribe execution order.

- Use `before`, `after` or `in order` when sequence matters.
- Use `atomic` for changes that become visible together or not at all.
- Use `parallel` only if concurrency itself is required.
- Independent `when` clauses can all apply. Use `otherwise` for the alternative to the immediately preceding condition or group.
- When several cases could match but exactly one should win, state the priority.

```text
pub func DeliveryFee(weightGrams) -> cents or error:
    first matching rule:
        weightGrams <= 0 -> InvalidWeight
        weightGrams <= 500 -> 300
        weightGrams <= 2000 -> 600
        otherwise -> TooHeavy

    examples:
        0 -> InvalidWeight
        500 -> 300
        501 -> 600
```

Examples constrain the cases shown. They do not define every other case. If an example conflicts with a rule, flag the conflict rather than silently choosing one.

### Requirements and freedom

| Wording | Review meaning |
| --- | --- |
| Ordinary statement | A requirement within its scope |
| `target` | A measurable objective whose result should be reported |
| `prefer` | A trade-off among otherwise acceptable implementations |
| `undecided` | An open question |
| `proposed` | A suggested resolution awaiting approval |

```text
pub func Compress(data) -> bytes:
    lossless, deterministic within a release
    compatible with zstd
    output must decode without an external dictionary

    ensures:
        for every input, decoding the result restores the exact original bytes

    target under 2s to compress the project benchmark corpus on the CI runner
    prefer size > speed

    undecided:
        must output stay byte-identical across releases?
```

When two implementations meet the requirements, prefer the smaller output even if compression takes longer. Neither may sacrifice losslessness. If a target is a release condition, write it as a requirement and define how to measure it. Keep proposed answers distinct from approved rules.

### Evidence

A guarantee states what must hold. An evidence request states how to check it. Add one only when the method or strength of the check matters. Keep generated tests, models and proofs alongside the implementation.

| Method | Example request | What a passing result establishes |
| --- | --- | --- |
| Example | Check the exact expiry instant with a fixed clock. | The observed result for that case. |
| Property test | Generate event lists with duplicate timestamps. Shrink any failure to a small example. | The sorting guarantees held for the inputs tried. |
| Model check | Explore every interleaving of two bookings for one available room and date. | The checked property holds in every state explored within the stated model and bounds. |
| Proof | Prove that the sorting implementation preserves every input event and its multiplicity. | The stated theorem holds for the representation and assumptions the proof covers. |

For the [booking example](#packages-and-visibility), a reviewer could request this additional evidence inside `Reserve`.

```text
    evidence:
        model check two callers, one free room, one date
        include simultaneous starts and every overlap the implementation permits
        assume no storage failures and both calls complete
        exactly one succeeds and the other returns Unavailable
        show the sequence of events if the rule fails
```

Model the actual steps used by the implementation. Treating the entire operation as an indivisible step would assume the very guarantee under review.

For formal verification, identify the property, assumptions and boundary of the proof. A proof about a reference model alone leaves the implementation unchecked. If the requirement covers executable code, request evidence connecting the implementation to the emitted instructions for each supported target. Report any gaps explicitly.

### Reviewing an implementation

A reviewer can use three passes.

1. **Interface.** Scan the `pub` declarations, changes in visibility and inherited context. Which callers or stored values could be affected?
2. **Consequences.** Check writes, permissions, external calls and failure outcomes. What can change even when the operation reports an error?
3. **Evidence.** Compare changed requirements with examples, tests or proofs. Identify untested cases and assumptions introduced by the implementation.

An AI agent may infer routine implementation details. It should surface choices that change observable behaviour, especially where two plausible interpretations lead to different results. A generated formal contract is itself a reviewable interpretation.

For a small change, start with the affected guarantees and their dependencies. Reuse earlier evidence only when its assumptions still hold. If a check was skipped or could not establish a property, say so.

## Contributing

Show a short example where two reasonable readers would implement different behaviour. Suggest the smallest change that helps them agree.

## Attribution and licence

The Specout documentation and examples are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). When sharing or adapting them, credit the creators, link to the [original](https://github.com/timohuovinen/specout) and the licence, and indicate any changes. You can use the convention in your own software without adopting this licence for that software.
