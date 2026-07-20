# novel-init

**Version**: 2.0  
**Function**: Step 0 - Project Initialization

---

## Input

```yaml
project_name: string    # Project name (user provided)
```

---

## Output

```yaml
status: "success"
message: "Project created"
project_path: string
file_tree:
  - config/status.md
  - config/prompts.yaml
  - memory/world-setting.md
  - memory/protagonist.md
  - memory/power-system.md
  - memory/organizations.md
  - memory/geography.md
  - memory/artifacts.md
  - memory/timeline.md
  - memory/races.md
  - memory/culture.md
  - memory/outline.md
  - memory/plot-hooks.md
  - memory/cognitive-log.md
  - memory/chapter-summaries.md
  - memory/characters/core/
  - memory/characters/secondary/
  - memory/characters/archive/
  - chapters/
  - deliverables/
next_action: "proceed_to_brainstorm"
```

---

## Actions

1. Create directory structure (root: `~/Documents/novel-projects/{project_name}`)
2. Generate initial status.md
3. Generate prompts.yaml (prompt configuration)
4. Return success message

---

## Notes

- **Output path is fixed to `~/Documents/novel-projects/`**
- If the directory already exists, ask whether to overwrite or use a different name
- Project name supports Chinese characters
