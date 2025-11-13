# ApkToolPlus 项目架构总结

## 项目概述

**项目名称**: ApkToolPlus  
**项目类型**: 可视化的跨平台 APK 分析和处理工具  
**技术栈**: Java + JavaFX (GUI框架)  
**开发环境**: IntelliJ IDEA  
**构建工具**: Apache Ant

---

## 项目整体架构

```
ApkToolPlus
├── 核心应用模块 (app)
├── 应用构建模块 (app.Builder)
├── 工具库模块 (7个库)
├── 资源模块 (lib.Res)
├── 框架资源 (framework/)
└── 文档 (doc/)
```

---

## 核心模块详解

### 1. **app** - 主应用模块

这是 ApkToolPlus 的主体应用模块，包含了所有的业务逻辑和UI界面。

#### 架构组织:
```
app/
├── src/
│   ├── com/linchaolong/apktoolplus/
│   │   ├── Main.java                 # 应用入口点 (JavaFX Application)
│   │   ├── Config.java               # 全局配置管理
│   │   ├── animation/                # 动画相关工具
│   │   ├── base/                     # 基础类库
│   │   ├── core/                     # 核心功能层
│   │   │   ├── AppManager.java       # 应用管理器 (资源管理、初始化)
│   │   │   ├── ActivityManager.java  # Activity生命周期管理
│   │   │   ├── ApkToolPlus.java      # ApkTool核心功能
│   │   │   ├── Jad.java              # Java反编译工具集成
│   │   │   ├── Proguard.java         # 代码混淆工具集成
│   │   │   ├── KeystoreConfig.java   # 数字签名配置
│   │   │   ├── Global.java           # 全局变量和工具方法
│   │   │   ├── SettingHelper.java    # 设置帮助类
│   │   │   ├── Callback.java         # 回调接口
│   │   │   ├── jiagu/                # APK加固核心模块
│   │   │   └── debug/                # 调试工具模块
│   │   ├── module/                   # 功能模块 (各个特性)
│   │   │   ├── main/                 # 主页面模块
│   │   │   │   ├── MainActivity.java
│   │   │   │   ├── MainView.java
│   │   │   │   ├── MultDexSupport.java
│   │   │   │   ├── Dex2SmaliMultDexSupport.java
│   │   │   │   └── Dex2JarMultDexSupport.java
│   │   │   ├── apktool/              # APK反编译模块
│   │   │   ├── jiagu/                # APK加固模块
│   │   │   ├── apkinfoprinter/       # APK信息查看模块
│   │   │   ├── icon/                 # 图标工具模块
│   │   │   ├── settings/             # 设置界面模块
│   │   │   └── debug/                # 调试界面模块
│   │   ├── ui/                       # UI工具类
│   │   │   ├── DialogPlus.java       # 自定义对话框
│   │   │   ├── FileSelecter.java     # 文件选择器
│   │   │   ├── DirectorySelecter.java # 目录选择器
│   │   │   ├── Loading.java          # 加载动画
│   │   │   ├── Popup.java            # 弹出菜单
│   │   │   ├── UIStack.java          # UI堆栈管理
│   │   │   └── Toast.java            # 轻提示
│   │   ├── utils/                    # 应用级工具类
│   │   │   ├── EncryptUtils.java     # 加密工具
│   │   │   └── ViewUtils.java        # UI视图工具
│   │   ├── css/                      # CSS样式表
│   │   └── res/                      # 资源文件 (图片、FXML等)
│   └── META-INF/                     # Manifest和配置
└── app.iml                           # IntelliJ IDEA 模块文件
```

#### 主要功能模块:

| 模块 | 功能 | 主类 |
|------|------|------|
| **ApkTool** | APK反编译、回编译、签名 | `ApkToolActivity`, `ApkToolView` |
| **JiaGu (加固)** | DEX加密、防逆向、防二次打包 | `JiaGuActivity`, `ApkItemView` |
| **ApkInfoPrinter** | APK信息查看 (Manifest、签名等) | `ApkInfoPrinterActivity` |
| **格式转换** | jar2smali, class2smali, dex2smali等 | `MainView` 中实现 |
| **Icon工具** | 图标角标生成 | `IconToolActivity` |
| **Settings** | 应用设置界面 | `SettingsActivity`, 多个Settings*Activity |
| **Debug** | 调试工具 | `DebugActivity`, `DebugView` |

