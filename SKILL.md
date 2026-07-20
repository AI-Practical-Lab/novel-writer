---
name: novel-writer
description: "Novel writing engine (v3.0). Mandatory validation + checkpoint + evolution mechanism. Supports the full process from concept to completion for long-form novels. Trigger: user says write novel, create story, serialize, etc."
metadata: {"clawdbot":{"emoji":"📚"}}
---

# novel-writer v3.0

**Core Philosophy**: Text conventions are no match for code constraints. Use scripts for mandatory validation, checkpoints for recoverability, and evolution mechanisms for continuous improvement.

---

## Project Output Path

**Path rule**: `~/Documents/{book_name}/`

- Directory name uses **pure Chinese characters**, matching the book title exactly
- Example: 《He Raised the Emperor》 → `~/Documents/He Raised the Emperor/`
- Example: 《The Hidden Prime Minister》 → `~/Documents/The Hidden Prime Minister/`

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

---

## Core Architecture

```
User ←→ novel-writer (orchestrator)
           │
           ├── scripts/validate_step.py (mandatory validation)
           ├── scripts/checkpoint.py (snapshot/rollback)
           └── Sub-Skills (execute specific tasks)
```

**Iron Laws**:
1. Every step must run the validation script upon completion
2. Validation failure = blocked, cannot be skipped
3. Auto-create checkpoints at key nodes

---

## State Machine (with Mandatory Validation)

### Step 0: init
```
Action: Initialize project
Validation: scripts/validate_step.py --step 0
Output: status.md (initial state)
```

### Step 1: brainstorm ⚠️ Must discuss with user
```
Action: Discuss and confirm the following six elements with the user
  1. Book title (provide 3-5 options for the user to choose from, or accept the user's own title)
  2. Length (short/medium/long, explain word count range)
  3. Narrative perspective (third person/first person/dual perspective, explain pros and cons)
  4. Story scope (focus on a specific period / full life)
  5. Emotional tone (e.g., suspenseful, touching,热血, lighthearted, etc.)
  6. Writing style (see [Style Selection Guide] below)

[Style Selection Guide]
Writing style is the core规范 of the writing process and must be determined in the brainstorming phase. Common options:

A. Verb-Driven (recommended for web novels)
   - Characteristics: Short sentences, fast-paced, information-dense, action-first
   - Forbidden: Adjective piling, long clauses, psychological adjectives
   - Examples: "Dafeng's Night Watchman," "Lord of the Mysteries"
   - Suitable for: Suspense, political intrigue, survival stories

B. Restrained & Elegant
   - Characteristics: Emotionally reserved, art of omission, classical nuance
   - Forbidden: Overly direct sentiment, modern colloquialisms, excessive explanation
   - Examples: "Nirvana in Fire," "Joy of Life"
   - Suitable for: Historical dramas, political intrigue, emotional stories

C. Humorous & Snarky
   - Characteristics: Rich internal monologue, modern memes, lighthearted tension relief
   - Forbidden: Overly sentimental, heavy and oppressive
   - Examples: "My Senior Brother Is Too Steady," "Dafeng's Night Watchman"
   - Suitable for: Power fantasies, time travel, system novels

D. Passionate &热血
   - Characteristics: Memorable quotes, high emotional energy, strong confrontations
   - Forbidden: Dragging, hesitation, excessive scheming
   - Examples: "Battle Through the Heavens," "Sword of the Snow"
   - Suitable for: Xianxia, martial arts, leveling-up stories

E. Suspenseful & Oppressive
   - Characteristics: Atmosphere building, information asymmetry, layer-by-layer revelation
   - Forbidden: Premature unmasking, flat narration
   - Examples: "Lord of the Mysteries," "The Lost Tomb"
   - Suitable for: Suspense, horror, detective stories

[Style Specification Template] (write into project_info.md after confirmation)
- Style type: xxx type
- Core principle: (one sentence summary)
- Sentence norms: (paragraph length, sentence length)
- Forbidden vocabulary: (list specific forbidden words)
- Psychological description: (how to express)
- Dialogue norms: (format requirements)
- Chapter hook: (ending requirements)

State lock (write to status.md):
  "Current task: waiting for user confirmation of {element name}"
  Update as each element is confirmed:
  "- [x] Book title confirmed: xxx"
  "- [x] Length confirmed: xxx"
  "- [x] Style confirmed: xxx"
  ...

Validation:
  scripts/validate_step.py --step 1 --book-name "{book_name}"
  
Checklist:
  □ status.md contains "Book title confirmed"
  □ status.md contains "Length confirmed"
  □ status.md contains "Perspective confirmed"
  □ status.md contains "Scope confirmed"
  □ status.md contains "Tone confirmed"
  □ status.md contains "Style confirmed"
  □ project_info.md contains the complete [Style Specification Template]

Blocking rule: All six elements must be confirmed before entering Step 2
```

