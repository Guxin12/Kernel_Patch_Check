# Kernel Patch Check

**Linux 内核补丁完整性与详细诊断工具**

[![GitHub Actions](https://github.com/Guxin12/Kernel_Patch_Check/actions/workflows/patch-check.yml/badge.svg)](https://github.com/Guxin12/Kernel_Patch_Check/actions/workflows/patch-check.yml)

## 项目介绍

Kernel Patch Check 是一个基于 GitHub Actions 的 Linux 内核补丁自动检测项目。

本项目通过自动获取指定内核仓库默认分支的最新提交，对用户提供的 `.patch` 和 `.diff` 文件进行逐个检测，判断补丁是否能够正确应用，以及是否存在行号偏移、模糊匹配、Hunk 应用失败等问题。

项目主要用于 Android Linux Kernel 开发，帮助开发者在正式编译内核之前检查补丁完整性，减少补丁应用失败、源码上下文不匹配等问题。

### 检测目标

- 检查 Patch 是否能够正常应用。
- 检查 Hunk 是否全部应用成功。
- 检查是否存在行号偏移（Offset）。
- 检查是否存在模糊匹配（Fuzz）。
- 检查目标源码文件是否存在。
- 检查补丁之间的应用顺序和依赖关系。
- 记录每个补丁的详细执行日志。
- 生成完整的 Markdown 诊断报告。

## 检测源码

默认检测仓库：

**[Guxin12/android_kernel_xiaomi_marble](https://github.com/Guxin12/android_kernel_xiaomi_marble)**

源码获取方式：

- 自动获取目标仓库的默认分支。
- 自动拉取默认分支最新提交。
- 使用浅克隆（Shallow Clone）。
- `fetch-depth: 1`，仅获取最新提交。
- 不下载完整 Git 历史。
- 不修改、不提交、不推送目标内核仓库中的任何内容。

每次运行均以检测开始时获取的内核源码提交作为检测基准。

## 项目目录

```text
Kernel_Patch_Check/
│
├── .github/
│   └── workflows/
│       └── patch-check.yml
│
├── patches/
│   ├── 01_susfs.patch
│   ├── 02_ptrace.patch
│   ├── 03_kallsyms.patch
│   └── 04_other.patch
│
└── README.md
```

### 文件说明

| 文件或目录 | 作用 |
|---|---|
| `.github/workflows/` | GitHub Actions 工作流目录 |
| `patch-check.yml` | 补丁自动检测工作流 |
| `patches/` | 存放需要检测的补丁 |
| `01_susfs.patch` | SUSFS 补丁示例 |
| `02_ptrace.patch` | Ptrace 补丁示例 |
| `03_kallsyms.patch` | Kallsyms 补丁示例 |
| `04_other.patch` | 其他补丁示例 |
| `README.md` | 项目说明文档 |

## 检测原理

项目使用 GNU Patch 对补丁进行预检测和实际应用，并通过 Python 解析执行日志，生成详细诊断报告。

### 1. 补丁预检测

在正式应用补丁之前，首先执行：

```bash
patch --dry-run --batch --forward --verbose -p1
```

预检测不会修改源码，用于确认补丁是否能够应用。

### 2. Hunk 检测

逐个分析补丁中的 Hunk，记录：

- Hunk 编号。
- 原始源码行号。
- 补丁目标行号。
- 实际匹配位置。
- Hunk 执行结果。
- 行号偏移数量。
- Fuzz 匹配等级。

### 3. 行号偏移检测

例如：

```text
Hunk #2 succeeded at 897 (offset 12 lines).
```

表示：

- Hunk #2 应用成功。
- 实际应用位置为第 897 行。
- 相对于预期位置偏移了 12 行。

即使补丁成功应用，也会判定为异常。

### 4. 模糊匹配检测

例如：

```text
Hunk #3 succeeded at 120 with fuzz 1.
```

表示补丁在应用时使用了一级模糊匹配。

项目会将非零 Fuzz 视为异常。

### 5. Hunk 应用失败检测

例如：

```text
Hunk #6 FAILED at 254.
1 out of 6 hunks FAILED.
```

表示第六个 Hunk 应用失败，无法完成该补丁的正常应用。

项目会记录失败位置、原始 Hunk 内容、源码上下文及完整执行日志。

## 检测规则

| 检测项目 | 检测条件 | 判定 |
|---|---|---|
| 精确匹配 | Hunk 正常应用，无偏移、无 Fuzz | 通过 |
| 行号偏移 | 出现非零 Offset | 失败 |
| 模糊匹配 | 出现非零 Fuzz | 失败 |
| Hunk 失败 | 出现 Hunk FAILED | 失败 |
| 文件不存在 | 找不到目标源码文件 | 失败 |
| 补丁格式异常 | 无法识别有效 Hunk | 失败 |
| 补丁依赖异常 | 前置补丁未能应用 | 后续结果仅供参考 |

## 自动检测报告

每次 GitHub Actions 运行结束后，都会生成完整的 Markdown 检测报告。

报告包含以下内容：

1. 内核源码仓库信息。
2. 内核默认分支信息。
3. 内核源码 Commit 信息。
4. 所有补丁文件的检测结果。
5. 每个补丁修改的源码文件。
6. 每个 Hunk 的独立检测结果。
7. 原始行号和实际匹配位置。
8. Offset 偏移数量及具体位置。
9. Fuzz 等级及具体位置。
10. Hunk 失败原因。
11. 原始 Hunk 补丁内容。
12. 源码实际上下文。
13. GNU Patch 完整执行日志。
14. 最终检测统计。

### 报告示例

```text
内核补丁完整性检测报告

02_ptrace.patch

修改文件：
kernel/signal.c

Hunk #2
检测结果：失败
原始行号：885
实际位置：897
偏移数量：12 行

Hunk #6
检测结果：失败
预期位置：254
失败原因：Hunk 应用失败

最终结论：
该补丁未通过严格检测。
```

### 报告下载

GitHub Actions 执行完成后：

1. 打开仓库的 Actions 页面。
2. 选择对应的检测任务。
3. 找到页面底部的 Artifacts。
4. 下载「内核补丁完整诊断报告」。

报告默认保留 30 天。

## 如何使用

### 1. 添加补丁

将需要检测的 `.patch` 或 `.diff` 文件放入：

```text
patches/
```

### 2. 按顺序命名

建议使用数字前缀：

```text
01_susfs.patch
02_ptrace.patch
03_kallsyms.patch
04_other.patch
```

工作流会按照文件名排序，依次应用补丁。

注意：补丁之间如果存在依赖关系，必须保证排列顺序正确。

### 3. 自动检测

当你向仓库提交或修改 `patches/` 中的文件时，GitHub Actions 会自动启动检测。

也可以进入：

```text
GitHub
  └── Actions
       └── 内核补丁完整性检测
            └── Run workflow
```

手动启动检测。

## 技术环境

| 项目 | 配置 |
|---|---|
| CI 平台 | GitHub Actions |
| 操作系统 | Ubuntu 22.04 |
| Git | 系统软件包 |
| Patch | GNU Patch |
| Python | Python 3 |
| 源码获取 | actions/checkout |
| 源码克隆 | 浅克隆 |
| 报告格式 | Markdown |
| 报告保留 | 30 天 |

## 注意事项

1. 本项目只负责补丁完整性检测，不负责内核编译。
2. 补丁默认按照 `-p1` 参数应用。
3. 建议使用标准 Git Unified Diff 格式。
4. 补丁文件应使用 `.patch` 或 `.diff` 扩展名。
5. 补丁的应用顺序会影响后续补丁的检测结果。
6. 如果前置补丁失败，后续补丁的检测结果可能受到影响。
7. Offset 和 Fuzz 检测失败不代表补丁一定无法运行，而是表示补丁没有满足严格的精确匹配要求。
8. 本项目不会向内核源码仓库提交任何修改。

## 项目地址

- 补丁检测仓库：[Kernel_Patch_Check](https://github.com/Guxin12/Kernel_Patch_Check)
- 内核源码仓库：[android_kernel_xiaomi_marble](https://github.com/Guxin12/android_kernel_xiaomi_marble)

---

**Kernel Patch Check**

让每一个内核补丁都经过严格检测，再进入正式编译流程。
