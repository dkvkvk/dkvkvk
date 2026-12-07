<div align="center">

# ph911 · 素笺工坊 (Folio Suite)

**零自建服务器 · 离线优先 PWA · 本地 AES-256-GCM 加密 · 暖纸 / 青苔极简书桌美学**

[![Folio Suite](https://img.shields.io/badge/Series-Folio%20Suite-244b5a?style=flat-square)](https://github.com/topics/folio-suite)
[![Local-First](https://img.shields.io/badge/Architecture-Local--First%20PWA-2f6f52?style=flat-square)](#-素笺工坊--folio-suite-系列)
[![Zero Dependency](https://img.shields.io/badge/Runtime-Zero%20Dependency-b97d3b?style=flat-square)](#-共同工程标准)

</div>

---

## 🌿 素笺工坊 · Folio Suite 系列

一套设计语言统一、数据完全归属用户本地的离线优先个人效率工具集——无需注册账号、无需付费订阅、断网可用，支持浏览器一键安装为桌面/移动端 PWA。

| 应用 | 定位 | 核心亮点 | 仓库 | 在线体验 |
| :--- | :--- | :--- | :--- | :--- |
| **研笺 · PaperFolio** | 学术论文精读台 | `.md/.txt/.pdf/.bib` 本地导入、三色荧光高亮、四要素论文卡、SVG 双链图谱、跨论文对比矩阵、BibTeX 与 Obsidian 导出 | [paper-folio](https://github.com/dkvkvk/paper-folio) | [立即打开 ↗](https://dkvkvk.github.io/paper-folio/) |
| **素账 · ClearLedger** | 隐私记账与净资产 | `Ctrl+K` 自然语言记账、账户转账/信用卡还款、微信/支付宝 CSV 自动分类去重、分类子预算、每日消费热力日历、攒钱目标、隐私护盾 | [clear-ledger](https://github.com/dkvkvk/clear-ledger) | [立即打开 ↗](https://dkvkvk.github.io/clear-ledger/) |
| **码坊 · PromptForge** | 开发者 Prompt 工坊 | 多模板 `{{变量}}` 工作区、版本快照与 Diff、多模型并排流式对比与打分报告、代码片段库、多环境 HTTP/Webhook 调试器 | [prompt-forge](https://github.com/dkvkvk/prompt-forge) | [立即打开 ↗](https://dkvkvk.github.io/prompt-forge/) |
| **静案 · QuietDesk** | 专注书桌与白噪音 | 6 轨立体声 Web Audio 实时合成白噪音、定时渐弱与专注联动、番茄钟与任务预估、4-4-4 呼吸引导、微习惯与热力图复盘 | [quiet-desk](https://github.com/dkvkvk/quiet-desk) | [立即打开 ↗](https://dkvkvk.github.io/quiet-desk/) |
| **素笺研习 · Verba Folio** | 四六级英语精读台 | 离线真题精读与荧光标注、生词 SRS 间隔复习、五通道端到端加密同步、PWA + Windows 原生双端自动发版 | [cet-practice-native](https://github.com/dkvkvk/cet-practice-native) | [立即打开 ↗](https://dkvkvk.github.io/cet-practice-native/) |

> 查看全系列仓库标签：[`#folio-suite`](https://github.com/dkvkvk?tab=repositories&q=topic%3Afolio-suite)

### 共同工程标准
- **完全本地优先**：零外部运行时依赖、零遥测、零云端强绑定，离线缓存完整可用。
- **端到端加密备份**：基于浏览器原生 Web Crypto API（`PBKDF2-SHA256` + `AES-256-GCM`），支持明文脱敏导出与加密跨设备恢复。
- **严谨工程护栏**：严格导入 Schema 校验、跨标签页 `_rev` 冲突检测、无打断 PWA 安全更新与自动化 CI 回归测试。

---

## 🛠️ 其他精选项目

- **[声轨工坊 · Breeze TTS](https://github.com/dkvkvk/breeze-tts-2-desktop)** — Windows 本地配音与字幕制作工具，支持 WAV 与 SRT 导出。
- **[听风音乐舫 · WindTune](https://github.com/dkvkvk/windtune)** — 六平台聚合搜索与跨平台补链的音乐工具。
- **[OpenRouter Free Hub](https://github.com/dkvkvk/openrouter-free-hub)** — 纯前端 OpenRouter 免费模型测活与四路并发流式对话对比台。