### Step 2: project_init ⚠️ First mandatory blocking point
```
Action: Create project directory
Commands:
  mkdir -p ~/Documents/{book_name}/{config,memory,chapters,deliverables}
  echo "# {book_name}" > ~/Documents/{book_name}/config/project_info.md

Validation (must pass all):
  scripts/validate_step.py --step 2 --book-name "{book_name}"
  
Checklist:
  □ Directory exists: ~/Documents/{book_name}/
  □ All subdirectories present: config/, memory/, chapters/, deliverables/
  □ project_info.md exists and is non-empty

Failure handling: Report error and stop, do not proceed to Step 3
Checkpoint: Auto-create step_2_complete.checkpoint upon validation pass
```

### Step 3: world_building ⚠️ Second mandatory blocking point
```
Action: Build world settings and character profiles
Outputs (all required):
  1. config/worldbuilding.md     - Era background, key scenes, systems and customs
  2. config/characters.md        - Protagonist and supporting character biographies
  3. memory/character_cards.md   - Structured character cards (YAML)
  4. memory/relationship_map.md  - Character relationship map

Validation:
  scripts/validate_step.py --step 3 --book-name "{book_name}"

Checklist:
  □ All four files exist
  □ Each file has > 500 words
  □ character_cards.md contains YAML structures for at least 3 characters

Failure handling: List missing files, forbid entering Step 4
Checkpoint: Create step_3_complete.checkpoint upon validation pass
```

### Step 4: volume_outline
```
Action: Design three-volume themes, core conflicts, emotional arcs
Output: config/volume_outline.md
Confirmation: User reviews and explicitly confirms

Validation:
  scripts/validate_step.py --step 4 --book-name "{book_name}"

Checklist:
  □ volume_outline.md exists
  □ Contains plans for at least 3 volumes
  □ User has confirmed (confirmation record in status.md)

Checkpoint: Create step_4_complete.checkpoint after confirmation
```

