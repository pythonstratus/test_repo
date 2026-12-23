```
Thanks Duong, good catch. The two-parameter evictGroupSummaryCache() was saving a HoldAndSkip list under the case-assignment cache key, which is supposed to hold CaseAssignment data. We'll remove that version, use the single-parameter one, and rebuild the cache when it's empty.

Going forward, let's all try to avoid this kind of mistake: one cache key should only ever hold one type of data. Before writing to an existing key, please check who else reads it, and use a new key if the data is different. Let's also watch for this in code reviews, since the compiler won't catch it. Thanks, everyone!

```
