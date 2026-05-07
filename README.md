# LeetCode VS Code Environment

这个仓库已经配置成适合刷题的 `VS Code + clangd` 工作区。

## 已包含的内容

- `clangd` 智能提示与跳转
- `clang-format` 保存自动格式化
- 活动文件的一键构建、运行、调试
- `lc` 代码片段
- `templates/leetcode.cpp` 本地调试模板

模板默认使用标准头文件，而不是 `bits/stdc++.h`，这样 `clangd` 在本地更稳定。

## 第一次使用

1. 用 VS Code 打开本仓库。
2. 安装工作区推荐扩展：
   - `llvm-vs-code-extensions.vscode-clangd`
   - `vadimcn.vscode-lldb`
3. 确认本机安装了以下工具：
   - `clangd`
   - 一个 C++ 编译器：`clang++` 或 `g++`

### Ubuntu

```bash
sudo apt install clangd clang build-essential
```

### macOS

先安装 Apple 命令行工具：

```bash
xcode-select --install
```

这一步会提供系统自带的 `clang++`，通常已经可以构建和运行题目。

如果希望使用 Homebrew 版本的 `clangd`，再安装 LLVM：

```bash
brew install llvm
```

安装后确认 VS Code 能找到 `clangd`：

```bash
clangd --version
```

如果命令找不到，可以把 Homebrew LLVM 加到 shell 配置里。Apple Silicon Mac 通常使用：

```bash
echo 'export PATH="/opt/homebrew/opt/llvm/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

当前工作区默认用 `clang++` 编译。Ubuntu 和 macOS 都可以直接使用这个默认值。

如果你想切回 `g++`，把 `.vscode/settings.json` 里的 `leetcode.compilerPath` 改成 `g++` 即可。

如果 `CodeLLDB` 在你的 Linux 环境里提示缺少调试后端，再补：

```bash
sudo apt install lldb
```

## 常用操作

- 新建题目文件，例如 `array/two-sum.cpp`
- 输入 `lc` 展开模板
- `Ctrl+Shift+B` 构建当前文件
- 运行任务 `leetcode: run active file`
- 按 `F5` 用 `CodeLLDB` 调试当前文件

编译产物会放到 `build/<题目目录>/<文件名>`。

## 推荐写法

提交到 LeetCode 时，只保留 `Solution` 类即可。

本地调试逻辑建议放在：

```cpp
#ifdef LOCAL
int main() {
    // 本地测试代码
}
#endif
```

这样在线提交时只需要删除或忽略 `main` 部分。
