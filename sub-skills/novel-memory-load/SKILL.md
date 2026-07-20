# novel-memory-load

**Version**: 2.0  
**Function**: Intelligent loading of writing memory

---

## Input

```yaml
chapter_number: number
framework: object
project_path: string
```

---

## Output

```yaml
status: "success"
memory:
  essential:
    - world_setting
    - protagonist
    - power_system
    - outline
  relevant:
    - active_hooks
    - previous_chapter
    - previous_summary
    - characters: [...]
  filtered: boolean
```

---

## Loading Strategy

1. Load essential memory
2. Read active plot hooks
3. Read previous chapter
4. Load characters based on framework
   - Check offline duration
   - Interval ≥ 10 chapters: generate changes
5. Token count (≤ 8000)
6. Truncate by relevance if limit exceeded