---

### 2. **app.Builder** - 应用构建模块

用于构建和打包APK加固库，自动更新加固模块。

```
app.Builder/
├── src/
│   └── com/linchaolong/apktoolplus/builder/
│       ├── UpdateJiaGu.java          # 更新加固库的入口
│       └── task/
│           └── UpdateJiaGuTask.java  # 加固库更新任务
└── libs/                             # 依赖库
```

**关键作用**: 
- 打包 `lib.JiaGu` 模块成 APK 加固库
- 自动集成到 `app` 模块中

---

## 工具库模块

### 1. **lib.Utils** - 通用工具库

包含所有通用的工具函数，被其他模块广泛引用。

```
lib.Utils/
├── src/com/linchaolong/apktoolplus/utils/
│   ├── ThreadUtils.java          # 线程工具
│   ├── TaskManager.java          # 任务管理器
│   ├── TaskQueue.java            # 任务队列
│   ├── IOUtils.java              # IO操作工具
│   ├── FileHelper.java           # 文件操作助手
│   ├── StringUtils.java          # 字符串工具
│   ├── CmdUtils.java             # 命令行执行工具
│   ├── OSUtils.java              # 操作系统工具
│   ├── ZipUtils.java             # ZIP压缩工具
│   ├── JarUtils.java             # JAR文件工具
│   ├── XmlFormatter.java         # XML格式化
│   ├── LogUtils.java             # 日志工具
│   ├── XXTEA.java                # XXTEA加密算法
│   ├── ReflectUtils.java         # 反射工具
│   ├── ClassUtils.java           # 类加载工具
│   ├── VersionUtils.java         # 版本工具
│   ├── PinyinUtils.java          # 拼音工具
│   └── javafx/                   # JavaFX相关工具
│       ├── Delta.java
│       ├── ResizeHelper.java
│       └── AnimationHelper.java
└── libs/                         # 第三方依赖
```

**核心工具类**:
- **TaskManager**: 异步任务管理，支持任务队列
- **FileHelper**: 文件系统操作
- **CmdUtils**: 执行系统命令 (如apktool)
- **ZipUtils**: 压缩文件处理
- **LogUtils**: 统一日志输出

---

### 2. **lib.ApkParser** - APK解析库