### Step 5: volume_chapter_outline ⚠️ Must execute before starting each volume
```
Trigger conditions:
  - New project starting on Volume 1
  - Previous volume complete, moving to next volume

Action: Generate plot summaries for all chapters in the current volume
Output: config/volume_{X}_chapter_outline.md

[Four Principles of Chapter Progression] ⚠️ Absolutely inviolable

**Principle 1: Causality**
- Each chapter's crisis must develop from the previous chapter's隐患
- No standalone events — every chapter must build on the previous one; new crises cannot appear out of nowhere
- Format requirement: Each chapter outline must specify "crisis source" (which隐患 from the previous chapter)

**Principle 2: Choice + Cost**
- The protagonist must make a clear choice each chapter (active choice, not passive endurance)
- Every choice has a cost; this cost becomes the next chapter's crisis
- Format requirement: Each chapter outline must specify "protagonist's choice" and "隐患 planted"

**Principle 3: Escalation**
- Crises must escalate layer by layer, like a rope pulled ever tighter
- Progress from "might be exposed" → "about to be exposed" → "already exposed"
- Repeating the same level of crisis is forbidden

**Principle 4: Rhythm Weight** ⚠️ Use chapter count to reflect pacing
- **Transition phase**: Move quickly; use only 1 chapter per year/event, or even merge multiple events into 1 chapter
- **Buildup phase**: Accumulate tension; each chapter brings closer to the crisis core than the last
- **Climax phase**: Elaborate in detail; split one major event into 3-6 chapters, taking 40%+ of the volume's length
- **Resolution phase**: Emotional release, wrap up quickly; each chapter resolves one problem

[Weight Marking Standards]
| Weight | Meaning | Suggested Chapters | Usage |
|--------|---------|-------------------|-------|
| ⭐ | Transition | 1 chapter/year or less | Time passage, daily exposition |
| ⭐⭐ | Buildup | 1-2 chapters | Tension accumulation, initial crisis signs |
| ⭐⭐⭐ | Turning point | 2-3 chapters | Major changes, deteriorating situation |
| ⭐⭐⭐⭐ | Pre-climax | 3-4 chapters | Final battle preparation, direct confrontation |
| ⭐⭐⭐⭐⭐ | Major climax | 4-6 chapters | Most exciting segment of the entire book, detailed展开 |

[Outline Format Requirements]
Each chapter must include the following elements:
```
Chapter X: Chapter Title
- Time: Specific time point
- Weight: ⭐-⭐⭐⭐⭐⭐
- Crisis source: Which隐患 from the previous chapter
- Core conflict: What problem this chapter solves
- Protagonist's choice: What decision the protagonist makes
-隐患 planted: What new crisis this choice creates
- Leading to next chapter: How the next chapter is introduced
```

[Mandatory Constraints] ⚠️ Absolutely inviolable
  1. **Only write current volume content**: Strictly limited to the time range and plot defined for the current volume in volume_outline.md
  2. **Don't write previous volume content**: Previous volume events are only briefly mentioned in "continuity context," not elaborated
  3. **Don't write next volume content**: No next volume content should leak into the current volume outline
  4. **Ensure inter-volume continuity**:
     - Current volume first chapter: Briefly explain the state inherited from the previous volume
     - Current volume final chapter: Clearly define the ending state, setting up the next volume
  5. **Clear timeline**: Each chapter's time point must fall within the current volume's defined time range

Violation examples (forbidden):
  ❌ Volume 1 outline contains Volume 2 chapters about "Court Life"
  ❌ Volume 1 final chapter directly写到 accession (this is Volume 3 content)
  ❌ Current volume outline contains dependencies referencing "see next volume"

Correct examples:
  ✅ Volume 1 final chapter: Liu Bingyi is pardoned and released from prison, ending at the court gate (sets up Volume 2)
  ✅ Volume 2 first chapter: Starts with court life, briefly mentioning "pardoned last year"

Process:
  1. Read config/volume_outline.md to understand the current volume's theme and plot scope
  2. [Check time boundaries] Confirm the start and end time of this volume, never cross boundaries
  3. Assign plot to each chapter based on the current volume's chapter count
  4. [Self-check] Verify there is no content outside the current volume's scope
  5. Write to config/volume_{X}_chapter_outline.md
  6. ⚠️ [Auto-review loop] Call scripts/validate_volume_outline.py for review
     - Review the outline against 10 quality standards for excellent web novels
     - If review fails, automatically call the model to revise
     - Loop "review → revise → re-review", up to 5 times
     - Only proceed after review passes
  7. User confirms before entering Step 6

Validation:
  scripts/validate_step.py --step 5 --book-name "{book_name}" --volume {X}

Checklist:
  □ volume_{X}_chapter_outline.md exists
  □ scripts/validate_volume_outline.py executed successfully
  □ Review result is "passed" (or review report exists)
  □ User has confirmed
  □ Contains plot summaries for all chapters in this volume
  □ [New] No重复 elaboration of previous volume content
  □ [New] No premature泄露 of next volume content
  □ [New] Timeline is完全 within this volume's bounds
  □ User has confirmed

Checkpoint: Create volume_{X}_outline_complete.checkpoint after confirmation
```

