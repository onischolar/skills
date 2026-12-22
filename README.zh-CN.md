<div align="center">

<img src="assets/icon.png" width="96" alt="OniScholar">

# OniScholar Skills

**让 AI 智能体直接使用你的 OniScholar 文献库**

[**下载 OniScholar**](https://onischolar.com/zh/desktop) · [安装](#安装) · [分享你的工作流](#分享你的工作流)

[English](README.md) · **简体中文** · [繁體中文](README.zh-Hant.md)

<br>

<img src="assets/banner.zh-CN.png" alt="在智能体中发送安装指令，即可装好 onischolar Skill" width="100%">

</div>

<br>

让 AI 智能体直接使用你的 OniScholar 文献库：检索、阅读全文、写回笔记、整理分类、生成参考文献，在文稿中插入引用并排版。适用于 Codex、Claude Code、WorkBuddy、豆包工作版、DeepSeek Harness 等支持 Skill 的智能体。

## 安装

在智能体里发送下面这句话，它会自己完成安装：

```
请根据 https://onischolar.com/skills/onischolar/install.md 安装 onischolar Skill
```

也可以在终端运行 OniScholar 桌面版自带的 `oni` 命令行：

```bash
oni setup claude   # Claude Code
oni setup codex    # Codex
oni setup codex --target <智能体的 Skill 目录>/onischolar   # 其他智能体
```

使用时保持 OniScholar 桌面版打开。还没有安装桌面版，请先[下载](https://onischolar.com/zh/desktop)。

## 可以这样用

- 「在我的文献库里找关于注意力与长时阅读的研究，按年份列出来」
- 「读一下这三篇的全文，整理成对比表，每条结论注明页码」
- 「把这个 DOI 加进文献库，放进『学位论文』分类」
- 「用 GB/T 7714-2025 生成这一章的参考文献，贴进 Word」
- 「检查我的文稿里有没有找不到出处的引用，然后排版成 PDF」

## 目录

| 目录 | 内容 |
|---|---|
| [`onischolar`](onischolar) | 官方 onischolar Skill：[`SKILL.md`](onischolar/SKILL.md) 与参考文档 |

参考文档：[安装与连接](onischolar/references/setup.md) · [命令行](onischolar/references/cli.md) · [常用流程](onischolar/references/workflows.md) · [引用](onischolar/references/citations.md) · [文稿](onischolar/references/manuscripts.md) · [账号与额度](onischolar/references/account-and-limits.md) · [故障排查](onischolar/references/troubleshooting.md)

## 分享你的工作流

欢迎分享你的 Skill，例如「每周把新文献整理成阅读清单」「按审稿意见逐条找文献」：

1. 新建一个目录，放入 `SKILL.md`。开头的 `description` 写清楚什么时候使用，正文写明用到的 `oni` 命令。
2. 提交 Pull Request。
3. 合并后，到 [onischolar/onischolar](https://github.com/onischolar/onischolar) 的 [`community-skills.json`](https://github.com/onischolar/onischolar/blob/main/community-skills.json) 登记。

对官方 onischolar Skill 的建议，请提交 [Issue](https://github.com/onischolar/onischolar/issues/new/choose) 或 Pull Request。

## 引用

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25514872.svg)](https://doi.org/10.5281/zenodo.25514872)

在论文或报告中引用 onischolar Skill：

> OniScholar. (2026). *OniScholar Skill: reference management, rebuilt for AI agents* [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25514872

采用 MIT 许可证。