基于开源项目 [apk-parser](https://github.com/clearthesky/apk-parser)，用于解析APK文件结构。

```
lib.ApkParser/
├── src/net/dongliu/apk/parser/
│   ├── parser/                   # 解析器
│   │   ├── BinaryXmlParser.java
│   │   ├── DexParser.java
│   │   ├── ResourceTableParser.java
│   │   ├── CertificateParser.java
│   │   ├── ApkMetaTranslator.java
│   │   └── ...
│   ├── bean/                     # 数据模型
│   │   ├── ApkMeta.java
│   │   ├── Manifest.java
│   │   ├── Permission.java
│   │   ├── Icon.java
│   │   └── ...
│   └── utils/                    # 工具类
│       └── xml/                  # XML处理工具
└── res/                          # 资源文件
```

**主要功能**:
- 解析 AndroidManifest.xml
- 获取APK签名信息
- 解析DEX文件
- 提取图标资源

---

### 3. **lib.AXMLPrinter** - 二进制XML解析库

基于开源项目 AXMLPrinter2，用于解析Android的二进制XML格式。

```
lib.AXMLPrinter/
├── src/
│   ├── axmlprinter/
│   │   └── AXMLPrinter.java      # 主解析器
│   └── android/content/res/      # Android兼容类
│       ├── AXmlResourceParser.java
│       ├── StringBlock.java
│       ├── ChunkUtil.java
│       └── ...
└── src/axmlprinter/org/xmlpull/  # XML Pull解析接口
```

**功能**: 将Android二进制XML转换为可读的XML格式

---

### 4. **lib.JiaGu** - APK加固模块

实现APK加固的核心逻辑，使用了JNI (Java Native Interface)。

```
lib.JiaGu/
├── src/com/linchaolong/apktoolplus/jiagu/
│   ├── ProxyApplication.java     # 代理应用入口
│   ├── DynamicDexClassLoder.java # 动态DEX加载器
│   └── utils/
│       ├── SignatureUtils.java   # 签名验证工具
│       ├── DexProtector.java     # DEX保护器
│       ├── MultiDexHelper.java   # MultiDex支持
│       ├── IOUtils.java
│       └── Reflect.java          # 反射工具
├── jni/                          # 原生代码
│   └── (C/C++ 实现的加密算法)
├── libs/                         # 第三方库
├── AndroidManifest.xml           # Android应用清单
├── build.xml                     # Ant构建文件
├── JiaGu.pro                     # ProGuard配置
└── project.properties            # Android项目配置
```

**核心机制**:
- DEX文件加密存储
- 运行时动态加载和解密
- 签名校验防止二次打包
- 支持MultiDex

---

### 5. **lib.JBE** - Java字节码编辑器

包含 jclasslib 项目的代码，用于编辑和查看Java字节码。

```
lib.JBE/
├── src/org/gjt/jclasslib/
│   ├── bytecode/                 # 字节码指令
│   ├── structures/               # 类文件结构
│   ├── attributes/               # 属性解析
│   └── util/                     # 工具类
└── src/... (共523个Java文件)
```

**功能**: 解析和编辑Java class文件

---

### 6. **lib.Jad** - Java反编译工具

- 类型: 外部工具集成
- 用途: Java class 文件反编译
- 集成点: `core/Jad.java`

---

### 7. **lib.Proguard** - 代码混淆工具

- 基于开源项目 ProGuard
- 用途: Java代码混淆和优化
- 配置: `JiaGu.pro` 中

---

## 资源模块

### **lib.Res** - 资源存储

```
lib.Res/
├── src/
│   ├── apktool/                  # ApkTool相关资源
│   │   └── apktool.jar           # ApkTool工具包
│   └── strings/                  # 字符串资源
```

### **framework** - Android框架资源

```
framework/
├── framework-25.jar              # Android framework库
└── framework-res.apk             # Android框架资源
```

---

## 核心数据流和架构模式

### 1. **启动流程**

```
Main.main()
    ↓
AppManager.init()  (初始化资源、配置、工具)
    ↓
Application.launch()  (JavaFX启动)
    ↓
Main.start(Stage)  (创建UI)
    ↓
MainActivity  (显示主界面)
```

### 2. **任务执行流程**

```
用户操作 (UI)
    ↓
Module Activity (处理业务逻辑)
    ↓
TaskManager.add()  (异步任务管理)
    ↓
线程池执行
    ↓
回调更新UI
```

### 3. **APK处理流程**

```
选择APK文件
    ↓
lib.ApkParser 解析APK
    ↓
获取APK信息 (签名、Manifest等)
    ↓
根据不同功能处理:
    ├─ 反编译: ApkTool处理
    ├─ 加固: lib.JiaGu处理
    └─ 信息查看: 显示解析结果
```

### 4. **模块依赖关系**

```
app (主应用)
├── 依赖: lib.Utils, lib.ApkParser, lib.AXMLPrinter
├── 可选: lib.JiaGu (运行时加载)

lib.JiaGu (APK加固)
├── 依赖: lib.Utils
└── 使用: JNI原生代码

各工具库
└── 基础依赖: lib.Utils
```

---

## 配置管理

### **Config.java** - 全局配置

关键配置项:

```java
// 窗口尺寸
WINDOW_WIDTH = 960
WINDOW_HEIGHT = 500

// 配置键值
kAppOutputDir          // 应用输出目录
kLogLevel              // 日志级别
kLastPageIndex         // 上次打开的页面
kLastOpenDecompileDir  // 最后打开的反编译目录
kLastOpenApkSignDir    // 最后打开的签名目录
kKeystorePath          // Keystore文件路径
kKeystorePassword      // Keystore密码
```

### **Keystore信息**

```
文件: ApkToolPlus.jks
Alias: ApkToolPlus
密码: linchaolong
Keystore密码: linchaolong
```

---

## UI层架构 (JavaFX)

### **页面导航**

```
MainActivity
├── 主页 (多标签页)
│   ├── ApkTool (反编译)
│   ├── 加固
│   ├── 信息查看
│   ├── 格式转换
│   ├── Icon工具
│   └── 其他工具
└── 设置页
    ├── 通用设置
    ├── ApkTool设置
    └── 关于
```

### **UI组件库**

位置: `app/src/com/linchaolong/apktoolplus/ui/`

- **DialogPlus**: 自定义对话框
- **FileSelecter**: 文件选择器
- **Loading**: 加载进度条
- **Popup**: 右键菜单
- **Toast**: 轻提示

---

## 外部工具集成

项目集成了多个外部工具:

| 工具 | 来源 | 用途 | 集成位置 |
|------|------|------|---------|
| **ApkTool** | 开源项目 | APK反编译/编译 | `core/ApkToolPlus.java` |
| **Jad** | 开源工具 | Java反编译 | `core/Jad.java` |
| **JBE** | 开源项目 jclasslib | 字节码编辑 | `lib.JBE` |
| **ProGuard** | 开源项目 | 代码混淆 | `core/Proguard.java` |
| **apk-parser** | 开源库 | APK解析 | `lib.ApkParser` |
| **AXMLPrinter** | 开源工具 | XML解析 | `lib.AXMLPrinter` |

---

## 构建和部署

### **构建配置**

- 构建工具: Apache Ant (需要在PATH中配置)
- IDE: IntelliJ IDEA
- Java版本: 需要支持JavaFX的JDK

### **运行方式**

1. **开发环境**: 直接运行 `Main` 类
2. **发布版本**: 
   - 通过IDEA生成Artifact: `Build -> Artifacts -> ApkToolPlus -> Build`
   - 输出: `out/artifacts/ApkToolPlus/ApkToolPlus.jar`
   - 运行: `java -jar ApkToolPlus.jar`

### **特殊构建**

- **lib.JiaGu更新**: 运行 `app.Builder` 中的 `UpdateJiaGu` 类

---

## 关键技术点

### **1. 异步任务管理**
- 使用 `TaskManager` 和 `TaskQueue` 管理后台任务
- 防止UI阻塞

### **2. 命令行执行**
- 使用 `CmdUtils` 执行系统命令
- 如: apktool, jad 等外部工具

### **3. 资源管理**
- JAR内资源提取到临时目录
- 资源版本管理和更新

### **4. 反射和类加载**
- 动态加载JiaGu加固库
- 运行时DEX加载

### **5. JavaFX UI框架**
- FXML布局文件
- CSS样式表
- 自定义组件

---

## 文件结构总览

```
/home/engine/project/
├── app/                          # 主应用模块
│   └── src/com/linchaolong/apktoolplus/
├── app.Builder/                  # 应用构建模块
│   └── src/com/linchaolong/apktoolplus/builder/
├── lib.Utils/                    # 通用工具库
├── lib.ApkParser/                # APK解析库
├── lib.AXMLPrinter/              # 二进制XML解析
├── lib.JiaGu/                    # APK加固模块
├── lib.JBE/                      # 字节码编辑器
├── lib.Jad/                      # Java反编译工具
├── lib.Proguard/                 # 代码混淆工具
├── lib.Res/                      # 资源库
├── framework/                    # Android框架资源
├── doc/                          # 文档和图片
├── release/                      # 发布版本
├── ApkToolPlus.jks              # 签名密钥库
├── README.md                     # 中文文档
├── README_en.md                  # 英文文档
├── LICENSE                       # 许可证
└── .git/                        # Git仓库
```

---

## 项目统计

### **代码量分布**

| 模块 | 文件数 | 功能 |
|------|--------|------|
| **app** | 44 | 主应用+UI |
| **lib.Utils** | 22 | 通用工具 |
| **lib.ApkParser** | 68 | APK解析 |
| **lib.AXMLPrinter** | 12 | XML解析 |
| **lib.JiaGu** | 8 | APK加固 |
| **lib.JBE** | 523 | 字节码编辑 |
| **app.Builder** | 2 | 构建工具 |

---

## 总结

**ApkToolPlus** 是一个功能完整的APK分析和处理工具，采用模块化架构:

1. **清晰的分层**: 
   - 应用层 (app)
   - 业务逻辑层 (core, module)
   - 工具层 (lib.Utils, lib.*)

2. **高度模块化**: 各功能独立封装，易于扩展和维护

3. **外部工具集成**: 充分利用现有开源项目，降低重复开发

4. **异步处理**: 任务管理确保UI响应性

5. **跨平台**: 基于JavaFX和Java，支持Windows、Linux、macOS

这个架构设计使得项目既能满足复杂的APK处理需求，又能保持代码的可维护性和可扩展性。
