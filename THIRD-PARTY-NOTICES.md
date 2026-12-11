# 第三方开源组件声明 / Third-Party Notices

本文件列出 **好AI导演（HaoAI Director）** Windows 桌面安装包中实际包含和使用的第三方开源组件及其许可声明。完整许可证原文保存在本仓库 [`licenses/`](licenses/) 目录并随安装包同步分发。

---

## 1. 上游桌面框架基础 — Apache-2.0

本桌面应用部分基础架构衍生自以 Apache-2.0 协议发布的开源桌面应用框架（见 [`NOTICE`](NOTICE) 与 [`LICENSE`](LICENSE)）。好AI导演在此基础上移除了与自身视频创作业务无关的第三方引擎插件模块，并进行了大量的产品架构重构与独立功能研发。

---

## 2. 本地动画渲染运行库（HyperFrames & GSAP）

安装包内嵌以下未修改的浏览器端运行库，用于本机离线渲染代码动画成片：

- **HyperFrames 0.8.36** — Apache-2.0
  - 源码仓库：[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
  - 许可证原文：[`licenses/HYPERFRAMES-LICENSE.txt`](licenses/HYPERFRAMES-LICENSE.txt)
- **GSAP 3.14.2** — GSAP Standard License
  - 许可说明：[GSAP Standard License](https://gsap.com/standard-license/)
  - 许可证原文：[`licenses/GSAP-LICENSE.html`](licenses/GSAP-LICENSE.html)

---

## 3. 代码动画风格参考 — MIT

内置代码动画风格参考笔记借鉴了以下 MIT 许可开源项目，其许可原文随应用保留：

- [`licenses/code-video_LICENSE.txt`](licenses/code-video_LICENSE.txt)
- [`licenses/Lemo-Opuscar_LICENSE.txt`](licenses/Lemo-Opuscar_LICENSE.txt)
- [`licenses/mg-styles-15_LICENSE.txt`](licenses/mg-styles-15_LICENSE.txt)

---

## 4. 图像处理库（sharp / libvips）— Apache-2.0 / LGPL-3.0-or-later

应用使用 `sharp`（Apache-2.0）及其预编译 Windows 动态库 `libvips`（LGPL-3.0-or-later）进行本机图片缩放与格式转换：

- Windows x64 构建包含未修改的 `@img/sharp-win32-x64`（0.35.4）与 `libvips`（8.18.6），以独立动态库形式分发。
- 组成库清单与来源见 [`licenses/libvips-Windows-NOTICES.md`](licenses/libvips-Windows-NOTICES.md)。
- 许可证全文：
  - [`licenses/LGPL-3.0.txt`](licenses/LGPL-3.0.txt)
  - [`licenses/GPL-3.0.txt`](licenses/GPL-3.0.txt)
  - [`licenses/LGPL-2.1.txt`](licenses/LGPL-2.1.txt)
  - [`licenses/MPL-2.0.txt`](licenses/MPL-2.0.txt)
- 对应上游源码仓库：
  - [sharp](https://github.com/lovell/sharp)
  - [libvips](https://github.com/libvips/libvips)
  - [sharp-libvips](https://github.com/lovell/sharp-libvips)
  - [build-win64-mxe](https://github.com/libvips/build-win64-mxe)
- 如需获取本发行版所含 LGPL 动态库对应的构建源码信息，请在本仓库提交 [Issue](https://github.com/haoc2986-cpu/haoai-director-releases/issues) 或通过官网 [https://haoaicenter.com](https://haoaicenter.com) 联系我们。

---

## 5. 本机离线语音识别（whisper.cpp & Whisper Small）— MIT

Windows 本机语音识别使用未修改的 `whisper.cpp v1.8.3`（CPU 版本）与 `Whisper Small Q5_1` 权重，作为独立子进程运行：

- 源码仓库：[ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp/releases/tag/v1.8.3)
- 权重来源：[ggml-small-q5_1.bin](https://huggingface.co/ggerganov/whisper.cpp/blob/main/ggml-small-q5_1.bin)
- 许可证全文：[`licenses/whisper.cpp-MIT.txt`](licenses/whisper.cpp-MIT.txt)、[`licenses/openai-whisper-MIT.txt`](licenses/openai-whisper-MIT.txt)

---

## 6. 其他双许可前端/通用依赖

| 组件 | 上游许可选项 | 本应用采用 |
|---|---|---|
| `jszip` | MIT 或 GPL-3.0-or-later | MIT |
| `dompurify` | MPL-2.0 或 Apache-2.0 | Apache-2.0 |

其他 NPM 间接依赖的许可证均随安装包内依赖包原样保留。
