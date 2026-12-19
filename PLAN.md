# Fitness PWA: Product & Build Plan

Working name: **FORGE** (placeholder: pick your own brand. The "5X Method" and "VFIT Legacy" names in the reference video belong to that creator, so we use the general ideas, not their branding.)

An installable Progressive Web App, like VedAvatar.com (Vite + React + PWA manifest + install prompt + Firebase). It turns the reference video's system into a coached daily routine: calories, macros, a 4-day split, 1-hour Sunday meal prep, daily habits, and morning and night protocols. It adds AI meal logging, health-app and Bluetooth device sync, physique photo tracking, and game-style streaks and levels.

---

## 1. What the reference video teaches (core rules for the app)

| Area | Rule from the video | How the app uses it |
|---|---|---|
| BMR | Mifflin-St Jeor (men): `10×kg + 6.25×cm − 5×age + 5` | Women use `−161` instead of `+5`. Kids use Schofield/WHO formulas (see §6). |
| Maintenance | BMR × activity factor (1.55 = 4 workouts + 8–10k steps) | Factor comes from onboarding (1.2 → 1.9) and later **adapts to real data** (§4). |
| Fat loss | Maintenance × 0.8 (20% deficit) | Goal presets: cut −10/−20%, maintain, lean bulk +10%. Hard floors apply. |
| Protein | 2 g × kg bodyweight | Adjustable 1.6–2.2 g/kg. Uses goal weight when body fat is high. |
| Fat | 0.8 g × kg | Minimum 0.6 g/kg. |
| Carbs | Leftover kcal ÷ 4 | Auto-calculated. |
| Progress rate | Lose 0.5–1% bodyweight a week. Stalled 2 weeks → drop 100–150 kcal from carbs | Built into the **adaptive coach** as an automatic weekly check-in. |
| Week | Mon Push · Tue Pull · Wed Rest · Thu Legs+Core · Fri Full Upper · Sat Rest · Sun Meal Prep | Default "4-Day Split" program (about 1 hour per session, 5 hrs/week incl. prep). |
| Training | Sets × reps ranges. Rest 2–3 min on the first lift, 60–90 s after. Last set 1–2 reps from failure. Hit the top of the range, then add weight. | Workout player with rest timer, RIR prompt and **double-progression** auto-suggestions. |
| Meal prep | 2.8 kg chicken, 700 g rice, 2 kg veg, onion+tomato, curd, 12 eggs, spices → 14 containers (150 g chicken · 150 g rice · 140 g sabzi) | Meal-prep planner that scales the shopping list to *your* macros, with veg swaps (paneer/tofu/soya). |
| Daily habits | Water 35 ml/kg · 8–10k steps · protein every meal · track food · sleep 7–8 h · journal 2×/day · daily weigh-in · weekly check-in | Daily quest board. Each ticked habit earns XP. |
| Morning protocol | 9 steps (first alarm, bed, 500 ml water, prayer/gratitude, sunlight, mobility, top-3, coffee after water, D3) | Guided morning routine with timers and sounds. |
| Night protocol | 10 steps (wind-down alarm, last meal 2–3 h before bed, phone outside, magnesium, journal, read, cool room, same bedtime…) | Guided night routine plus a bedtime reminder. |

Exercise library seed (from the four day plans): DB incline press, machine chest press, cable high-to-low fly, DB shoulder press, lateral raise, straight-bar pushdown, overhead triceps extension, pull-ups, close-grip cable row, single-arm DB row, lat pulldown, wide-grip machine pull, reverse fly, incline curl, hammer curl, ab crunch, hack squat, lying leg curl, barbell RDL, leg extension, walking lunges, calf raise, plank, ab roller, hanging leg raise, cable crunch, Smith incline press, machine fly, single-arm pulldown, DB seated press, shrugs, wide-grip curl, skull crusher.

---

## 2. Feature list

