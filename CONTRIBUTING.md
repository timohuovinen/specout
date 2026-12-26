# Contributing to Specout

**Every additional convention must reduce human review effort.**

[Specout](README.md) lets people describe software behaviour in any pseudocode. When suggesting a change to the convention itself, start with a decision a reviewer could miss.

## How to suggest a change

1. Show a short, realistic `.spec` example and the mistake a reader could make.
2. Show the same behaviour with your change. Keep the diff small.
3. Explain what a reviewer can now spot faster and whether an existing convention would work just as well.

## Example

A reviewer scanning a document move needs to know whether a failed notification undoes the move.

```diff
-    notify the owner after moving the document and warn without undoing the move if delivery fails
+    notify the owner after moving the document
+    notification fails -> keep the move, return a warning
```

The second line makes the lasting effect explicit. The existing `->` convention already expresses the outcome, so a new keyword would add little.

## How to review a convention

- Prioritise reading speed over writing speed. A shorter expression can take longer to understand.
- Prefer familiar syntax. Reuse an existing convention when it conveys the same decision.
- Preserve implementation freedom. A reviewer should be able to see which choices the behaviour requires and which remain open.
- Keep the notation optional. Readers should be able to understand the example without learning a grammar.

**Would removing this convention make a specification harder to review?**

If the answer is no, leave it out.
