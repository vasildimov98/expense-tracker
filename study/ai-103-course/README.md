# AI-103 Udemy course notes

Notes from the AI-103 Udemy course, written with active recall.

```
ai-103-course/
├── README.md        ← this file: how the system works
├── REVISION.md      ← the revision queue (start every session here)
└── notes/
    └── sNN/         ← one folder per course section
        └── sNN-topic.md
```

## Note-taking loop

One note file per video. A note grows in **parts**, one per ~10-minute chunk (pause at the end of a presentation slide). Each part has its own `Recall`, `Corrections and nuances` and `Gaps`.

**For each ~10-minute part:**

1. **Watch** the chunk.
2. **Pause and recall**: write what you remember under that part's `Recall`, in your own words. Don't look back at the video.
3. **Re-watch** the chunk. Add what you missed straight into the Recall text, as `(gap: ...)` or as an `Entire section gap:` paragraph. When the part is formatted, these become 🔍 markers, and the part's `Gaps` section lists them, so you know what to revise first.
4. **Review**: ask Claude to fix grammar, format the part and push back on anything wrong. Corrections go under that part's `Corrections and nuances`, so you can see what you got wrong.
5. **Add 2–3 self-test questions** to the shared `Self-test` at the bottom.

**When the video is finished:**

6. Update the **"Revise in 60 seconds"** summary at the top and set `Status` to ✅ done.
7. **Queue it**: add the topic to the bottom of [REVISION.md](REVISION.md), unless it's already there.

The "Revise in 60 seconds" summary is the one paragraph to read if you have no time.

## Revision system

[REVISION.md](REVISION.md) is a first-in, first-out queue.

**Every day, before learning something new, revise two topics:**

1. **Yesterday's topic** (the last one you learned), always.
2. **The top of the queue**: the first row that isn't yesterday's topic. If there's none, skip it.
3. For each one, **answer its Self-test questions out loud first**, then read the note to check.
4. Rate yourself:
   - 🟢 knew it all
   - 🟡 knew most, hesitated (put the shaky point in brackets)
   - 🔴 forgot key points
5. Update the row: `Reviews + 1`, set `Confidence`, then **move it to the bottom** of the queue.
6. After **3 🟢 in a row**, move it to **Mastered**. A 🟡 or 🔴 resets the streak.
7. When you finish learning a topic, add it to the bottom of the queue.

**Why this works:** old topics come back round regularly without needing dates or an app, and weak ones (🔴) keep cycling until they stick. Recalling before rereading is what makes it stick; rereading alone feels productive but isn't.

**Before the exam:** go through **Mastered** once as well, and check `study/` for the exam notes made during the labs.