### Step 6: chapter_loop
```
On entry check:
  - Is this the first chapter of this volume?
  - Does volume_{X}_chapter_outline.md already exist for this volume?
  - If not, execute Step 5 first

On entry update status.md:
  "Current task: Volume {X} Chapter {Y} - waiting for chapter outline discussion"

├─ 6.1: chapter_outline
│   [Pre-checks]
│     1. Read config/volume_{X}_chapter_outline.md, confirm this chapter's plot
│     2. If not the first chapter, read the previous chapter chapters/vol{X}_chapter_{Y-1}.md
│     3. [Continuity check] Confirm timeline, character states, and plot衔接 with the previous chapter
│        - Time: When does this chapter take place relative to the previous one? (same day/next day/days later)
│        - Characters: Do the positions and states at the end of the previous chapter match the beginning of this one?
│        - Plot: Does the previous chapter's ending have foreshadowing that needs to be paid off in this chapter?
│   [Rhythm constraint] Strictly follow the chapter outline; compression or expansion is forbidden
│   
│   Output: memory/chapter_{X}_{Y}_outline.md
│   Validation: File exists + word count > 300
│   
│   [Mandatory confirmation] ⚠️ Required
│     - After creating the chapter outline, must stop and show the content to the user
│     - Clearly ask: "Please confirm the chapter outline. Writing will begin after confirmation."
│     - After user confirmation, update status.md = "Volume {X} Chapter {Y} - outline confirmed, waiting for writing"
│     - ❌ Forbidden: Proceeding directly to Step 6.2 writing without confirmation
│
├─ 6.2: chapter_write
│   Prerequisite: Check status.md state must be "outline confirmed"
│   
│   [Validation script] ⚠️ Must pass before writing
│     python3 scripts/validate_outline_confirmation.py <book_name> <chapter_number>
│     - Validation failure = block flow, must confirm outline first
│   
│   [Context preparation] ⚠️ Must read the following before writing
│   
│   1. Chapter outline positioning: config/volume_{X}_chapter_outline.md
│      - Read the plot summaries of the previous three chapters (Y-3, Y-2, Y-1) if they exist
│      - Read the plot summary of this chapter (Y)
│      - Read the plot summaries of the next three chapters (Y+1, Y+2, Y+3) if they exist
│      - ⚠️ Clear boundaries: what this chapter writes, what previous chapters already wrote, what later chapters will write
│      - ⚠️ Avoid repetition: don't write content from previous chapters
│      - ⚠️ Avoid jumping ahead: don't write content from later chapters prematurely
│   
│   2. Full previous chapter content (if not the first chapter): chapters/vol{X}_chapter_{Y-1}.md
│      - Already includes the ending, no additional reads needed
│      - Ensure timeline continuity and character state consistency
│   
│   3. Character cards: memory/character_cards.md (characters appearing in this chapter)
│   
│   4. Foreshadowing tracking: memory/foreshadowing.md (if any)
│   
│   5. [Style specification] ⚠️ Must read and strictly follow
│      Read: [Style Specification Template] in config/project_info.md
│      - Style type: confirm the style used for this chapter
│      - Sentence norms: paragraph length, sentence length
│      - Forbidden vocabulary: absolutely prohibited
│      - Psychological description: express according to style requirements
│      - Dialogue norms: format must comply
│      - Chapter hook: ending must leave a hook
│      
│      [Style Checklist] (self-check while writing)
│      □ Each paragraph不超过 3 sentences
│      □ Each sentence不超过 15 words
│      □ No forbidden vocabulary used
│      □ Psychological description expressed through action/scene, not adjectives
│      □ Dialogue: one line per person, max two lines
│      □ Strong hook at chapter结尾
│      □ New information or action every 100 words
│   
│   [Scope constraints] ⚠️ Must follow
│     - Only write what this chapter's outline specifies
│     - Don't write content from previous chapters
│     - Don't prematurely write content from later chapters
│     - Leave suspense at the end to set up the next chapter
│   
│   Output: chapters/vol{X}_chapter_{Y}.md
│   Word count: 3000-4000 (mandatory)
│   
│   [Writing Principles] ⚠️ Must follow
│   
│   [Anti-AI-Tone Mandatory Requirements] ⚠️ Absolutely禁止 the following AI-typical sentence patterns
│   
│   一、Forbidden "not...but..." constructions
│     - ❌ Absolutely禁止: "not...but...", "it is not...but rather...", "if anything..."
│     - ❌ Wrong: "He wasn't scared, he was angry" / "This isn't the end, it's the beginning"
│     - ✅ Correct: Show through action and expression, "He clenched his fist, veins bulging on his forehead"
│     - ✅ Correct: Present through concrete scenes, "The door closed; a new storm was just beginning"
│   
│   二、Forbidden other AI-typical expressions
│     - ❌ Forbidden: "in a sense", "from a certain perspective", "in other words"
│     - ❌ Forbidden: "notably", "the key is", "the core is"
│     - ❌ Forbidden: "on the one hand...on the other hand...", "both...and..." (overuse)
│     - ❌ Forbidden: "as the saying goes", "as if in the same way" (excessive metaphors)
│     - ❌ Forbidden: "perhaps", "maybe", "possibly" (overused hedging)
│     - ❌ Forbidden: "suddenly", "abruptly", "all of a sudden" (overused to create tension)
│     - ❌ Forbidden: "however", "but", "yet" (转折 in every paragraph)
│     - ❌ Forbidden: "ultimately", "finally", "in the end" (excessive总结)
│   
│   一、Vividness First
│     - Use details and scene描写, let the reader "see" rather than be "told"
│     - ❌ Wrong: He was very nervous.
│     - ✅ Correct: His fingers tapped the desk unconsciously, fine beads of sweat forming on his forehead.
│     - Use the five senses: sight, hearing, smell, touch, taste
│   
│   二、Immersion Building
│     - Make the reader feel present, experiencing the character's emotions and circumstances
│     - Describe environmental atmosphere: light, temperature, smell, sound
│     - Convey information through the character's sensory experience
│   
│   三、Conflict Tension
│     - Every scene must have conflict or suspense
│     - Conflict types: person vs person, person vs environment, internal conflict
│     - Leave suspense or a hook at the end of each scene
│   
│   四、Purposeful Dialogue
│     - Dialogue must advance the plot and reveal character
│     - ❌ Wrong: "What do you think?" "I don't think it's great."
│     - ✅ Correct: "What do you think?" He raised his teacup, but his gaze wasn't on the other person.
│     - Use action and expression to interrupt dialogue, avoid "back and forth"
│     - Dialogue must have subtext; don't spell everything out
│   
│   五、Pacing Control
│     - Alternate short and long sentences to avoid monotony
│     - Action scenes: use short sentences to build tension
│     - Emotional scenes: use longer sentences to create atmosphere
│     - Don't make paragraphs too long; keep them readable
│   
│   六、Art of Omission
│     - Don't write everything out
│     - Let the reader imagine and deduce
│     - Use暗示 instead of explicit statements
│   
│   七、Strong Opening
│     - The beginning must have a hook
│     - Use: suspense, conflict, dialogue, scene
│     - Avoid long background exposition at the start
│   
│   八、Emotional Resonance
│     - Make the reader care about the character's fate
│     - Show the character's vulnerability and困境
│     - Use concrete events rather than abstract description
│   
│   九、Ending Hook ⚠️ Must leave a hook for the next chapter
│      - The ending must tightly衔接 with the next chapter, leaving a clear hook
│      - Hook types:
│        - Suspense hook: an unresolved question ("Footsteps outside the door — who is it?")
│        - Action hook: a character about to act ("He stood up and walked toward the prison door")
│        - Dialogue hook: ending with dialogue,暗示ing what's about to happen ("'Sir, the envoy has arrived.'")
│        - News hook: important news arrives ("A message from Sweet Springs Palace: the sky-watcher detected an abnormal celestial phenomenon")
│        - Scene hook: scene change,暗示ing change ("In the distance, hoofbeats drew near")
│      - Endings must be concrete, not vague (❌ "A storm is coming" → ✅ "Hoofbeats sounded in the distance; Guo Rang's men had arrived")
│      - Endings must point to a specific event in the next chapter, making the reader want to know "what happens next"
│      - Don't summarize this chapter; instead, open up悬念 for the next chapter
│   Validation (must pass all):
│     1. Basic validation:
│        scripts/validate_step.py --step 6 --chapter {X}_{Y} --book-name "{book_name}"
│        □ File exists
│        □ Word count between 3000-4000
│        □ Opening has punctuation/dialogue
│        □ Contains sensory description
│        □ Contains dialogue
│     
│     2. ⚠️ [New] 10-criteria quality review for excellent web novels (mandatory):
│        scripts/validate_chapter_quality.py "{book_name}" "{X}_{Y}"
│        □ Strong opening (2 pts) - first 3 paragraphs have suspense/conflict/emotion
│        □ Tight pacing (2 pts) - mini-climax every 3-5 paragraphs
│        □ Conflict per chapter (2 pts) - at least 2 conflicts
│        □ Character motivation (2 pts) - clear motivation for protagonist and antagonist
│        □ Purposeful dialogue (2 pts) - dialogue advances plot, has subtext
│        □ Ending hook (2 pts) - leaves悬念 for next chapter
│        □ Information density (2 pts) - new info every 100 words
│        □ Vividness (2 pts) - five-senses描写
│        □ Emotional authenticity (2 pts) - layered emotions
│        □ Anti-AI-tone (2 pts) - natural flow, no AI痕迹
│        
│        Scoring:
│        - 80-100% (16-20 pts): Excellent 🌟
│        - 60-79% (12-15 pts): Good ✅ Passable
│        - 40-59% (8-11 pts): Marginal ⚠️ Suggestions for improvement
│        - <40% (<8 pts): Failing ❌ Must rewrite
│   
│   Update: status.md = "Volume {X} Chapter {Y} - completed, waiting for review"
│   Checkpoint: Create chapter_{X}_{Y}_complete.checkpoint
│   ⚠️ Immediately proceed to 6.3 after completion; cannot skip
│
├─ 6.3: character_check ⚠️ Mandatory after each chapter
│   [Trigger] Executed immediately after Step 6.2; cannot skip
│   [Action] Check characters appearing in this chapter; create character cards for new ones
│   [Process]
│     1. [Extract characters] Analyze this chapter's content; list all characters appearing
│     2. [Compare character cards] Read memory/character_cards.md; mark those without cards
│     3. [Determine importance] For characters without cards:
│        - Read config/volume_outline.md
│        - Read config/volume_{X}_chapter_outline.md
│        - Search for the character's name; check if they appear in later chapters
│        - If appearing ≥2 times → important character, must create character card
│        - If appearing only once → minor角色, optional
│     4. [Create character card] For important characters, create a card including:
│        - id: Pinyin ID
│        - name: Name
│        - roles: Role list
│        - significance: Role in the story
│        - key_events: Key events (optional)
│     5. [Update关系图] If there are new character relationships, update relationship_map.md
│   [Output] Update memory/character_cards.md (if needed)
│   [Validation] Confirm all important characters have character cards
│   [After completion] Proceed to 6.4, wait for user review
│
├─ 6.4: user_review
│   Satisfied → proceed to next chapter
│   Revision → return to 6.1 or 6.2
│   Evolution: write to lessons_learned.md (user revision feedback, improvement directions)
│
└─ 6.5: volume_complete
    Volume not finished → return to 6.1, discuss next chapter
    Volume finished → user confirms, create volume checkpoint, proceed to next volume (Step 5)
```

