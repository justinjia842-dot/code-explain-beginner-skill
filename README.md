# 代码解析小助手

![代码解析小助手介绍图](assets/code-explain-hero.svg)

一个面向零基础学习者的 Codex Skill：当你丢进一段代码、代码截图或包含代码的文件时，它会把代码拆成“目标 -> 整体结构 -> 从零开始怎么写 -> 逐句解释 -> 变量变化 -> 知识点 -> 下次怎么想”的学习路径，并默认生成清晰的 PNG 学习卡片。

## 它适合做什么

![功能概览](assets/code-explain-features.svg)

- 给零基础同学解释 Python、C++、Java、算法题、NumPy、机器学习片段等代码。
- 把代码先讲清整体结构，再逐行说明“这是什么”和“为什么要这样写”。
- 遇到数组、矩阵、循环、张量 shape 时，自动整理变量表和变化过程。
- 默认产出编号 PNG 学习卡，包含流程图、概念图、变量表和复盘清单。
- 对代码截图先转写关键代码，再按学习卡流程讲解。

## 仓库结构

```text
.
├── README.md
├── assets/
│   ├── code-explain-hero.svg
│   └── code-explain-features.svg
└── code-explain-beginner/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        ├── png_visual_cards.md
        ├── python_numpy_patch_embedding.md
        └── one_page_pdf_visual.md
```

## 安装

把 `code-explain-beginner` 文件夹复制到你的 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R code-explain-beginner ~/.codex/skills/
```

重启 Codex，或重新打开会话后即可使用。

## 使用方式

直接把代码贴给 Codex，并说明你想让它用这个 skill 讲解：

```text
用代码解析小助手解释下面这段 Python，生成 PNG 学习卡。

<你的代码>
```

也可以上传代码截图，然后说：

```text
用代码解析小助手帮我把这张截图里的代码讲给零基础听。
```

## 默认输出

这个 skill 的默认目标不是只做逐行翻译，而是把代码变成一套可复习的学习材料：

1. 一句话说明程序目标。
2. 先讲输入、输出和核心转换。
3. 总览代码结构。
4. 从零开始推导应该怎么写。
5. 按执行顺序解释每个关键语句。
6. 用变量表追踪值、类型或 shape。
7. 输出流程图、概念图和 PNG 学习卡。
8. 最后给出“下次遇到类似题怎么想”的 checklist。

## 设计原则

- 面向真正零基础：默认解释函数、输入读取、数组、shape、循环和常见库调用。
- 先整体后细节：不让学习者一上来淹没在单行语法里。
- 图文优先：复杂结构用流程图、变量表和学习卡帮助复盘。
- 可验证输出：PNG 卡片要求检查中文字体、裁切、重叠和边距。

## License

MIT
