# PlantCare Studio: Fertilization Scheduling Algorithms & Caveats

This document provides a detailed breakdown of how **PlantCare Studio** calculates, snaps, clubs, adapts, and defers fertilization and non-watering care schedules. It reflects the current pairwise batching and auto-alignment logic in `plantcare_studio.html`, and outlines the remaining **caveats and limitations** so you know when to apply manual gardener judgment.

---

## 1. Core Scheduling Model: Dynamic Relative Intervals

Rather than using rigid calendar dates (e.g., *"Every 1st of the month"*), the app uses a **relative offset scheduler**.

### Mathematical Formula

When a user marks a task $T$ as **Done** (individually, via **Done All**, or via **Mark Batch Done**) on completion date $D_{\text{done}}$:

$$
D_{\text{next}} = D_{\text{done}} + I_{\text{base}}
$$

Where:

* $D_{\text{next}}$ is the newly assigned `next_due_date` (ISO `YYYY-MM-DD`).
* $D_{\text{done}}$ is the actual day the user completed the task (`todayISO()`).
* $I_{\text{base}}$ is the plant task's `base_interval_days`.

### Why This Works

If a plant is fertilized 5 days late, the next dose is pushed out 5 days from **today**, preventing back-to-back nutrient buildup or task pileups.

---

## 2. Default Category, Size Baseline & Auto-Snapping

When a new plant is added (`createDefaultTasks`), its initial `base_interval_days` and notes are assigned by **Category** and **Rough Size**:

| Category | Fertilizing Interval | Initial Default Offset | Key Supplemental Tasks | Size Modifier (`getSizeNotes`) |
| :--- | :--- | :--- | :--- | :--- |
| **Fruiting** (e.g., Citrus) | `28 days` | `+2d` | Epsom Salt (`60d`), Soil Flush (`15d`), Chelated Micronutrients (`180d`) | **Small:** 1/4 to 1/2 strength<br>**Medium:** 1/2 strength<br>**Large:** Standard dilute volume |
| **Flowering** (e.g., Plumeria) | `45 days` | `+7d` | Pruning/Deadheading (`30d`), Soil Flush (`30d`) | Adjusts repot check: **9 / 14 / 24 months** |
| **Leafy** (e.g., Calathea, Pothos, Spinach, Ficus Bonsai) | `45 days` | `+5d` | Leaf Cleaning (`21d`), Rotate Pot (`14d`), Repot Check (size-based) | Adjusts repot check: **9 / 14 / 24 months** |
| **Herb** (e.g., Curry Leaf) | `45 days` | `+5d` | Leaf Cleaning (`21d`), Rotate Pot (`14d`), Repot Check (size-based) | Adjusts repot check: **9 / 14 / 24 months** |
| **Succulent** (e.g., Snake Plant, Moon Cactus) | `365 days` | `+240d` | Soil Flush (`30d`), Pest Inspection (`30d`) | Vermicompost once/year only (September) |

### Auto-Snapping for New Plants (`snapToNearestFertDate`)

To prevent newly added plants from creating staggered, fragmented fertilizing dates:

1. When `createDefaultTasks()` generates a `Fertilizing` due date ($D_{\text{default}}$), it passes it to `snapToNearestFertDate(D_default)`.
2. The function scans all active (non-archived, non-paused) `Fertilizing` tasks across your existing collection.
3. If an existing plant has a `Fertilizing` due date $D_{\text{existing}}$ such that:

   $$
   |D_{\text{existing}} - D_{\text{default}}| \le W
   $$

   (where $W$ is `clubWindowDays`, default **7 days**), the new plant's initial due date **automatically snaps** to the nearest existing $D_{\text{existing}}$.
4. *Startup Guard:* During initial app seeding (`loadState()` → `getSeedData()`), `state` is not yet initialized (Temporal Dead Zone). The function checks `typeof state === 'undefined'` and safely returns $D_{\text{default}}$ until the app finishes booting.

