# Specdown

**Specification Markdown** for software that humans review and AI agents implement.

```text
func Compress(data) -> bytes:
    lossless, deterministic
    compatible with zstd
    prefer size > speed
```

Four lines tell you what goes in, what comes out and which trade-off is acceptable. A smaller file is worth a slower run. Lost data is a bug.

**Optimise for human review speed.** Specdown is a writing convention. Use ordinary Markdown, a few familiar visual cues and as much plain language as the decision needs. No compiler, plugin or particular coding agent is required.

[Specification](spec.md) · [Notation](spec.md#notation) · [Review a change](#review-a-change)

## Start with one file

Save this example as `bookmarks.spec.md`. The Markdown heading gives readers a place to link to. The fenced block keeps indentation intact on GitHub.

````markdown
# Bookmarks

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
````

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

Give the agent the feature file and [specification](spec.md). Try this prompt.

> Summarise the observable changes. Flag conflicting rules and unresolved choices that affect users, data or permissions. Keep your proposals separate from approved requirements. Implement the agreed behaviour using the project's conventions. Show evidence for each changed rule and identify anything still unchecked.

A useful review asks whether the timestamp collision is covered. A passing test for two different timestamps would miss the point.

## Contributing

Show a short example where two reasonable readers would implement different behaviour. Suggest the smallest change that helps them agree.

## Attribution and licence

The Specdown documentation and examples are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). When sharing or adapting them, credit the creators, link to the original and the licence, and indicate any changes. You can use the convention in your own software without adopting this licence for that software.
