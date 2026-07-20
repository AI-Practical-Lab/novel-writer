# novel-writer | AI Novel Writing Engine v3.0

This is a Skill project that enables **full-process automation of long-form novels from concept to completion**. Authors only need to tell the AI in natural language what story they want to write, and it will handle the entire workflow from **creative brainstorming, worldbuilding, character design, chapter outlining, chapter-by-chapter writing, to final compilation**.

Supports mainstream AI editors: Antigravity / Trae / Claude Code / Cursor.

![ai_novel](assets/ai_novel.png)

***

## What It Can Do

| Feature | Description |
|---------|-------------|
| **Creative Brainstorming** | Discuss core elements like title, length, perspective, emotional tone with the AI |
| **Worldbuilding** | Automatically generate settings for era, key scenes, social systems, etc. |
| **Character Design** | Create structured character cards (YAML format), relationship maps |
| **Volume Outline** | Design three-volume themes, core conflicts, emotional arcs |
| **Chapter Outline** | Generate plot summaries for all chapters in each volume, following four progression principles |
| **Chapter Writing** | Auto-write 2500-3500 words/chapter, ensuring vividness, immersion, and tension |
| **Character Check** | Automatically check for new characters after each chapter, create character cards for important ones |
| **Foreshadowing Tracking** | Automatically record set-up foreshadowing, ensure callbacks |
| **Experience Evolution** | Record user revision feedback, continuously improve writing quality |
| **Checkpoint System** | Auto-create snapshots at key nodes, support rollback at any time |
| **Final Assembly** | Merge all chapters into final.md and final.docx |

***

## What It Cannot Do

- **Not a fully automatic writing machine** -- key nodes (chapter outline, volume outline) require user confirmation before proceeding
- **Cannot replace human review** -- each chapter needs user review and revision based on feedback
- **Cannot guarantee publication quality** -- generated content needs human polish to meet publication standards
- **Does not support multilingual writing** -- currently optimized for Chinese long-form novels
- **Cannot access real-time online research** -- worldbuilding relies on the AI's existing knowledge; users need to provide material for specific domains

***

## 🚀 Quick Start

### 1. Install Skill

**🤖 Antigravity / Gemini Code Assist:**

```bash
git clone https://github.com/AI-Practical-Lab/novel-writer.git .agent/skills/novel-writer
```

**🚀 Trae IDE:**

```bash
git clone https://github.com/AI-Practical-Lab/novel-writer.git .trae/skills/novel-writer
```

**🧠 Claude Code:**

```bash
git clone https://github.com/AI-Practical-Lab/novel-writer.git .claude/skills/novel-writer
```

**💻 Cursor / VSCode / General:**

```bash
git clone https://github.com/AI-Practical-Lab/novel-writer.git skills/novel-writer
```

### 2. Try Talking to the AI Like This

**Start a new novel**

> "I want to write a novel"

**Specify genre**

> "Help me write a historical romance novel, something touching"

**Continue previous work**

> "Continue writing 'He Raised the Emperor'"

**Check current progress**

> "Where am I in the novel?"

**Rollback to a checkpoint**

> "Rollback to the state after chapter 3 was completed"

**Revise a written chapter**

> "Chapter 5 is too slow, help me rewrite it"

***

## 📦 Environment Setup

### Project Output Path

**Path rule**: `~/Documents/{book_name}/`

- Directory name uses **pure Chinese characters**, matching the book title exactly
- Example: 《He Raised the Emperor》 → `~/Documents/He Raised the Emperor/`

**Directory structure**:

```
~/Documents/{book_name}/
├── config/
│   ├── project_info.md        # Project metadata
│   ├── worldbuilding.md       # Worldbuilding settings
│   ├── characters.md          # Character biographies
│   └── volume_outline.md      # Volume outline
├── memory/
│   ├── character_cards.md     # Character cards (YAML format)
│   ├── relationship_map.md    # Character relationship map
│   ├── foreshadowing.md       # Foreshadowing tracking
│   ├── lessons_learned.md     # Creative experience accumulation
│   └── checkpoints/           # Checkpoint snapshots
├── chapters/
│   ├── vol1_chapter_01.md
│   ├── vol1_chapter_02.md
│   └── ...
├── deliverables/
│   ├── final.md               # Compiled manuscript
│   └── final.docx             # Exported document
└── status.md                  # Current status (single source of truth)
```

