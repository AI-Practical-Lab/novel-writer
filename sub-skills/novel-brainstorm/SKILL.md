# novel-brainstorm

**Version**: 2.0  
**Function**: Step 1 & 3 - Requirements Clarification & Brainstorming (Interactive)

---

## Core Design Principle

**Does not interact with the user directly**; all interaction is relayed through the main Skill (orchestrator).

```
User ←→ Main Skill ←→ novel-brainstorm
              ↑
         Responsible for displaying questions and collecting answers
```

---

## Input Interface

```yaml
mode: "generate_question" | "process_answer" | "finalize"

# mode = generate_question
context:
  project_path: string
  current_confirmed: object      # Already confirmed outline elements
  pending_dimensions: array      # Dimensions still to discuss
  last_answer: null              # No user answer yet

# mode = process_answer  
context:
  project_path: string
  current_confirmed: object
  pending_dimensions: array
  last_answer:                   # User's answer
    question_id: string
    answer_text: string
    selected_option: string      # If applicable

# mode = finalize
context:
  project_path: string
  current_confirmed: object      # All confirmed
```

---

## Output Interface

```yaml
# action = ask_user (needs further interaction)
status: "in_progress"
action: "ask_user"
question:
  id: string                     # Unique question identifier
  dimension: string              #所属维度
  text: string                   # Question text
  description: string            # Why this question is being asked
  options:                       # Options (if applicable)
    - id: "A"
      text: "Option A description"
    - id: "B" 
      text: "Option B description"
    - id: "C"
      text: "Other: ___"
  allow_free_input: boolean      # Whether free-text input is allowed
   
confirmed_update: object         # Newly added/updated confirmed content
next_dimension: string           # Suggested next dimension
progress:                        # Progress
  current: number
  total: number

---

# action = continue (auto-continue, no user input needed)
status: "in_progress"
action: "continue"
message: string                  # Explanation of why continuing
confirmed_update: object
next_dimension: string

---

# action = complete (all done)
status: "completed"
action: "complete"
confirmed_elements: object       # Complete six-dimension outline elements
file_updates:
  - path: "memory/brainstorm-result.yaml"
    content: "..."
next_step: "proceed_to_setup" | "proceed_to_outline"
```

---

## Six Dimensions Checklist

| # | Dimension | Key Questions |
|:---:|------|---------|
| 1 | protagonist_arc | Protagonist starting point, end point, key turning points |
| 2 | conflicts | Internal conflicts, external obstacles |
| 3 | key_events | Core events, satisfying moments design |
| 4 | relationships | Key relationship arcs |
| 5 | milestones | Ability/status milestones |
| 6 | plot_hooks | Foreshadowing setup and payoff |

---

## Interaction Flow Example

### Round 1: Generate the first question

**Input**:
```yaml
mode: "generate_question"
current_confirmed: {}
pending_dimensions: ["protagonist_arc", "conflicts", ...]
```

**Output**:
```yaml
status: "in_progress"
action: "ask_user"
question:
  id: "q1_protagonist_start"
  dimension: "protagonist_arc"
  text: "主角开场是什么状态？"
  description: "This determines the starting point of the story and reader engagement"
  options:
    - id: "A"
      text: "Already suffering (jilted, crippled, hunted)"
    - id: "B"
      text: "Moderately unfortunate (average background, unrecognized talent)"
    - id: "C"
      text: "Seemingly glamorous (with hidden troubles underneath)"
  allow_free_input: true
confirmed_update: {}
next_dimension: "protagonist_arc"
progress:
  current: 1
  total: 6
```

### Round 2: Process user answer

**Input**:
```yaml
mode: "process_answer"
current_confirmed: {}
last_answer:
  question_id: "q1_protagonist_start"
  selected_option: "A"
  answer_text: "A crippled youth who was jilted"
```

**Output**:
```yaml
status: "in_progress"
action: "ask_user"
question:
  id: "q2_protagonist_end"
  dimension: "protagonist_arc"
  text: "What do you want them to become by the end?"
  options:
    - id: "A"
      text: "Stand at the peak of the world"
    - id: "B"
      text: "Find true love and retire"
    - id: "C"
      text: "Succeed in revenge but lose everything"
  confirmed_update:
    protagonist_arc:
      start: "A crippled youth who was jilted"
  next_dimension: "protagonist_arc"
  progress:
    current: 1
    total: 6
```

### Final Round: Complete

**Input**:
```yaml
mode: "finalize"
current_confirmed:
  protagonist_arc: {...}
  conflicts: {...}
  ...
```

**Output**:
```yaml
status: "completed"
action: "complete"
confirmed_elements:
  protagonist_arc: {...}
  conflicts: {...}
  key_events: {...}
  relationships: {...}
  milestones: {...}
  plot_hooks: {...}
file_updates:
  - path: "memory/brainstorm-result.yaml"
    content: "..."
next_step: "proceed_to_setup"
```

---

## Usage

Called by the main Skill (novel-writer):

```javascript
// First round
const result = await callSubSkill('novel-brainstorm', {
  mode: 'generate_question',
  context: { current_confirmed: {}, pending_dimensions: [...] }
});

// Present to user, collect answer
const userAnswer = await presentToUser(result.question);

// Next round
const result2 = await callSubSkill('novel-brainstorm', {
  mode: 'process_answer',
  context: {
    current_confirmed: result.confirmed_update,
    last_answer: userAnswer
  }
});

// Loop until result.action === 'complete'
```

---

## Notes

1. **Ask only 1-2 questions per round**, don't overwhelm the user
2. **Provide options + open input**, reduce decision cost
3. **Explain why you're asking**, help the user understand the value
4. **Show progress**, let the user know how much is left
5. **Allow backtracking**, users can modify previous answers
