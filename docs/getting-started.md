# 快速入门指南

## 📋 系统要求

- **操作系统**：Windows 10/11 或 macOS 12+ 或 Linux
- **内存**：至少 16GB RAM（推荐 32GB）
- **显卡**：支持 CUDA 的 NVIDIA GPU（推荐）或支持 Metal 的 Apple Silicon
- **存储空间**：至少 20GB 可用空间

## 🛠️ 安装步骤

### 第一步：安装 Ollama

**Windows 用户**：
1. 打开浏览器访问 [ollama.com/download](https://ollama.com/download)
2. 点击 "Download for Windows" 按钮
3. 运行下载的安装程序，按提示完成安装

**macOS 用户**：
1. 打开终端
2. 执行命令：`curl https://ollama.ai/install.sh | sh`
3. 输入电脑密码完成安装

**Linux 用户**：
```bash
curl https://ollama.ai/install.sh | sh
```

### 第二步：获取 OpenClaw-Hermes

1. 下载最新版本的插件包
2. 解压到任意目录

### 第三步：启动服务

**Windows**：
```
双击「一键启动.bat」
```

**macOS/Linux**：
```bash
chmod +x 一键启动.sh
./一键启动.sh
```

### 第四步：启动完成

首次启动时，系统会自动下载所需的 AI 模型（约 15GB），请耐心等待。

当看到以下提示时，表示启动成功：
```
==============================================
    🎉 启动完成！
==============================================
模型已加载，可在 OpenClaw 中使用。
```

## 🚀 使用方法

1. 打开 OpenClaw 应用
2. 在聊天框中输入问题
3. Hermes 会自动：
   - 回忆之前的对话内容
   - 查找相关知识和技能
   - 提供智能回答

## 💡 提示

- 首次启动需要下载模型，可能需要 5-15 分钟
- 建议保持网络连接稳定
- 如果遇到问题，请参考 [问题排查指南](troubleshooting.md)