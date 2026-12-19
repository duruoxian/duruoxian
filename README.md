# Hi there, I'm Du 👋 / 你好，我是杜若贤

> 🎓 Software Engineering @ Chongqing Normal University · 💻 Embedded Linux & Systems · 🛠 C/C++ · Qt · Python · Node

我是一名软件工程专业的本科生，正在往**嵌入式与系统底层**的方向深挖：从 STM32MP157A 上板跑 U-Boot、内核和设备树，到 Qt/C++ 桌面程序，再到现在维护一整套把各家 AI 服务接进 [Magpie](https://usemagpie.ai) 的插件。

同时，我在 2026 年 12 月起步备考 **2027 年 12 月初试**（数学一 · 408 · 英语一 · 政治），并把复习资料与节奏公开在 [`kaoyan`](https://github.com/duruoxian/kaoyan) 里。

> “代码是最好的老师，硬件是最好的伙伴。” *Code is the best teacher, and hardware is the best partner.*

<p>
  <a href="https://duruoxian-blog.pages.dev"><img alt="Blog" src="https://img.shields.io/badge/VISIT_MY_BLOG-duruoxian--blog.pages.dev-1f6feb?style=for-the-badge&logo=cloudflare&logoColor=white"></a>
  <a href="https://github.com/duruoxian?tab=repositories"><img alt="Repos" src="https://img.shields.io/badge/Repositories-17-238636?style=for-the-badge&logo=github&logoColor=white"></a>
  <img alt="Location" src="https://img.shields.io/badge/Chongqing-China-8b949e?style=for-the-badge&logo=googlemaps&logoColor=white">
</p>

---

## 🧰 Tech Stack & Skills

| 领域 Domain | 技术栈 Technologies |
| :--- | :--- |
| **嵌入式 / 底层** | `C` `ARM` `STM32MP157A` `Cortex-A7` · U-Boot（SPL / TF-A）、Linux 5.4 内核与设备树、Buildroot + BusyBox 根文件系统、`arm-ostl-linux-gnueabi-gcc` 交叉编译、字符设备驱动、GPIO / 设备树 OF、eMMC / SD / NFS |
| **C++ / Qt 桌面** | `C++20`（Modules）`CMake` · Qt6 Widgets / QML / Qt Quick、QML 与 C++ 混合、信号与槽、`QTcpServer`/`QTcpSocket` 自定义协议、SQLite / PostgreSQL、Qt5 `linuxfb` 交叉编译上板 |
| **系统与内核编程** | 内核模块（kbuild）、`kthread`、`fork` / `pthread`、System V 消息队列与信号量、文件与低级 I/O、信号处理、管道 IPC |
| **后端 / 服务** | `Python` `FastAPI` `SQLAlchemy` `uvicorn` `curl_cffi` · `Spring Boot 3`（Maven）、`JWT`、`Node.js 22 ESM` 插件与桥接 |
| **前端 / Web** | `Vue 3` `Element Plus` `Vite` `TypeScript` · `Next.js 16` `React 19` `Tailwind CSS v4`、静态导出 + Cloudflare Pages、单文件 HTML + Canvas |
| **桌面跨端** | `Tauri v2`（Rust + React/TS）、`C# / WPF / .NET 10`、Python `pywebview` |
| **算法与基础** | BFS、动态规划、回溯、分治、贪心、分支限界；链接与重定位、Cache 策略、虚拟存储器、进程与异常中断、IA-32 指令系统 |
| **工程与文档** | 需求工程（UML 用例 / 类 / 顺序 / 活动图、需求基线与变更控制）、软件项目管理（WBS、里程碑、测试计划）、Git / GitHub Actions |

---

## 📌 Featured Projects

| 项目 Project | 技术 | 一句话 What it does |
| :--- | :--- | :--- |
| **[webai2api](https://github.com/duruoxian/webai2api)** ★17 | Python · FastAPI · pywebview | 把 DeepSeek / 智谱清言 / Kimi / 通义千问 的**网页版反向代理成 OpenAI 兼容 API**，四平台全支持工具调用，自带中文管理面板，开源免费；有独立桌面版与 Magpie 插件版。 |
| **[ocs](https://github.com/duruoxian/ocs)** ★3 | Python（单文件 TUI，零依赖） | **Open Coding Sessions**：把 opencode / claude code / codex 三个 CLI 的历史会话统一浏览、检索、一键跳回，73KB 单文件、零第三方依赖。 |
| **[duruoxian-blog](https://github.com/duruoxian/duruoxian-blog)** ★2 | Next.js 16 · React 19 · TS · Tailwind 4 | 个人技术博客：Markdown 写作、按分类/标签/系列组织、站内模糊搜索、GitHub 热力图，静态导出到 Cloudflare Pages。 |
| **[SysMonitor](https://github.com/duruoxian/SysMonitor)** ★1 | C + X11 + FreeType / 纯 Java | **透明桌面系统监视器**：手写渲染，常驻内存仅 8.7MB、二进制 38KB，CPU/内存/网络/磁盘/托盘双模式自适应。 |
| **[today-magpie-bridge](https://github.com/duruoxian/today-magpie-bridge)** ★2 | Node.js ESM · Magpie 插件 | 把已登录的 **Today 桌面客户端**复用成 OpenAI / Anthropic 兼容供应商，一个插件两个供应商（国内版 + 国际版），令牌自动续期。 |
| **[xingchi-magpie-bridge](https://github.com/duruoxian/xingchi-magpie-bridge)** ★1 | Node.js ESM · Magpie 插件 | 星驰 API 公益站的 **Responses 流式桥接**，带百轮守护与可选每日签到。 |

## 🗂️ More Projects

| 项目 | 技术 | 说明 |
| :--- | :--- | :--- |
| [SmartLab-Reservation](https://github.com/duruoxian/SmartLab-Reservation) | C++17 · Qt6 QML · FastAPI · SQLite | 智约·实验室设备预约管理系统（软件项目管理课程第 9 组，负责客户端单元设计与项目协调） |
| [cqnu-jiaowu](https://github.com/duruoxian/cqnu-jiaowu) | Vue 3 · Element Plus · Spring Boot 3 | 重师大门户 + 数字校园 + 学生端教务系统重构（13 个功能页，课程设计/作品集，模拟数据） |
| [qdbaby](https://github.com/duruoxian/qdbaby) ★3 | HTML + Canvas | 拍照打卡水印相机 H5：时间 / 日期 / 天气 / 地点水印，原图分辨率导出，纯前端单文件 |
| [freepi-magpie-bridge](https://github.com/duruoxian/freepi-magpie-bridge) ★2 | Node.js ESM | 把 FreePi 免费额度接进 Magpie，装好即选模型 |
| [FanitoWin](https://github.com/duruoxian/FanitoWin) | C# · WPF · .NET 10 | Fanito 的 Windows 重写版（非官方）：托盘温度读数、风扇曲线调速、系统监控 |
| [kaoyan](https://github.com/duruoxian/kaoyan) | Markdown / PDF | 考研复习资料：数学一、408、英语一、政治，含备考总纲、周复盘与错题表 |

---

## 🎯 Now / 最近在做什么

- 🐧 **嵌入式 Linux 全链路实验**：在 FS-MP1A（STM32MP157A / Cortex-A7）上完成 U-Boot `basic → trusted`（SPL / TF-A）移植、Linux 5.4.31 内核与 `fsmp1a.dtb` 设备树、Buildroot/BusyBox 根文件系统、字符设备与 GPIO/设备树驱动，累计 37 个实验。
- 🧩 **Magpie 生态**：维护 webai2api 与 today / freepi / xingchi 四个 provider 插件，以及 CloudBase 额度/生图补丁——让各家订阅在 Claude Code、Codex、ZCode、opencode 里都能直接选。
- 📐 **需求工程实战**：以 GridYard（鸽邮）为对象做反向需求工程 + AI 辅助需求提取 + 人工校验，产出 123 条需求与用例/类/顺序/活动四类 UML 图，做到需求基线与变更控制。
- 📚 **考研**：数学一 · 408 · 英语一 · 政治，2026-12 起步，按周复盘推进。

---

## 📈 GitHub Stats

<p>
  <img height="160" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=duruoxian&show_icons=true&hide_border=true&theme=tokyonight&locale=cn&count_private=true">
  <img height="160" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=duruoxian&layout=compact&hide_border=true&theme=tokyonight&langs_count=8">
</p>
<p>
  <img alt="Streak" src="https://streak-stats.demolab.com?user=duruoxian&theme=tokyonight&hide_border=true&locale=zh_Hans">
</p>

---

## 📫 Reach me

<p>
  <a href="mailto:drx00112233@qq.com"><img alt="Email" src="https://img.shields.io/badge/Email-drx00112233%40qq.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
  <a href="https://duruoxian-blog.pages.dev"><img alt="Blog" src="https://img.shields.io/badge/Blog-duruoxian--blog.pages.dev-1f6feb?style=flat-square&logo=cloudflare&logoColor=white"></a>
  <a href="https://github.com/duruoxian"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-duruoxian-181717?style=flat-square&logo=github&logoColor=white"></a>
</p>

<sub>⭐ 如果你觉得某个项目有用，欢迎 star、开 issue 或者直接提 PR。</sub>