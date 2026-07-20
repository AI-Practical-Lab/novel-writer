# novel-chapter-write

**Version**: 2.0  
**Function**: Step 4.4 - Chapter Writing

---

## Input

```yaml
framework: object
characters: object
memory: object
user_feedback: object        # Revision notes (if any)
```

---

## Output

```yaml
status: "success"
content: string              # Full chapter text
word_count: number
change_summary:
  plot_progress: {...}
  character_changes: {...}
  new_characters: [...]
  world_changes: [...]
  next_chapter_hints: [...]
```

---

## Writing Constraints

### Opening Hook (first 100 characters)
✓ Conflict/crisis/secret/abnormality
✗ No environmental description or background exposition

### Pacing Control
✓ Minor progression every 300 characters
✓ Emotional shift every 800 characters
✓ Tension release after max 1500 characters of压抑

### Satisfaction Engineering (60%-20%-20%)
- Buildup: Create anticipation, raise stakes, build tension
- Climax: Timely trigger, contrast, decisive action
- Aftermath: Side character reactions (≥3 types), environmental changes, new hooks

### Language Style
✓ Show through action, minimize adjectives
✓ Few metaphors, direct presentation
✓ Short sentences preferred, verbs first
✓ Show, don't tell

### Originality Constraints (New)
✓ Avoid direct replication of classic tropes
✓ Unique power/ability design
✓ At least one "unexpected" element per chapter

### Anti-Trope Checklist (Forbidden)
✗ "Thirty years in the making" style dialogue
✗ Old master hidden in a ring/jade pendant
✗ Public talent testing with face-slapping
✗ Fiancée showing up to humiliate

### Ending Requirements
✓ New problem/crisis/question
✗ No圆满 endings
