# EasyEDA Introduction 嘉立创EDA介绍

> A brief introduction to **EasyEDA** (international edition) and **嘉立创EDA / LCEDA** (China edition).
>
> 嘉立创EDA（国内版）与 EasyEDA（海外版）简介。

**Language / 语言：** [English](#english) · [中文](#中文)

---

<a id="english"></a>

## EasyEDA (English)

> EasyEDA is a board-level EDA (Electronic Design Automation) tool independently developed by a Chinese team, with its own intellectual property, in operation since 2010. It covers the complete design flow — schematic capture, PCB layout, circuit simulation, component library management, and manufacturing file output — and is built around a "free forever" core strategy. It is deeply integrated with LCSC's component inventory and JLCPCB's PCB/SMT manufacturing services, forming a closed loop from design to production. As of late 2026, it has more than 8.1 million registered users worldwide and over 60 million hardware projects designed.

**Contents:** [Product Lineup](#product-lineup) · [Core Capabilities](#core-capabilities) · [Site & Ecosystem](#site--ecosystem) · [Download](#download) · [Installation & Usage](#installation--usage) · [Documentation & Learning](#documentation--learning) · [Notes](#notes) · [中文](#中文)

### Product Lineup

EasyEDA maintains two main editions with clearly differentiated positioning:

- **EasyEDA Pro**: Launched in late 2019, this is the actively developed, recommended edition. Built on a WebGPU/Canvas2D engine (earlier versions used WebGL/SVG), it handles PCB designs with tens of thousands of pads smoothly, and supports up to 500 pages of multi-level hierarchical schematics, 50,000-component PCBs, multi-board projects, autorouting, circuit simulation, panel design, FPC design, and 3D shell design. Aimed at enterprises, complex projects, and engineers with strict design constraints.
- **EasyEDA Std**: Launched in 2011, this is the original edition and the forerunner of the China edition, built on an SVG engine. Its China counterpart is 嘉立创EDA标准版. Suitable for small-scale designs (up to roughly 300 components or 1,000 pads), with a lightweight, cloud-first experience. It is now in maintenance mode — no major new features are being added, and the official guidance is to migrate new projects to Pro. Data between the two editions is not interoperable, but Pro provides an import and migration entry point for Std projects.

Pro represents the product's current direction, while Std remains available for accessing existing projects. For any new design, Pro is the default and recommended starting point.

### Core Capabilities

- **Schematic & simulation**: Multi-sheet schematics, hierarchical/reuse blocks, circuit simulation based on NGSpice/SimulIDE (Std uses LTspice), SPICE model creation, waveform viewing and CSV export.
- **PCB design**: Design rule checking, multilayer boards, push routing, blind/buried vias, high-performance dynamic copper pour, differential-pair length matching, multi-route routing, autorouting, panel design, FPC design, 3D shell design with STEP export, and Gerber/SMT coordinate file output.
- **Library & parts**: Pro uses a "device = symbol + footprint + 3D model + attributes" reuse model. The built-in free online library exceeds 1.4 million official symbols and footprints; most parts are already linked to 3D models and connected directly to LCSC's live inventory and pricing, so parts can be selected while designing — no switching between the editor and the distributor site, and no time spent hunting for footprints and 3D models.
- **Interoperability**: Import from Altium, EAGLE, KiCad, Allegro, Protel, PADS, PADS Pro/Xpedition, and LTspice; export to Altium, PADS, PDF, PNG, SVG, DXF, ODB++, IPC-2518, IDF, Gerber, BOM, and more.
- **Collaboration & data**: Cloud project storage, a shared central library for teams, real-time multi-user collaboration on the same project and page, permission management for editing and review, project version history, edit operation logs, and automatic document backup and recovery.
- **Development & integration**: Rich extension APIs with complete API documentation and a full SDK; the API covers most editor functions. CLI support lets scripts or AI operate the client directly, completing the whole flow from a blank project to manufacturing files to production — well suited to CI, pipelines, and automation. Enterprise system integration (PLM, ERP, PDM, OA, etc.) is supported.

### Site & Ecosystem

easyeda.com is more than a software download site — it is the international entry point to the same “design → select parts → fabricate” ecosystem that lceda.cn provides in China:

- **Extensions Marketplace (jlcext.com)**: Provides a rich catalog of EDA extension plugins for users — the world's largest EDA extension marketplace.
- **LCSC (lcsc.com)**: A leading self-operated component distributor, whose real-time pricing and inventory are built into EasyEDA — parts can be selected and purchased during design, with one-click ordering from the editor. LCSC part numbers are the linking thread between design and assembly.
- **JLCPCB (jlcpcb.com)**: PCB fabrication and SMT assembly, with one-click ordering from within EasyEDA. Components marked “JLCPCB Assembled” in the library are guaranteed to be available for JLCPCB's assembly service.
- **OSHWLab (oshwlab.com)**: Open-source hardware community offering many reproducible project cases, forums, training camps, and educational resources. It is one of the world's largest open-source hardware communities and functions as the international counterpart to the Chinese OSHWHub platform.
- **Workspace/Education (u.easyeda.com)**: The workspace lets users manage projects and teams and manage account information. The education edition serves universities with class management, assignment management, assignment grading, and an online exam system, and has co-built “electronic design joint laboratories” with many universities.
- **OpenKits (openkits.easyeda.com)**: Provides electronic engineers with online tutorials, an online compiler, and downloadable materials, supporting professional growth and working to make it easier to get started with electronics.

**Pricing model**: Individual users are free forever; the tool itself is not charged for. The ecosystem is supported by component sales through LCSC and manufacturing orders through JLCPCB. An enterprise edition provides private deployment and other dedicated features plus customized services, at prices more favorable than competing products.

### Download

- [Download Page (All Platforms)](https://easyeda.com/page/download): Windows (x64/arm64/Windows 7), Linux (x64/arm64), macOS (x64/arm64), plus tutorial PDFs.
- EasyEDA Pro installers (each link always points to the latest release):
    - [Windows x64](https://easyeda.com/files/easyeda-pro-windows-x64.exe): for Windows 10/11 (x64).
    - [Windows 7 x64](https://easyeda.com/files/easyeda-pro-windows7-x64.exe): for Windows 7 (x64).
    - [Windows arm64](https://easyeda.com/files/easyeda-pro-windows-arm64.exe): for Windows 10/11 (arm64).
    - [macOS arm64](https://easyeda.com/files/easyeda-pro-mac-arm64.zip): for macOS 11 (arm64).
    - [macOS x64](https://easyeda.com/files/easyeda-pro-mac-x64.zip): for macOS 11 (x64).
    - [Linux x64](https://easyeda.com/files/easyeda-pro-linux-x64.zip): for Linux 4.9 (x64).
- [EasyEDA Pro — Online Editor](https://pro.easyeda.com/editor): Full Pro features in the browser, no installation required.
- [EasyEDA Std — Online Editor](https://easyeda.com/editor): The Std edition is primarily used online; maintenance mode, recommended only for existing Std projects.

### Installation & Usage

- **No separate activation file is required from v4.1.105 onward.** Install, register, and log in to start using the Pro desktop client.
- Versions prior to v4.1.105 may still prompt for activation on first launch; upgrading to the latest version removes that step.

### Documentation & Learning

- [EasyEDA Pro Documentation](https://prodocs.easyeda.com): Feature guides, client version history, import/export references.
- [EasyEDA Pro Quick Start](https://prodocs.easyeda.com/en/introduction/introduction/index.html): Installation, interface, and basic workflow.
- [EasyEDA Std Documentation](https://docs.easyeda.com): Std edition reference (historical).
- [Pro vs Std Feature Comparison](https://prodocs.easyeda.com/en/introduction/introduction/index.html): Item-by-item edition differences.
- [EasyEDA Pro Docs & Extension Examples](https://github.com/easyeda): The official GitHub organization hosts a large number of extension-development examples along with development and learning documentation.
- [EasyEDA Pro File Format](https://github.com/easyeda/easyeda-format-skill): The latest EasyEDA Pro file-format definitions and documentation are published here, so AI can quickly generate valid project files from the definition.
- [EasyEDA Pro Client CLI Documentation](https://github.com/easyeda/easyeda-cli-skill): Drive the client through its CLI to access the full editor API — faster, more stable, and more token-efficient than API bridging. This is currently the recommended way to use EasyEDA Pro from AI.

### Notes

- The direct download links above use the fixed filename pattern (e.g. `easyeda-pro-windows-x64.exe`), which always resolves to the latest release. For a pinned version, get the versioned filename from the download page (e.g. `easyeda-pro-windows-x64-4.1.105.exe`) and replace the filename in the link.
- The Std desktop client is not the primary distribution form at present; Std is centered on the online editor and receives maintenance-only updates.
- The China and international editions maintain separate account and project data systems that are not interoperable: China-edition data is stored within China, while international-edition data is stored in Germany. To migrate a project, download the project file in one edition and open/save it in the other. The China edition, with faster access for domestic users, is available at [https://lceda.cn](https://lceda.cn).

[↑ Back to top](#easyeda-introduce) · [跳转中文](#中文)

---

<a id="chinese"></a>

## 嘉立创EDA（中文）

> 嘉立创EDA（LCEDA）是一款完全由中国团队自主研发的板级EDA（电子设计自动化）工具，起于2010年，拥有独立知识产权。它提供原理图设计、PCB设计、电路仿真、元器件库管理、制造文件输出等完整设计流程，并以“工具永久免费”为核心策略，深度整合立创商城的元器件库存与嘉立创的PCB/SMT制造服务，形成从设计到生产的闭环。截至2026年末，全球累计注册用户超过810万，累计设计硬件项目超过6000万个。

**目录：** [产品线概览](#产品线概览) · [核心能力](#核心能力) · [站点生态](#站点生态) · [下载](#下载) · [安装与使用](#安装与使用) · [文档与学习资源](#文档与学习资源) · [说明](#说明) · [English](#english)

### 产品线概览

嘉立创EDA目前维护两个主要版本，定位差异明确：

- 嘉立创EDA专业版（Pro）：2019年末发布，是当前主推版本。基于WebGPU/Canvas2D引擎（前期基于WebGL/SVG引擎），可流畅处理数万焊盘级别的PCB设计，支持多达500页多层次原理图、五万元件级PCB、多板设计、自动布线、电路仿真、面板设计、FPC设计、3D外壳设计等。面向企业用户、复杂项目和有严格设计约束需求的工程师。
- 嘉立创EDA标准版（Std）：2011年立项，是国内版的前身（海外版为EasyEDA）。基于SVG引擎，适合300个器件或1000个焊盘以下的小规模设计，侧重轻量化云端体验。目前标准版已进入维护阶段，不再增加大功能，官方建议新项目迁移至专业版。两版数据不互通，但专业版提供标准版工程导入与迁移入口。

专业版代表当前产品方向，标准版保留对历史工程的兼容访问。对于任何新设计场景，专业版是默认且推荐的起点。

### 核心能力

- 原理图与仿真：支持多页原理图、层次图/复用图块、基于NGSpice/SimulIDE的电路仿真 (标准版基于LTSpice)、SPICE模型创建、波形查看与CSV导出。
- PCB设计：设计规则检查、多层板、推挤布线、盲埋孔、高性能动态铺铜、差分等长、多路布线、自动布线、3D外壳设计与STEP导出、Gerber与SMT坐标文件输出。
- 库与器件管理：专业版采用“器件 = 符号 + 封装 + 3D模型 + 属性”的复用模型；内置超过140万的在线免费的官方器件与封装库，大部分器件已经关联好3D模型，并直接对接立创商城的实时库存与价格数据，设计时即可完成选型，无需在编辑器与商城之间反复切换，无需花费时间查找封装与3D模型。
- 格式兼容：支持导入Altium、EAGLE、KiCad、Allegro、Protel、PADS、PADS Pro/Xpedition、LTspice；可导出Altium、PADS格式、PDF、PNG、SVG、DXF、ODB++、IPC2518、IDF、Gerber、BOM等。
- 协作与数据：云端工程存储、团队共用中央库，多人实时协作同一项目同一图页、修改与评审等权限管理、工程版本与历史记录、编辑操作日志、文档自动备份与恢复。
- 开发与对接：提供丰富的扩展API、完整的API文档、完善的SDK，API基本覆盖了编辑器大部分功能，并且支持 CLI 能力，可以通过脚本或AI直接操作客户端，完成工程的从0到1到输出制造文件再到生产的全流程应用，非常适合CI/流水线/自动化集成；支持企业系统对接，如 PLM、ERP、PDM、OA 等。

### 站点生态

lceda.cn 不只是一个软件下载站，而是“设计—选型—制造”链条的入口：

- 嘉立创EDA扩展广场（jlc-ext.com）：为用户提供丰富的 EDA 扩展插件资源，是全球最大的 EDA 扩展广场。
- 立创商城（szlcsc.com）：国内领先的元器件自营商城，嘉立创EDA内置其实时价格与库存，支持设计阶段直接选型与采购，支持从EDA一键下单。
- 嘉立创（jlc.com）：PCB打样与SMT贴片制造服务，支持从EDA一键下单。
- 立创开源硬件平台（oshwhub.com）：国内开源硬件项目社区，提供大量可复刻的工程案例与论坛支持。是全球最大的开源硬件社区之一。
- 嘉立创EDA工作区/教育版（u.lceda.cn ）：工作区支持用户管理工程与团队，支持管理账号信息；教育版面向高校的班级管理、作业管理、作业评分与在线考试系统，已与多所高校共建“电子设计联合实验室”。
- 课程项目库（wiki.lceda.cn）：覆盖32位/51位单片机、物联网、模数电、PCB制造等方向的开源实战案例，原理图、PCB、BOM与代码齐全。
- 立创开发板（lckfb.com）：立创开发板为电子工程师提供在线教程、在线编译器、资料下载。为电子工程师职业成长提供服务，致力于让电子入门更简单。

盈利模式：个人用户永久免费，工具本身不收费；运营依托立创商城元器件销售和嘉立创制造服务支撑；企业版提供私有部署等专属功能与定制服务收取比竞品更优惠的费用。

### 下载

- [专业版下载页面（全平台）](https://lceda.cn/page/download)：Windows (x64/arm64/Windows 7)、Linux (x64/arm64/loong64/sw64)、macOS (x64/arm64)，以及教程PDF。
- 嘉立创EDA专业版安装包直接下载，始终指向最新发布版本：
    - [ Windows x64位 ](https://lceda.cn/files/lceda-pro-windows-x64.exe)：适用于 Windows 10/11 (x64)
    - [ Windows7 x64位 ](https://lceda.cn/files/lceda-pro-windows7-x64.exe)：适用于 Windows 7 (x64)
    - [ Windows arm64位 ](https://lceda.cn/files/lceda-pro-windows-arm64.exe)：适用于 Windows 10/11 (arm64)
    - [ macOS arm64位 ](https://lceda.cn/files/lceda-pro-mac-arm64.zip)：适用于 macOS 11 (arm64)
    - [ macOS x64位 ](https://lceda.cn/files/lceda-pro-mac-x64.zip)：适用于 macOS 11 (x64)
    - [ Linux x64位 ](https://lceda.cn/files/lceda-pro-linux-x64.zip)：适用于 Linux 4.9 (x64)
- [专业版在线编辑器](https://pro.lceda.cn/editor)：无需安装，浏览器直接使用专业版全部功能。
- [标准版在线编辑器](https://lceda.cn/editor)：标准版以浏览器在线使用为主；已进入维护阶段，仅建议用于已有标准版工程。

### 安装与使用

- **自 v4.1.105起，专业版客户端不再需要单独的激活文件。** 安装后注册登录即可直接使用。
- v4.1.105之前的旧版本首次打开时可能仍弹出激活窗口；升级到最新版即可免除该步骤。

### 文档与学习资源

- [专业版产品文档](https://prodocs.lceda.cn)：功能说明、客户端版本历史、格式导入导出指南。
- [专业版快速入门](https://prodocs.lceda.cn/cn/introduction/introduction/index.html)：安装、界面与基础流程。
- [标准版用户指南](https://docs.lceda.cn)：标准版功能说明（历史参考）。
- [专业版 vs 标准版详细对比](https://prodocs.lceda.cn/cn/introduction/introduction/index.html#具体功能对比)：逐项功能差异。
- [专业版文档与扩展案例](https://github.com/easyeda)：官方github仓库存放了大量扩展开发例子，各种开发与学习文档。
- [专业版文件格式](https://github.com/easyeda/easyeda-format-skill)：上传了嘉立创EDA专业版最新的文件格式定义与说明，AI可以根据这个定义快速生成合法的工程文件。
- [专业版客户端CLI使用文档](https://github.com/easyeda/easyeda-cli-skill)：可以通过操作客户端CLI实现完整编辑器API能力，比使用API桥接更快更稳定更省token，目前主推荐这个方式通过AI使用嘉立创EDA专业版。

### 说明

- 本文件中的直接下载链接使用固定文件名 `lceda-pro-windows-x64.exe`，始终解析到最新版本；如需固定版本号，请在下载页面获取带版本号的文件名（如 `lceda-pro-windows-x64-4.1.105.exe`），再更换下载链接的文件名。
- 标准版桌面客户端并非当前主要分发形式；标准版的重心已转向在线编辑器，且仅进行维护性更新。
- 国内版与海外版 EasyEDA 账号数据体系独立，不互通；国内版数据存储在中国境内，海外版数据存储在德国。如需迁移海外版工程，可在海外版下载工程文件后，在国内版编辑器中打开并保存。

[↑ 回到顶部](#easyeda-introduce) · [Back to English](#english)
