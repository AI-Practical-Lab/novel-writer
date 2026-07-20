# novel-chapter-update

**Version**: 2.0  
**Function**: Step 4.7 - Memory Update

---

## Input

```yaml
chapter_number: number
chapter_content: string
change_summary: object
project_path: string
```

---

## Output

```yaml
status: "success"
updated_files:
  - chapters/chapter-{N}.md
  - memory/protagonist.md
  - memory/characters/{name}.md
  - memory/plot-hooks.md
  - memory/cognitive-log.md
  - memory/chapter-summaries.md
  - config/status.md
```

---

## Update Order

1. Save chapter content
2. Update protagonist profile
3. Update/create supporting character profiles
4. Update plot hook tracking table
5. Append cognitive log
6. Add chapter summary
7. Update project status

All updates are atomic; failures can be rolled back.
