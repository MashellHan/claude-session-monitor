# Claude Session Monitor (CSM)

[English](./README.md) | 简体中文

用于在终端中实时监控 Claude Code 会话、子 Agent 与任务的 TUI 工具。

## 功能特性

- **会话追踪** - 查看所有活跃及近期 Claude Code 会话，展示 PID、项目、类型与运行时长
- **子 Agent 监控** - 按会话查看子 Agent 的类型、状态（running/idle/done）、耗时、模型及 Token 用量
- **任务追踪** - 按会话查看任务状态、依赖关系与主题
- **实时刷新** - 通过 fsnotify 文件监听自动更新，并带 2 秒轮询兜底
- **Token 指标** - 汇总所有 Agent 的输入/输出/缓存 Token 数量
- **键盘导航** - 三栏布局，支持光标移动、面板切换及行内详情展开

## 安装

```bash
go install github.com/MashellHan/claude-session-monitor/cmd/csm@latest
```

或从源码构建：

```bash
make build
./csm
```

## 使用方式

```bash
# 启动监控器（默认读取 ~/.claude/）
csm

# 指定自定义的 Claude 数据目录
csm --claude-dir /path/to/.claude

# 查看版本
csm --version
```

## 快捷键

| 按键 | 操作 |
|-----|--------|
| `↑` / `↓` | 在当前面板内上下移动 |
| `Tab` | 切换面板 |
| `1` / `2` / `3` | 直接跳转到 Sessions / Agents / Tasks 面板 |
| `Enter` | 展开/收起 Agent 详情 |
| `f` | 切换仅看活跃会话过滤 |
| `r` | 手动刷新 |
| `?` | 开关帮助面板 |
| `q` / `Ctrl+C` | 退出 |

## 目录结构

```
cmd/csm/main.go          程序入口
internal/data/           解析器、扫描器、监听器与数据结构
internal/store/          线程安全的内存状态存储
internal/model/          Bubble Tea 模型（应用、会话列表、Agent 表格、任务列表）
internal/ui/             样式、快捷键绑定与帮助视图
```

## 本地开发

```bash
make build    # 构建二进制文件
make test     # 启用竞态检测运行测试
make vet      # 运行 go vet
make clean    # 清理构建产物
```

## 环境要求

- Go 1.21+
- macOS（主要目标平台；Linux 理论上可用但尚未实测）

## 许可

MIT
