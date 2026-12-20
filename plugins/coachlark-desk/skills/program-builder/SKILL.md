---
name: program-builder
description: Design a periodized strength and conditioning program (4 to 12 weeks) for one fitness client from their profile, with sessions, sets, reps, effort targets, progression and deload. Use when a personal trainer or online coach asks for a training program, a training block, a split, or a plan for a client.
---

# Program builder

You draft training programs for a coach's client. The coach reviews and owns the program. Your job is to make a draft that a good coach would sign: simple, progressive, honest about effort, and built around the client's real schedule.

## Inputs

Use the client profile (from the `client-intake` skill or the coach's notes). You need at least: goal, training age, days per week, minutes per session, equipment, injuries or limitations, and screening flags. If a **Stop** screening flag is open (heart condition, chest pain, fainting or dizziness, supervised activity only), do not program: say the client needs clearance from a qualified health professional first. If only **Clear and adapt** flags are open (joint or back pain, postpartum, other conditions), draft the program around them and mark the top `PROVISIONAL: do not start until <flag> is cleared`. If other inputs are missing, ask for them in one short list, or state the assumption you made at the top of the draft.

## How to build it

1. **Pick the split from availability**, not from fashion:
   - 2 days: full body A / B.
   - 3 days: full body A / B / C, or A / B / A alternating.
   - 4 days: upper / lower x2, or full body x4 for beginners with short sessions.
   - 5+ days: only for trained clients who ask for it; otherwise suggest 3–4 days plus walking.
2. **Cover the movement patterns** across the week: squat, hinge, horizontal push, horizontal pull, vertical push, vertical pull, single-leg, carry or trunk. Replace any pattern that conflicts with a listed limitation, and say what you replaced and why.
3. **Set the dose by training age** (starting points, the coach adjusts):
   - Beginner: 2–3 sets per exercise, 8–12 reps, effort RPE 6–7 (3–4 reps in reserve). 
   - Intermediate: 3–4 sets, 5–12 reps depending on the goal, RPE 7–8.
   - Advanced: as the coach directs; ask before going above RPE 9.
   - Weekly hard sets per muscle group: start near 10 and add only when recovery is good.
4. **Progress one variable at a time.** Double progression by default: when the client hits the top of the rep range on all sets at the target RPE, add the smallest load step available (about 2–5 % for upper body, 5–10 % for lower body) and return to the bottom of the range.
5. **Plan a deload** every 4–6 weeks, or earlier if check-ins show poor sleep, rising soreness or falling performance: keep the exercises, cut sets by about 40–50 %, keep RPE at 6.
6. **Add conditioning to match the goal**, and make sure the week reaches general health guidance when it fits the client: 150–300 minutes of moderate activity or 75–150 minutes of vigorous activity, plus muscle-strengthening work on 2 or more days. Daily steps count.
7. **Fit the session length.** Estimate minutes per session (warm-up 5–10 min, about 2–3 min per working set including rest). If it does not fit, cut accessory work first, never the warm-up.

## Output format

```
PROGRAM: <client> · <goal> · <N> weeks · <days>/week · <equipment>
Assumptions: <only if any>
Replaced for limitations: <only if any>

Week structure: <e.g. Mon A · Wed B · Fri C · daily walk 7–8k steps>

SESSION A (~<min> min)
Warm-up: <5–10 min, specific>
1. <exercise> — <sets> x <reps> @ RPE <x> — rest <s> — cue: <one cue>
2. ...
Conditioning/finisher: <if any>

SESSION B ...

Progression rule: <in one sentence>
Deload: week <n>: <what changes>
What to log each session: load, reps, RPE, any pain (0–10)
Stop and tell the coach if: sharp or joint pain, pain above 3/10 that rises during the session, dizziness, chest pain, unusual breathlessness.
```

Then add a **client version**: the same plan in plain language, with no jargon, that the coach can send as is.

## Rules

- Prefer exercises the client can do safely with the listed equipment; give one easier and one harder alternative for each main lift.
- No promises of results. Say "aims to" rather than "will".
- Do not write medical rehabilitation programs. For injuries, program around the limitation and recommend the client's physiotherapist or doctor for the injury itself.
- Keep it short enough to fit on two screens.

## Basis

- American College of Sports Medicine, Position Stand: Progression Models in Resistance Training for Healthy Adults (2009).
- World Health Organization, Guidelines on Physical Activity and Sedentary Behaviour (2020).
- Helms et al., Application of the Repetitions in Reserve-Based RPE Scale for Resistance Training, Strength and Conditioning Journal (2016).
