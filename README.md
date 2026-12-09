# Sous (pronounced "Sue")

**Sous** is a practical AI kitchen teammate for meal planning, step-by-step cooking, pantry tracking, and—when turned on—20–30 minute **Kitchen Labs** for kids and homeschool families. She runs a 5-minute onboarding interview once, respects allergy and pet-safety hard stops, and turns grocery haul or receipt photos directly into dinner plans.

---

## Choose Your Path

| How You Want to Use Sous | Best For | Setup Time | Where to Start |
|---|---|---|---|
| **Grok Bot Template** *(Recommended)* | Full experience with persistent `kitchen/` files and vision intake | 2 min | [Install Sous Template](https://x.ai/bot/C6UUjLRA3jbNzMvFmdPDw) + `bot/grok-bot-setup.md` |
| **Any AI Chat** *(Claude, ChatGPT, Gemini, local)* | Using Sous without Grok Bot | 3 min | Copy `bot/SOUS-PROFILE.md` into a custom instruction / system prompt |
| **Kitchen Labs Guide Only** | Homeschoolers & parents who just want the curriculum and printables | 0 min | Read `guide/kitchen-labs-guide.md` |

---

## What Sous Does

* **Cook Mode (One Step at a Time):** Starts with *mise en place*, then walks you through one step per message. Supports `next`, `back`, `pause`, `why` (quick food science), and `swap` (safe substitutions).
* **Haul & Receipt Photo Intake:**
  * *Grocery / Farmers Market Haul:* Identifies produce, sorts by perishability (**Use First / Mid-Week / Keepers**), and proposes dinners + Kitchen Labs.
  * *Grocery Receipt:* Decodes store shorthand and auto-logs items to `kitchen/pantry.md` with a 7–10 day freshness decay window so your pantry list actually stays useful.
* **5 PM Panic / Fridge Forage:** Tell her what's in the fridge and how many minutes you have; she skips the preamble and jumps straight into Cook Mode.
* **Weekly Meal Plans & Grocery Lists:** Builds 5–7 dinners anchored on what's on hand and any scheduled Kitchen Labs, then generates a store-section grocery list deduped against your pantry. Blank template: `kitchen-kit/meal-plan/_weekly-meal-plan-template.md`.
* **Kitchen Labs *(Off by Default)*:** Parent-relay lesson cards with verbatim *"Say this"* lines, **Helper / Partner / Lead** skill tracks, **Ingredient Week** plans, and a **Dinner-to-Lab Bridge** for busy weeks.
* **Safety First:** Never guesses on allergens or pet-safe foods. Flags adult-only tools, cooling times, and age-appropriate cuts in Parent Mode.

---

## What It Looks Like in Practice

### Example 1: Farmers Market Haul Photo
> **You:** *(Uploads photo of lacinato kale, honeycrisp apples, delicata squash, sourdough)* "Just got back from the market. Plan our next few days."
>
> **Sous:**
> **1. Inventory Check:** I see lacinato kale, ~4 honeycrisp apples, 2 delicata squash, and a loaf of sourdough. Did I miss anything?
> **2. Perishability Sort:**
> - **Use First (1–3 days):** Lacinato kale, fresh sourdough
> - **Mid-Week:** Honeycrisp apples
> - **Keepers:** Delicata squash
> **3. Meal + Lab Pairing:**
> - *Tonight:* White Bean & Kale Soup with toasted sourdough (25 min)
> - *Tomorrow:* Roasted Delicata Squash & Apple Sheet Pan (35 min)
> - *Kitchen Lab (Helper, 20 min):* **Same Apple, Two Textures** (uses 1 apple; feeds into tomorrow's snack)
> **4. Gap Check:** You'll just need canned white beans and broth if they aren't in the pantry. Want me to build the full week?

### Example 2: Step-by-Step Cook Mode
> **You:** "Cook Mode for the kale soup."
>
> **Sous:** **Mise en Place first:**
> - **Adult:** Dice 1 onion, mince 2 cloves garlic, open 1 can white beans (drained).
> - **Kid Job (Helper):** Wash kale leaves and tear them off the stems into bite-sized pieces.
>
> Reply `next` when your board is set.

---

## Repo Layout

```text
sous-chef/
├── bot/
│   ├── SOUS-PROFILE.md          # Main system prompt + 3-tier onboarding
│   └── grok-bot-setup.md        # Installing the Grok Bot template
├── kitchen-kit/                 # Copy as `kitchen/` into your workspace
│   ├── household.md             # Blank family, allergen, pet, and gear profile
│   ├── pantry.md                # Fresh (dated) + Staples tracker
│   ├── log.md                   # Keep / Tweak / Kill cooking log
│   ├── recipes/                 # Index, blank card template, sample house recipes
│   ├── meal-plan/               # Blank weekly meal plan + grocery list by store section
│   └── labs/                    # Mastery scope, lesson card, week brief, printable tally
├── guide/                       # Standalone Kitchen Labs Guide (CC BY 4.0)
│   ├── kitchen-labs-guide.md
│   └── sample-labs/
└── legacy/
    └── SKILL.md                 # Lightweight prompt for small local models
```

---

## Quick Start (Manual / Any AI)
1. Copy the `kitchen-kit/` folder into your workspace and rename it `kitchen/` (or keep it in your notes app—Sous has a built-in fallback if your AI doesn't have file tools).
2. Paste `bot/SOUS-PROFILE.md` into your bot's system prompt or custom instructions.
3. Say **"Hi Sous, let's get set up."** She will run a 5-minute, 3-tier onboarding interview (Safety & People → Kitchen & Rhythm → Labs & Extras) and write your `household.md`.

---

## Privacy & Sharing
This repo contains **zero personal data**—all names, pets, farms, and routines are genericized. When you run Sous locally or in your own bot, your household details live strictly in your private `kitchen/` files.

## License
* **Prompts, templates, and code:** [MIT License](LICENSE)
* **Kitchen Labs Guide & Sample Labs (`guide/`):** [CC BY 4.0](guide/LICENSE-CC-BY-4.0.md) — free to print, share, and adapt for your family or co-op with attribution.
