# Specout

**Spec out what matters.**

Specout is a convention for writing software behaviour in pseudocode. Humans can scan the decisions quickly and AI agents can choose how to implement them.

A `.speco` file can contain **any pseudocode**. There is no compiler, required grammar or list of reserved words. Use familiar patterns where they help a reader.

**Every additional convention must reduce human review effort.**

```text
func Sort(values) -> ascending:
    stable
    in place
    preserve every value and its multiplicity
    prefer speed
```

Or write the same decisions in two sentences.

```text
Sort values in place from lowest to highest, keeping all occurrences and the order of ties.
Among correct implementations, prefer the faster one.
```

The first version makes individual changes easy to spot in a diff. The second may be all you need in a longer workflow.

[Example](#start-with-one-file) · [Review a change](#review-a-change) · [Conventions](#conventions) · [Evidence](#evidence) · [Multiple files](#multiple-files) · [Checklist](#review-checklist)

## Start with one file

Save this as `bookmarks.speco` alongside the code it describes.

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
    otherwise create a bookmark with the current time

    failure -> SaveFailed, bookmarks unchanged

pub func List() -> []Bookmark:
    reads current user's bookmarks

    newest first by savedAt
    break ties by URL in ascending byte order
```

Here `pub` marks the public interface. Sign-in applies to both operations. The first line under each function tells you whose data it touches.

## Review a change

A user asks for an existing bookmark to move to the top when they save it again. Would you approve this diff?

```diff
     when the exact URL already exists:
         update the title
-        keep the original savedAt
+        set savedAt to the current time
```

**Two saves can share a timestamp.** Save two existing bookmarks, `/a` then `/z`, in the same clock tick. The URL tie-breaker still puts `/a` first.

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

## Conventions

A Specout document is a proposal made up of decisions. State them directly. Keep open questions and alternatives in the review discussion.

### Visual landmarks

Pick the conventions that help readers find their way around. Use them consistently within a project.

| To help readers find | Try |
| --- | --- |
| Data and relationships | `struct Order` |
| An operation and its result | `func Total(order) -> cents` |
| A decision for one case | `empty order -> 0` |
| Rules that belong together | A heading ending in `:` with indented lines below |
| A note explaining why | `//` followed by the explanation |

Use a colon to open a block. A single line like `writes current user's bookmarks` reads naturally without one. Keep independent decisions on separate lines so a diff shows exactly what changed.

### Data and results

Use as much detail as the reader needs to distinguish correct behaviour from a bug.

```text
struct Order:
    itemPricesCents
    discountCents
    totalCents = sum(itemPricesCents) - discountCents

    submitted orders keep their original prices
```

Here the unit matters. Storage layout and the choice to cache the total are left to the implementation. A result can be a type, a description, several possible outcomes or simply clear from the body.

### Scope and exceptions

Put shared rules at the top of the file. Indent a smaller group when only some operations share a rule. Make exceptions visible where they apply.

```text
timezone UTC

Shop reports:
    override timezone Europe/Amsterdam

    func DailySales(day) -> sales on that local day
    func DailyReturns(day) -> returns on that local day

func AuditLog(day) -> events recorded on that day
```

A sale at 23:30 UTC on 31 December appears in the shop’s 1 January sales report and the 31 December audit log. The indentation shows where the exception ends.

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

Here `atomic` tells the reader the two changes become visible together. The notification sits outside that boundary. Where order matters, say so with words like `before` or `after`.

### Guarantees and preferences

Use ordinary language for requirements. Words like `requires`, `ensures` and `preserve` can help readers compare assumptions with promises.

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

If invalid timestamps are expected input, give them an outcome such as `invalid timestamp -> InvalidTime, input unchanged`. That changes who handles the error.

For compression, `lossless` is a requirement. Write `prefer size > speed` to rank acceptable implementations. A measurable goal like `target under 2s on the CI benchmark` calls for a measurement. If missing it should block a release, say so explicitly.

## Evidence

Ask for a particular check when its strength matters to the decision. For example, two callers racing to book the same room can expose a bug that sequential tests miss.

```text
func Reserve(room, date) -> Reservation or Unavailable:
    writes reservations
    already booked -> Unavailable, no changes
    otherwise create and return the reservation

    ensures at most one reservation per room and date

    evidence:
        model check two callers competing for one free room on one date
        explore every overlap allowed by the model
        assume both calls complete and storage succeeds
        exactly one succeeds and the other returns Unavailable
```

Check that the model includes the steps between checking availability and recording the booking. Combining them into one step could hide the race.

For a proof, name the guarantee and what the proof must cover. For example, `prove SortByTime preserves the count of every input event for all valid inputs`. Review the assumptions and whether the proof covers the model, the implementation or the emitted code. Keep tests, models and proofs alongside the implementation.

## Multiple files

Use these conventions when a reviewer needs to trace a dependency, see an interface boundary or find where a program starts.

### Packages and visibility

A heading such as `#booking` names a package. Files with the same heading can share package-internal declarations. Behavioural defaults stay local to each file.

`reservations.speco`

```text
#booking

pub struct Reservation:
    room
    date

pub func Reserve(room, date) -> Reservation or Unavailable:
    reserve the room for the date or return Unavailable if already booked
    never double-book, even when requests overlap

pkg func CheckAvailability(room, date) -> bool:
    true when no reservation exists for that room and date
```

Use `pub` for declarations other packages may rely on and `pkg` for those kept within the package. When this distinction matters, mark each declaration so a change in visibility stands out in a diff. Describe user permissions separately.

### Imports

Name the file explicitly and use its filename as a prefix at the point of use. A reviewer can follow the reference directly.

`checkout.speco`

```text
#checkout

import "reservations.speco"

pub func Confirm(room, date):
    call reservations.Reserve(room, date)
    Unavailable -> ask the customer to choose another room
    success -> show the reservation
```

Here checkout can use `reservations.Reserve`. The availability check stays inside booking. If filenames collide, give one a local name with `import hotel "rooms/reservations.speco"` and write `hotel.Reserve`.

### Entry points

Use `<name>.main.speco` to identify each independently started program. Several can live in the same folder. The filename tells a reader where to start, so the opening operation can have any name.

| File | Starting point |
| --- | --- |
| `api.main.speco` | `func Serve(address)` |
| `lookup.main.speco` | `func Lookup(args) -> exit code` |
| `reservations.speco` | Shared booking behaviour |

## Review checklist

1. **Interface** — Which callers, inputs or stored values are affected? Check shared rules and exceptions.
2. **Consequences** — Whose data can change? What happens on failure, retry or simultaneous calls?
3. **Evidence** — Which example would catch a plausible mistake? What did the checks cover and what remains unchecked?

### Working with a coding agent

Give the agent the relevant `.speco` files and a short instruction.

> Summarise the observable changes. Flag conflicts or missing decisions that affect users, data or permissions before implementing them. Choose implementation details using the project’s conventions. For each changed rule, report what you checked and any gaps.

For the bookmark change, look for a check where two saves share a timestamp. A passing test with different timestamps misses the point.

## Contributing

Show a short example where two reasonable readers would implement different behaviour. Suggest the smallest change that helps them agree.

## Attribution and licence

The Specout documentation and examples are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). When sharing or adapting them, credit the creators, link to the [original](https://github.com/timohuovinen/specout) and the licence, and indicate any changes. You can use the convention in your own software without adopting this licence for that software.
