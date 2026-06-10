# Deprecated PDF Workflow

This file is kept only for compatibility with older prompts that may still mention `one_page_pdf_visual.md`.

The current `code-explain-beginner` default is **not** PDF. Use `references/png_visual_cards.md` instead.

Rules:

- Create numbered PNG learning cards by default.
- Treat PNG files as the source-of-truth visual deliverable.
- Do not create a PDF unless the user explicitly asks for one.
- If a PDF is explicitly requested, first generate and visually verify the PNG cards, then compile those verified PNGs into a PDF as a secondary artifact.