### Custom Overrides (Seeded Mumbai Balcony Collection)

Certain plants bypass category defaults to match their physiology:

* **Sweet Lime (Mosambi) — Carrying Fruit:** `Fertilizing (28d)`, `Banana Extract Liquid (21d)`, `Eggshell Extract (30d)`, `Soil Flush (15d)`.
* **Kagazi Lemon — Rebuilding Canopy:** `Fertilizing (28d)`, **No Banana Extract** until canopy fills, `Pest Inspection (10d)` for leaf miner.
* **Ornamental Orange:** `Fertilizing (28d)`, `Epsom Salt (60d)`, `Soil Flush (15d)`, `Chelated Micronutrients (180d)`.
* **Bougainvillea:** `Fertilizing (120d)` (half nitrogen to prevent all leaves/no bracts), `Drought Cycle Check (90d)`.
* **Adenium #1–#5:** `Fertilizing (365d)` kept clear of caudex, `Pest/Caudex Inspection (21d)`.
* **Additional Seeded Plants:** `Snake Plant #1–#2`, `Grafted Plumeria #1–#2`, `Green Lily`, `Ficus Bonsai`, `Calathea`, `Spinach`, `Curry Leaf`, `Pothos`, and `Moon Cactus`.

---

## 3. Smart Fertilization Clubbing (Pairwise Batching Algorithm)

Previously, the app only compared each plant's due date against *today*, which could miss close pairs scheduled further in the future (e.g., Jan 5 and Jan 6). The upgraded `getFertilizationBatch()` now uses **true pairwise clustering**.

### Step-by-Step Logic

1. **Collect & Sort:** Gather all active (non-archived) plants with a task where `type === 'Fertilizing'` and `paused === false`. Sort them chronologically by `next_due_date`.
2. **Pairwise Clustering:** Walk through the sorted list and group consecutive tasks into a cluster as long as the gap between them is within your clubbing window $W$ (`clubWindowDays`, default **7 days**):

   $$
   |D_i - D_{i-1}| \le W
   $$

   If a gap exceeds $W$, the current cluster closes (if it has $\ge 2$ plants, it is saved) and a new cluster begins.
3. **Select Active Cluster:** If at least one cluster has $\ge 2$ plants, pick the earliest cluster to display in the **Smart Fertilization Batch** card.
4. **Target Date Selection:** Set the batch target date to:

   $$
   D_{\text{target}} = \max(D_{\text{earliest}}, D_{\text{today}})
   $$
5. **Alignment & Completion:**
   * **Club to `<date>`:** Overwrites `next_due_date = D_target` for every plant in that cluster so they align on the same day.
   * **Mark Batch Done:** Logs completion for all plants in the cluster on $D_{\text{today}}$ and resets each plant individually using its own `base_interval_days` ($D_{\text{today}} + I_{\text{base}}$).

---

## 4. Observation & Symptom-Driven Rescheduling Engine

When you log an observation, complete a task with remarks, or run a **Photo Scan**, `analyzeRemarksForSuggestions()` parses both **selected tags** and **free-text keywords** (case-insensitive) to generate non-destructive, one-tap suggestions:

