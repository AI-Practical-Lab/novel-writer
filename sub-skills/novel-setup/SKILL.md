# novel-setup

**Version**: 2.0  
**Function**: Step 2 - Setting Generation

---

## Input

```yaml
brainstorm_result: object    # Elements confirmed during brainstorming
project_path: string
```

---

## Output

```yaml
status: "success"
generated_files:
  essential:                 # Has content
    - world-setting.md
    - protagonist.md
    - power-system.md       # If applicable, otherwise political-system.md
  extension:                 # Framework-only
    - organizations.md
    - geography.md
    - artifacts.md
    - timeline.md
    - races.md
    - culture.md
user_prompt: |
  Extended setting frameworks have been created. Which of the following do you already have in mind?

  □ Factions/Organization Distribution
  □ Map/Key Locations
  □ Items/Artifact System
  □ History/Timeline
  □ Races/Bestiary
  □ Culture/Social Rules

  I'll fill in the details for the ones you check, and leave the rest as 'TBD'.
next_action: "wait_user_selection"
```

---

## Actions

1. Generate 3 essential settings (based on brainstorm results)
2. Create 6 extended settings (framework + TBD markers)
3. Ask user which ones need immediate completion

---

## 13 Setting Categories

### Essential (3)
1. world-setting.md
2. protagonist.md
3. power-system.md / political-system.md

### Extended (6)
4. organizations.md
5. geography.md
6. artifacts.md
7. timeline.md
8. races.md
9. culture.md

### Dynamic (maintained during writing)
10-13. Supporting characters, plot hooks, cognition, chapter summaries
