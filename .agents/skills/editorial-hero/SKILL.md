---
name: editorial-hero
description: Design custom, non-AI-looking hero sections and websites using full-bleed visuals, oversized typography, depth layering, and minimal intentional motion.
---
# Editorial Hero & Anti-AI Design Rules
Apply these 7 rules to EVERY website and landing page you build:
1. Delete the AI Extras: No generic glowing pills, floating badges, fake stat bars, or cluttered secondary buttons in the hero. Minimal nav only (brand mark + 3–4 links max).
2. Photo Fills the Screen: Never trap the main hero visual inside a small rounded card. Make it full-bleed across the hero viewport.
3. Match Background to Photo Colors: Pull the page background, gradients, and accent colors directly from the dominant tones of the hero image so it blends seamlessly.
4. One Expressive Font + One Plain Font: Pair one bold display font for brand/headlines with one clean sans-serif for body and nav (e.g., Cairo/Tajawal for Arabic RTL or Fraunces/Manrope/Syne/Inter for English).
5. Make the Brand Name Huge: Scale the brand name across the viewport width using wide letter-spacing and fluid `clamp()` sizing so typography becomes a graphic element.
6. Layer Subject in Front of Text: Use CSS stacking (`position: relative/absolute` + `z-index`) to place the main subject/product in front of the oversized brand name letters while the background stays behind.
7. Subtle, Intentional Motion: Add one refined micro-animation (e.g., gentle light-sweep sheen or smooth subtle parallax reveal) that feels calm and purposeful.