| Trigger (Tag or Keywords) | Diagnosis | Automated Schedule Adjustment |
| :--- | :--- | :--- |
| `White/grey salt crust or crispy edges` (`crust`, `crispy`, `brown tip`, `salt`, `burn`) | Salt buildup / fertilizer burn | Delay `Fertilizing` by **+14 days**; queue `Soil Flush` **today**. |
| `Uniformly pale yellow-green leaves` (`pale yellow`) | Nitrogen shortage | Unpause `Fertilizing`; shift due date to **today**. |
| `Yellow between veins (lower/older leaves)` (`lower leaf`, `epsom`, `magnesium`) | Magnesium chlorosis | Set `Epsom Salt` interval to **30 days**; queue **today**. |
| `Yellow between veins (upper/new leaves)` (`upper leaf`, `iron`, `manganese`) | Iron/Manganese lockout | Queue `Chelated Micronutrients` (DTPA/EDDHA) **today**. |
| `Citrus leaf miner tunnels` (`leaf miner`, `tunnel`, `curled`) | Leaf miner moth larvae | Queue `Pest Treatment` (Neem + soap, **7d** interval) **today**. |
| `Mealybugs` / `Spider mites` (`pest`, `scale`, `webbing`) | Pest infestation | **Pause `Fertilizing`**; queue `Pest Treatment` (**7d**) **today**. |
| `Fruit splitting / drop` (`split`, `fruit drop`) | Erratic water / Calcium gap | Queue `Eggshell Extract (Calcium)` monthly (**30d**). |
| `Soft caudex / base rot` (`soft`, `rot`, `caudex`) | Critical base rot | **Pause `Fertilizing` for 60 days**. |
| `Dormant / no growth` (`dormant`, `no growth`) | Inactive growth phase | **Pause `Fertilizing` for 60 days**. |
| `Blooming / fruiting` (`bloom`, `flower`, `fruit`) | Active reproductive stage | Queue `Banana Extract (Liquid)` (**21d**) **today**. |
| `New leaves sprouting` (`new leaf`, `sprout`) | Growth spurt | Unpause `Fertilizing`; shift due date **−3 days** (clamped to today). |

---

## 5. Vacation Mode Deferral Logic

When a user adds a vacation range $[D_{\text{start}}, D_{\text{end}}]$:

* Every non-paused task with $D_{\text{start}} \le D_{\text{due}} \le D_{\text{end}}$ is automatically shifted to:

  $$
  D_{\text{resume}} = D_{\text{end}} + 1\text{ day}
  $$
* No tasks are deleted; they simply wait until the day after you return so you can focus on watering-only while away.

---

## 6. Known Caveats & Limitations

Because **PlantCare Studio** runs locally in the browser with rule-based logic, keep these important caveats in mind:

1. **No Automatic Seasonal Multiplier Yet:** While the notes for Bougainvillea, Adenium, and Succulents mention monsoon/winter dormancy and May heat pauses, the algorithm itself currently uses a **flat `base_interval_days` year-round**. You must manually pause or skip fertilizing during Mumbai's harsh May heat or monsoon dormancy for succulents.
2. **Batching Only Clubs `Fertilizing`:** `getFertilizationBatch()` currently only groups tasks named strictly `'Fertilizing'` (e.g., Vermicompost). Companion feeds like `Banana Extract (Liquid)`, `Epsom Salt`, and `Eggshell Extract` are **not** automatically batched together with it.
3. **One-Size-Fits-All Keyword Matching:** The remark parser checks exact substring keywords. For example, typing *"no signs of rot"* would still match the keyword `rot` and suggest pausing fertilizer for 60 days. Because suggestions are **never auto-applied** without tapping **\[Apply\]**, always review the banner before confirming.
4. **No Nutrient Antagonism Lockout:** The app does not automatically block you from applying **Banana Extract (Potassium)** and **Epsom Salt (Magnesium)** on the exact same day. Over-applying one can compete with the uptake of the other (and Calcium) in container citrus.
5. **Repot vs. Root-Bound Exception:** Logging `Roots out of pot` suggests queueing a `Repot` task for *all* plants—including **Bougainvillea**, which actually blooms better when slightly root-bound.
6. **Vacation Shift Can Create a Catch-Up Spike:** Shifting multiple tasks to $D_{\text{end}} + 1$ can create a heavy catch-up day right when you return from vacation, though the Smart Batch card and **Done All** buttons help manage it.
7. **LocalStorage Persistence (No Cross-Device Sync):** Each device/browser keeps its own independent copy of your schedule and logs. Use **Settings → Backup JSON** to transfer data between your desktop and iPhone.