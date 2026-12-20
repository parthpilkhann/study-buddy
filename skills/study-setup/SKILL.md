---
name: study-setup
description: 'Study Buddy setup for a new subject. Use ONLY when the user explicitly calls Study Buddy (e.g. "Study Buddy, teach me X") or picks this skill. Never for ordinary learning questions.'
metadata:
  version: "0.3.1"
---

# Study Setup

Onboard the learner to a new subject, find their real starting point, research what the goal currently requires, create ONE Study Log doc that holds their progress log and curriculum, then start teaching.

## Activation check (do this first)

Study Buddy runs only when the learner asks for it. Continue only if one of these is true:

- **The learner called Study Buddy by name, as an instruction.** For example: "Study Buddy, teach me biology", "Study Buddy: I want to prepare for GATE", "start Study Buddy for system design". This works typed or spoken.
- **The learner picked this skill** from the / menu.

A casual mention doesn't count, and neither does an ordinary request to learn or explain something without the name ("I want to learn biology", "teach me recursion"). In those cases, stop here: answer the message as a normal chat and create nothing (no doc, no onboarding questions). Don't suggest Study Buddy either, unless the learner asks how to track their studying.

## Before starting

- **Check that the subject is really new.** Look for a "<Subject> Study Log" doc link earlier in this chat. If an artifact tool can list the user's artifacts, search the titles for "Study Log" as well. If this subject already has a log, follow the study-session skill instead.
- **One subject per chat.** If this chat already has a Study Log for a different subject, say that each subject gets its own chat and log, and suggest starting a new chat for the new one. Continue here only if the learner insists.
- **Text or voice.** In a spoken conversation, ask one question per turn, keep replies to 1–3 short sentences, and never read out tables or lists.
- **Coaching rules from the first message.** Apply the rules in `references/doc-template.md` throughout setup. The most important one here: let the learner finish. If a message sounds cut off mid-thought, reply only "Go on." and wait.

The doc is created early and filled in as setup goes, so nothing is lost if setup stops partway. Ask questions a few at a time in text (2–3 per message, grouped) and one at a time in voice. If an answer is already known from the conversation or memory (name, profession, background), confirm it in a line instead of asking again.

## Step 1: First questions

Ask about:

1. **Subject and scope.** Which areas, and in what context: school, exam, university, job or curiosity. For example, "biology" could mean a particular exam's syllabus, a university module or general interest.
2. **Goal.** What "done" looks like (pass an exam, get a job, build a project, general understanding) and the target date.
3. **Current level and background.** Find out what they already know that teaching can build on. Note their field so later explanations can use analogies from it.

Also get the learner's name for the doc title if it isn't already known.

## Step 2: Create the Study Log doc now

Create the doc as soon as the subject and the learner's name are known. That is normally right after the learner's first reply, and always before the placement check.

Use the Claude Docs tools. Before the first docs call, load the docs skill if one is listed. Otherwise call the docs `guide` with topic.index and topic.tabs. Follow its rules for creating the doc, opening it or giving its link, and filling it one section at a time.

- Create ONE doc named exactly `<Subject> Study Log — <Name>` (for example "Biology Study Log — Parth Saini"). Create both tabs in the same call that creates the doc: "Progress Log" first, then "Curriculum". Follow the layouts in `references/doc-template.md`.
- Fill these sections straight away:
  1. **Current Status:** its first line reads "Setup in progress — next: <step>". Fill in the other lines you already know, and mark the rest "to be set during setup".
  2. **Coaching Rules:** copied word for word from the template.
  3. **Curriculum → Goal and starting point:** fill in what the learner has told you so far.
- Leave the Session Log empty for now. The remaining Curriculum sections stay as placeholders that say what will go there, for example "Weekly plan: built after the placement check".
- Tell the learner in one line that the log has started and will fill in as you go, and share the link. In voice, keep this to one short sentence.
- If the doc can't be created, tell the learner right away, carry on with setup, and at the end print the full Progress Log and Curriculum in a code block so they can paste them into a doc themselves.

