---
name: code-explain-beginner
description: Explain code to absolute beginners in Chinese, especially when the user asks how to understand a snippet, how to write it from scratch, what the structure is, what knowledge points are involved, how each line executes, or wants polished visual PNG learning cards with deterministic diagrams. Use for Python, C++, Java, algorithm problems, ML/Numpy snippets, screenshots, pasted code, and requests that need patient step-by-step teaching plus readable diagrams, flowcharts, and visual QA.
---

# Code Explain Beginner

## Purpose

Use this skill to turn a code snippet into a beginner-friendly learning path, not just a line-by-line paraphrase. The output should help the user understand what the code does, why it is structured that way, and how they could write it themselves from zero. When the user invokes this skill with code, a code screenshot, or a file/image containing code, default to producing a sequence of polished PNG learning cards with diagrams, unless the user explicitly says they only want text/Markdown/chat explanation.

PNG is the source-of-truth visual deliverable. Do not default to PDF. If the user explicitly asks for a PDF, first create and visually verify the PNG pages, then optionally compile those verified PNG pages into a PDF as a secondary artifact.

## Workflow

1. Restate the program goal in one plain sentence.
2. Identify the input, output, and core transformation.
3. Give the whole-code structure before line details:
   - imports
   - main function or class
   - input reading
   - computation steps
   - output
   - program entry point
4. Build the code from scratch in small stages:
   - start from the required output
   - infer what values must be computed
   - add formulas one by one
   - add input parsing
   - wrap it in `solve()` when that matches the problem style; otherwise keep the existing `main()`/entry style
5. Explain each line in execution order. For every important line or block, include:
   - what it literally does
   - why it is needed in this program
   - what later step depends on it or what would go wrong without it
   - what beginner knowledge point it uses
   - a tiny concrete example when helpful
6. Track variable shapes, types, or values in a small table when the code uses arrays, tensors, matrices, loops, or formulas.
7. End with a "next time how to think" checklist that teaches a reusable problem-solving habit.
8. Default visual deliverable rule: if the user invokes `code-explain-beginner` and provides code, a code screenshot, or a file/image containing code, follow `references/png_visual_cards.md` and create numbered PNG learning cards by default. Skip the visual workflow only when the user explicitly asks for text-only, Markdown-only, chat-only, or says not to create images.
9. Preserve the normal beginner explanation structure inside the PNG cards: include `整体结构` and `从零开始怎么写` as required sections, then include line-by-line explanation, variable table, knowledge points, and reusable thinking checklist across as many cards as needed.
10. Before final delivery, visually verify every PNG card: no overlapping text, no clipped/cropped diagrams, no headings colliding with content, no missing Chinese glyphs, and no explanation text stuck to card borders.

## Beginner Teaching Rules

- Prefer simple Chinese. Define jargon before using it.
- Do not assume the user knows functions, imports, arrays, shape, stdin, or `if __name__ == "__main__"`.
- When code uses a library, explain only the library features used by the snippet.
- Separate "must understand now" from "can learn later".
- Point out code that is present only for convention, platform input, or future extension.
- If the code appears in a screenshot, transcribe the relevant code before explaining it.
- If the snippet is likely from an online judge, mention that `solve()` and `sys.stdin.read()` are common contest patterns.
- Avoid overwhelming the user with unrelated theory. Teach concepts exactly when the line needs them.
- Assume the user is near zero foundation. Do not stop at naming an operation; explain why this operation appears here and how it helps the program reach the final output.
- For library calls such as `np.zeros`, `np.concatenate`, `.shape`, `map`, `split`, or tensor/array constructors, explain both the plain meaning and the reason for using that call in this specific code.

## Output Template

Use this structure for text-only answers. For the default PNG visual deliverable, keep the same section logic and adapt it into numbered learning cards:

```markdown
**一句话目标**
...

**先看整体结构**
...

**从零开始怎么写**
1. ...
2. ...
3. ...

**逐句顺下来**
...

**变量变化表**
| 名字 | 含义 | 例子/shape |
|---|---|---|

**涉及知识点**
...

**你下次可以这样想**
...
```

## Reference Example

For a complete worked example based on the user's Python/Numpy patch embedding snippet, read `references/python_numpy_patch_embedding.md` when the user asks for this exact code or a similar beginner explanation of ViT-style image patches, `np.zeros`, `np.concatenate`, or `.shape`.

For default visual deliverables, deterministic diagrams, multi-card layout, complete-image display rules, spacing/padding rules, and no-overlap verification rules, read `references/png_visual_cards.md`.
