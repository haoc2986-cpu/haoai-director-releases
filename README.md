<p align="center">
  <img src="assets/logo.png" width="96" alt="好AI导演">
</p>

<h1 align="center">好AI导演 · HaoAI Director</h1>

<p align="center">
  <b>一站式 AI 视频创作与自动化导演桌面应用</b>
</p>

<p align="center">
  <a href="https://github.com/haoc2986-cpu/haoai-director-releases/releases/latest">
    <img alt="Latest Release" src="https://img.shields.io/badge/release-v1.3.4-22c55e">
  </a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0ea5e9">
  <a href="LICENSE">
    <img alt="License" src="https://img.shields.io/badge/notices-Apache--2.0%20%26%20Third--Party-6366f1">
  </a>
</p>

<p align="center">
  <a href="https://haoaicenter.com">官方网站</a> ·
  <a href="https://github.com/haoc2986-cpu/haoai-director-releases/releases">版本发布</a> ·
  <a href="CHANGELOG.md">更新日志</a> ·
  <a href="https://github.com/haoc2986-cpu/haoai-director-releases/issues">问题反馈</a> ·
  <a href="THIRD-PARTY-NOTICES.md">开源组件声明</a>
</p>

---

> 本仓库为 **好AI导演（HaoAI Director）** 官方公开发布、文档与问题反馈仓库，提供正式版安装包、完整性校验值、版本更新日志及开源合规声明。

## 下载安装（Windows x64）

当前最新正式版：**`v1.3.4`**（Windows 10 / 11 64 位 · OV 代码签名版）

| 下载线路 | 说明 | 下载地址 |
|---|---|---|
| **国内高速直链（推荐）** | 腾讯云国内节点高速下载（已签名引导包） | [HaoAI-Director-1.3.4-Windows-x64-signed.exe](https://download.haoaicenter.com/releases/pi/win-x64/HaoAI-Director-1.3.4-Windows-x64-signed.exe) |
| **官网统一最新入口** | 自动跳转最新官方正式签名安装包 | [haoaicenter.com/api/downloads/latest](https://haoaicenter.com/api/downloads/latest) |
| **GitHub Releases** | 国际镜像与历史版本归档（已签名引导包） | [前往 Releases 页面下载](https://github.com/haoc2986-cpu/haoai-director-releases/releases/tag/v1.3.4) |

### 安装包完整性与代码签名校验（`v1.3.4`）

- **文件名**：`HaoAI-Director-1.3.4-Windows-x64-signed.exe`
- **文件大小**：`552,749,504` 字节（约 527.1 MB）
- **代码签名**：Windows Authenticode `Valid`（OV 代码签名 + `Certum Timestamp 2026` 时间戳，仅签外层安装器，支持应用内平滑自动更新至后续版本）
- **SHA-256**（同步留档于 [CHECKSUMS.txt](CHECKSUMS.txt)）：
  ```text
  e4af3be6d12f9a7cf1c277746bf39d617f666c2597bb00e42c47a102fe83508c
  ```
- **Windows 校验命令（PowerShell / CMD）**：
  ```powershell
  certutil -hashfile HaoAI-Director-1.3.4-Windows-x64-signed.exe SHA256
  ```

---

## 核心能力

- **智能 AI 导演工作台**：通过自然语言对话完成创意策划、分镜脚本撰写、镜头拆解与全流程制作调度，每一步改动和预算清晰可见。
- **多模型套餐编排**：按订阅档位灵活配置主力导演模型、视觉理解模型与轻量辅助模型，支持实时额度透明核对与自动更新。
- **筹备分镜与视觉定调**：支持脚本阶段参考图/分镜图生成、素材理解与风格统一，先确认方案再进入正式成片制作。
- **数字人口播与专业配音**：支持高质量口播视频生成、配音合成与声音克隆，自动完成字幕与音画同步。
- **代码动画与本地高清渲染**：内置本地浏览器矢量/代码动画引擎，支持多帧预检、快速迭代修图与本地零云端渲染出片。
- **动作迁移与视频二创**：支持连续动作视频的人物造型迁移与视频二创流程，自动预处理 24fps 帧率与音轨对齐。
- **原创纯器乐配乐（Pro / Max）**：支持按视频节奏与氛围一键生成原创背景配乐并自动混音合成成片。
- **本地工具链集成**：内置离线语音识别与本地音视频处理能力，支持直接导出成品视频与时间线交付物。

---

## 快速开始

1. 下载并运行 `HaoAI-Director-1.3.4-Windows-x64-signed.exe` 完成安装。
2. 前往 [好AI官网（haoaicenter.com）](https://haoaicenter.com) 注册登录并开通对应套餐。
3. 打开 **好AI导演**，一键登录/连接账号后即可同步模型配置并开始创作。
4. 应用内置自动更新，后续版本发布后将在启动时自动检测提示升级。

### 系统要求

- **操作系统**：Windows 10 / Windows 11（64 位 x64）
- **内存建议**：8 GB 及以上（推荐 16 GB）
- **磁盘空间**：预留至少 5 GB 可用空间用于安装包及本地视频缓存
- **网络环境**：需正常联网以使用云端模型与视频制作服务

---

## 反馈与支持

- **Bug 反馈 / 功能建议**：欢迎直接在本仓库提交 [New Issue](https://github.com/haoc2986-cpu/haoai-director-releases/issues/new/choose)。
- **账号、套餐与商务支持**：请访问 [https://haoaicenter.com](https://haoaicenter.com)。

---

## 版权与开源合规声明

- **好AI导演（HaoAI Director）** 商业产品名称、视觉标识及新增/衍生创作内容版权归 **好AI导演** 所有。
- 本桌面应用包含基于 Apache-2.0 协议的衍生架构以及多项第三方开源组件，完整归属与随包许可证见：
  - [LICENSE](LICENSE)
  - [NOTICE](NOTICE)
  - [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
  - [`licenses/`](licenses/)
