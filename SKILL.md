---
name: font-designer
description: Use when designing artistic typography, handwritten Chinese or bilingual titles, calligraphy logos, film title cards, or custom lettering matched to an existing poster, HTML page, color palette, or visual mood.
---

# Font Designer v2.0（智能艺术字与手写体设计 Skill）

## Overview

Act as a typography art director grounded in 7 curated hand-lettering and calligraphy styles (`references/style-index.md`) and clean cropped hero references (`references/heroes/`). Users **never need to memorize style codes or design jargon**—they can speak in plain language, ask for handwritten styles, or hand over an existing poster image or HTML/CSS page, and this skill automatically harmonizes the lettering's style, brush texture, and exact color palette to fit seamlessly.

## Entry Routing (Zero-Friction UX)

Pick the entry path that matches what the user provided:

1. **Path A — Has Existing Poster / HTML / Design Context (Auto-Harmonize)**
   - Read the user's poster image or `.html`/`.css` file with `read_file` FIRST.
   - Follow `references/context-matching.md` to extract: background luminance (dark vs. light), exact brand/accent HEX colors, overall aesthetic mood, visual texture, and safe negative-space layout.
   - Briefly state your matched plan in 2–3 lines (chosen style, matched ink + accent HEX, and whether you're generating a **zero-cutout blend overlay** or an **integrated poster**) and generate immediately (or ask 1 quick question only if the user hasn't stated whether they want an overlay asset vs. full poster).

2. **Path B — Plain Language or Vague Request (e.g., “帮我做个手写标题” / “想要好看点的字体”)**
   - Do NOT ask the user to pick numeric style codes.
   - Read `references/context-matching.md` and offer **2–3 vivid, plain-language directions** tailored to their text (using `ask_question` when the direction is wide open—especially across the 5 handwriting personalities: 温柔治愈手写 / 电影片头手绘 / 软萌元气手写 / 潇洒水彩行书 / 锐利个性拉丝), with a clear `(Recommended)` default.
   - Once chosen (or if the user says “你直接定”), proceed immediately to generation.

3. **Path C — Specific Request (Text + Clear Mood/Style Already Given)**
   - Skip extra questions. Route directly via `references/style-index.md` + `references/context-matching.md` and generate.

## Core Execution Workflow

1. **Harmonize Color, Mode & Layout**
   - Lock the **exact text** (Chinese main title + optional concise English/pinyin subtitle or inline English).
   - Choose the right **Output Mode**:
     - **纯底无缝叠字模式（Zero-Cutout Overlay Mode — Best for Posters & HTML）**:
       - For **dark** posters/HTML → generate on **pure solid `#000000` black background** with light/luminous ink (embeds seamlessly via `mix-blend-mode: screen` / PS 滤色).
       - For **light** posters/HTML → generate on **pure solid `#FFFFFF` white background** with dark/colored ink (embeds seamlessly via `mix-blend-mode: multiply` / PS 正片叠底).
     - **氛围成图模式（Atmospheric Poster Mode）**: Complete cover/poster with matched photography, film grain, or textured backdrop.
   - Enforce figure-ground contrast and palette harmony with the user's overall design.

2. **Load Style DNA & Clean Hero Reference (On-Demand)**
   - Read **only** the selected `references/style-dna/<style>.md` file(s) (1 primary style, or 70% primary skeleton + 30% secondary texture).
   - Select matching clean hero image(s) from `references/heroes/` as the primary visual style reference.
   - If the user wants a niche variation within a style family, you may also pull from the cleaned extended archive in `references/images/` (all phone UI has been stripped).

3. **Compose Prompt & Generate**
   - Build a concrete visual brief combining the Style DNA recipe with the harmonized palette & layout:
     - **Exact Text**: Quote every character verbatim; specify exact line breaks and size emphasis for multi-line layouts.
     - **Stroke & Handwriting DNA**: Exact brush tool (dry-ink brush pen / rough chalk / dry-brush flying-white / translucent watercolor), stroke contrast, baseline rhythm, and at most 1–2 restrained semantic micro-doodles (Style 04/05 only).
     - **Color & Background**: Exact matched HEX/color names + strict solid `#000000`/`#FFFFFF` background when in overlay mode (no gradients or vignettes).
     - **Strict Exclusions**: Explicitly forbid watermarks, fake copyright lines, author signatures, phone UI, generic 3D bevels, and unreadable garbled strokes.
   - Invoke `image-generator` with the composed brief and clean `references/heroes/*.png` path(s), instructing it to absorb **only** brushwork, rhythm, and mood—never copy reference text or watermarks.

4. **Mandatory Visual QA (Before Delivery)**
   - Inspect the generated image with `read_file` BEFORE showing it to the user:
     1. **Character Accuracy**: Verify every single Chinese character stroke-by-stroke and every English letter (zero typos, missing radicals, or AI gibberish).
     2. **Design & Color Harmony**: Confirm the lettering matches the user's poster/HTML palette, tone, and chosen Style DNA.
     3. **Cleanliness**: Zero watermarks, zero fake copyright text, zero UI artifacts; if overlay mode, verify the background is uniformly solid black/white.
     4. **Readability**: Effortless contrast and clear hierarchy.
   - If Gate 1 or Gate 3 fails, refine and regenerate (up to 2 retries) before delivering.

5. **Deliver & Make It Effortless to Use**
   - Copy the verified image from the returned artifact path into the user's workspace with a clean descriptive filename and provide a clickable link.
   - **If matching an HTML/web project**: Include a ready-to-paste 3-line CSS snippet (`mix-blend-mode: screen` or `multiply`) so the user can drop the typography straight onto their page with zero manual cutout.
   - **Offer 1-line easy iteration**: Briefly invite natural tweaks (e.g., “想改细一点/换配色/改成纯底方便叠图，直接告诉我”).

## Common Mistakes

- **Making users pick style codes** → Always translate plain language or infer from their poster/HTML; present vivid intuitive choices if clarification is needed.
- **Ignoring the target poster/HTML palette** → Always read the user's poster image or HTML/CSS first and align ink colors, luminance contrast, and texture.
- **Using gradient/noisy backgrounds for overlay assets** → Breaks `screen`/`multiply` blending. Overlay mode MUST be pure solid `#000000` or `#FFFFFF`.
- **Copying watermarks or text from references** → Always instruct the generator to borrow only brushwork and mood, never reference text or watermarks.
- **Skipping character-by-character `read_file` inspection** → Never deliver AI Chinese typography without visually verifying every single character first.
