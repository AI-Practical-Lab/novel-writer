# novel-check-quality

**Version**: 2.0  
**Function**: Quality Check

---

## Input

```yaml
chapter_content: string
chapter_number: number
framework: object
project_path: string
```

---

## Output

```yaml
status: "success"
passed: boolean
warnings:
  - type: "consistency" | "structure" | "style"
    message: string
    severity: "low" | "medium" | "high"
errors:
  - type: string
    message: string
    severity: "critical"
details:
  word_count: number
  structure_ratio:
    setup: number
    climax: number
    aftermath: number
```

---

## Check Dimensions

| Dimension | Check Item | Handling |
|-----------|-----------|----------|
| Consistency | Setting conflicts, character OOC | Warning, non-blocking |
| Structure | 60-20-20 ratio | Error, must fix |
| Style | Excessive adjectives | Warning, non-blocking |
| Completeness | Missing required elements | Error, must fix |

Check results are for reference; only severe structure errors block the workflow.
