# PNG Visual Card Workflow

Use this reference whenever `code-explain-beginner` is invoked with code, a code screenshot, or a file/image containing code, unless the user explicitly asks for text-only/Markdown-only/chat-only output or says not to create images. Also use it when the user asks for a visual explanation, handout, flowchart, beautiful printable explanation, or study sheet.

## Required Deliverable

Create a set of polished PNG learning cards. Each card is one complete image. Short snippets may fit in 2-4 cards. Longer code should use as many cards as needed. Never force content into one card if that would make text tiny, cramped, clipped, cropped, or overlapping.

The PNG card set must include:

- A short beginner explanation of the code.
- The original beginner structure, especially `整体结构` and `从零开始怎么写`.
- A compact code-structure summary.
- A "from scratch" writing path.
- A line-by-line or step-by-step explanation that covers both `这是什么` and `为什么要这样写` for each important code block.
- A key variable/value/shape table when arrays, loops, formulas, or state changes appear.
- One conceptual diagram for the submitted code.
- One flowchart that shows the code execution path.
- A clean visual hierarchy with no cramped, overlapping, clipped, cropped, garbled, or tiny unreadable text.

Also provide the PNG paths in the final response. If useful, include a contact-sheet preview image that shows all cards at once.

## PNG First Rule

- PNG files are the primary deliverable and the artifact to visually inspect.
- Do not create a PDF by default.
- If the user explicitly requests a PDF, first generate and QA the PNG cards, then compile the verified PNGs into a PDF only as an optional secondary artifact.
- Avoid direct PDF layout engines for the primary result because they are more likely to produce font, clipping, or preview issues.

## Recommended Rendering Approach

Prefer deterministic image rendering, such as:

- HTML/CSS rendered to PNG with a browser screenshot when browser tooling is available.
- Pillow-based card drawing with a known Chinese-capable font.
- SVG rendered to PNG only if the renderer is known to preserve Chinese text correctly.

Do not rely on model-generated raster images for text-heavy content. If image generation is used for decorative or conceptual visuals, keep labels extremely short and place all serious Chinese explanation text with deterministic rendering.

## Card Layout

Use a stable card size rather than a PDF page size. Good defaults:

- 1600 x 2200 px portrait for dense teaching cards.
- 1800 x 1200 px landscape for broad diagrams or flowcharts.
- 120-160 px outer margins.
- 32-48 px spacing between major blocks.
- 24-36 px internal padding inside cards, tables, and explanation boxes.

Use as many cards as needed. Suggested split:

1. `01_goal_structure.png`: title, one-sentence goal, input/output/core transformation, overall structure.
2. `02_from_scratch_diagram.png`: from-scratch writing path plus conceptual diagram.
3. `03_flowchart_variables.png`: execution flowchart plus key variable/shape table.
4. `04_steps_*.png`: step-by-step explanation cards; create multiple images when needed.
5. `last_checklist.png`: knowledge points and reusable thinking checklist.

The exact number can change, but every card should feel spacious and readable.

## Visual Style

- Use a white or near-white background.
- Use 2-3 accent colors maximum.
- Use clear Chinese headings.
- Use monospace only for code tokens.
- Keep tables compact but readable.
- Avoid decorative gradients, clutter, giant titles, and text-heavy generated images.
- Use high contrast: dark text on light backgrounds.
- Keep every important visual element inside visible bounds with margins.
- Text must wrap inside its container. If a label is long, shorten it, split it into two lines, or enlarge the box.
- Avoid non-ASCII arrow glyphs if the chosen font cannot render them reliably; `->`, `v`, or simple line shapes are acceptable.
- For Chinese text, choose a known Chinese-capable font and verify glyph rendering before final delivery.

## Diagram Requirements

For diagrams, prioritize readability and complete display over decoration.

- Build readable text labels deterministically with HTML/CSS/SVG/Pillow instead of relying on AI image generation.
- All diagrams must fit completely inside the image canvas; never crop-style scale diagrams.
- Arrows should live between boxes, not on top of labels.
- Every diagram box must have enough fixed height for its label.
- Keep at least 32 px vertical spacing between major diagram rows and at least 18 px between adjacent boxes.
- If the diagram becomes crowded, split it into two cards.

## Step-By-Step Explanation Card Rules

For `逐句顺下来`, do not make note text stick to the code box. Each card should teach a zero-foundation reader, not merely label the code.

- Prefer one card section per line/step, with code and explanation separated inside the block.
- Each important block must include at least:
  - `这是什么`: explain the operation in plain Chinese.
  - `为什么`: explain why this operation is needed here, what later computation uses it, or what would go wrong without it.
- When helpful, add `例子` or `下一步用到`.
- Give each explanation block generous internal padding.
- Put visible spacing between the code pill and explanatory text.
- Put clear spacing between adjacent step blocks.
- If a code line is long, wrap it or shorten it with an ellipsis and explain the full meaning in the note.
- If cards become dense, create another numbered PNG instead of reducing padding or font size.

## PNG Creation Steps

1. Analyze the code using the normal beginner workflow.
2. Decide card count from content length and learner depth:
   - very short code: 2-3 cards may be enough
   - medium/long code or zero-foundation teaching: use 5+ cards freely
   - never compress by making text tiny or reducing spacing until content overlaps
3. Preserve required sections across cards: `一句话目标`, `整体结构`, `从零开始怎么写`, `逐句顺下来`, `变量变化表`, `涉及知识点`, `你下次可以这样想`.
4. Generate deterministic diagrams for text-heavy flowcharts or Chinese-labeled diagrams.
5. Save all cards into the workspace `outputs/` directory, preferably under a named subdirectory.
6. Create a contact-sheet preview image that shows all generated cards together when practical.
7. Visually verify every PNG card and the contact sheet:
   - no text overlap
   - no clipped text
   - no heading collision
   - no arrows over labels
   - no diagram/image is cropped
   - Chinese text renders correctly
   - code and explanation have visible padding
   - each important code card contains both `这是什么` and `为什么`
   - card space is used reasonably, without large accidental blank areas
8. If verification fails, add cards, increase box height, shorten labels, wrap text, move sections apart, scale diagrams down with aspect ratio preserved, or rebuild the diagram deterministically. Do not deliver until the issue is fixed.

## Final Response

Keep the final response short:

- Say the PNG learning cards were created.
- Link to the output folder, key PNG cards, and contact-sheet preview if available.
- Mention whether diagrams were deterministic or image-generated.
- Mention that visual QA checked for text overlap, cropped diagrams, Chinese glyph rendering, and card spacing.
- Mention a PDF only if the user explicitly requested one or if it was created as a secondary artifact.
