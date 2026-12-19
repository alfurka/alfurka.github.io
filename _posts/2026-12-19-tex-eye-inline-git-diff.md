---
layout: post
title: "Tex Eye: inline git diff for LaTeX"
subtitle: "New VS Code extension: Tex Eye"
date: 2026-12-19
tags: [latex, vscode, tooling, blog]
---

I wanted to see my LaTeX the way it reads, without giving up the plain `.tex` file. I continue the development of **[TeX Visual](https://github.com/hugosantanna/tex-visual)** by Hugo Sant'Anna, which is built on his earlier project, [Basil](https://github.com/hugosantanna/basil). Hugo made an excellent, practical LaTeX renderer, and I am grateful for it. 

As I have used it continuously for my writing and kept running into small bugs. I fixed them one by one, vibe coding as I went. So, instead of making many pull request, i released of my own. I will probably stop at some point and hope that someone, more qualified, will take over where i will leave :)

The main feature I added is **inline git diff**. Changes since the last commit show right in the LaTeX source, word by word, so I can review edits without switching to a separate diff view. This is particularly useful when AI agents make change and you wanna micro-manage them. 

![Inline git diff in Tex Eye (light theme)](/img/tex-eye-inline-git-diff.webp)

Install it from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=AliFurkanKalay.tex-eye).

Here is the github repo: [alfurka/tex-eye](https://github.com/alfurka/tex-eye)
