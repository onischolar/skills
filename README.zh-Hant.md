<div align="center">

<img src="assets/icon.png" width="96" alt="OniScholar">

# OniScholar Skills

**讓 AI 智能體直接使用你的 OniScholar 文獻庫**

[**下載 OniScholar**](https://onischolar.com/zh-hant/desktop) · [安裝](#安裝) · [分享你的工作流程](#分享你的工作流程)

[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文**

<br>

<img src="assets/banner.zh-Hant.png" alt="在智能體中傳送安裝指令，即可裝好 onischolar Skill" width="100%">

</div>

<br>

讓 AI 智能體直接使用你的 OniScholar 文獻庫：檢索、閱讀全文、寫回筆記、整理分類、產生參考文獻，在文稿中插入引用並排版。適用於 Codex、Claude Code、WorkBuddy、豆包工作版、DeepSeek Harness 等支援 Skill 的智能體。

## 安裝

在智能體裡傳送下面這句話，它會自己完成安裝：

```
請根據 https://onischolar.com/skills/onischolar/install.md 安裝 onischolar Skill
```

也可以在終端機執行 OniScholar 桌面版內建的 `oni` 命令列：

```bash
oni setup claude   # Claude Code
oni setup codex    # Codex
oni setup codex --target <智能體的 Skill 目錄>/onischolar   # 其他智能體
```

使用時請保持 OniScholar 桌面版開啟。還沒安裝桌面版，請先[下載](https://onischolar.com/zh-hant/desktop)。

## 可以這樣用

- 「在我的文獻庫裡找關於注意力與長時閱讀的研究，依年份列出來」
- 「讀一下這三篇的全文，整理成對比表，每條結論註明頁碼」
- 「把這個 DOI 加進文獻庫，放進『學位論文』分類」
- 「用 GB/T 7714-2025 產生這一章的參考文獻，貼進 Word」
- 「檢查我的文稿裡有沒有找不到出處的引用，然後排版成 PDF」

## 目錄

| 目錄 | 內容 |
|---|---|
| [`onischolar`](onischolar) | 官方 onischolar Skill：[`SKILL.md`](onischolar/SKILL.md) 與參考文件 |

參考文件：[安裝與連線](onischolar/references/setup.md) · [命令列](onischolar/references/cli.md) · [常用流程](onischolar/references/workflows.md) · [引用](onischolar/references/citations.md) · [文稿](onischolar/references/manuscripts.md) · [帳號與額度](onischolar/references/account-and-limits.md) · [疑難排解](onischolar/references/troubleshooting.md)

## 分享你的工作流程

歡迎分享你的 Skill，例如「每週把新文獻整理成閱讀清單」「依審稿意見逐條找文獻」：

1. 新建一個目錄，放入 `SKILL.md`。開頭的 `description` 寫清楚何時使用，正文寫明用到的 `oni` 命令。
2. 提交 Pull Request。
3. 合併後，到 [onischolar/onischolar](https://github.com/onischolar/onischolar) 的 [`community-skills.json`](https://github.com/onischolar/onischolar/blob/main/community-skills.json) 登記。

對官方 onischolar Skill 的建議，請提交 [Issue](https://github.com/onischolar/onischolar/issues/new/choose) 或 Pull Request。

## 引用

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25514872.svg)](https://doi.org/10.5281/zenodo.25514872)

在論文或報告中引用 onischolar Skill：

> OniScholar. (2026). *OniScholar Skill: reference management, rebuilt for AI agents* [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25514872

採用 MIT 授權條款。
