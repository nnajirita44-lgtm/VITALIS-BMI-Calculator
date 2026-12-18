# VITALIS — BMI Calculator

> **Know your number. Own your health.**

A single-file Python desktop app that takes a person's height and weight, calculates
their **Body Mass Index**, and displays the **WHO category** — inside a living
"rain on glass" night scene that changes with the result.

Built for a competition. Built to win. Runs on **Python 3 standard library only**.

---

## 1. Run it

```bash
python3 vitalis.py
```

Optional (makes the frosted glass genuinely translucent, and unlocks PNG report cards):

```bash
pip install pillow
```

The app runs perfectly without Pillow — it falls back to an opaque-glass style.
Tested on Linux with Tk 8.6; should run on Windows and macOS the same way
(`python vitalis.py`).

Command line extras:

| Command | What it does |
|---|---|
| `python3 vitalis.py` | Normal start |
| `python3 vitalis.py --demo normal` | Auto-loads a demo reading (also: `under`, `over`, `obese`) |
| `python3 vitalis.py --demo auto` | Same, and saves the reading to history |

---

## 2. What it does (feature list)

**Core requirement**
- Accepts **height** and **weight** — metric (cm · kg) **or** imperial (ft · lb)
- Calculates BMI with the standard formula: `BMI = weight (kg) ÷ height (m)²`
- Displays the **WHO category**: Underweight · Healthy · Overweight · Obese
- Shows the worked maths on screen: `68.0 kg ÷ (1.70 m)² = 23.5`

**Makes it valuable, not just correct**
- **Healthy weight range** for *your* height (BMI 18.5 – 24.9)
- **Ideal weight** (BMI 22 midpoint) and the exact kg to gain/lose
- **Daily energy needs** (TDEE) and **basal metabolic rate** (Mifflin-St Jeor,
  accounting for age, sex and activity level)
- **Personalised action plan** — three concrete, safe, medically sensible steps
- **Saved readings + trend line** (`history.csv`) — shows progress over time
- **Shareable report-card PNG** — one click, ready for WhatsApp/print
- **Input validation** with friendly messages (no crashes, no nonsense numbers)
- **Medical disclaimer** on screen: BMI is a screening tool, not a diagnosis

**The "stunning" part**
- Animated **rain-on-glass** atmosphere: glass beads with highlights, refraction
  arcs and motion trails, fine diagonal rain, drifting clouds, twinkling skyline,
  wet street with shimmer and splashes, occasional shooting star
- **The weather responds to your health result:**

  | Result | Scene |
  |---|---|
  | Healthy | the storm clears — light rain, calm starry skies, green glow |
  | Underweight | cold blue drizzle |
  | Overweight | amber rain |
  | Obese | heavy storm, red glow, lightning |

- **Animated gauge** with category bands, ticks and a glowing head that sweeps
  to your BMI
- **WHO colour scale** with a marker showing exactly where you sit
- Live **atmosphere widget** (rainfall graph) in the header
- Frosted-glass cards, glossy buttons, hover states, toasts, fade-in window

---

## 3. Controls

| Action | How |
|---|---|
| Calculate BMI | `CALCULATE MY BMI` button, `Enter`, or `F5` |
| Save a reading | `SAVE READING` button or `Ctrl+S` |
| Switch units | `Metric (cm · kg)` / `Imperial (ft · lb)` toggle — values convert automatically |
| Choose sex | `Male` / `Female` toggle |
| Change activity level | click the activity chip (right-click cycles backwards) |
| Export report card | `REPORT PNG` button (needs Pillow) |
| Quit | `Esc` or close the window |

---

## 4. Why this should win

**1. It solves the real problem, not just the exercise.**
The brief is "accept height and weight, calculate BMI, display the category."
VITALIS does that — and then answers the questions a real person actually has:
*"Am I in range for my height? How much should I lose? How many calories do I need?
What do I do next week?"* A BMI number alone changes nobody's behaviour. A BMI
number plus a healthy range, a calorie target and three safe steps does.

**2. It puts health data in people's hands — the public-health angle.**
- No internet, no account, **no data leaves the computer** (privacy matters for health data)
- Works on cheap school/lab computers: **zero dependencies**, one `.py` file
- CSV history + shareable PNG card means it also works in a clinic, a chemist's
  shop, a school nurse's office or a church health drive — write it to a USB stick
  and it runs
- Unit switching (cm/kg and ft/lb) makes it usable in Nigeria and everywhere else
- The "rain clears when you're healthy" feedback makes the number *felt* — not
  just read. That is behaviour-change design, not decoration

**3. The craft.**
Zero external assets. Every pixel — frosted glass, raindrop sprites, the gradient
sky, the glowing gauge — is generated at runtime in pure Python + Tk canvas.
The weather engine is a small particle system with depth-of-field (soft
foreground beads), physics (accelerating drops, wobble) and performance
budgeting (~40 FPS in software rendering; static layers are cached, only the
dynamic layer is repainted).

