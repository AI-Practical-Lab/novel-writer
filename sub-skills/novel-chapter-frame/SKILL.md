# novel-chapter-frame

**Version**: 2.0  
**Function**: Step 4.2 - Chapter Outline Planning

---

## Input

```yaml
chapter_number: number
previous_chapter_summary: string
memory_context: object
outline_requirement: string
```

---

## Output

```yaml
status: "success"
framework:
  chapter: number
  type: "setup" | "climax" | "aftermath" | "transition"
  goal:
    narrative: string
    emotion: string
    word_count: 3000
  structure:
    setup: [beat1, beat2, ...]      # 60%
    climax: [beat1, beat2]          # 20%
    aftermath: [beat1, beat2]       # 20%
  characters:
    required: [name1, name2]
    optional: [name3]
    new: [{name, role, importance}]
  hooks:
    resolve: [hook_id]
    plant: [{description, importance}]
    remind: [hook_id]
```

---

## Constraint Check

- Buildup ≤ 60%
- Climax ≥ 20%
- Aftermath ≥ 20%
- Regenerate if not satisfied
