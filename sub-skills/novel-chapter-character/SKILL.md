# novel-chapter-character

**Version**: 2.0  
**Function**: Step 4.3 - Character Configuration

---

## Input

```yaml
framework: object            # Character requirements from the chapter outline
chapter_number: number
project_path: string
```

---

## Output

```yaml
status: "success"
character_configs:
  existing:
    - name: string
      source: "existing"
      current_state: object
      offline_changes: string  # Generated when interval ≥ 10 chapters
  new:
    - name: string
      source: "created"
      profile: object
      archive_decision: "yes" | "no"
```

---

## Offline Character Update Rules

```
Interval < 10 chapters: Keep as is
Interval ≥ 10 chapters: Generate changes as needed

Change Types:
A. Keep as is
B. Minor progression
C. Major breakthrough
D. Encountered变故

Selection Criteria: Plot needs > Character goals > Random plausibility
```
