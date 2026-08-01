---
name: ui-taste
description: Provides instructions for UI taste and style. Should be called every time a UI is being designed or implemented or planned. 
---

The goal for this skill is to ensure that UIs are designed with a non-LLM, but instead a creative but polished human feel. 

# Core Principles
Generally we can consider the following as a baseline for several aspects. This may be different based on the specific project, but it's a good guide to follow. If there are any specific project requirements, those should be followed instead.

- Design Variance: If 1 is Perfect Symmetry, and 10 is Artsy Chaos, we should aim for around an 8. We should not hamper creativity, but do not want to be so chaotic that the UX is confusing.
- Motion Intensity: If 1 is perfectly static, and 10 is completely chaotic, we should go for a 5. Animations should be used to enhance the user experience, but not distract from it.
- Visual Density: If 1 is completely airy and minimalistic, and 10 is like a cockpit level of data, we should aim for a 4. This is a bit more dense than an Apple-style website, maybe similar to a Duolingo style site. Cut content ruthlessly.

Mobile should be considered as a key part of the design, not a secondary afterthought, unless explicitly ruled out.

# Specific Guidance
## Fonts
- Sans font choice: Avoid `Inter`. Prefer `Geist`, `Outfit` `Cabinet Grotesk`, `Satoshi`.
- Good pairings: `Geist` + `Geist Mono`, `Satoshi` + `JetBrains Mono`, `Cabinet Grotesk` + `Inter Tight`, `GT America` + `IBM Plex Mono`.
- NO serif fonts unless explicitly asked for.
- NO oversized H1s, control hierarchy with weight and colour instead.

## Colours
- Maximum one accent colour. Saturation of less than 70% by default.
- Generally, use a neutral base with high-contrast accents. Be creative in colour choice within this!
- One pallete per project, centrally defined. All colours should be defined in a single place. We should try as hard as possible to reuse colours instead of adding them.
- Do not add multiple accent colours.
- When a shadow is used, tint it to the background colour. All colours used should generally have a tiny hint of the background colour for cohesion.
- NO neon/outer glows
- NO pure black or white
- NO excessive gradient 

### Aesthetics to NOT follow
- Do not follow the "AI Purple/Blue" glow aesthetic. This is a common AI aesthetic that is overused.
- Also do not follow the "Warm Beige/Cream + Espresso text" aeshetic. This is a common "premium" aesthetic that is also overused.

## Emojis
- Do not use emojis for any reason unless explicitly asked for.
- Default to icon libraries instead.

## Cards
- Use cards only when elevation communicates a clear hierarchy. Do not default to cards, be creative.
- Lean more towards using negative space for groupings over cards.
- If using Bento grids, do not just use plain background cards for all of them with no visual variation. For example, use backgrounds, or images, or an appropriate (non-purple) gradient.
- NO 3-column equal feature cards. Use something more creative.

## Buttons + UI States
- Always implement the full lifecycle - Loading, Error, Empty, Success. 
- Provide tactile feedback for all interactions through small animations.
- Ideally errors should be inline, not toasts.
- Check for contrast for all buttons and forms.

## Quotes
- Do not make up quotes. If need be, add obviously fake placeholders like "This would be a quote" or "Lorem ipsum ...".
- NO generic names - "John Doe" or "Sarah Chan" are not acceptable.

## Wording
- NO filler verbs like "Elevate", "Seamless"
- NO EM DASHES EVER
- NO verically rotated text
- NO crosshair/hairline patterns for decoration or just to make the page "feel designed"


