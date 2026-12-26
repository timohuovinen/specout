# Specout

**Spec out what matters.**

Specout combines familiar programming syntax with plain language so humans can review software behaviour quickly and AI agents can choose how to implement it.

```text
pub func Compress(data) -> bytes:
    lossless, deterministic
    compatible with zstd
    prefer size > speed
```

The signature and three rules tell you what goes in, what comes out and which trade-off is acceptable. A smaller file is worth a slower run. Lost data is a bug.

**Optimise for human review speed.** Write specs as plain text in `.speco` files. Specout is a convention you can use with any editor or coding agent.

[Quick start](#start-with-one-file) · [Review a change](#review-a-change) · [Specification](#specification) · [Notation](#notation)

## Start with one file

Save this example as `bookmarks.speco`. Copy the text directly, starting with `#bookmarks`.

```text
#bookmarks

Personal:
    access: signed-in user only

    pub type Bookmark:
        url
        title
        savedAt

    pub func Save(url, title) -> Bookmark:
        writes: current user's bookmarks

        when the exact URL already exists:
            update the title
            keep the original savedAt
        otherwise:
            create a bookmark with the current time

        on failure:
            leave bookmarks unchanged
            report SaveFailed

    pub func List() -> []Bookmark:
        reads: current user's bookmarks

        newest first by savedAt
        break ties by URL in ascending byte order
```

Scan `pub type` and `pub func` to see the public interface. The `Personal` rule still limits access to the signed-in user. Read `writes` and `reads` to see what they touch. Follow the indentation to see which rules apply.

## Review a change

A user asks for an existing bookmark to move to the top when they save it again. Would you approve this diff?

```diff
         when the exact URL already exists:
             update the title
-            keep the original savedAt
+            set savedAt to the current time
```

**Two saves can share a timestamp.** Save `/a` and then `/z` in the same clock tick. The URL tie-breaker still puts `/a` first.

A better change states the behaviour directly and updates both operations.

```diff
     pub func Save(url, title) -> Bookmark:
         writes: current user's bookmarks
+        every successful save moves the bookmark to first place

     pub func List() -> []Bookmark:
         reads: current user's bookmarks

-        newest first by savedAt
-        break ties by URL in ascending byte order
+        most recently saved first, even when timestamps match
```

The original timestamp can stay intact. The implementation is free to choose how to track save order.

## Use it with a coding agent

Give the agent the feature file and [specification below](#specification). Try this prompt.

> Summarise the observable changes. Flag conflicting rules and unresolved choices that affect users, data or permissions. Keep your proposals separate from approved requirements. Implement the agreed behaviour using the project's conventions. Show evidence for each changed rule and identify anything still unchecked.

A useful review asks whether the timestamp collision is covered. A passing test for two different timestamps would miss the point.

## Specification

**Draft 0.4** · [Files](#files) · [Visibility](#packages-and-visibility) · [Entry points](#entry-points) · [Imports](#file-imports) · [Notation](#notation) · [Functions](#functions) · [Data models](#data-models) · [Scope](#context-and-scope) · [Effects and failures](#effects-and-failures) · [Order](#order-and-alternatives) · [Preferences](#requirements-and-freedom) · [Review](#reviewing-an-implementation)

Complete files start with a package heading. Short excerpts omit it. The examples use English and four spaces per level. The rules below help two readers recognise when they disagree.

### Files

Use `.speco` for every Specout file. Each file contains plain text with indentation for scope.

| Filename | Purpose |
| --- | --- |
| `catalog.speco` | Shared types, functions and rules |
| `api.main.speco` | Entry point for the API service |
| `lookup.main.speco` | Entry point for a command-line lookup |

Keep related rules together. Use [imports](#file-imports) to refer to another file. Files in the same directory do not automatically share rules.

### Packages and visibility

Start each file with a package heading such as `#booking`. Files with the same heading belong to the same package within a project, even in different folders. The heading identifies the package. Indentation still defines local scope.

**Put visibility on every type and function**, including those inside a named context. There are two choices.

| Prefix | Who can reference the declaration? |
| --- | --- |
| `pub` | Any package that imports the file, plus the defining file itself |
| `pkg` | Only files in the same package |

**`reservations.speco`**

```text
#booking

pub type Reservation:
    room
    date

pub func Reserve(room, date) -> Reservation or Unavailable:
    writes: reservations

    atomic:
        when CheckAvailability(room, date) is false -> Unavailable
        otherwise create and return the reservation

pkg func CheckAvailability(room, date) -> bool:
    true if no reservation exists for that room and date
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

pub type Product:
    id
    name
    priceCents integer >= 0

pub func Lookup(id) -> Product or NotFound:
    reads: published products only
```

**`cart.speco`**

```text
#cart

import "catalog.speco"

pub type CartItem:
    product catalog.Product
    quantity integer >= 1

pub func Add(id) -> CartItem or NotFound:
    writes: current user's cart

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
- Keep named contexts in the path. A function inside `Seasonal:` becomes `catalog.Seasonal.Lookup(id)`.
- An import prefix is local to the importing file. Aliases never change visibility. Import each file you reference directly. Referenced declarations keep their own enclosing rules. Those rules do not spread to unrelated declarations in the importing file.

### Notation

| Form | Read as |
| --- | --- |
| `#booking` | Package shared by files with this heading |
| `pkg func Main(...)` in `<name>.main.speco` | Entry point for the named program |
| `import "catalog.speco"` | Refer to another file through `catalog.` |
| `import stock "catalog.speco"` | Use `stock.` as the local prefix |
| `pub type Name:` | Public data model |
| `pkg type Name:` | Package-internal data model |
| `pub func Name(inputs) -> output:` | Public operation with a stated result |
| `pkg func Name(inputs):` | Package-internal operation with an inferred result |
| `Heading:` | A context or group of related rules |
| `key: value` | A property, constraint or derived value |
| `condition -> outcome` | The required result in this case |
| `field Type` | A field with an explicit type |
| `[]Type`, `Type?`, `A \| B` | A collection, an optional value, alternatives |
| `// comment` | A note for readers with no behavioural force |

`type` and `func` introduce local definitions. `import` names an external context. Other labels draw their meaning from ordinary language and their enclosing block. Use the same label for the same concept throughout a project.

#### Layout

- End a line with a colon when children follow. Keep a single property on one line.
- Indent children consistently. A return to the previous indentation closes a block.
- Use blank lines to separate concerns. They never change scope.
- Use `//` for notes on their own line or after whitespace at the end of a rule. The slashes in `https://` are part of the URL.
- Keep one decision per line when it might change independently.
- A complete one-line declaration needs no trailing colon.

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
    deletes: current user's search history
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

```text
pub type OrderItem:
    productID
    quantity integer >= 1
    unitPriceCents integer >= 0

    subtotalCents: quantity * unitPriceCents

pub type Order:
    id UUID
    items []OrderItem
    note string?
    status draft | submitted | cancelled

    totalCents: sum of item subtotals in cents

    invariants:
        submitted orders contain at least one item
        submitted item prices never change
```

Bare field names leave the representation open. A derived field defines a relationship. It may be calculated, cached or stored as long as the relationship holds. An invariant must hold in every externally visible state, including states left by a failed operation.

### Context and scope

A parent applies to every descendant. A named context can group types, operations and shared rules. A local block narrows where a rule applies.

```text
Reports:
    access: members of the current workspace
    timezone: UTC

    pub func Daily(day) -> report:
        reads: current workspace's events
        include events on that calendar day

    pkg func Preview(day, zone) -> report:
        reads: current workspace's events
        override timezone: zone
        include events on that calendar day
```

`Preview` changes the time zone and inherits the access restriction. An override names the inherited rule it replaces. Treat any reduction in access controls, privacy or correctness guarantees as a decision requiring explicit review. A conflict without an explicit resolution stays open.

Use a parameter when the caller chooses a value. Use context when a value comes from the environment, such as the authenticated workspace. Make the source visible when it affects behaviour.

### Effects and failures

Put observable interactions near the top. Name the resource and its scope. Useful verbs include `reads`, `writes`, `deletes`, `sends` and `calls`.

```text
pub func Move(item, destination) -> item and notification status or error:
    writes: source and destination folders
    sends: move notification to the item owner after commit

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

For a failure, state what the caller observes and what persists. If retries matter, specify their limit and whether a repeat may duplicate an effect. Use `requires` for assumptions. If the software must reject invalid input, specify the rejection explicitly.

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

    target: compress the project benchmark corpus in under 2s on the CI runner
    prefer size > speed

    undecided:
        must output stay byte-identical across releases?
```

When two implementations meet the requirements, prefer the smaller output even if compression takes longer. Neither may sacrifice losslessness. If a target is a release condition, write it as a requirement and define how to measure it. Keep proposed answers distinct from approved rules.

### Reviewing an implementation

A reviewer can use three passes.

1. **Interface.** Scan the `pub` declarations, changes in visibility and inherited context. Which callers or stored values could be affected?
2. **Consequences.** Check writes, permissions, external calls and failure outcomes. What can change even when the operation reports an error?
3. **Evidence.** Compare changed requirements with examples, tests or proofs. Identify untested cases and assumptions introduced by the implementation.

An AI agent may infer routine implementation details. It should surface choices that change observable behaviour, especially where two plausible interpretations lead to different results. A generated formal contract is itself a reviewable interpretation.

For example, a contract saying “the result is sorted” admits an implementation that always returns an empty list. Requiring the same elements with the same multiplicities closes that gap. Stability needs a further rule about the order of equal keys.

## Contributing

Show a short example where two reasonable readers would implement different behaviour. Suggest the smallest change that helps them agree.

## Attribution and licence

The Specout documentation and examples are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). When sharing or adapting them, credit the creators, link to the [original](https://github.com/timohuovinen/specout) and the licence, and indicate any changes. You can use the convention in your own software without adopting this licence for that software.