### Step 7: final_assemble
```
Action: Merge all chapters
Outputs:
  - deliverables/final.md
  - deliverables/final.docx (optional)

Validation:
  scripts/validate_step.py --step 6 --book-name "{book_name}"

Checklist:
  □ final.md exists
  □ Contains all chapters
  □ Total word count meets expectations
```

---

## Validation Script Usage

**Must run before every step transition**:

```bash
# Validate Step 2 (project initialization)
python3 scripts/validate_step.py --step 2 --book-name "He Raised the Emperor"

# Validate Step 3 (worldbuilding)
python3 scripts/validate_step.py --step 3 --book-name "He Raised the Emperor"

# Validate Step 5 (chapter writing)
python3 scripts/validate_step.py --step 5 --chapter 1_01 --book-name "He Raised the Emperor"
```

**Return values**:
- 0 = validation passed
- 1 = validation failed (outputs specific errors)

---

## Checkpoint System

**Create checkpoint**:
```bash
python3 scripts/checkpoint.py create --book-name "{book_name}" --name "step_3_complete"
```

**Rollback to checkpoint**:
```bash
python3 scripts/checkpoint.py rollback --book-name "{book_name}" --name "step_3_complete"
```

**Checkpoint storage**:
```
~/Documents/{book_name}/memory/checkpoints/
├── step_2_complete.checkpoint
├── step_3_complete.checkpoint
├── step_4_complete.checkpoint
└── chapter_1_01_complete.checkpoint
```

