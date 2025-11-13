# ApkToolPlus 模块详细说明

## 目录

1. [app 主应用模块](#app-主应用模块)
2. [app.Builder 构建模块](#appbuilder-构建模块)
3. [lib.Utils 工具库](#libutils-工具库)
4. [lib.ApkParser APK解析库](#libapkparser-apk解析库)
5. [lib.AXMLPrinter XML解析库](#libaxmlprinter-xml解析库)
6. [lib.JiaGu 加固模块](#libjagu-加固模块)
7. [lib.JBE 字节码编辑](#libjbe-字节码编辑)
8. [其他模块](#其他模块)

---

## app 主应用模块

### 概述

**app** 是ApkToolPlus的核心应用模块，包含所有用户界面和业务逻辑。

### 代码结构

```
app/src/com/linchaolong/apktoolplus/
│
├── Main.java                    # JavaFX应用启动类
│   └─ 职责: 初始化JavaFX,加载主界面
│
├── Config.java                  # 全局配置管理
│   └─ 职责: 配置加载/保存,配置项定义
│
├── animation/                   # 动画效果
│   ├── AnimationBase.java
│   ├── FadeAnimation.java
│   └── ...
│
├── base/                        # 基础类
│   ├── BaseActivity.java        # Activity基类
│   ├── BasePage.java            # 页面基类
│   └── ...
│
├── core/                        # 核心功能
│   ├── AppManager.java          # ★ 应用管理器
│   ├── ApkToolPlus.java         # ★ 核心功能: 反编译/编译
│   ├── Jad.java                 # Java反编译工具
│   ├── Proguard.java            # 代码混淆工具
│   ├── KeystoreConfig.java      # 数字签名配置
│   ├── ActivityManager.java     # Activity生命周期
│   ├── Global.java              # 全局方法
│   ├── SettingHelper.java       # 设置帮助
│   ├── Callback.java            # 回调接口
│   ├── jiagu/                   # 加固模块
│   │   └── JiaGu.java           # 加固核心
│   └── debug/                   # 调试模块
│       └── LogManager.java      # 日志管理
│
├── module/                      # 功能模块
│   ├── apktool/                 # APK反编译模块
│   │   ├── ApkToolActivity.java
│   │   └── ApkToolView.java
│   │
│   ├── jiagu/                   # APK加固模块
│   │   ├── JiaGuActivity.java
│   │   └── ApkItemView.java
│   │
│   ├── apkinfoprinter/          # APK信息查看
│   │   └── ApkInfoPrinterActivity.java
│   │
│   ├── icon/                    # 图标工具
│   │   └── IconToolActivity.java
│   │
│   ├── main/                    # ★ 主页面
│   │   ├── MainActivity.java    # 主页面管理
│   │   ├── MainView.java        # 主UI
│   │   ├── MultDexSupport.java  # MultiDex支持
│   │   ├── Dex2SmaliMultDexSupport.java
│   │   └── Dex2JarMultDexSupport.java
│   │
│   ├── settings/                # 设置模块
│   │   ├── SettingsActivity.java
│   │   ├── CommonSettingsActivity.java
│   │   ├── ApkToolSettingsActivity.java
│   │   └── AboutSettingsActivity.java
│   │
│   └── debug/                   # 调试模块
│       ├── DebugActivity.java
│       └── DebugView.java
│
├── ui/                          # UI工具类
│   ├── DialogPlus.java          # 自定义对话框
│   ├── FileSelecter.java        # 文件选择器
│   ├── DirectorySelecter.java   # 目录选择器
│   ├── Loading.java             # 加载进度
│   ├── Popup.java               # 弹出菜单
│   ├── UIStack.java             # UI栈管理
│   └── Toast.java               # 轻提示
│
├── utils/                       # 应用级工具
│   ├── EncryptUtils.java        # 加密工具
│   └── ViewUtils.java           # UI工具
│
├── res/                         # 资源文件
│   ├── white_icon/              # 应用图标
│   ├── gif/                     # 动画文件
│   ├── fxml/                    # 布局文件
│   └── ...
│
└── css/                         # 样式表
    └── style.css
```

### 核心类详解

#### Main.java

```java
public class Main extends Application {
    @Override
    public void start(Stage stage) {
        // 1. 设置窗口属性
        // 2. 加载主FXML布局
        // 3. 绑定事件处理
        // 4. 显示窗口
    }
    
    public static void main(String[] args) {
        AppManager.init();      // 初始化
        launch(args);           // 启动JavaFX
    }
}
```

#### AppManager.java

关键方法:

```java
// 初始化应用
public static void init() {
    isReleased = !getRoot().isDirectory();
    Config.init();
    initApkTool();
}

// 获取ApkTool工具
public static File getApkTool() {
    initApkTool();
    return apkTool;
}

// 优雅退出
public static void exit() {
    if (TaskManager.get().queueSize() > 0) {
        // 提示用户
    } else {
        quit();
    }
}

// 获取各种目录
public static File getRuntimeDir()      // 运行时目录
public static File getTempDir()         // 临时目录
public static File getProjectDir()      // 项目目录
public static File getAppOutputDir()    // 应用输出目录
```

#### ApkToolPlus.java (核心功能)

```java
// APK反编译
public void decompile(String apkPath, File outputDir)

// APK回编译
public void recompile(String apkPath, File smaliDir, File outputDir)

// 签名APK
public void signApk(String apkPath, KeystoreConfig config, File outputDir)

// 获取APK信息
public ApkInfo getApkInfo(String apkPath)
```

#### Config.java (配置管理)

```java
// 配置键常量
public static final String kAppOutputDir
public static final String kLogLevel
public static final String kLastPageIndex
public static final String kKeystorePath
public static final String kKeystorePassword
...

// 配置操作
public static String get(String key, String defaultValue)
public static void set(String key, String value)
public static void save()
public static void init()
```

### Module（功能模块）详解

#### ApkTool 模块

**功能**: APK反编译、回编译、签名

```
ApkToolActivity
├─ 选择APK文件
├─ 选择操作类型 (反编译/回编译/签名)
├─ 显示进度
└─ 输出结果

关键类:
- ApkToolActivity.java  # UI逻辑
- ApkToolView.java      # UI布局
- ApkToolPlus.java      # 核心逻辑 (在core/)
```

**工作流**:
```
选择APK → 验证 → 创建TaskManager任务 
→ 调用ApkToolPlus.decompile() 
→ 执行"apktool d apk_file" 
→ 返回结果
```

#### JiaGu 模块

**功能**: APK加固 (DEX加密、防逆向)

```
JiaGuActivity
├─ 选择APK文件
├─ 配置keystore
├─ 显示加固进度
└─ 输出加固后的APK

关键类:
- JiaGuActivity.java    # UI逻辑
- ApkItemView.java      # 项目列表项
- JiaGu.java            # 加固核心 (在core/jiagu/)
```

**加固过程**:
```
1. 解析原APK
2. 注入加固库 (lib.JiaGu)
3. 修改AndroidManifest
4. 加密DEX文件
5. 打包新APK
6. 签名
7. 输出结果
```

#### ApkInfoPrinter 模块

**功能**: 查看APK信息 (Manifest, 签名, 版本等)

```
ApkInfoPrinterActivity
├─ 显示基本信息 (包名、版本号等)
├─ 显示权限列表
├─ 显示签名信息
├─ 显示图标
└─ 支持拖拽加载

使用库: lib.ApkParser
```

#### Icon 模块

**功能**: 图标角标生成

```
IconToolActivity
├─ 选择原始图标
├─ 生成角标
└─ 输出新图标
```

#### Main 模块

**功能**: 主页面，包含多标签页

```
MainActivity
├─ 管理所有功能模块页面
├─ 提供页面切换
├─ 管理任务栏状态
└─ 处理全局快捷键

关键类:
- MainActivity.java     # 主界面管理
- MainView.java        # UI实现
- MultDexSupport.java  # MultiDex格式转换
```

#### Settings 模块

**功能**: 应用设置

```
SettingsActivity
├─ CommonSettingsActivity     # 通用设置
├─ ApkToolSettingsActivity    # ApkTool设置
└─ AboutSettingsActivity      # 关于页面
```

---

## app.Builder 构建模块

### 概述

用于构建和打包APK加固库（lib.JiaGu）到应用中。

### 代码结构

```
app.Builder/src/com/linchaolong/apktoolplus/builder/
│
├── UpdateJiaGu.java
│   └─ 职责: 更新加固库的入口类
│
└── task/
    └── UpdateJiaGuTask.java
        └─ 职责: 加固库构建任务
```

### 工作流程

```
UpdateJiaGu.main()
    ↓
读取lib.JiaGu源代码
    ↓
编译Java源代码
    ↓
打包成APK or JAR
    ↓
复制到app/lib/目录
    ↓
完成
```

### 使用方式

```bash
# 在IDEA中运行
Run -> app.Builder/src/UpdateJiaGu

# 或命令行
java -cp app.Builder/out com.linchaolong.apktoolplus.builder.UpdateJiaGu
```

---

## lib.Utils 工具库

### 概述

通用工具库，被所有其他模块广泛使用。

### 主要工具类

#### TaskManager - 任务管理

```java
// 核心功能：异步任务管理

public class TaskManager {
    // 添加任务
    public void add(Task task)
    
    // 获取单例
    public static TaskManager get()
    
    // 获取队列大小
    public int queueSize()
    
    // 取消任务
    public void cancel(String taskName)
}

// 使用示例
TaskManager.get().add(new Task("处理APK") {
    @Override
    public void execute() throws Exception {
        // 后台执行
        processAPK();
    }
    
    @Override
    public void onSuccess() {
        // 主线程回调
        updateUI();
    }
    
    @Override
    public void onFailed() {
        // 错误处理
        showError();
    }
});
```

#### FileHelper - 文件操作

```java
public class FileHelper {
    // 检查文件存在
    public static boolean exists(File file)
    
    // 拷贝文件
    public static void copyFile(File src, File dest)
    
    // 删除文件/目录
    public static void delete(File file)
    
    // 列出文件
    public static File[] listFiles(File dir)
    
    // 创建目录
    public static void makeDir(File dir)
    
    // 读取文件
    public static String readText(File file)
    
    // 写入文件
    public static void writeText(File file, String text)
}
```

#### CmdUtils - 命令执行

```java
public class CmdUtils {
    // 同步执行命令
    public static String execCmd(String cmd)
    
    // 异步执行命令
    public static void execCmdAsync(String cmd, CmdCallback callback)
    
    // 执行jar文件
    public static String execJar(String jarPath, String args)
}

// 使用示例
String output = CmdUtils.execCmd("apktool d app.apk");
```

#### ZipUtils - 压缩操作

```java
public class ZipUtils {
    // 压缩文件
    public static void zipFiles(File[] files, File zipFile)
    
    // 解压文件
    public static void unzip(File zipFile, File outputDir)
}
```

#### LogUtils - 日志记录

```java
public class LogUtils {
    public static void d(String tag, String msg)      // Debug
    public static void i(String tag, String msg)      // Info
    public static void w(String tag, String msg)      // Warn
    public static void e(String tag, String msg)      // Error
    public static void e(String tag, String msg, Exception ex)
}
```

#### IOUtils - 输入输出

```java
public class IOUtils {
    // 拷贝流
    public static void copy(InputStream in, OutputStream out)
    
    // 读取流
    public static byte[] readBytes(InputStream in)
    
    // 关闭资源
    public static void close(Closeable closeable)
}
```

#### StringUtils - 字符串工具

```java
public class StringUtils {
    public static boolean isEmpty(String str)
    public static String trim(String str)
    public static String[] split(String str, String separator)
    // ...
}
```

#### 其他工具类

```java
ClassUtils       // 类加载, 资源获取
XmlFormatter     // XML格式化
XXTEA           // XXTEA加密算法
ReflectUtils    // 反射操作
JarUtils        // JAR文件处理
OSUtils         // 操作系统操作
VersionUtils    // 版本信息
PinyinUtils     // 拼音处理
javafx/         // JavaFX相关
  - Delta.java         # 鼠标位置追踪
  - ResizeHelper.java  # 窗口大小调整
  - AnimationHelper.java  # 动画辅助
```

---

## lib.ApkParser APK解析库

### 概述

基于开源项目 apk-parser，用于解析APK文件结构。

### 主要类

```
lib.ApkParser/src/net/dongliu/apk/parser/
│
├── parser/              # 解析器
│   ├── ApkParser.java           # 主解析器
│   ├── BinaryXmlParser.java     # 二进制XML解析
│   ├── DexParser.java           # DEX解析
│   ├── ResourceTableParser.java # 资源表解析
│   ├── CertificateParser.java   # 证书解析
│   └── ...
│
├── bean/                # 数据模型
│   ├── ApkMeta.java             # APK元数据
│   ├── Manifest.java            # 清单信息
│   ├── Permission.java          # 权限
│   ├── Icon.java                # 图标
│   ├── DexHeader.java           # DEX头
│   └── ...
│
└── utils/              # 工具类
    ├── xml/
    │   ├── XmlEscaper.java
    │   └── ...
    └── ...
```

### 使用示例

```java
// 解析APK
ApkParser apkParser = new ApkParser(new File("app.apk"));

// 获取元数据
ApkMeta apkMeta = apkParser.getApkMeta();
System.out.println("包名: " + apkMeta.getPackageName());
System.out.println("版本: " + apkMeta.getVersionName());

// 获取权限
List<Permission> permissions = apkMeta.getPermissions();

// 获取图标
Icon icon = apkMeta.getIcon();
```

---

## lib.AXMLPrinter XML解析库

### 概述

解析Android二进制XML格式，将其转换为可读的XML。

### 核心类

```
lib.AXMLPrinter/src/
│
├── axmlprinter/
│   └── AXMLPrinter.java         # 主解析器
│
└── android/content/res/         # Android兼容类
    ├── AXmlResourceParser.java  # 资源解析器
    ├── StringBlock.java         # 字符串块
    ├── ChunkUtil.java           # 数据块工具
    ├── IntReader.java           # 整数读取
    └── ...
```

### 使用示例

```java
// 解析AndroidManifest.xml
AXmlResourceParser parser = new AXmlResourceParser();
parser.open(new FileInputStream("resources.arsc"));

// 转换为XML字符串
String xmlString = parser.toString();
```

---

## lib.JiaGu 加固模块

### 概述

实现APK加固功能，主要包括DEX加密和动态加载。

### 代码结构

```
lib.JiaGu/
│
├── src/com/linchaolong/apktoolplus/jiagu/
│   ├── ProxyApplication.java      # 代理应用入口
│   ├── DynamicDexClassLoader.java # 动态DEX加载器
│   └── utils/
│       ├── SignatureUtils.java    # 签名验证
│       ├── DexProtector.java      # DEX保护
│       ├── MultiDexHelper.java    # MultiDex支持
│       ├── IOUtils.java           # 输入输出
│       └── Reflect.java           # 反射工具
│
├── jni/                          # 原生代码
│   └── (C/C++实现的加密算法)
│
├── libs/                         # 第三方库
│
├── AndroidManifest.xml           # Android清单
├── build.xml                     # Ant构建文件
├── JiaGu.pro                     # ProGuard配置
└── project.properties            # Android项目配置
```

### 核心类详解

#### ProxyApplication.java

```java
public class ProxyApplication extends Application {
    // 加壳应用的代理入口点
    
    @Override
    protected void attachBaseContext(Context base) {
        // 加载加密的DEX
        // 执行签名校验
        // 替换真实的Application
    }
}
```

#### DynamicDexClassLoader.java

```java
public class DynamicDexClassLoader extends ClassLoader {
    // 动态加载加密的DEX文件
    
    public void loadDex(File dexFile, File dexDir)
    
    public Class<?> loadClass(String className)
}
```

#### DexProtector.java

```java
public class DexProtector {
    // DEX加密和保护
    
    public void encryptDex(File dexFile, File encryptedFile)
    
    public void decryptDex(File encryptedFile, File dexFile)
}
```

### 加固工作流

```
原始APK
    ↓
[Step 1] 解析APK
    ├─ 提取classes.dex
    ├─ 提取资源
    └─ 提取签名
    ↓
[Step 2] 加密DEX
    ├─ 使用DexProtector加密
    └─ 生成encrypted.dex
    ↓
[Step 3] 构建加固库
    ├─ ProxyApplication
    ├─ DynamicDexClassLoader
    └─ 签名校验代码
    ↓
[Step 4] 打包新APK
    ├─ 加入加固库代码
    ├─ 修改AndroidManifest
    │  └─ 更改Application为ProxyApplication
    └─ 加入加密的DEX
    ↓
[Step 5] 签名
    ├─ 使用指定的keystore签名
    └─ 验证签名
    ↓
加固后的APK
    ↓
[运行时] 启动应用
    ├─ ProxyApplication.attachBaseContext()
    ├─ 签名校验 (防止二次打包)
    ├─ 加载加密的DEX
    ├─ 动态加载真实Application
    └─ 启动原始应用
```

---

## lib.JBE 字节码编辑

### 概述

集成 jclasslib 项目代码，用于编辑和查看Java字节码。

### 代码量

- 共计 **523 个Java文件**
- 主要来自 org.gjt.jclasslib 包

### 主要类群

```
lib.JBE/src/org/gjt/jclasslib/
│
├── bytecode/                    # 字节码指令
│   ├── Instruction.java         # 指令基类
│   ├── SimpleInstruction.java   # 简单指令
│   ├── SwitchInstruction.java   # Switch指令
│   └── ...
│
├── structures/                  # 类文件结构
│   ├── ClassFile.java           # 类文件结构
│   ├── MethodInfo.java          # 方法信息
│   ├── FieldInfo.java           # 字段信息
│   ├── ConstantPoolUtil.java    # 常量池工具
│   └── ...
│
├── attributes/                  # 属性解析
│   ├── AttributeInfo.java       # 属性基类
│   ├── CodeAttribute.java       # Code属性
│   ├── AnnotationAttribute.java # 注解属性
│   └── ...
│
└── util/                        # 工具类
    ├── GUIHelper.java
    ├── FileUtils.java
    └── ...
```

### 功能

- 解析Java .class 文件
- 显示类结构 (字段、方法、常量池)
- 编辑和修改字节码
- 支持反编译
- 验证类文件

---

## 其他模块

### lib.Jad

**类型**: 外部工具集成  
**功能**: Java class 反编译  
**集成点**: `app/src/core/Jad.java`

```
lib.Jad/lib.Jad.iml
└─ 主要用于IDE集成配置
```

### lib.Proguard

**类型**: 外部工具集成  
**功能**: Java代码混淆和优化  
**集成点**: `app/src/core/Proguard.java`

### lib.Res 资源库

```
lib.Res/src/
├── apktool/
│   └── apktool.jar          # ApkTool工具包
└── strings/                 # 字符串资源
```

**用途**: 存储内置工具和资源文件

### framework Android框架

```
framework/
├── framework-25.jar         # Android framework库
└── framework-res.apk        # Android框架资源
```

**用途**: 
- 提供Android相关的库和资源
- 用于反编译时参考

---

## 模块间依赖关系

```
app (主模块)
├─ 依赖: lib.Utils (强)
├─ 依赖: lib.ApkParser (中)
├─ 依赖: lib.AXMLPrinter (中)
├─ 依赖: lib.JBE (中)
├─ 依赖: lib.JiaGu (运行时可选)
└─ 依赖: framework/ (可选)

lib.JiaGu
├─ 依赖: lib.Utils (强)
├─ 使用: jni/ (原生代码)
└─ 使用: lib.Proguard (可选)

lib.ApkParser
├─ 依赖: lib.AXMLPrinter (可选)
└─ 内置部分XML处理

app.Builder
└─ 依赖: lib.JiaGu, lib.Utils
```

---

## 编译和打包

### 编译流程

```
1. 编译 lib.Utils (基础库)
2. 编译 lib.ApkParser, lib.AXMLPrinter, lib.JBE (工具库)
3. 编译 lib.JiaGu (可选，通常预构建)
4. 编译 app (主应用)
5. 打包成 ApkToolPlus.jar
```

### 开发环境

```
IDEA → Compile → out/production/
                 ├─ app/
                 ├─ lib.Utils/
                 ├─ lib.ApkParser/
                 └─ ...
```

### 发布流程

```
IDEA Artifacts → Build → ApkToolPlus.jar
                            ↓
                       (包含所有lib)
                            ↓
                       发布到 release/
                            ↓
                       用户下载并运行
```

---

## 总结

| 模块 | 作用 | 优先级 | 维护频率 |
|------|------|--------|---------|
| **app** | 主应用 | ★★★ | 高 |
| **lib.Utils** | 工具库 | ★★★ | 中 |
| **lib.ApkParser** | APK解析 | ★★ | 低 |
| **lib.AXMLPrinter** | XML解析 | ★★ | 低 |
| **lib.JiaGu** | APK加固 | ★★ | 中 |
| **lib.JBE** | 字节码编辑 | ★ | 低 |
| **app.Builder** | 构建工具 | ★ | 低 |

各模块相互独立又紧密联系，形成了一个功能完整的APK处理平台。

