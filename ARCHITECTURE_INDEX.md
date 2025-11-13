# ApkToolPlus 架构文档索引

这份文档提供了关于ApkToolPlus项目的完整架构分析和开发指南。

## 📚 文档清单

### 1. **PROJECT_ARCHITECTURE.md** ⭐ 推荐首先阅读

**内容**:
- 项目整体架构概述
- 核心模块介绍 (app, app.Builder, 7个库)
- 功能模块详解 (ApkTool, JiaGu, 加固等)
- 数据流和架构模式
- 配置管理说明
- 构建和部署流程

**适合**: 了解项目全貌，快速入门

---

### 2. **ARCHITECTURE_DIAGRAMS.md** ⭐ 推荐查看

**内容**:
- 11个详细的架构图和流程图
  - 系统架构图
  - 类关系图
  - 模块依赖关系图
  - 应用启动流程
  - APK处理流程
  - APK加固完整流程
  - 配置管理流程
  - 模块间通信模式
  - 线程管理架构
  - 数据流完整例
  - 错误处理和日志流程

**适合**: 理解系统设计和数据流

---

### 3. **MODULE_DETAILS.md** 📖 深度参考

**内容**:
- 每个模块的详细说明
  - app (主应用)
  - app.Builder (构建工具)
  - lib.Utils (工具库)
  - lib.ApkParser (APK解析)
  - lib.AXMLPrinter (XML解析)
  - lib.JiaGu (加固模块)
  - lib.JBE (字节码编辑)
  - 其他模块
- 每个模块的代码结构
- 核心类的详细说明
- 使用示例

**适合**: 深入理解各个模块，开发新功能

---

### 4. **QUICK_REFERENCE.md** 🚀 快速工作手册

**内容**:
- 项目基本信息
- 快速导航和模块索引
- 常用代码片段 (复制即用)
- 文件系统布局
- 构建和运行命令
- 配置文件说明
- 常见问题排查
- 开发者常用命令
- 性能优化提示
- 扩展开发指南

**适合**: 日常开发工作，快速查阅

---

## 🎯 使用建议

### 场景 1: 我是新入团队的开发者

**阅读顺序**:
1. 项目概述 (README.md)
2. PROJECT_ARCHITECTURE.md - 了解架构
3. ARCHITECTURE_DIAGRAMS.md - 理解流程
4. QUICK_REFERENCE.md - 学习常用代码

**预计时间**: 2-3 小时

---

### 场景 2: 我要修复一个bug

**阅读顺序**:
1. QUICK_REFERENCE.md - 快速定位相关模块
2. MODULE_DETAILS.md - 理解模块细节
3. 源代码 - 找到问题所在

**预计时间**: 30 分钟 - 2 小时 (取决于bug复杂度)

---

### 场景 3: 我要添加新功能

**阅读顺序**:
1. QUICK_REFERENCE.md - 了解框架和模式
2. MODULE_DETAILS.md - 查看相似功能实现
3. ARCHITECTURE_DIAGRAMS.md - 了解集成点
4. 开始开发 (参考扩展开发指南)

**预计时间**: 1 小时准备 + 开发时间

---

### 场景 4: 我要优化性能

**阅读顺序**:
1. ARCHITECTURE_DIAGRAMS.md - 了解线程模型
2. QUICK_REFERENCE.md - 性能优化部分
3. 源代码分析

**预计时间**: 1-2 小时分析

---

### 场景 5: 我要整理或重构代码

**阅读顺序**:
1. PROJECT_ARCHITECTURE.md - 了解当前结构
2. MODULE_DETAILS.md - 理解各模块职责
3. ARCHITECTURE_DIAGRAMS.md - 了解依赖关系
4. 制定重构计划

**预计时间**: 2-3 小时规划

---

## 📊 架构一览

