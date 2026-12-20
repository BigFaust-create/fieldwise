# Fieldwise Coach Desk

Three skills that take the admin out of personal training and online fitness coaching, so the coach spends their time coaching. Every output is a draft: the coach reviews it and decides.

## What's inside

| Skill | What it does | Say something like |
|---|---|---|
| `client-intake` | Turns a new client's form, notes or messages into a clear profile, flags health-screening answers that need medical clearance (based on the PAR-Q+ questions), and lists the questions still missing. | "New client, here's her intake form." |
| `program-builder` | Drafts a 4 to 12 week periodized program that fits the client's days, session length, equipment and limitations, with sets, reps, effort targets (RPE), a progression rule, a deload, and a plain-language version for the client. | "Build Sam a 3-day, 8-week program from this profile." |
| `weekly-checkin` | Reads a weekly check-in, scores adherence, performance, recovery and progress, proposes at most two adjustments, and drafts a short, specific reply to the client. | "Here's Leo's week 4 check-in." |

The skills work on their own or together: the intake profile feeds the program, and the program feeds the check-in.

## What it does not do

- It does not diagnose, treat injuries, write rehabilitation programs or prescribe diets. When something sounds medical, it tells the coach to refer the client to a qualified health professional.
- It never promises results.
- It runs nothing, fetches nothing and sends nothing anywhere: the plugin is instructions only, and everything stays in your conversation with Claude.

## Basis

Program rules follow the ACSM position stand on progression models in resistance training (2009), the WHO Guidelines on Physical Activity and Sedentary Behaviour (2020), and the repetitions-in-reserve RPE scale described by Helms et al. (2016).

## Data

Use first names only. Do not paste ID numbers, addresses or medical records. You are responsible for your clients' consent and for the rules on health data where you work.

## License

MIT

## Install

In Claude Code:

```
/plugin marketplace add BigFaust-create/fieldwise
/plugin install fieldwise-coach@fieldwise
```
