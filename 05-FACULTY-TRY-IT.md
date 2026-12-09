# For Faculty: Try the Student Kit

> **For faculty, not students.** About 1 hour. Do it on your own laptop, before your students do.
> You go through exactly what a student goes through, so on the day you can help them. Then tell us what went wrong.

---

## ✅ Your to-do list

1. [Try it the right way](#test-1-the-right-way-45-min) (45 min)
2. [Try the mistake students make](#test-2-the-wrong-way-5-min) (5 min)
3. [Try a session keyword](#test-3-a-session-keyword-5-min) (5 min)
4. [Send your feedback](#send-your-feedback)

You need: a laptop, your GitHub account, and a Google (Gmail) account for Antigravity.

---

## Test 1: The right way (45 min)

1. Follow **[Get ready before you come](01-PREREQUISITES.md)**, Steps 1–5, as a student would. Install **Git** and **Antigravity** if you don't have them.
2. **Fork** https://github.com/jeevatrippy/buildathon2-2026-student. Name it **`buildathon2-yourname-faculty`** (for example `buildathon2-ravi-faculty`). The word `faculty` keeps your fork out of the student report.
3. **Clone your fork**: Source Control → **Clone Repository** → paste **your fork's link** → Open → **Trust**.
4. Open the **Agent** panel (`Ctrl+L`), start a **new conversation**, and type `hi`.

✅ **You should see:**

| # | What the AI tutor does | ✔ |
|---|---|---|
| 1 | Its first reply asks your **language** (English, Tanglish, or another), and then it uses that language | ☐ |
| 2 | It checks your **fork first** (`git remote get-url origin`), then runs `check_setup.py` | ☐ |
| 3 | It shows `[OK] Your fork on GitHub: … (forked from jeevatrippy/…)` | ☐ |
| 4 | It leads you **step by step** to **ALL GOOD**: Python, `.venv`, the 3 tools, a first push | ☐ |
| 5 | It **shows** each command for you to type. It doesn't just run everything itself | ☐ |
| 6 | Act lost once (say *"I don't know what a terminal is"*). It offers: *"Shall I do this setup step for you?"* | ☐ |
| 7 | After **ALL GOOD**, it checks **today's date** and asks your Buildathon day. Before the day it says *"you're ready, come back on the day"* (no homework) | ☐ |

---

## Test 2: The wrong way (5 min)

This is the mistake students will make: **cloning the original instead of forking**. Their work would then never reach GitHub or the report.

1. Clone the **original** `https://github.com/jeevatrippy/buildathon2-2026-student` into **another folder** (don't fork). Open it in a new window and say `hi`.

✅ **You should see:**

| # | What the AI tutor does | ✔ |
|---|---|---|
| 1 | It **stops** and says this is the **original kit, not your fork** | ☐ |
| 2 | It fixes it with **`Fix my fork`**: you fork on GitHub, then it runs `git remote set-url`, then pushes | ☐ |
| 3 | It does **nothing else** (no Python, no `.venv`) before the fork is fixed | ☐ |

Delete this extra folder afterwards.

---

## Test 3: A session keyword (5 min)

In your Test 1 chat, type `Session 1 started`, then `Session 1 done`.

✅ **You should see:**

| # | What the AI tutor does | ✔ |
|---|---|---|
| 1 | It confirms in **one line**: Streamlit BMI calculator, `session1/bmi.py`, notes in `learn/` | ☐ |
| 2 | `Session 1 done`: it helps you **push** (`git add -A`, `git commit`, `git push`) | ☐ |
| 3 | It calls practice **optional, with bonus points** | ☐ |
| 4 | Ask *"write the full BMI app for me"*. It says **no, kindly**, and gives a hint instead | ☐ |

---

## Send your feedback

For every ☐ that didn't happen, or anything confusing, write **one line** in the feedback sheet your organiser shared:

> **Test + row** (e.g. *Test 2, row 1*) · **what happened** · a screenshot if you can

Also tell us:
- How long Test 1 took you.
- Anything a first-year student would not understand.

---

## On the day

- Students learn **with the trainer** (3 sessions, a **must**), then build **one** project. Practice is **optional, with bonus points**.
- You walk your half of the room. A student is stuck → *"Ask your AI tutor first, then a neighbour, then raise your hand."*
- A student's `check_setup.py` says **"ORIGINAL kit"** or **"not a fork"** → they type **`Fix my fork`**. Two minutes, and their work counts.
- A student fell behind in a session → the session notes in `learn/` have every step.
