# Intel Mac 应用筛选（intel-mac-app-picker）

一个给 AI 助手用的 Skill：从 Mac 应用清单里，筛出适合 Intel Mac 的真免费应用。

## 它解决什么问题

网上流传的 Mac 应用清单大多默认 Apple Silicon + 最新 macOS。Intel 老机器照着装，经常遇到：只支持 M 芯片、要求 macOS 26、免费版带水印、商店版收费但 GitHub 版免费、清理工具要完全磁盘访问还停更。这个 Skill 把筛选标准写死，逐项核实再推荐。

## 筛选标准

1. **真免费**：排除纯试用、核心功能付费墙、订阅制；Freemium 注明限制和商用条款。
2. **Intel 能装**：官方支持 Intel 或 Universal 通用包，系统要求不高于 macOS 15，证据来自官网/GitHub。
3. **真有用**：贴合日常工作流，不与系统自带功能完全重复。
4. **安全与维护**：优先开源和官方渠道；高权限、剪贴板记录、清理类标注风险；长期停更排除。
5. **赞助位标注**：付费推广位单独标明，不因赞助推荐。

只筛选报告，不下载不安装，用户拍板后再装。

## 文件

- `SKILL.md`：技能本体，含默认机器档案（2020 款 Intel i7 / 16GB / macOS Sequoia 15.8.4）、硬标准和工作流程。
- `references/screened-list-2026-12-18.md`：2026-12-18 从 [Awesome Native macOS Apps](https://github.com/open-saas-directory/awesome-native-macosx-apps) 清单筛出的结果，10 款推荐 + 可选 + 明确不推荐，含证据链接。

## 触发话术

「帮我筛 Mac 应用」「这个 Mac 软件我能装吗」「这份 Mac 清单哪些适合我」

## License

MIT
