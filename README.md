# Codely CLI

Codely CLI 提供了便捷的命令行工具，支持代码搜索、分析和相关开发工作流。通过简单的命令即可快速定位代码、理解项目结构，提升开发效率。同时深度适配Unity/团结引擎，AI 赋能代码生成、调试、重构，让游戏开发效率翻倍！

## 📦 安装

### 公版（推荐）

```bash
npm install -g @unity-china/codely-cli
```

### 测试版

> ⚠️ **注意**：测试版不保证稳定性，每日更新。如果已安装公版，需要先卸载再安装测试版。

#### Windows

在 PowerShell 中运行以下命令：

```powershell
# 如果已经安装公版，需要先卸载
npm remove -g @unity-china/codely-cli

# 安装测试版
iex (iwr "https://codesearch-plugins.tos-cn-shanghai.volces.com/codely-cli/install.ps1" -UseBasicParsing)
```

#### Linux / macOS

在终端中运行以下命令：

```bash
# 如果已经安装公版，需要先卸载
npm remove -g @unity-china/codely-cli

# 安装测试版（macOS 用户可能需要 sudo 权限）
curl -fsSL "https://codesearch-plugins.tos-cn-shanghai.volces.com/codely-cli/install.sh" | bash
```

## 🚀 快速开始

安装完成后，可以通过以下命令开始使用：

```bash
codely --help
```

更多使用示例和详细说明，请参考[使用手册](#-文档和资源)。

## 📚 文档和资源

- **官方网站**：https://codely.tuanjie.cn/
- **使用手册**：https://yousandi.feishu.cn/wiki/Sqmlw31sYiTm8qkh7s1cSlbenmb
- **发布记录**：https://codely.tuanjie.cn/release-notes?type=cli
  > 内测期间以测试版本为准

## 🤝 贡献
欢迎提交 Issue 来帮助改进 Codely CLI。
