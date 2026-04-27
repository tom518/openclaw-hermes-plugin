# 问题排查指南

## 🚨 常见问题

### 问题1：启动脚本一闪而过

**现象**：双击「一键启动.bat」后，窗口立刻消失

**解决方法**：
1. 按 Win + R 键打开运行窗口
2. 输入 `cmd` 并回车打开命令提示符
3. 输入 `cd `（注意空格），然后将「一键启动.bat」拖到窗口中
4. 按回车执行，查看具体错误信息

### 问题2：提示找不到 ollama

**现象**：显示 "'ollama' 不是内部或外部命令"

**解决方法（Windows）**：
1. 确认已安装 Ollama
2. 导航到 `C:\Users\你的用户名\AppData\Local\Programs\Ollama`
3. 双击 `ollama.exe` 启动服务
4. 重新运行启动脚本

**解决方法（macOS/Linux）**：
```bash
export PATH="$HOME/.ollama/bin:$PATH"
```

### 问题3：模型下载很慢或卡住

**现象**：显示 "pulling manifest..." 后停止

**解决方法**：
1. 确认网络连接正常
2. 尝试切换网络（如手机热点）
3. 手动下载模型：
   ```bash
   ollama pull qwen3-vl:8b
   ```

### 问题4：GPU 内存不足

**现象**：显示 "failed to allocate device memory"

**解决方法**：
1. 关闭其他占用内存的程序
2. 修改启动脚本中的 GPU 层数：
   - 找到 `OLLAMA_GPU_LAYERS=37` 行
   - 将 37 改为更小的数字（如 20 或 10）
3. 改用 CPU 模式：
   ```bash
   # Windows
   set OLLAMA_NUM_GPU=0
   
   # macOS/Linux
   export OLLAMA_NUM_GPU=0
   ```

### 问题5：OpenClaw 无法连接

**现象**：提示 "无法连接到 Hermes"

**解决方法**：
1. 关闭所有命令窗口和 OpenClaw
2. 重新运行启动脚本
3. 等待启动完成后再打开 OpenClaw
4. 检查防火墙设置，确保 Ollama 被允许通过

## 📞 技术支持

如果以上方法都无法解决问题，请准备以下信息联系技术支持：

1. 操作系统版本（如 Windows 11 或 macOS 14）
2. 完整的错误提示信息（最好截图）
3. 电脑配置（CPU、内存、显卡型号）
4. 操作步骤描述

联系邮箱：your-email@example.com