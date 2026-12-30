# SafeMask Pro (零信盾) & PixelQuota Pro (限流盾) — Local-First AI Privacy & Exact-KB Utility Matrix

> **浏览器本地离线运行 · `CSP connect-src 'none'` 零数据上传** | **Browser-Local Execution · Zero Outbound Uploads**
>
> - 🌐 **在线免费工具站 / Live Free Web Matrix (141+ Micro-Tools)**: [https://xiaofuqi.me](https://xiaofuqi.me)
> - 🛡️ **AI 文档脱敏在线沙盒 / SafeMask Sandbox**: [https://xiaofuqi.me/safemask/](https://xiaofuqi.me/safemask/)
> - 🖼️ **二分法精准卡 KB 压图水印沙盒 / PixelQuota Sandbox**: [https://xiaofuqi.me/pixel/](https://xiaofuqi.me/pixel/)
> - 
> - 🩻 **DocXRay Sandbox (文件隐形隐私 X 光透视台)**: Inspect and locally scrub `.docx`/`.xlsx` hidden authors, editing minutes, unaccepted `<w:del>` redlines, photo EXIF/GPS, PNG AI prompt chunks, and `.har` Cookie/Bearer tokens — [https://xiaofuqi.me/xray/](https://xiaofuqi.me/xray/)
> - 📦 **Companion GitHub Repos**: [docx-privacy-xray](https://github.com/buxiangxiedaimacao/docx-privacy-xray) · [pixelquota-exact-kb-image-compressor](https://github.com/buxiangxiedaimacao/pixelquota-exact-kb-image-compressor)

> - 📦 **离线完整单文件买断包（微信/支付宝自动发货）/ Offline Lifetime Suite**: [https://xiaofuqi.me/buy/](https://xiaofuqi.me/buy/)
> - 🧰 **141 款细分场景免费微工具库 / All 141 Interactive Micro-Tools**: [https://xiaofuqi.me/tools/](https://xiaofuqi.me/tools/)

---

## 一、中文简介（解决什么痛点？）

日常用 **DeepSeek、Kimi、ChatGPT、Claude、豆包** 审阅合同、润色年终述职、分析 Excel 财报或排查线上报错日志时，最头疼的是原文中包含**真实公司名、客户联系人、18 位身份证、统一社会信用代码、银行账号、合同大小写金额与 API 密钥**；同样，考公/教资报名照要求**严格小于 20KB / 30KB**，或给身份证、营业执照、银行流水加防盗水印时，也不希望把原图上传到第三方服务器。

本项目提供该工具矩阵的开源架构说明、免费在线沙盒导航与本地批处理用法参考（注：本公开仓库为文档与架构索引仓，不包含付费离线单文件压缩包产物）：

1. **SafeMask Pro（零信盾 / VaultPrompt Pro）**：
   - 支持 `.docx` / `.xlsx` 跨 XML 节点原排版脱敏与 AI 回复容错还原（保留表格边框、红头样式、页眉页脚与印章图片）；
   - 覆盖 12 类敏感实体，支持**财务金额同比例缩放**（如 `×0.37`，隐藏真实底数的同时保留毛利率、占比与同比勾稽关系）；
   - 内置 `Content-Security-Policy: connect-src 'none'`，按 `F12 -> Network` 可核验零出站请求；配套 Chrome/Edge 侧边栏插件与 Node.js 22+ 零依赖批处理脚本。
2. **PixelQuota Pro（限流盾）**：
   - 画质 `Q` 值二分搜索精准逼近目标体积（`20KB` / `30KB` / `50KB` / `200KB`，内置一寸 `295×413`、二寸 `413×579`、电商方图、小红书 `3:4` 预设）；
   - `45°` 满屏平铺斜纹防盗水印 + JPEG 二进制 `APP1 EXIF/GPS` 定位信息剥离（内置含真实二进制 EXIF 头的合成测试样张）。

### 常用免费在线微工具直达（浏览器本地内存运行）
- [保密协议（NDA）喂 DeepSeek 前本地脱敏](https://xiaofuqi.me/tools/nda-contract-mask-for-deepseek/)
- [企业微信 / 飞书群聊记录喂 AI 总结前本地脱敏](https://xiaofuqi.me/tools/wechat-work-chat-export-ai-mask/)
- [年终述职报告业绩数据同比例缩放脱敏](https://xiaofuqi.me/tools/year-end-summary-anonymizer/)
- [财务利润表同比例缩放喂 AI 分析](https://xiaofuqi.me/tools/financial-sheet-scale-for-ai/)
- [国考 / 省考公务员报名照压 20KB~30KB](https://xiaofuqi.me/tools/gongkao-shengkao-photo-20kb-30kb/)
- [身份证复印件防盗斜纹水印本地生成](https://xiaofuqi.me/tools/id-card-copy-watermark-local-generator/)
- [银行流水与工资条防盗斜纹水印（本地离线）](https://xiaofuqi.me/tools/bank-statement-payslip-watermark-offline/)

---

## II. Architecture & English Overview

Teams routinely use ChatGPT, Claude, DeepSeek, or Gemini to review contracts, debug stack traces, or summarize spreadsheets while needing to avoid raw exposure of client names, tax IDs, bank accounts, monetary figures, or API keys.

```mermaid
flowchart LR
  A["Raw .docx / .xlsx / Logs"] --> B["Local Browser / CLI Tokenization"]
  B --> C["CSP connect-src 'none' & Local Ledger"]
  B --> D["Sanitized Text or File"]
  D --> E["Cloud LLM (ChatGPT / Claude / DeepSeek)"]
  E --> F["AI Output with Placeholders"]
  F --> G["Local Reversible Restore"]
  C --> G
```

### Security Model & Honest Boundaries
- **Zero-Network CSP Lock**: Standalone HTML workbenches and web micro-tools enforce `connect-src 'none'`, processing text and images inside local browser memory.
- **Minimal MV3 Extension**: Uses `sidePanel`, `activeTab`, `scripting`, `storage` with zero broad `host_permissions`; encrypts cross-session ledgers with Web Crypto `AES-256-GCM` (`.smvault`).
- **Known Boundaries**: Rule- and regex-based tokenization (not semantic NER; review high-sensitivity output manually before sharing); standard `.docx`/`.xlsx` & plain text supported (convert legacy `.doc`/`.xls` first; Excel `<f>` formula expressions are left untouched; no offline OCR for scanned image PDFs); PNG output in Canvas is lossless (select JPEG or WebP for strict KB ceilings).

### Popular English Browser-Local Micro-Tools
- [Redact NDA Before Pasting Into ChatGPT](https://xiaofuqi.me/tools/redact-nda-before-chatgpt/)
- [M&A Term Sheet & Cap Table Proportional Scaling Anonymizer](https://xiaofuqi.me/tools/m-and-a-term-sheet-cap-table-anonymizer/)
- [Kubernetes YAML & .env Secret Sanitizer](https://xiaofuqi.me/tools/kubernetes-yaml-env-secret-sanitizer/)
- [US Visa DS-160 Photo 240KB Compressor](https://xiaofuqi.me/tools/us-visa-ds160-photo-240kb-compressor/)
- [Strip GPS & EXIF From iPhone Listing Photos](https://xiaofuqi.me/tools/strip-gps-exif-from-iphone-listing-photos/)
- [Apify Data Pipelines & Automation Actors](https://xiaofuqi.me/actors/)

---

## License

Documentation and architecture examples in this repository are released under the [MIT License](./LICENSE) — Copyright (c) 2026 XiaoFuQi AI Lab ([https://xiaofuqi.me](https://xiaofuqi.me)).
