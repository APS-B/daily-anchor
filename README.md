# Daily Anchor

**Daily Anchor** is a single-file, mobile-first Progressive Web App (PWA) designed as a low-friction, ADHD-friendly daily well-being, training, and recovery companion. It runs entirely in the browser with no backend, no build step, and automatic local persistence on your device.

> Live URL (GitHub Pages): `https://aps-b.github.io/daily-anchor/`

---

## Core Features

### 1. Reminders & Daily Progress
* **Continuous visibility:** Saved reminders remain visible throughout the day (no disappearing tasks as the day progresses) to preserve the visual sense of accomplishment. Items not scheduled for today display a subtle day indicator.
* **Completion progress bar:** Displays completed vs. total reminders (`completed / total`, `%`) at the top of the Reminders view with automatic daily rollover.
* **Grouped by natural time anchors:** *Morning*, *Midday & Afternoon*, *Movement, Training & Recovery*, and *Evening & Sleep* (including ungrouped bedtime steps such as brushing teeth, removing your watch, and the 22:30 shutdown).
* **Day-of-the-week scheduling:** Configure active days per reminder (Every day, Weekdays, Weekends, or individual Sun–Sat pills).
* **Low-Energy Mode:** One-tap filter with an active toggle highlight that narrows the list to your core feasible anchors. Every reminder has a **Low Energy** toggle pill so you decide what qualifies.
* **Editable details:** Tap any reminder's description (or open its modal) to edit its title, multi-line notes (e.g., specific clutter spots), category, time, active days, and Low-Energy flag.
* **Gestures & bulk actions:**
  * **Drag-and-drop reordering** via the `⋮⋮` handle (within and across categories, touch + desktop).
  * **Swipe left to delete** with a confirmation modal.
  * **Multi-select mode:** `Select` + `Delete (n)` for batch removal.

### 2. Daily Steps Goal
* Track progress toward your daily step target (default `12,000`) with `-1k`, `+1k`, `+2k`, and `Reset Day` controls.
* **Editable target:** Tap **Edit Goal** to set any custom daily target between `500` and `200,000` steps.
* Locale-aware number formatting (`en-GB` / `pt-PT`).

### 3. Date Navigation & History
* Navigate between days using the `< [date] >` header control (with a quick **Today / Hoje** return action when viewing another date).
* Reminder completions, step counts, and Wellness Scores are stored per date in `historyByDate`, so past days stay intact across automatic midnight resets and app updates.

### 4. Daily Log (Journal & Wellness Score)
A top-level **Reminders / Daily Log** tab switcher with smooth horizontal slide transitions and two sub-tabs:
* **Journal:** Quick timestamped check-in notes saved locally. Supports both **swipe-left-to-delete** (with confirmation) and **Select / Delete (n)** multi-select removal.
* **Wellness Score (*Score de Bem-Estar*):**
  * **1–5 Likert scales** for *Sleep & Rest*, *General Mood*, *Post-Workout Feeling*, and *Goal Adherence*, with brief descriptions and a live daily average.
  * **Comfort Colour scales** (*Calm / Tight / Sharp*) for physical discomfort tracking (excluded from the 1–5 numeric average).
  * Add custom scales (`+ Add Score`), remove any default or custom scale via multi-select, and restore default scales whenever needed.

### 5. Quick Menu Side Bar & User Settings
* Tap the **Daily Anchor** logo to slide the **Quick Menu** drawer open/closed.
* Mutually exclusive **Home** and **User Settings** views.
* Optional **Name** and **Date of Birth** fields with calendar-accurate age calculation, stored separately from reminders and logs.

### 6. Bilingual Support (EN / PT)
* Switch between **English** and **Português** using the buttons anchored at the bottom of the Quick Menu.
* Translates UI chrome, buttons, modals, tabs, sub-tabs, time-of-day headings, day pills, install instructions, and default preset labels/descriptions while keeping **Daily Anchor** untranslated and leaving your custom-typed text untouched.

---

## Install on iPhone (Add to Home Screen)

1. Open `https://aps-b.github.io/daily-anchor/` in **Safari** on your iPhone.
2. Tap **Share** (square with an arrow pointing up) → **Add to Home Screen** → **Add**.
3. Your data stays saved locally in `localStorage`; reopen or refresh the app after GitHub Pages updates to load the latest version.

---

## Data Persistence & Storage Keys

All data is stored exclusively in browser `localStorage`:

| Key | Purpose |
| :--- | :--- |
| `daily_anchor_lang_v1` | Selected UI language (`en` or `pt`) |
| `daily_anchor_profile_v1` | Optional user profile (`name`, `dob`) |
| `daily_anchor_reminders_v2` | Reminders list, custom `stepGoal`, current date, steps, and `historyByDate` |
| `daily_anchor_logs_v2` | Journal entries, custom/hidden Wellness scales, daily 1–5 scores, and comfort states |

### First-Run-Only Defaults
* `DEFAULT_REMINDERS` are strictly **first-run-only** (or triggered manually via an explicit **Restore defaults** action).
* Once a user's reminders exist in `localStorage`, app updates never overwrite, re-seed, or append new preset reminders to their list.

---

## Deployment (GitHub Pages)

1. Keep the app in a single `index.html` file at the root of the repository.
2. Go to **Settings → Pages** and set the source branch to `main` / `/ (root)`.
3. To update, upload the new `index.html` (overwriting the existing file) and commit. GitHub Pages redeploys automatically in ~1–2 minutes.

---

## Development Guidelines

* **Single-file architecture:** All HTML, CSS, and JavaScript live inside `index.html` with zero external dependencies.
* **Locked-layout & additive-only:** Treat existing features, UI controls, copy, default reminders, `localStorage` keys, and localization (including the install instructions button/modal and keeping **Daily Anchor** untranslated) as locked requirements. Add new features non-destructively and flag any unavoidable conflict or relocation explicitly.