### 2.1 Onboarding (about 3 minutes, one question per screen, animated)
- Name, sex, date of birth, height, weight, goal weight, unit system (kg/cm or lb/ft).
- **Profile type**: Kid (6–12) · Teen (13–17) · Adult · 60+ · Pregnant/postpartum (gives safe defaults and turns off deficits).
- **Profession and daily activity**: desk job, standing (teacher, shop), physical labor (construction, delivery), shift worker, student, homemaker. This sets the NEAT baseline.
- **Activity types**: gym, home workouts, running, cycling, yoga, sports, walking, swimming, dance, kids' play/sports.
- Training days per week, session length, equipment (full gym / dumbbells / bodyweight).
- Diet: veg / eggetarian / non-veg / vegan / Jain, allergies, cuisine (Indian by default), meals per day, budget.
- Sleep and wake time (used for morning and night protocol reminders).
- Health flags (PAR-Q style). Anything flagged shows "consult a doctor" and keeps conservative targets.
- Optional: connect health app, pair devices, take baseline physique photos.
- Result screen: animated reveal of BMR → maintenance → target kcal → macros → water → steps, with sound.

### 2.2 Today (home dashboard)
- Calorie ring plus protein/carb/fat bars, water glasses, steps ring, sleep score.
- Today's workout card (or the Rest / Meal Prep card).
- Habit quest board (morning protocol, night protocol, daily habits).
- Streak flame, XP bar, level badge, daily coach message.

### 2.3 Food logging
- **Snap a photo** → an AI vision model names each food, estimates portion grams and returns kcal and macros, with a confidence score. The user can edit every line before saving.
- Manual search over a food database (Indian foods first: IFCT 2017, plus USDA FoodData Central and Open Food Facts).
- **Barcode scan** (BarcodeDetector API, with a ZXing fallback) → Open Food Facts.
- Quick add (kcal only), recent and favourite foods, "copy yesterday", meal-prep containers as one-tap items.
- Voice log ("2 rotis and dal"): speech-to-text, then AI parsing.
- The app **learns your foods**: corrections you make to AI estimates are saved as personal food entries, so the next photo of "my mom's rajma" is more accurate.

### 2.4 Training
- Program builder with the 4-day split preloaded, plus beginner/home/female-focused/kids-play templates.
- Workout player: exercise demo (GIF/Lottie), set logging, rest timer with sound and vibration, RIR prompt, PR detection with celebration.
- Double-progression engine: hit the top of the rep range on all sets → suggest +2.5 kg next time.
- Live heart rate from a paired strap or band during the session.

### 2.5 Body and progress
- Daily weigh-in → **7-day moving-average trend** (the number that matters).
- Weekly check-in: photos (front, side, back), waist and other measurements, adherence review → coach adjusts targets.
- **Physique vision analysis**: guided pose overlay so photos line up; side-by-side and slider comparison; AI notes on visible changes (waist, shoulders, definition), a body-fat *range* estimate, and a time-lapse video of your journey. Off for under-18s.
- Charts: weight trend, intake vs target, steps, sleep, volume per muscle group, strength PRs.

### 2.6 Gamification ("immersive and fun")
- **XP** for logging food, finishing workouts, habits, check-ins, hitting protein.
- **Levels** (Rookie → Iron → Bronze → Silver → Gold → Platinum → Legend), each with an unlock animation.
- **Streaks** per habit plus an overall streak, with **streak freezes** earned by consistency.
- **Goals and badges**: first PR, 7/30/100-day streaks, 100k steps a week, 30 days on protein target, first meal prep…
- Weekly challenges, optional friends leaderboard (phase 3).
- Sound design: subtle UI clicks, a level-up fanfare, a PR "clang", a streak "whoosh". Mute toggle, and respects silent mode.
- Haptics (`navigator.vibrate` on Android), confetti, particle bursts, spring-physics cards, a dark gold theme.

