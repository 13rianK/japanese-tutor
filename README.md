# Japanese Tutor — Claude Code Skill

A personalized, structured daily Japanese tutor that runs inside [Claude Code](https://claude.ai/code). Each session teaches new vocabulary, covers a grammar concept, runs a corrected dialogue, and gives graded practice questions — all adapted to your level and saved between sessions.

---

## What It Does

- **Baseline quiz on first run** — 14 questions calibrate your level, pace, romaji preference, and goals before the first lesson
- **Spaced repetition review** — returning sessions open with a smart vocabulary review queue based on confidence and recency
- **5 new words per session** — three example sentences each, memory hooks, and related words
- **Grammar concept** — one focused concept per session with examples and a quick check question
- **Guided dialogue** — you pick from two scenarios; the tutor plays the other person and corrects errors inline
- **10 practice questions** — graded mix of vocabulary, grammar, and translation
- **Progress saved automatically** — all vocabulary, grammar patterns, scores, and notes written to `~/.claude/japanese-tutor/history.md`
- **Streak + milestone tracking** — session streaks and milestone celebrations (5 sessions, 25 words, etc.)
- **On-demand progress report** — say "progress" or "stats" at any time to see a full dashboard
- **Personalized resource recommendations** — at session 15, 30, and 50 (or on request), the tutor recommends curated external tools tailored to your level, goals, and weak areas

---

## Requirements

- [Claude Code](https://claude.ai/code) installed and running
- Claude Code Skills feature enabled (see [Skills documentation](https://docs.anthropic.com/en/docs/claude-code/skills))

---

## Installation

### 1. Clone or download this repo

```bash
git clone https://github.com/13rianK/japanese-tutor.git
```

Or download the ZIP and extract it.

### 2. Copy the skill files into your Claude Code skills directory

```bash
# Create the skills directory if it doesn't exist
mkdir -p ~/.claude/skills/japanese-tutor

# Copy the skill files
cp japanese-tutor/SKILL.md ~/.claude/skills/japanese-tutor/SKILL.md
cp japanese-tutor/resources.json ~/.claude/skills/japanese-tutor/resources.json
```

### 3. That's it

Claude Code automatically detects skills in `~/.claude/skills/`. No restart required.

---

## Usage

### Start a session

In any Claude Code conversation, type:

```
/japanese-tutor
```

Or just say something like "let's do Japanese today" or "start my Japanese lesson" — Claude Code will recognize the intent and load the skill.

**First run:** You'll be walked through a 14-question calibration quiz (~10 minutes). This sets your level, pace, romaji preference, and learning goals. Your answers are saved so future sessions start immediately.

**Returning sessions:** You'll see a progress summary, a spaced repetition review of due vocabulary, then the full lesson.

---

### Check your progress

At any point — mid-session or as a standalone request — say:

```
progress
```

or "stats", "dashboard", "how am I doing". You'll get a full learning dashboard:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Your Japanese Learning Dashboard
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 OVERVIEW
  Level: Lower-Intermediate
  Sessions completed: 8
  🔥 Current streak: 5 sessions
  🏆 Longest streak: 5 sessions

📝 VOCABULARY
  Total words learned: 40
  ★★★ Solid:        12 words
  ★★☆ Building:     20 words
  ★☆☆ New/Review:    8 words

📐 GRAMMAR
  Patterns introduced: 6
  ...
```

---

### Get resource recommendations

At session 15, 30, or 50 the tutor will offer personalized recommendations automatically. You can also ask at any time:

```
What should I study outside of these sessions?
```

or "any recommendations?", "resources". The tutor reads your history and recommends textbooks, vocabulary apps, listening resources, speaking practice, and cultural media — each with a "why this for you" note based on your level, goals, and weak areas.

---

## File Structure

```
japanese-tutor/
├── SKILL.md          # The skill instructions (loaded by Claude Code)
├── resources.json    # Curated resource database for recommendations
└── README.md         # This file
```

**Data files** (created automatically on first run, stored in your home directory):

```
~/.claude/japanese-tutor/
└── history.md        # Your learning history, vocabulary, scores, and notes
```

You can open `history.md` at any time to review your vocabulary list, session log, or personalized learning plan. It's plain markdown — readable in any text editor.

---

## Customization

### Edit the resource database

`resources.json` contains all the external resources used for recommendations. You can add, remove, or update entries. Each resource includes:

- `level` — which learner levels it suits
- `goals` — trip, test, casual
- `pace` — thorough, balanced, brisk
- `why` — explanation shown to the learner

### Modify the skill behavior

`SKILL.md` is plain markdown with instructions for the Claude Code agent. You can edit it to:

- Change the session structure or timing
- Adjust the spaced repetition thresholds
- Add vocabulary topic areas
- Change the milestone thresholds
- Modify the tone and teaching style

---

## How the Skill Works

This skill is a set of natural-language instructions in `SKILL.md` that Claude Code's agent follows during your session. It reads and writes `~/.claude/japanese-tutor/history.md` via Bash to persist your progress between conversations.

There is no separate server or account. Your progress is stored in a file on your computer. The lesson itself, including the history that Claude reads, is processed by Claude like any other Claude Code conversation.

```
/japanese-tutor invoked
        ↓
Claude reads ~/.claude/japanese-tutor/history.md
        ↓
First session? → Baseline quiz → create history.md
Returning?     → Progress summary + spaced repetition review
        ↓
Vocabulary (5 words) → Grammar concept → Dialogue → Practice (10 Qs)
        ↓
Claude grades answers, updates history.md with new words,
grammar patterns, score, streak, and session notes
```

---

## Spaced Repetition

Vocabulary is tracked with three confidence levels:

| Level | Meaning | Review cadence |
|-------|---------|----------------|
| ★☆☆ | New — just introduced | Every session |
| ★★☆ | Building — seen a few times | Every 3 sessions |
| ★★★ | Solid — well retained | Every 7 sessions |

At the start of each returning session, the tutor builds a review queue of up to 5 words that are due. Correct answers upgrade confidence; incorrect answers keep the current level. The `Last Reviewed` session is always updated so words don't get re-queued immediately.

---

## Contributing

Contributions welcome. Some areas that would improve the skill:

- Additional vocabulary topic areas in `SKILL.md`
- More resources in `resources.json` (especially for intermediate and upper-intermediate learners)
- JLPT N3/N2/N1 resource coverage
- Business Japanese topic expansion

Please open an issue before large changes to discuss the approach.

---

## License

MIT — use, modify, and share freely.
