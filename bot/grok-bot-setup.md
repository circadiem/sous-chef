# Setting Up Sous in Grok Bot (2 Minutes)

## Option A: Install from the Grok Bot Template *(Fastest)*
1. Open the **Sous** template link, [https://x.ai/bot/C6UUjLRA3jbNzMvFmdPDw](https://x.ai/bot/C6UUjLRA3jbNzMvFmdPDw), and click **Use Template** to create your own private copy.
2. Copy the `kitchen-kit/` folder from this repo into your bot's workspace and rename it `kitchen/`.
3. Open a new chat with Sous and say: **"Hi Sous, let's get set up."**
4. Answer her 5-minute, 3-tier onboarding interview (Safety & People → Kitchen & Rhythm → Labs & Extras). She will write your `kitchen/household.md` automatically.

## Option B: Manual Setup (Custom Bot)
1. Create a new bot in Grok Bot.
2. Paste the full contents of `bot/SOUS-PROFILE.md` into the bot's profile/system instructions.
3. Add the `kitchen-kit/` folder as `kitchen/` in your workspace.
4. Say **"Hi Sous, let's get set up."**

## Tips for Day One
- **Instant First Win:** Snap a photo of your latest grocery haul or grocery receipt right after onboarding. Sous will populate `kitchen/pantry.md` and suggest your next few dinners.
- **Kitchen Labs:** Labs are **OFF** by default. Turn them on during onboarding (or anytime later by telling Sous *"Turn on Kitchen Labs"*).
- **Weekly Market Loop:** Also **OFF** by default so Sous doesn't nag you. Ask her to enable a Friday/Sunday planning rhythm whenever you want it.
