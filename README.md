# 闲兔 · Tela RTX 20 系社区编译版 v0.6.1

适用于 Windows x64 的 RTX 20 系显卡（Turing，sm_75），基于 [Sfumato AI 的 Tela v0.6.1](https://github.com/sfumato-ai/tela/releases/tag/v0.6.1) 编译。此为非官方社区测试构建。

**版权与许可**　Tela © 2026 ScrapeGraphAI Inc.，适用 [Business Source License 1.1 及 Additional Use Grant](https://github.com/sfumato-ai/tela/blob/v0.6.1/LICENSE)。生产使用请先阅读许可。第三方组件沿用各自许可，详见包内 LICENSE、THIRD_PARTY_NOTICES.txt 和 cuda-licenses。Qwen 分词器适用 [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)。

## 安装和更新

- [下载完整离线引擎包](https://github.com/xiantuhenlan/Xiantu-Tela-RTX20/releases/download/v0.6.1/tela-v0.6.1-rtx20xx-sm75-win64-cu134.zip)，保留原 ZIP，并与 FFmpeg / FFprobe 媒体 ZIP 一起放在启动器的 tools/tela-offline 目录，选择 RTX 20 系离线安装或更新。该目录只保留一个适用的 CU134 引擎 ZIP，旧版请先备份到其他目录。
- 支持增量更新的启动器会校验签名、版本和本地文件，选择可用的补丁或完整包。不要手工解压覆盖，也不要将 .xtpatch 作为离线安装包。
- 仅包含引擎和所需 CUDA 13.4 运行库。FFmpeg、模型和工作台需另备。未包含可选的 codec_gazer。实际运行库以包内的 CUDA 13.4 许可和文件为准。

## 构建和校验

上游提交 [f606750be9eb8a3dc5a6f14f314ebca2c767b374](https://github.com/sfumato-ai/tela/commit/f606750be9eb8a3dc5a6f14f314ebca2c767b374)。0.6.1 改进 Windows 显存与系统内存检测、任务启动前的内存检查和多线程文本分词，修复 H3 图像两阶段处理中的参考图问题。保留 RTX 20 系 sm_75 专用适配，支持从 0.5.26 增量更新。

- tela-v0.6.1-rtx20xx-sm75-win64-cu134.zip  ·  448738301 字节  ·  SHA256 034e51a6d00dc9e5b45493c2177e09950a369cceeadf1f41f20a08a37f13156b
- tela-v0.5.26-to-v0.6.1-rtx20xx-sm75-win64-cu134.xtpatch  ·  66477457 字节  ·  SHA256 cec8cc556fcfe050742e712b98fda8542c38f12c24efb2007b42088390cf6853

本仓库版本与上游同步。官方 Windows 预编译包经确认支持 sm_75 后，本仓库停止发布新版本，旧版保留用于回退。