***

## 📂 Folder Structure

- `SKILL.md`: Complete instructions for the AI, including state machine and mandatory validation rules
- `README.md`: This document for users
- `scripts/`: Validation scripts and checkpoint management
  - `validate_step.py`: Mandatory validation script, must run at every step
  - `checkpoint.py`: Checkpoint creation and rollback
  - `workflow.py`: Workflow management
- `sub-skills/`: Sub-skill directory
  - `novel-init/`: Project initialization
  - `novel-brainstorm/`: Creative brainstorming
  - `novel-setup/`: Project setup
  - `novel-memory-load/`: Memory loading
  - `novel-chapter-frame/`: Chapter framework
  - `novel-chapter-write/`: Chapter writing
  - `novel-chapter-character/`: Character checking
  - `novel-chapter-update/`: Chapter updating
  - `novel-check-quality/`: Quality checking

***

## ⚠️ Core Mechanism

### Mandatory Validation

After each step, the validation script must be run; failure blocks the workflow:

```bash
# Validate Step 2 (project initialization)
python scripts/validate_step.py --step 2 --book-name "Book Title"

# Validate Step 3 (worldbuilding)
python scripts/validate_step.py --step 3 --book-name "Book Title"

# Validate chapter writing
python scripts/validate_step.py --step 6 --chapter 1_01 --book-name "Book Title"
```

### Checkpoint System

Auto-create snapshots at key nodes, support rollback at any time:

```bash
# Create checkpoint
python scripts/checkpoint.py create --book-name "Book Title" --name "step_3_complete"

# Rollback to checkpoint
python scripts/checkpoint.py rollback --book-name "Book Title" --name "step_3_complete"
```

### State Machine Flow

```
Step 0: init → Step 1: brainstorm → Step 2: project_init 
→ Step 3: world_building → Step 4: volume_outline 
→ Step 5: volume_chapter_outline → Step 6: chapter_loop 
→ Step 7: final_assemble
```

### Four Principles of Chapter Progression

1. **Causality Principle**: Each chapter's crisis must develop from the previous chapter's隐患
2. **Choice + Cost Principle**: The protagonist must make a clear choice each chapter, and every choice has a cost
3. **Escalation Principle**: Crises must escalate layer by layer; repeating the same level of crisis is forbidden
4. **Rhythm Weight Principle**: Use chapter count to reflect pacing across transition/buildup/climax/resolution phases

***

## ⚠️ FAQ

1. **How to check current writing progress?**
   View the `~/Documents/{book_name}/status.md` file — this is the single source of truth.
2. **How to revise a written chapter?**
   Tell the AI "Help me revise Chapter X," and the AI will rewrite based on your feedback and record it in `lessons_learned.md`.
3. **What if validation fails?**
   The validation script will output specific errors; fix them as prompted and re-run validation.
4. **Can I skip a step?**
   No. The mandatory validation mechanism ensures every step is completed before moving to the next.
5. **How to resume previous work?**
   Tell the AI "Continue writing 'Book Title'," and it will automatically read status.md and resume from the breakpoint.
6. **What if I want to rollback mid-way?**
   Tell the AI "Rollback to XXX checkpoint," and it will restore to that checkpoint state.

***

## 🔄 How to Update

When new features are released, you can run the following command for a one-click update:

```bash
cd .trae/skills/novel-writer
git pull
```

***

## 🌟 Core Features (V3.0)

- **Mandatory Validation**: Every step must pass the validation script, ensuring workflow integrity
- **Checkpoint System**: Auto-create snapshots at key nodes, support rollback at any time
- **Evolution Mechanism**: Record user revision feedback, continuously improve writing quality
- **Character Tracking**: Auto-check for new characters, maintain relationship maps
- **Foreshadowing Management**: Auto-record set-up foreshadowing, ensure callbacks
- **Context Awareness**: Auto-read previous chapters, character cards, foreshadowing, etc. during writing
- **Quality Constraints**: Word count control (2500-3500 words/chapter), vividness, immersion, tension — eight major writing principles

***

## Support

If this project helps you, feel free to support us. Your support directly fuels continued development and maintenance.
![good](assets/good.jpg)