```
┌─────────────────────────────────────┐
│    ApkToolPlus (主应用)              │
│  - 反编译/编译                       │
│  - APK加固                          │
│  - 信息查看                         │
│  - 格式转换                         │
└────────────┬────────────────────────┘
             │
    ┌────────┼────────┐
    │        │        │
    ▼        ▼        ▼
 ┌──────┐ ┌────────┐ ┌────────┐
 │Core  │ │Module  │ │UI      │
 │      │ │Layer   │ │Layer   │
 └──┬───┘ └────┬───┘ └────┬───┘
    │         │          │
    └─────────┼──────────┘
              │
     ┌────────▼───────┐
     │  lib.Utils     │
     │  (基础工具)     │
     └────────┬───────┘
              │
    ┌─────────┼──────────┐
    │         │          │
    ▼         ▼          ▼
 ┌──────┐ ┌────────┐ ┌──────┐
 │Parser│ │JiaGu   │ │JBE   │
 │      │ │        │ │      │
 └──────┘ └────────┘ └──────┘
```

---

## 🔑 关键概念

### 1. 模块化架构

项目采用**高度模块化**设计:
- **app**: 用户界面和业务逻辑
- **lib.Utils**: 通用工具 (其他模块的基础)
- **lib.*** : 专业功能库 (ApkParser, JBE, JiaGu等)
- **app.Builder**: 构建和打包工具

**好处**:
- 清晰的职责分离
- 易于扩展和维护
- 可独立测试

---

### 2. 异步任务模型

使用 **TaskManager** 和线程池管理异步操作:

```
UI线程 → TaskManager → 线程池 → 后台工作 → 主线程回调 → UI更新
```

**优势**:
- 防止UI阻塞
- 支持长时间操作
- 统一的异常处理

---

### 3. JavaFX GUI框架

- FXML 布局文件
- CSS 样式表
- 事件驱动模型
- 响应式设计

---

### 4. 工具集成

充分利用现有开源工具:

| 工具 | 用途 |
|------|------|
| ApkTool | APK反编译/编译 |
| Jad | Java反编译 |
| ProGuard | 代码混淆 |
| JBE | 字节码编辑 |
| apk-parser | APK解析 |
| AXMLPrinter | XML解析 |

---

## 💡 核心设计模式

### 1. MVC 模式

```
Model (数据) ← → Controller (业务逻辑) → View (UI)
```

每个功能模块都遵循MVC模式:
- **Activity**: 控制器
- **View**: UI视图
- **Core 类**: 模型/业务逻辑

---

### 2. 策略模式

不同的操作 (反编译/回编译/签名) 使用不同的策略:

```java
ApkToolPlus apkTool = new ApkToolPlus();
apkTool.decompile();   // 策略1
apkTool.recompile();   // 策略2
apkTool.sign();        // 策略3
```

---

### 3. 观察者模式

任务完成后通知UI:

```java
task.addListener(new TaskListener() {
    onSuccess() → UI更新
    onFailed()  → 错误处理
});
```

---

### 4. 工厂模式

创建各种对话框:

```java
DialogPlus.showFileDialog()    // 文件选择对话框
DialogPlus.showWarning()       // 警告对话框
Toast.show()                   // 轻提示
```

---

## 📁 文件结构速查

```
/home/engine/project/
├─ app/                        ★★★ 主应用代码
├─ lib.Utils/                  ★★★ 通用工具库
├─ lib.ApkParser/              ★★ 解析库
├─ lib.AXMLPrinter/            ★★ XML解析
├─ lib.JiaGu/                  ★★ 加固模块
├─ lib.JBE/                    ★ 字节码编辑
├─ lib.Jad/                    ★ 反编译工具
├─ lib.Proguard/               ★ 混淆工具
├─ lib.Res/                    ★ 资源库
├─ app.Builder/                ★ 构建工具
├─ framework/                  ★ Android框架
├─ doc/                        文档和图片
├─ release/                    发布版本
├─ ApkToolPlus.jks             签名密钥库
├─ README.md                   中文文档
├─ PROJECT_ARCHITECTURE.md     ✓ 架构总结
├─ ARCHITECTURE_DIAGRAMS.md    ✓ 架构图
├─ MODULE_DETAILS.md           ✓ 模块详解
├─ QUICK_REFERENCE.md          ✓ 快速参考
└─ ARCHITECTURE_INDEX.md       ✓ 本文档
```

---

## 🚀 快速开始

### 第一步: 了解项目

```bash
# 阅读基本信息
cat README.md

# 了解架构
cat PROJECT_ARCHITECTURE.md
```

### 第二步: 运行项目

