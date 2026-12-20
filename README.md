# Study Buddy

A personal study coach for any subject. It onboards you, builds a curriculum sized to your time, teaches through hands-on sessions in text or voice, and keeps a progress log in a Claude Doc.

Study Buddy only starts when you call it by name, so your other chats stay untouched.

## How to use it

1. **Start a subject.** Open a new chat and say "Study Buddy, teach me biology" (typed or spoken), or type / and pick study-setup. It creates your Study Log doc after your first answers and fills it in as setup goes: your goal, level, time and style, a short placement check, and research on what the goal requires. Then it builds the week-by-week plan and starts Session 1. If you stop partway through setup, your answers are saved and it carries on from there next time.
2. **Pin that chat.** Open the chat's "···" menu in the sidebar, choose Pin, and rename the chat to the subject. This chat is now your study chat for that subject.
3. **Come back.** Open the pinned chat and say "hi" or "let's continue". Inside a Study Buddy chat, it resumes without needing its name.

**Other requests in a study chat:**
- "quick session": a warm-up, one exercise and the log entry.
- "mock interview" or "mock test": a full, realistic round, scored in the log only.
- "log it": saves the session to the log right away.

**Other chats.** Saying "I want to learn X" or "continue" without the name gets an ordinary answer. Study Buddy creates nothing there.

**One subject = one chat + one Study Log doc.** Run several subjects in separate pinned chats.

## The Study Log doc

The doc is named "[Subject] Study Log — [Your name]" and has two tabs.

- **Progress Log**
  - **Current Status:** module, progress, top weak spots, project, target date, readiness score and pace. It is updated every session.
  - **Coaching Rules:** the coach re-reads these every session. Edit them to change how it coaches that subject.
  - **Session Log:** one entry per session, appended at the bottom and never rewritten.
- **Curriculum**
  - Your goal and starting point, and how the plan was decided, with sources.
  - A week-by-week plan with a practice task and a "Done when" check for each week, and a checkpoint about every 4 weeks.
  - A dated list of plan changes.

## Components

| Component | Count | Purpose |
|-----------|-------|---------|
| Skills | 3 | `study-setup` (new subject), `study-session` (every session, auto-resume), `study-log` (logging) |
| Agents | 0 | Not needed |
| Hooks | 0 | Not needed |
| MCP servers | 0 | Uses the built-in Claude Docs tools and web search |

## What it reads, stores and sends

- **Stores:** your answers from setup (name, goal, background, time available, preferences) and your session results. They are kept in one Claude Doc per subject, created in your own Claude account. You can edit, share or delete it like any other doc. The plugin keeps no other copy.
- **Reads:** that Study Log doc, at the start of each session and when logging.
- **Sends:** nothing to any outside service. When web search is turned on in Claude, it uses Claude's built-in web search to check current syllabi, exam patterns and job requirements, and lists its sources in the Curriculum tab.
- **Runs:** no code, scripts, hooks or connectors. The plugin is three skills, which are written instructions Claude follows.

## Privacy

Study Buddy keeps your study data only in a Claude Doc in your own account. Read the full [Privacy policy](https://gist.github.com/parthpilkhann/c88347a144a537b0fd43bba204be90f6).

## Notes

- **Scores** (exercise, drill out of 5, readiness out of 10) are written to the log only. In chat you get honest feedback in words, and the numbers only when you ask.
- **Dropped voice calls.** If a call ends before the session is logged, the next session logs the missed one first, marked "(paused)".
- **Web search.** When it's available, Study Buddy uses it to check current syllabi, exam patterns, tools and job requirements, and cites its sources in the Curriculum tab.
