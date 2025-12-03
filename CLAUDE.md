# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

PLUMED 是一个用于分子动力学模拟的插件库，主要用于增强采样和自由能计算。该项目采用 C++ 编写（需要 C++11 支持），并使用模块化架构设计。

## 构建系统

### 基本构建流程

```bash
# 配置构建环境
./configure --prefix=$HOME/opt

# 编译核心库
make -j$(nproc)

# 可选：构建文档
make doc

# 可选：运行测试
make test

# 安装到指定路径
make install
```

### 开发模式运行

无需安装即可运行 PLUMED：

```bash
source sourceme.sh  # 设置环境变量
```

这将设置以下环境变量：
- `PATH`: 添加 src/lib 目录
- `LD_LIBRARY_PATH`: 添加 src/lib 目录
- `PLUMED_KERNEL`: 指向 libplumedKernel.so
- `PLUMED_VIMPATH`: 指向 vim 语法文件
- `PYTHONPATH`: 添加 python 模块

### 构建目标

- `make` 或 `make all`: 编译核心库、vim 语法和 Python 模块
- `make lib`: 仅编译核心库
- `make doc`: 生成用户和开发者文档
- `make check`: 运行回归测试（使用未安装版本）
- `make installcheck`: 运行测试（使用已安装版本）
- `make clean`: 清理编译文件
- `make distclean`: 完全清理（包括配置）

## 代码架构

### 模块化设计

PLUMED 采用模块化架构，每个功能模块都是独立的目录：

```
src/
├── core/           # 核心类和接口
├── lib/            # 主构建目录
├── wrapper/        # MD引擎包装器
├── tools/          # 命令行工具
├── bias/           # 偏置势模块
├── colvar/         # 集合变量模块
├── analysis/       # 分析模块
├── multicolvar/    # 多变量模块
└── [其他模块]/     # 按功能分类
```

每个模块通过 `module.type` 文件标识其类型，构建系统会自动发现和链接这些模块。

### 核心组件

- **PlumedMain**: 主要的控制类
- **Action**: 所有动作的基类
- **Value**: 数据传递的基础类
- **ActionRegister**: 动作注册系统

### 与 MD 引擎集成

PLUMED 通过包装器与多种 MD 引擎集成：
- GROMACS
- LAMMPS
- AMBER
- NAMD
- 等其他引擎

## 测试系统

### 回归测试

回归测试位于 `regtest/` 目录，按功能模块组织：

```bash
# 运行所有回归测试
make check

# 并行运行测试
make -j4 check

# 使用已安装版本运行测试
make installcheck

# 内存泄漏检测
make valgrind
```

### 添加新测试

1. 在 `regtest/` 下创建新的 `rtXXX` 目录
2. 添加 `Makefile`：`echo "include ../scripts/test.make" > Makefile`
3. 创建 `config` 文件定义测试类型（simplemd 或 driver）
4. 添加必要的输入文件
5. 生成参考文件：`cp tmp/output output.reference`

## 代码质量控制

### 代码格式化

```bash
make astyle        # 格式化所有代码
```

### 静态分析

```bash
make cppcheck      # C++ 静态分析
make plumedcheck   # PLUMED 特定检查
make codecheck     # 综合代码检查
```

### 符号检查

```bash
make nmcheck       # 检查符号导出（调试模式下跳过）
```

## 开发环境设置

### 必需软件

- GNU make
- C/C++ 编译器（支持 C++11）
- 现代 `patch` 命令行工具
- POSIX `dirent.h` 支持

### 可选依赖

- MPI 库（并行模拟）
- BLAS/LAPACK 库（线性代数）
- VMD molfile 插件（文件格式支持）
- Zlib 库（压缩文件支持）
- Doxygen（文档生成）

### 开发者文档

用户文档：`user-doc/html/index.html`
开发者文档：`developer-doc/html/index.html`
在线文档：https://www.plumed.org/doc

## 常用开发任务

### 编译单个模块

```bash
make -C src/[module_name]
```

### 调试构建

```bash
./configure --enable-debug --prefix=$HOME/opt
make
```

### 清理和重新构建

```bash
make distclean    # 完全清理
./configure       # 重新配置
make              # 重新构建
```

## 版本信息

- 当前稳定版本：v2.8.x
- 主分支：包含开发中的功能
- 发布分支：v2.X 对应各自的发布版本
- 标签：v2.X.Y 为正式发布，v2.XbY 为 beta 版本

## 问题报告

- 正式版本问题：plumed-users@googlegroups.com
- 主分支问题：plumed2-git@googlegroups.com
- 报告时请提供 git hash（`git rev-parse HEAD`）