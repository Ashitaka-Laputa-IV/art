# 贡献指南

感谢您对C++代码规范指南项目的关注！我们欢迎所有形式的贡献，包括但不限于：

- 报告错误和提出改进建议
- 提交代码改进
- 添加新的示例代码
- 完善文档
- 分享使用经验

## 📋 开始之前

在开始贡献之前，请：

1. 阅读我们的[代码规范指南](cpp_coding_standards.md)
2. 查看现有的[Issues](https://github.com/your-username/cpp-coding-standards/issues)和[Pull Requests](https://github.com/your-username/cpp-coding-standards/pulls)
3. 确保您的贡献符合项目的目标和方向

## 🐛 报告错误

如果您发现了错误或有改进建议，请：

1. 检查是否已存在相关的Issue
2. 如果没有，请创建新的Issue，包含：
   - 清晰的标题
   - 详细的描述
   - 复现步骤（如果是错误）
   - 预期行为和实际行为
   - 环境信息（操作系统、编译器版本等）

## 💻 提交代码

### 开发环境设置

1. Fork本项目到您的GitHub账户
2. 克隆您的Fork：
   ```bash
   git clone https://github.com/your-username/cpp-coding-standards.git
   cd cpp-coding-standards
   ```
3. 添加上游仓库：
   ```bash
   git remote add upstream https://github.com/original-owner/cpp-coding-standards.git
   ```
4. 创建新分支：
   ```bash
   git checkout -b feature/your-feature-name
   ```

### 代码风格

请确保您的代码符合本项目的规范：

1. 遵循[cpp_coding_standards.md](cpp_coding_standards.md)中定义的规范
2. 使用一致的代码格式
3. 添加必要的注释和文档
4. 确保代码编译无警告

### 提交流程

1. 进行您的更改
2. 测试您的更改
3. 提交您的更改：
   ```bash
   git add .
   git commit -m "feat: 添加新功能描述"
   ```
4. 推送到您的Fork：
   ```bash
   git push origin feature/your-feature-name
   ```
5. 创建Pull Request

### 提交信息规范

请使用[Conventional Commits](https://www.conventionalcommits.org/)规范：

- `feat:` 新功能
- `fix:` 错误修复
- `docs:` 文档更新
- `style:` 代码格式化（不影响功能）
- `refactor:` 代码重构
- `test:` 添加或修改测试
- `chore:` 其他不涉及源代码和测试的更改

示例：
```
feat: 添加智能指针使用示例

- 添加了unique_ptr和shared_ptr的使用示例
- 更新了内存管理章节
- 添加了相关注释和说明
```

## 📝 文档贡献

如果您想贡献文档：

1. 确保内容准确且易于理解
2. 使用一致的格式和风格
3. 添加适当的示例和代码片段
4. 检查拼写和语法错误
5. 更新相关目录和链接

## 🧪 示例代码

如果您想添加示例代码：

1. 将代码放在`examples/`目录下的适当子目录中
2. 确保代码符合规范
3. 添加必要的注释和说明
4. 包含构建和运行说明
5. 确保代码可编译且运行正常

## 🔍 代码审查

所有提交都需要通过代码审查。审查者会检查：

- 代码质量和风格
- 功能正确性
- 文档完整性
- 测试覆盖
- 性能影响

请及时回应审查意见并进行必要的修改。

## 📋 发布流程

项目维护者负责发布新版本。发布流程包括：

1. 更新版本号
2. 更新CHANGELOG
3. 创建发布标签
4. 发布GitHub Release

## 🤝 行为准则

我们致力于为每个人提供友好、安全和欢迎的环境。请：

- 尊重不同的观点和经验
- 使用友好和包容的语言
- 接受建设性批评
- 专注于对社区最有利的事情
- 对其他社区成员表示同理心

## 📞 联系我们

如果您有任何问题或需要帮助：

1. 查看[FAQ](https://github.com/your-username/cpp-coding-standards/wiki/FAQ)
2. 搜索现有的[Issues](https://github.com/your-username/cpp-coding-standards/issues)
3. 创建新的Issue或Discussion
4. 联系项目维护者

---

再次感谢您的贡献！🎉