```bash
# 在IDEA中
Run → Main.java

# 或命令行 (开发环境)
javac -d out src/...
java -cp out com.linchaolong.apktoolplus.Main
```

### 第三步: 探索代码

```bash
# 查看关键类
cat app/src/com/linchaolong/apktoolplus/Main.java
cat app/src/com/linchaolong/apktoolplus/core/AppManager.java
cat app/src/com/linchaolong/apktoolplus/core/ApkToolPlus.java
```

### 第四步: 开发新功能

按照 QUICK_REFERENCE.md 中的扩展开发指南操作

---

## 🔗 相关资源

### 外部项目

- **ApkTool**: https://github.com/iBotPeaches/Apktool
- **apk-parser**: https://github.com/clearthesky/apk-parser
- **jclasslib**: https://github.com/ingokegel/jclasslib
- **ProGuard**: https://sourceforge.net/projects/proguard/

### 开发者信息

- **Email**: linchaolong.dev@gmail.com
- **Blog**: http://www.jianshu.com/u/149dc6683cc7
- **GitHub**: https://github.com/linchaolong/ApkToolPlus

---

## 📝 文档维护

这套文档由以下文件组成:

| 文件 | 大小 | 用途 |
|------|------|------|
| PROJECT_ARCHITECTURE.md | ~15KB | 完整架构说明 |
| ARCHITECTURE_DIAGRAMS.md | ~25KB | 详细架构图 |
| MODULE_DETAILS.md | ~30KB | 模块详细说明 |
| QUICK_REFERENCE.md | ~20KB | 快速参考指南 |
| ARCHITECTURE_INDEX.md | ~10KB | 本索引文档 |

**总计**: ~100KB 的精品文档

---

## ✅ 文档检查清单

- [x] 项目架构总体说明
- [x] 11个详细的流程图
- [x] 所有模块的详细说明
- [x] 常见代码片段
- [x] 快速参考和查找
- [x] 故障排除指南
- [x] 扩展开发指南
- [x] 文档索引

---

## 📞 如何使用这些文档

### 💬 提问时参考

开发者遇到问题时，可以:

1. 查看 QUICK_REFERENCE.md 的 **常见问题排查**
2. 查看 MODULE_DETAILS.md 了解模块细节
3. 查看 ARCHITECTURE_DIAGRAMS.md 理解数据流
4. 查看源代码验证

### 📚 团队培训

新成员入团时:

1. 阅读 PROJECT_ARCHITECTURE.md (30分钟)
2. 查看 ARCHITECTURE_DIAGRAMS.md (30分钟)
3. 浏览 QUICK_REFERENCE.md (20分钟)
4. 实践开发 (参考代码片段)

### 🔍 代码审查

审查代码时:

1. 检查是否遵循项目架构
2. 检查是否符合设计模式
3. 使用 QUICK_REFERENCE.md 中的最佳实践
4. 参考 MODULE_DETAILS.md 确保职责正确分离

---

## 🎓 学习路径建议

```
第1天: 理论基础
  ├─ 阅读 README.md
  ├─ 阅读 PROJECT_ARCHITECTURE.md
  └─ 查看 ARCHITECTURE_DIAGRAMS.md

第2天: 深入了解
  ├─ 阅读 MODULE_DETAILS.md
  ├─ 浏览源代码
  └─ 运行项目

第3天: 动手实践
  ├─ 修改一个简单的功能
  ├─ 参考 QUICK_REFERENCE.md
  └─ 编写第一个新特性

第4天+: 继续深化
  ├─ 阅读更多源代码
  ├─ 参与功能开发
  └─ 优化现有代码
```

---

## 🎯 核心要点总结

1. **架构**: 模块化 + 分层设计
2. **线程**: TaskManager 异步处理 + JavaFX主线程
3. **工具**: 集成6个开源项目 + 自己开发的加固库
4. **模式**: MVC + 工厂模式 + 观察者模式
5. **开发**: 遵循现有模式，充分利用工具库

---

**最后更新**: 2024年  
**文档版本**: 1.0  
**ApkToolPlus**: https://github.com/linchaolong/ApkToolPlus

**🎉 现在你已经拥有了完整的架构文档！开始开发吧！**