**4. It is honest.**
The BMI formula is the standard one. Categories are the WHO adult cut-offs
(< 18.5 / 18.5–24.9 / 25–29.9 / 30+). Energy needs use Mifflin-St Jeor. The app
states clearly that BMI does not distinguish muscle from fat and is not a
diagnosis — and the action plan never recommends crash diets.

---

## 5. Demo script (3 minutes — rehearse this)

1. **Open the app.** It greets you with a live result (170 cm, 68 kg → 23.5,
   Healthy) and a calm, green-tinted scene. *"This is a BMI calculator — but
   watch what the weather does."*
2. **Change weight to 98 kg** → press Calculate.
   *"Heavy storm. Lightning. The scene turns red because the result is a health
   warning — the visual is the message."* Point at the gauge sweeping round.
3. **Point at the panel:** healthy range 53.5–72.0 kg, "lose 26.0 kg", 2277 kcal
   a day, and the action plan. *"That's the part that actually helps someone."*
4. **Type 170 / 68 again** → *"the storm clears when you're in the green zone."*
5. **Switch to Imperial** → height and weight convert instantly (5.58 ft, 150 lb).
6. **Save two readings, then a third** → the trend line draws itself.
7. **Press REPORT PNG** → show the shareable report card.
8. **Close with the pitch:** *"One file, no internet, no installs, no data leaves
   the machine — it runs on any school computer in the country, and it turns a
   number into a next step."*

**Killer lines if you only get 30 seconds:**
- "Most BMI calculators show you a number. This one shows you what to do about it."
- "The weather changes with your health — the storm clears when you're healthy."
- "Zero pip installs. One Python file. Runs offline."

---

## 6. Judge Q&A — be ready for these

**"Is the BMI formula correct?"**
`BMI = kg / m²`. 170 cm, 68 kg → 68 / 1.70² = 23.53 → Healthy. Boundaries are
the WHO adult cut-offs: < 18.5, 18.5–24.9, 25–29.9, ≥ 30.

**"What about children, pregnancy, athletes?"**
BMI thresholds for children are age- and sex-specific (BMI-for-age percentiles),
so VITALIS targets adults 18+; the app says BMI does not distinguish muscle from
fat, so muscular athletes can read "overweight" while being very healthy. That's
why it is labelled a screening tool, not a diagnosis.

**"Why imperial feet like 5.58 instead of 5 ft 7 in?"**
Decimal feet keeps the conversion exact (1 ft = 30.48 cm) and the input simple.
Metric is the default.

**"Is the health advice safe?"**
Yes — no crash diets. Underweight: add 300–500 kcal, protein, strength training.
Overweight: gentle 300–500 kcal deficit, walking, re-check in 2 weeks. Obese:
see a clinician, start with 10-minute walks, seek support. This matches standard
public-health guidance.

**"How did you do the rain?"**
A particle system in Tk canvas. Beads are rendered once as sprites (Pillow,
2× supersampled) with a tail, radial shading, rim light, specular highlight and
caustic; they fall with wobble and accelerate, then respawn. Near-plane beads are
bigger, slower and blurred for depth of field. The static backdrop (sky gradient,
glow, skyline, wet street) is cached and only rebuilt when the result colour
changes.

**"Does it need the internet / a database?"**
No. Everything is local. History is a plain `history.csv` next to the script.

**"What would you add next?"**
Optional waist-circumference input (better risk signal than BMI alone), a
BMI-for-age mode, WhatsApp/PDF sharing, and a tiny population dashboard for
schools or clinics.

---

## 7. Files

```
vitalis/
├── vitalis.py            the whole application (single file, ~2,200 lines)
├── README.md             this document
└── screenshots/
    ├── vitalis_normal.png       170 cm / 68 kg  → Healthy 23.5 (calm, green)
    ├── vitalis_under.png        170 cm / 48 kg  → Underweight 16.6 (blue)
    ├── vitalis_over.png         170 cm / 80 kg  → Overweight 27.7 (amber)
    ├── vitalis_obese.png        170 cm / 98 kg  → Obese 33.9 (red storm)
    └── vitalis_report_card.png  exported shareable report card
```

Created at runtime (not committed):

```
history.csv                         saved readings
VITALIS_report_YYYYMMDD_HHMMSS.png  exported report cards
```

---

## 8. If something goes wrong

| Symptom | Fix |
|---|---|
| `ModuleNotFoundError: tkinter` | Linux: `sudo apt install python3-tk` · Windows/macOS: use the python.org installer |
| Cards look solid instead of glassy | Pillow is not installed — `pip install pillow` (app still works) |
| `REPORT PNG` says "Install Pillow" | `pip install pillow` |
| Window is taller than the screen | Screen is under 1240 × 868; the window hugs the top. Resize via display settings or run on 1366×768+ |

---

*VITALIS v1.0 · WHO categories · Mifflin-St Jeor energy model · data stays on your computer.*
