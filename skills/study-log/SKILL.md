---
name: study-log
description: 'Logs a Study Buddy session to its Study Log doc. Use ONLY in a chat where Study Buddy is running (a Study Log doc was made or linked here): at session end, on interruption, or "log it".'
metadata:
  version: "0.3.1"
---

# Study Log

Record a session in the subject's Study Log doc. Append one entry at the bottom of the Session Log, then update Current Status at the top.

**Activation check:** write only in a Study Buddy chat, meaning one where Study Buddy created or linked a "<Subject> Study Log" doc earlier in this same chat, or where Study Buddy setup is running. Elsewhere, "log it" means something else: answer normally and don't touch any doc.

**During setup:** if Current Status starts with "Setup in progress", or setup is still running in this chat, follow the "If setup is interrupted" section of the study-setup skill instead of writing a normal entry. If the doc doesn't exist yet, create it first, as study-setup Step 2 describes.

Use this skill:
- at the end of every session;
- whenever the learner says "log it";
- when a session is interrupted;
- when the study-session skill finds a session in the chat that was never logged.

## Rules

- **Append only.** Add the new entry at the very end of the Progress Log tab. Session Log is the tab's last section, so that is where entries go. Never edit or delete earlier entries. The one exception is completing a "(paused)" entry (see below).
- **Then update Current Status.** Replace the list under the Current Status heading with fresh values (see below).
- **No scores in chat.** After logging, confirm in one line, for example "Logged Session 7." Give numbers only if the learner asks for them.
- **Docs tools.** Before the first docs call, load the docs skill if one is listed. Otherwise call the docs `guide` with topic.index, plus topic.editing before ticking a checkbox or replacing a whole section. Read only what you need: the outline, the last entry and Current Status.

## Entry format (exact)

Send each line as its own paragraph (a blank line between lines) so the doc shows one field per line. Put the Covered bullets directly under their label.

```markdown
### Session [n] — [date]

**Module:** [name] | **Topic:** [topic]

**Duration:** [approx, and voice/text]

**Covered:**

- [2–4 bullets]

**Exercise:** [what the learner did] — **Result:** [how it went, key feedback]

**Drill:** [questions] — **Score:** [x/5]

**Readiness:** [x/10 — one-line reason]

**Strengths:** [what they did well]

**Weak spots:** [specific gaps to revisit]

**Homework:** [tasks before next session]

**Next session plan:** [topic + focus]

**Overall progress:** [module X of Y, ~Z%]

---
```

## How to fill each field

- **[n]:** the last entry's number plus one. Session 0 is the setup session. Paused entries count as sessions.
- **[date]:** today, written like "10 Dec 2026". Use the current-time tool if one is available.
- **Duration:** an estimate from the message times if they're visible, otherwise from the length of the exchange. Write it like "~45 min, voice", "~30 min, text" or "~40 min, voice + text".
- **Exercise result:** an honest verdict plus the one or two most useful pieces of feedback.
- **Score (x/5):** the drill questions' average, graded honestly:
  - 5 = a strong answer that an examiner or interviewer would rate top.
  - 3 = acceptable, with clear gaps.
  - 1 = major gaps.
  For a mock, use the overall score. For a quick session with no drill, write "—".
- **Readiness (x/10):** measured against the anchor in Current Status. Move it only on evidence from this session, and give the reason in one line.
- **Weak spots:** specific gaps, such as "mixes up anaphase and telophase", not "needs more practice".
- **Overall progress:** module X of Y, and Z% = weeks whose Done-when check is ticked ÷ total weeks in the curriculum.

## Update Current Status

Replace the list under Current Status, keeping its layout (see the study-setup template):

- **Current module and week.**
- **Overall progress** (the same as in the entry).
- **Top 3 weak spots:** older gaps that are still unresolved, merged with today's.
- **Project status.**
- **Target date:** unchanged unless the learner agreed to a change.
- **Readiness** (the same as in the entry).
- **Pace:** on track, or n weeks behind or ahead. Compare the curriculum week with the calendar weeks since Started.
- **Started:** unchanged.
- **Last session:** the number and date.
- **Commitment:** unchanged unless the learner changed it.

If the week's Done-when check was met in this session, tick it in the Curriculum tab.

## Paused and recovered sessions

- **Interrupted session.** If the learner leaves, the call drops, or they say "pause" or "stop here", log what happened so far under the heading `### Session [n] — [date] (paused)`. Write "—" for fields that don't apply yet, and set Next session plan to "Finish: <what's left>". Update Current Status as usual.
- **Never-logged session.** If the study-session skill finds one during Resume, log it the same way, using its original date if that's known.
- **Completing a paused session later.** Fill in the remaining fields of that same entry and change "(paused)" to "(completed [date])". This is the only edit ever made to an earlier entry. Then update Current Status.

## If the doc can't be read or written

Tell the learner in one line right away. Then print the full entry in a code block, followed by the new Current Status list, so they can paste both into the doc. Never say it was saved when it wasn't. In voice, say it briefly and mention that the text is in the chat.
