# 在脚本中使用 Cursor（cursor CLI）

下面以 **Cursor 的命令行入口 `cursor`** 为核心，介绍如何在脚本里调用它。不同版本的
`cursor` 可能支持的参数略有差异，请以你本机 `cursor --help` 的输出为准。

## 1. 确认 `cursor` 命令可用

在 Cursor 里打开命令面板（Ctrl/Cmd + Shift + P），搜索并执行类似：

- `Install 'cursor' command in PATH`（或同名选项）

终端检查是否可用：

```bash
command -v cursor
cursor --help
```

如果找不到命令，需要把 Cursor 的 CLI 可执行文件加入 PATH。

## 2. 基本调用方式

```bash
# 打开当前目录
cursor .

# 打开指定文件或目录
cursor /path/to/file.txt
cursor /path/to/project

# 路径带空格时要加引号
cursor "/path/with spaces/file.txt"
```

## 3. 在脚本中调用（示例）

### 3.1 Bash 脚本

```bash
#!/usr/bin/env bash
set -euo pipefail

if ! command -v cursor >/dev/null 2>&1; then
  echo "cursor 命令未安装或不在 PATH 中" >&2
  exit 1
fi

# 如果你的 cursor 支持 --wait，可让脚本等编辑结束再继续
cursor --wait "./notes.md"

echo "编辑完成，继续后续步骤..."
```

> 若 `cursor --help` 中没有 `--wait`，请去掉该参数。

### 3.2 Python 脚本

```python
import subprocess

file_path = "./notes.md"

# 如果你的 cursor 支持 --wait，可阻塞直到编辑结束
subprocess.run(["cursor", "--wait", file_path], check=False)
```

### 3.3 Node.js 脚本

```javascript
import { spawnSync } from "node:child_process";

const filePath = "./notes.md";

// 如果你的 cursor 支持 --wait，可阻塞直到编辑结束
spawnSync("cursor", ["--wait", filePath], { stdio: "inherit" });
```

## 4. 常见场景

- **构建失败后快速打开日志**：构建脚本捕获日志文件路径，调用 `cursor` 打开。
- **生成文件后立即查看**：脚本生成报告或配置文件，自动在 Cursor 中打开。
- **定位到特定位置**：如 `cursor --goto file:line:col`（若你的版本支持）。

## 5. 实用建议

- 在脚本里使用 **绝对路径**，避免工作目录变化导致找不到文件。
- 路径有空格时务必加引号。
- 依赖具体参数前先看 `cursor --help`，确保兼容性。