---

## Evolution Mechanism

**After each chapter**, write to `memory/lessons_learned.md`:
```markdown
## Chapter: Volume 1 Chapter 1

### User Revision Feedback
- Opening pace too slow
- Protagonist's entrance not strong enough

### Improvement Directions
- Next chapter must have conflict within the first 3 paragraphs
- Character dialogue needs more tension

### Lessons Learned
- Successful foreshadowing: mysterious old man's identity
- Good word count control: 3200 words
```

**After each volume**, generate `memory/volume_{X}_retrospective.md`:
```markdown
## Volume 1 Retrospective

### Theme Execution
- Core conflict progression
- Emotional arc completion

### Character Development
- Protagonist growth trajectory
- Supporting character role assessment

### Foreshadowing Tracking
- Set up: 5
- Paid off: 2
- Pending: 3 (to be handled in Volume 2)

### Improvement Plan
- Increase pacing in Volume 2
- Add more antagonist screen time
```

---

## Error Handling

### Validation Failure
1. Stop current workflow
2. Output specific error message
3. Wait for user指令 (fix/rollback/skip requires explicit user authorization)

### Sub-Skill Execution Failure
1. Retry 3 times
2. Still failing → manual intervention
3. Option to rollback to last checkpoint

### User Dissatisfaction
1. Record revision feedback to lessons_learned.md
2. Loop revisions indefinitely until satisfied
3. Re-validate after each revision

---

## Status File Format (status.md)

```markdown
# {book_name} - Creation Status

**Current Phase**: Step 5 - chapter_loop
**Current Task**: Volume 1 Chapter 3 - outline confirmed, waiting for writing
**Last Updated**: 2026-03-04 12:30

## Progress Statistics
- Chapters completed: 2
- Current word count: 6,500
- Target word count: 300,000

## Checkpoint Log
- 2026-03-04 10:00: step_3_complete.checkpoint
- 2026-03-04 11:00: step_4_complete.checkpoint
- 2026-03-04 12:00: chapter_1_02_complete.checkpoint

## User Confirmation Log
- 2026-03-04 11:00: Volume outline confirmed
- 2026-03-04 12:00: Volume 1 Chapter 1 outline confirmed
```

---

## Usage

The user says "I want to write a novel" to activate.

**First creation**: Start from Step 0
**Continue creation**: Read status.md, continue from recorded state
**Resume creation**: Option to rollback to a specific checkpoint

---

**Remember**: Without validation, it's not complete. Without checking, it's not correct.
