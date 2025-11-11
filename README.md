# C++ 代码规范指南

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![C++](https://img.shields.io/badge/C%2B%2B-11%2F14%2F17%2F20-blue.svg)](https://isocpp.org/)

一份全面的C++代码规范指南，涵盖现代C++开发的各个方面，旨在帮助开发团队编写高质量、可维护的代码。

## 📋 目录

- [基本原则](#基本原则)
- [命名规范](#命名规范)
- [函数设计](#函数设计)
- [代码组织](#代码组织)
- [错误处理](#错误处理)
- [注释规范](#注释规范)
- [代码风格](#代码风格)
- [常见反模式](#常见反模式)
- [重构指南](#重构指南)
- [代码审查清单](#代码审查清单)
- [其他重要规范](#其他重要规范)

## 🚀 快速开始

您可以直接阅读[cpp_coding_standards.md](./docs/cpp_coding_standards.md)获取完整的规范内容。

如果您想在自己的项目中应用这些规范，可以：

1. 将此规范作为团队编码标准的基础
2. 根据项目特定需求进行适当调整

## 📖 详细内容

### 基本原则

本部分介绍了编写高质量C++代码的核心原则，包括：
- 单一职责原则
- DRY (Don't Repeat Yourself)
- KISS (Keep It Simple, Stupid)
- YAGNI (You Aren't Gonna Need It)
- SOLID原则

### 命名规范

提供了一致的命名约定，涵盖：
- 变量和常量命名
- 函数和方法命名
- 类和结构体命名
- 命名空间命名
- 模板参数命名

### 函数设计

指导如何编写清晰、高效的函数：
- 函数长度控制
- 参数数量限制
- 纯函数概念
- 函数职责划分
- 返回值处理

### 代码组织

介绍如何组织代码结构：
- 文件结构规范
- 类设计原则
- 模块化设计
- 依赖管理
- 头文件包含策略

### 错误处理

讲解C++中的错误处理最佳实践：
- 异常使用原则
- RAII (Resource Acquisition Is Initialization)
- 异常安全保证
- 错误码与异常的选择
- 资源管理

### 注释规范

指导如何编写有意义的注释：
- 何时需要注释
- 注释的风格和格式
- 文档注释规范
- 注释的最佳实践
- 避免的注释陷阱

### 代码风格

提供一致的代码格式规范：
- 缩进和空格使用
- 括号风格
- 空行使用
- 行长度限制
- 代码对齐

### 常见反模式

识别和避免常见的编程陷阱：
- 代码重复
- 过度设计
- 魔法数字
- 过长函数
- 过深嵌套
- 其他常见反模式

### 重构指南

提供改进现有代码的方法：
- 识别重构时机
- 重构技术
- 重构步骤
- 重构工具
- 重构最佳实践

### 代码审查清单

系统化检查代码质量的清单：
- 功能性检查
- 可读性检查
- 性能检查
- 安全性检查
- 可维护性检查
- C++特定检查

### 其他重要规范

涵盖其他重要的开发规范：
- 性能优化
- 内存管理
- 并发编程
- 模板使用
- 现代C++特性
- 测试规范
- 构建系统
- 版本控制
- 文档规范

## 🛠️ 工具和资源

### 代码检查工具

- [clang-tidy](https://clang.llvm.org/extra/clang-tidy/) - C++静态分析工具
- [clang-format](https://clang.llvm.org/docs/ClangFormat.html) - 代码格式化工具
- [cppcheck](http://cppcheck.sourceforge.net/) - 静态代码分析工具
- [PVS-Studio](https://www.viva64.com/en/pvs-studio/) - 静态代码分析工具

### 相关资源

- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/) - C++核心指南
- [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html) - Google C++风格指南
- [Modern C++ Features](https://github.com/AnthonyCalandra/modern-cpp-features) - 现代C++特性介绍

## 🤝 贡献

我们欢迎所有形式的贡献！请查看[CONTRIBUTING.md](CONTRIBUTING.md)了解如何参与项目。

### 贡献方式

- 报告错误和建议改进
- 提交代码改进
- 添加新的示例代码
- 完善文档
- 分享使用经验

## 📄 许可证

本项目采用MIT许可证 - 查看[LICENSE](LICENSE)文件了解详情。

## 🙏 致谢

感谢所有为这个项目做出贡献的开发者，以及C++社区提供的宝贵资源和最佳实践。

## 📞 联系方式

如果您有任何问题或建议，请通过以下方式联系我们：

- 提交[Issue](https://github.com/Ashitaka-Laputa-IV/cpp-coding-standards/issues)
- 发起[Pull Request](https://github.com/Ashitaka-Laputa-IV/cpp-coding-standards/pulls)
- 发送邮件至：[Ashitaka-Laputa-IV@outlook.com](mailto:Ashitaka-Laputa-IV@outlook.com)   

---

⭐ 如果这个项目对您有帮助，请给我们一个星标！