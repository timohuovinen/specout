# Specdown

**Specification Markdown** for software that humans review and AI agents implement.

```text
func Compress(data) -> bytes:
    lossless, deterministic
    compatible with zstd
    prefer size > speed
```

Four lines tell you what goes in, what comes out and which trade-off is acceptable. A smaller file is worth a slower run. Lost data is a bug.

**Optimise for human review speed.** Specdown is a writing convention. Use plain text or Markdown, a few familiar visual cues and as much plain language as the decision needs. No compiler, plugin or particular coding agent is required.

[Quick start](#start-with-one-file) · [Review a change](#review-a-change) · [Specification](#specification) · [Notation](#notation)

## Start with one file

Save this example as `bookmarks.specd`. Copy the text directly, starting with `Bookmarks:`. No Markdown fences are needed in a `.specd` file.

```text
Bookmarks:
    private to the signed-in user

    type Bookmark:
        url
        title
        savedAt

    func Save(url, title) -> Bookmark:
        writes: current user's bookmarks

        when the exact URL already exists:
            update the title
            keep the original savedAt
        otherwise:
            create a bookmark with the current time

        on failure:
            leave bookmarks unchanged
            report SaveFailed

    func List() -> []Bookmark:
        reads: current user's bookmarks

        newest first by savedAt
        break ties by URL in ascending byte order
```

Scan `type` and `func` to see the data and operations. Read `writes` and `reads` to see what they touch. Follow the indentation to see which rules apply.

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
     func Save(url, title) -> Bookmark:
         writes: current user's bookmarks
+        every successful save moves the bookmark to first place

     func List() -> []Bookmark:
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

**Draft 0.4** · [Files](#files-and-markdown) · [Notation](#notation) · [Functions](#functions) · [Data models](#data-models) · [Scope](#context-and-scope) · [Effects and failures](#effects-and-failures) · [Order](#order-and-alternatives) · [Preferences](#requirements-and-freedom) · [Review](#reviewing-an-implementation)

The examples use English and four spaces per level. The rules below help two readers recognise when they disagree.

### Files and Markdown

Choose the format that makes the feature easiest to review.

| File | When to use it |
| --- | --- |
| `bookmarks.specd` | Plain text with indentation, as in the [quick start](#start-with-one-file) |
| `search.spec.md` | Markdown with headings, links or tables alongside the same notation |

For example, the complete contents of `search.spec.md` could look like this.

````markdown
# Search

## Find a match

```text
func Reverse(items) -> reversed copy:
    preserve the original order of the input

    examples:
        (["a", "b", "a"], "a") -> 0
        ([], "a") -> NotFound
```
````

- Use Markdown headings for navigation and links. Place declarations in fenced `text` blocks so Markdown preserves line breaks, arrows and indentation.
- Indentation sets scope in both formats. Each fence starts a new top level. Keep a parent and its children together.
- Outside a block, use prose for context and rationale. If a table or another file defines a rule, name it explicitly inside the block, for example `apply the Delivery fees table below`.
- Headings, links and directory names alone do not add requirements. If a project has shared rules, state which features they cover.

### Notation

| Form | Read as |
| --- | --- |
| `type Name:` | A data model |
| `func Name(inputs) -> output:` | An operation with a stated result |
| `func Name(inputs):` | An operation whose result is left open |
| `Heading:` | A context or group of related rules |
| `key: value` | A property, constraint or derived value |
| `condition -> outcome` | The required result in this case |
| `field Type` | A field with an explicit type |
| `[]Type`, `Type?`, `A \| B` | A collection, an optional value, alternatives |
| `// comment` | A note for readers with no behavioural force |

Only `type` and `func` introduce declarations. Other labels draw their meaning from ordinary language and their enclosing block. Use the same label for the same concept throughout a project.

#### Layout

- End a line with a colon when children follow. Keep a single property on one line.
- Indent children consistently. A return to the previous indentation closes a block.
- Use blank lines to separate concerns. They never change scope.
- Use `//` for notes on their own line or after whitespace at the end of a rule. The slashes in `https://` are part of the URL.
- Keep one decision per line when it might change independently.
- A complete one-line declaration needs no trailing colon.

```text
func IsEven(n) -> true if n is divisible by 2

func Reverse(items) -> reversed copy:
    preserve the original order of the input
```

### Functions

Read the signature as the caller's view. Inputs name what the caller supplies. The output may be a type, a description or a set of alternatives. Include units, precision or representation when a different choice would surprise a caller.

```text
func Distance(a, b Point) -> metres:
    straight-line distance in the plane
    absolute error at most 1 mm

func ClearHistory() -> void:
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
type OrderItem:
    productID
    quantity integer >= 1
    unitPriceCents integer >= 0

    subtotalCents: quantity * unitPriceCents

type Order:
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

    func Daily(day) -> report:
        reads: current workspace's events
        include events on that calendar day

    func Preview(day, zone) -> report:
        reads: current workspace's events
        override timezone: zone
        include events on that calendar day
```

`Preview` changes the time zone and inherits the access restriction. An override names the inherited rule it replaces. Treat any reduction in access controls, privacy or correctness guarantees as a decision requiring explicit review. A conflict without an explicit resolution stays open.

Use a parameter when the caller chooses a value. Use context when a value comes from the environment, such as the authenticated workspace. Make the source visible when it affects behaviour.

### Effects and failures

Put observable interactions near the top. Name the resource and its scope. Useful verbs include `reads`, `writes`, `deletes`, `sends` and `calls`.

```text
func Move(item, destination) -> item and notification status or error:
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
func DeliveryFee(weightGrams) -> cents or error:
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
func Compress(data) -> bytes:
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

1. **Interface.** Scan declarations and inherited context. Which callers or stored values could be affected?
2. **Consequences.** Check writes, permissions, external calls and failure outcomes. What can change even when the operation reports an error?
3. **Evidence.** Compare changed requirements with examples, tests or proofs. Identify untested cases and assumptions introduced by the implementation.

An AI agent may infer routine implementation details. It should surface choices that change observable behaviour, especially where two plausible interpretations lead to different results. A generated formal contract is itself a reviewable interpretation.

For example, a contract saying “the result is sorted” admits an implementation that always returns an empty list. Requiring the same elements with the same multiplicities closes that gap. Stability needs a further rule about the order of equal keys.

## Contributing

Show a short example where two reasonable readers would implement different behaviour. Suggest the smallest change that helps them agree.

## Attribution and licence

The Specdown documentation and examples are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). When sharing or adapting them, credit the creators, link to the original and the licence, and indicate any changes. You can use the convention in your own software without adopting this licence for that software.
