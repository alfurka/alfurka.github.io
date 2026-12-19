---
layout: post
title: "Tex Eye: inline git diff for LaTeX"
subtitle: "New VS Code extension: Tex Eye"
date: 2026-12-19
tags: [latex, vscode, tooling, blog]
---

I wanted to see my LaTeX the way it reads, without giving up the plain `.tex` file. I continue the development of **[TeX Visual](https://github.com/hugosantanna/tex-visual)** by Hugo Sant'Anna, which is built on his earlier project, [Basil](https://github.com/hugosantanna/basil). Hugo made an excellent, practical LaTeX renderer, and I am grateful for it. The extension is now called **Tex Eye**.

I have used it continuously for my writing and kept running into small bugs. I fixed them one by one, vibe coding as I went.

The main feature I added is **inline git diff**. Changes since the last commit show right in the LaTeX source, word by word, so I can review edits without switching to a separate diff view.

![Inline git diff in Tex Eye (light theme)](/img/tex-eye-inline-git-diff.webp)

Install it from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=AliFurkanKalay.tex-eye).
