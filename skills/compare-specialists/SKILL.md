---
name: compare-specialists
description: "Compare two specialists to show differences and overlap. Triggers: /compare <type1> <type2>, compare specialists, diff specialists."
---

# /compare [type1] [type2]

Compare two specialist profiles side-by-side.

## Behavior
When triggered:
1. If two names are provided, read both profiles from `profiles/`
2. If fewer than two are provided, show the roster and ask which to compare
3. Present a structured comparison

## Comparison Format

```
## Comparison: <type1> vs <type2>

### Purpose
- **<type1>:** <purpose>
- **<type2>:** <purpose>

### Scope Overlap
<describe where these two specialists might compete for the same task>

### Key Differences
| Dimension | <type1> | <type2> |
|-----------|---------|---------|
| Core job | ... | ... |
| Permission posture | ... | ... |
| Output focus | ... | ... |
| Tool usage | ... | ... |
| Escalation triggers | ... | ... |

### When to Use Which
- **Use <type1> when:** <scenarios>
- **Use <type2> when:** <scenarios>
- **Could go either way when:** <edge cases>

### Recommendation
<are these distinct enough to coexist? should one be merged into the other? are the boundaries clear?>
```

## Rules
- Read-only — this command never modifies anything
- Be honest about overlap — if two specialists are too similar, say so
- If recommending a merge, suggest which profile to keep and what to absorb from the other
- Can also compare an existing specialist against a proposed one (from `/create-specialist` draft)

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