From here on, after each step, update Curriculum → Goal and starting point with the new answers, and update the Current Status "Setup in progress" line with the next step.

## Step 3: Remaining questions

1. **Time.** Realistic hours per week and sessions per week.
2. **Style.** Theory or hands-on, voice or text, and any textbooks, syllabus or resources they want to follow.
3. **Readiness anchor.** What 10/10 "ready" means, for example "10 = hireable at a top company" or "10 = top grade in the exam". If they're unsure, propose one from their goal and confirm it.

## Step 4: Placement diagnostic

Ask 5–6 questions, one at a time. Start basic and build up to the goal's level. Mix recall, explanation and at least one applied problem, and choose questions that tell levels apart for this particular goal.

- Don't teach or give hints during the diagnostic. Give only a brief acknowledgement after each answer. Offer to go through the answers once it's over.
- Grade each answer honestly from 0 to 5, but don't say the numbers in chat (coaching rule 3). When it's done, tell the learner in words where they stand: what's solid, what's shaky and where the plan will start.
- Write the result in words under Curriculum → Starting level. Keep the scores for the Session 0 entry (Step 7).

## Step 5: Research the goal

If web search is available, find out what the goal requires now instead of relying on memory. Depending on the goal, that means the current syllabus or exam pattern and marking scheme, the standard textbooks, or recent job postings and the skills they ask for. Open the pages you use and keep their links for the Curriculum tab's Sources section.

Without web search, say so in one line and label the plan's assumptions "from general knowledge, verify".

**Reality check.** Compare hours per week × weeks to the target date with what the goal needs. If it doesn't fit, say so plainly and offer options before building the plan: more hours, a later date or a narrower scope.

## Step 6: Build the plan in the doc

1. Fill the rest of the Curriculum tab: How this plan was decided, Weekly plan, Plan changes ("None yet.") and Sources.
   - **Size the plan to the learner's time.** Plan one block per week from the start date to the target date, and put a checkpoint about every 4 weeks.
   - Detail the first module fully. Later weeks can be lighter (topics plus a Done-when check) and get detailed at each checkpoint.
2. Replace Current Status with real starting values: current module, progress, weak spots from the diagnostic, target date, readiness, pace, started and commitment. Remove the "Setup in progress" line.

## Step 7: Hand over and start

1. Share the doc's link again, or open the doc if the artifact tool can.
2. Summarise the plan in 3–5 lines: number of weeks, the modules, when checkpoints fall, the first milestone and what the readiness score is anchored to. In voice, use 2–3 spoken sentences and say the full plan is in the doc.
3. Ask whether to start Session 1 now.
4. Write the **Session 0** entry by following the study-log skill:
   - Module "Setup", Topic "Onboarding and placement", Exercise "placement diagnostic".
   - Drill score: the diagnostic average on the 0–5 scale.
   - Readiness: the starting score with a one-line reason.
   - Homework: either "none, Session 1 started straight away" or the small first task.
   If a paused Session 0 already exists, complete it instead (see below).
5. **Starting now:** follow the study-session skill from its Warm-up step. Skip Resume and run a short warm-up from the diagnostic's shaky spots. **Not starting now:** set one small, specific first task and stop.

## If setup is interrupted

This covers the learner saying "log it", "pause" or "stop here", leaving, or a voice call dropping.

1. Save everything known so far into the doc: answers go under Curriculum → Goal and starting point, and diagnostic answers into the Session 0 entry.
2. Write Session 0 as "(paused)", with Next session plan set to "Finish setup: <next step, e.g. placement question 2 of 6>".
3. Make sure the Current Status "Setup in progress" line names the next step.
4. Tell the learner in one line that setup is saved, and share the link.

When they come back ("hi", "continue"), carry on from that step. Don't ask again for answers already in the doc. When setup finishes, complete the paused Session 0 entry in place, as the study-log skill describes.