### 2.7 "Gets trained day by day" (adaptive coach)
1. **Adaptive TDEE**: each week, compare the logged intake with the change in the trend weight. `TDEE_real ≈ avg_intake − (Δtrend_kg × 7700 / days)`. Blend it with the formula estimate and weight real data more heavily as weeks pass.
2. **Plateau rule**: if the trend loss is under 0.25%/week for 2 weeks, cut 100–150 kcal from carbs (the video's rule). If loss is over 1%/week, add food back.
3. **Personal food memory**: corrected photo estimates become reusable foods.
4. **Habit timing**: learns when you usually log and sends nudges at those times.
5. **Training load**: progression suggestions follow your logged performance and how fresh you are (sleep and HRV, when available).

---

## 3. Health data and devices: what is actually possible for a PWA

This is the hardest part, so here are the platform limits up front:

| Source | Can a PWA read it directly? | Plan |
|---|---|---|
| **Google Health Connect** (Android hub: Samsung Health, Fit, Mi Fitness, Garmin… all write here) | ❌ On-device Android API only | **Android wrapper** (Capacitor) using a Health Connect plugin. It is the same web app inside a thin native shell on the Play Store. |
| **Samsung Health** | ❌ SDK is Android only | Read it through Health Connect (Samsung Health syncs to it). |
| **Google Fit REST API** | ⚠️ Deprecated, no new sign-ups, shutting down | Do **not** build on it. Use Health Connect instead. |
| **Apple Health** (iPhone) | ❌ HealthKit is native only | Phase 3: Capacitor iOS wrapper, or an aggregator. |
| **Fitbit, Garmin, Withings, Oura, Polar, Strava, WHOOP** | ✅ Cloud OAuth APIs | Direct OAuth integrations, or one aggregator (Terra API / Rook / Vital) that covers 100+ devices with a single integration (paid). |
| **Steps with no device** | ⚠️ The web has no pedometer API | Steps come from Health Connect or a wearable. Manual entry is the fallback. |

**Bluetooth (Web Bluetooth API: Chrome on Android, Windows, Mac and ChromeOS. Not iOS Safari):**
- ✅ Standard GATT profiles work directly: **Heart Rate (0x180D)** on chest straps (Polar H10, Garmin HRM, Coospo, Wahoo) and some watches in "broadcast HR" mode; **Weight Scale (0x181D)** and **Body Composition (0x181B)** on smart scales that follow the standard; **Running Speed & Cadence**, **Cycling Power/Cadence**, and the fitness-machine profile.
- ❌ Most consumer bands and watches (Mi Band, Galaxy Watch, Fitbit) use closed protocols. Their data reaches us through Health Connect or a cloud API instead.
- Inside the Capacitor Android wrapper, `@capacitor-community/bluetooth-le` gives full BLE, including background scanning.

**Result:** one codebase, shipped two ways:
1. **PWA** (installable from the browser on desktop, Android and iOS): everything except Health Connect, plus Web Bluetooth on Chrome.
2. **Android app** (Capacitor shell, Play Store): adds Health Connect (steps, sleep, HR, weight from Samsung Health, Google Fit and others) and full BLE.

---

## 4. Architecture

```
┌──────────── Client (one React codebase) ────────────┐
│ Vite + React + TypeScript + Tailwind + Framer Motion │
│ Zustand (state) · TanStack Query (server cache)      │
│ Dexie/IndexedDB (offline-first log) · Workbox SW     │
│ Web Bluetooth · Camera (getUserMedia) · Web Audio    │
│ Capacitor shell (Android): Health Connect + BLE      │
└───────────────┬──────────────────────────────────────┘
                │ Firebase SDK (same stack as VedAvatar)
┌───────────────▼──────────────────────────────────────┐
│ Firebase Auth (Google / phone OTP / email)           │
│ Firestore (profiles, logs, programs, streaks, XP)    │
│ Cloud Storage (progress photos, encrypted, private)  │
│ Cloud Functions (Node 20/TypeScript):                │
│   • /analyzeMeal   → Claude vision → foods + macros  │
│   • /analyzePhysique → Claude vision → change notes  │
│   • /weeklyCoach   → adaptive TDEE + plateau rules   │
│   • OAuth callbacks + webhooks (Fitbit/Garmin/Terra) │
│   • scheduled jobs: streak rollover, reminders       │
│ FCM web push (reminders, streak-saver nudges)        │
└──────────────────────────────────────────────────────┘
```

- AI keys live **only** in Cloud Functions, never in the client.
- Offline-first: every log goes to IndexedDB first and syncs when online. Workouts work fully offline in the gym.
- AI model: Claude Sonnet 5.5 for meal and physique photos (fast and cheap enough per photo); Claude Opus 5.5 for the weekly coach summary.

### Core data model (Firestore)
`users/{uid}` profile, targets, settings · `foodLogs/{uid}/days/{date}` entries · `foods/{id}` shared DB · `userFoods/{uid}/{id}` learned foods · `programs/{id}` · `workouts/{uid}/{id}` sessions and sets · `bodyMetrics/{uid}/{date}` weight, measurements, device readings · `photos/{uid}/{id}` (Storage path + AI notes) · `habits/{uid}/days/{date}` · `gamification/{uid}` XP, level, streaks, badges · `devices/{uid}/{id}` paired devices and integrations.

---

## 5. UI/UX direction
- Dark charcoal with gold accent (similar mood to the video, original design), big bold condensed headlines, numbered lists, rounded cards.
- Motion: page transitions, ring fills, number count-ups, a level-up full-screen moment, a 3D-tilt badge reveal.
- Sound: Howler.js sprite sheet (under 100 KB total), on by default at low volume, one-tap mute.
- Accessibility: reduced-motion support, captions/labels, large tap targets, Hindi + English (i18n, as on VedAvatar).
- Install UX copies VedAvatar's: capture `beforeinstallprompt` early, show a custom "Install app" button, show iOS "Add to Home Screen" instructions, remember once installed.

---

## 6. Safety rules (non-negotiable)
- **Kids (6–12)**: no calorie deficits, no weight-loss targets, no body-fat estimates, no physique AI. The focus is play-based activity minutes (60 min/day, per WHO), sleep, water and balanced plates, with a parent account in control.
- **Teens**: maintenance-based targets, no aggressive deficit, and physique photo AI off.
- **Floors**: never below ~1,200 kcal (women) / ~1,500 kcal (men) without a clinician flag; weekly loss capped at 1%.
- **Pregnancy/postpartum, eating-disorder history, medical conditions**: maintenance only, plus a doctor prompt.
- **Supplements** (D3, magnesium from the protocols) are shown as "talk to your doctor", not as prescriptions.
- **Photos**: private by default, encrypted in Storage, deletable at any time, never used for training without opt-in. AI gives ranges, not diagnoses.
- Compliance: India's DPDP Act 2023 (health data counts as personal data; consent screens), Google Play Health Connect permission declarations, and GDPR basics if launching outside India.

---

## 7. Roadmap

| Phase | Weeks | Deliverables |
|---|---|---|
| **0. Setup** | 0.5 | Repo scaffold, Vite PWA, Firebase project, CI, design tokens, sound sprite, icon set |
| **1. MVP (PWA)** | 3–4 | Onboarding + calculator · Today dashboard · manual and photo food logging · 4-day program + workout player · weigh-ins + trend · habits + morning/night protocols · streaks/XP/levels · install prompt · offline mode |
| **2. Devices & adaptive** | 3 | Web Bluetooth (HR strap, standard scales) · Capacitor Android + Health Connect (steps, sleep, HR, weight) · adaptive TDEE weekly coach · push reminders · barcode scan |
| **3. Vision & social** | 3 | Progress-photo capture with pose guide + AI comparison + time-lapse · Fitbit/Garmin/Withings OAuth (or Terra) · badges/challenges · friends · Hindi |
| **4. Polish & launch** | 2 | Lighthouse PWA ≥ 95, accessibility pass, security review, Play Store listing, analytics, landing page |

---

## 8. What to install / set up

### On the dev machine
| Tool | Why |
|---|---|
| **Node.js 20 LTS+** and **pnpm** (or npm) | Build tooling |
| **Git** + GitHub repo (this one) | Source control |
| **VS Code** (+ ESLint, Prettier, Tailwind IntelliSense extensions) | Editor |
| **Firebase CLI** (`npm i -g firebase-tools`) | Hosting, Functions, emulators |
| **Android Studio** + JDK 17 | Capacitor Android build, Health Connect testing |
| **Google Chrome** (desktop + Android) | Web Bluetooth, PWA install, DevTools |
| A real Android phone with **Health Connect** + Samsung Health/Google Fit | Real data testing |
| Optional: a BLE heart-rate strap + a Bluetooth scale | Device testing |

### npm packages (main)
- App: `react`, `react-dom`, `react-router`, `typescript`, `vite`, **`vite-plugin-pwa`** (Workbox), `tailwindcss`
- UI/FX: `framer-motion`, `lottie-react`, `canvas-confetti`, `howler`, `lucide-react`, `@radix-ui/*`
- State/data: `zustand`, `@tanstack/react-query`, `dexie`, `zod`, `react-hook-form`, `date-fns`
- Charts: `recharts` (or `visx`)
- Backend: `firebase`, `firebase-functions`, `firebase-admin`, **`@anthropic-ai/sdk`**
- Camera/scan: `@zxing/browser` (barcode fallback)
- i18n: `i18next`, `react-i18next`
- Native shell: `@capacitor/core`, `@capacitor/android`, a Health Connect plugin (e.g. `capacitor-health-connect` / `@capgo/capacitor-health`, to be evaluated), `@capacitor-community/bluetooth-le`
- Testing: `vitest`, `@testing-library/react`, `playwright`, `lighthouse`

### Accounts and keys
- **Firebase / Google Cloud** project (Auth, Firestore, Storage, Functions on the Blaze plan, FCM)
- **Anthropic API key** (Claude vision for meals and physique)
- **Google Play Console** ($25 one-time) for the Android/Health Connect build
- Optional: **Terra API** (or Rook/Vital) for multi-wearable sync; Fitbit, Garmin Health and Withings developer accounts
- Free food data: USDA FoodData Central API key, Open Food Facts (no key), IFCT 2017 dataset (Indian foods)
- Domain + hosting (Firebase Hosting or your existing server like VedAvatar's)

---

## 9. Skills needed

### Team skills
| Skill | Used for |
|---|---|
| React + TypeScript, PWA/service workers | Core app, offline, install |
| Animation and sound design (Framer Motion, Lottie, Web Audio) | Immersive feel |
| Firebase (Firestore rules, Functions, Storage security) | Backend |
| Android/Capacitor basics | Health Connect + BLE shell |
| Web Bluetooth / BLE GATT | Straps and scales |
| LLM vision prompting (Claude API, structured JSON output) | Meal and physique analysis |
| Nutrition and exercise science (or a consulting coach/dietitian) | Formula validation, kids/women defaults, program content |
| UI/UX + gamification design | Onboarding, streaks, levels |
| Privacy/compliance (DPDP, health data) | Consent, photo handling |

### Claude Code skills that will help in this session
- `claude-api`: Claude vision calls for meal and physique analysis
- `dataviz`: progress charts and stat rings
- `run`: launch the app and screenshot the UI
- `security-review` / `code-review`: before launch (health data and photos)

---

## 10. Open decisions for you
1. **App name and brand** (FORGE is a placeholder).
2. **Backend**: Firebase (same as VedAvatar, recommended) or your existing VedAvatar server?
3. **Android wrapper in phase 2** for Health Connect/Samsung Health: yes or no? (Without it, a pure PWA cannot read phone step data.)
4. **Paid aggregator (Terra) vs direct integrations** for wearables.
5. **Languages** at launch: English only, or English + Hindi?
6. Should kids' mode be in v1 or later?

Once these are confirmed, Phase 0 + Phase 1 (MVP PWA) can start in this repo.

---

## 11. Exercise animation & form coach (prototype: `prototypes/form-coach/`)

- **Now:** a three.js form coach with realistic rigged male and female coaches (CC0 MakeHuman bodies exported with `ara3d`, ~1.5 MB each after glTF Transform compression; settings in `prototypes/form-coach/models/*.json`), 7 exercises from the plan, tempo phases, cues, joint-angle readouts, hand-path trail, muscle highlight, slow-mo, 360° camera, sounds, and a mistake mode with a gold "ghost" of correct form.
- **Next:** generate a coach per user from onboarding (sex, height, build, skin), kids' and 60+ coaches, and captured motion instead of keyframes.
- **Motion:** film each lift once → MediaPipe Pose (Apache-2.0) → clean in Blender → small GLB clip per exercise; Mixamo clips are usable in-app but not redistributable raw.
- **Live form check:** MediaPipe Pose Landmarker in the camera view counts reps and compares joint angles with the same clip.
- **Exercise data:** free-exercise-db (public domain, 887 exercises). Avoid third-party GIF packs with unclear commercial rights; treat wger (AGPL code, CC-BY-SA images) with care.

### Avatar spec v2 (from the reference videos)
- **Physique:** male coach pushed to an aesthetic bodybuilder shape with MakeHuman modifiers (V-taper, lats, pecs, delts, arms, legs, abs, low body fat); female coach toned and athletic. Settings in `prototypes/form-coach/models/*.json`.
- **Muscle view:** grey statue body with the working muscles in red fibres (anatomy-video style), toggled in the player.
- **Equipment:** flat bench for supported moves (single-arm row now matches the reference: knee and hand on the bench). Next: incline bench, cable station, preacher curl machine, barbell rack.
- **Form overlays:** green/red back line for hinges and squats, red rings on faulty joints, dumbbell path trail, gold ghost of correct form.
- **Next from the references:** wrist-angle cue (neutral vs bent), labelled "3 sets · 10–12 controlled" cards, and short exercise lists per muscle (biceps, triceps) with the same player.
