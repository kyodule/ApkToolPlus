# ApkToolPlus 快速参考指南

## 项目信息

| 项目 | 值 |
|------|-----|
| 名称 | ApkToolPlus |
| 类型 | 可视化APK分析工具 |
| 开发语言 | Java (JavaFX) |
| 主要工具链 | ApkTool, Jad, ProGuard, JBE |
| IDE | IntelliJ IDEA |
| 构建系统 | Apache Ant |
| 跨平台 | Windows, Linux, macOS |

---

## 快速导航

### 主要入口点

```
启动应用
└─ com.linchaolong.apktoolplus.Main.main()
   └─ com.linchaolong.apktoolplus.core.AppManager.init()
      └─ javafx.application.Application.launch()
```

### 核心类速查表

| 类名 | 位置 | 主要功能 |
|------|------|---------|
| `Main` | `app/src` | JavaFX应用入口 |
| `AppManager` | `core/` | 应用初始化和资源管理 |
| `Config` | `app/src` | 配置管理 |
| `ApkToolPlus` | `core/` | APK反编译/编译 |
| `TaskManager` | `lib.Utils/` | 异步任务管理 |
| `FileHelper` | `lib.Utils/` | 文件操作 |
| `LogUtils` | `lib.Utils/` | 日志输出 |
| `CmdUtils` | `lib.Utils/` | 命令行执行 |

---

## 模块速查

### 用户界面相关

```
查看UI代码
├─ app/src/com/linchaolong/apktoolplus/module/
│  ├─ apktool/          # APK反编译界面
│  ├─ jiagu/            # APK加固界面
│  ├─ apkinfoprinter/   # 信息查看界面
│  ├─ icon/             # 图标工具界面
│  ├─ settings/         # 设置界面
│  ├─ debug/            # 调试界面
│  └─ main/             # 主界面
├─ app/src/res/         # FXML布局文件
└─ app/src/css/         # 样式表
```

### 核心功能

```
处理APK文件
├─ lib.ApkParser/       # 解析APK结构
├─ lib.AXMLPrinter/     # 解析二进制XML
├─ app/core/ApkToolPlus.java
│  ├─ decompile()       # 反编译
│  ├─ recompile()       # 回编译
│  └─ sign()            # 签名
└─ app/core/Jad.java    # Java反编译

加固处理
├─ lib.JiaGu/           # 加固核心模块
├─ lib.JiaGu/jni/       # 原生加密代码
└─ app.Builder/         # 构建加固库
```

### 工具库

```
通用工具 (lib.Utils/src/com/linchaolong/apktoolplus/utils/)
├─ TaskManager          # ★★★ 异步任务管理
├─ FileHelper           # ★★★ 文件操作
├─ CmdUtils             # ★★ 命令执行
├─ ZipUtils             # ★ 压缩操作
├─ LogUtils             # ★ 日志记录
├─ IOUtils              # 输入输出
├─ StringUtils          # 字符串处理
├─ XmlFormatter         # XML格式化
├─ ClassUtils           # 类加载工具
├─ ReflectUtils         # 反射工具
├─ OSUtils              # 操作系统工具
├─ VersionUtils         # 版本管理
└─ javafx/              # JavaFX辅助工具
```

---

## 常见代码片段

### 1. 启动异步任务

```java
// 添加任务到队列
TaskManager.get().add(new Task("任务名") {
    @Override
    public void execute() throws Exception {
        // 后台执行的代码
        doSomethingHeavy();
    }

    @Override
    public void onSuccess() {
        // 成功回调（主线程）
        updateUI();
    }

    @Override
    public void onFailed() {
        // 失败回调（主线程）
        showError();
    }
});
```

### 2. 执行命令行

```java
// 执行外部命令
String output = CmdUtils.execCmd("apktool d myapp.apk");

// 或者使用回调
CmdUtils.execCmdAsync(
    "apktool d myapp.apk",
    new CmdCallback() {
        @Override
        public void onSuccess(String output) {
            LogUtils.d(TAG, output);
        }

        @Override
        public void onError(String error) {
            LogUtils.e(TAG, error);
        }
    }
);
```

### 3. 文件操作

```java
// 检查文件存在
if (FileHelper.exists(file)) {
    // ...
}

// 拷贝文件
FileHelper.copyFile(srcFile, dstFile);

// 删除文件或目录
FileHelper.delete(file);

// 列出目录下的文件
File[] files = FileHelper.listFiles(dir);
```

### 4. 日志记录

```java
LogUtils.d(TAG, "Debug message");      // 调试
LogUtils.i(TAG, "Info message");       // 信息
LogUtils.w(TAG, "Warning message");    // 警告
LogUtils.e(TAG, "Error message");      // 错误
LogUtils.e(TAG, "Error", exception);   // 带异常
```

### 5. UI操作

```java
// 显示提示
Toast.show(root, "操作成功");

// 显示对话框
Global.dialog(
    "确认删除？",
    new Callback<Integer>() {
        @Override
        public void callback(Integer button) {
            if (button == DialogPlus.YES) {
                delete();
            }
        }
    },
    null
);

// 文件选择
new FileSelecter().select(root, new Callback<File>() {
    @Override
    public void callback(File file) {
        processFile(file);
    }
});
```

### 6. 获取配置

```java
// 获取配置值
String outputDir = Config.get(Config.kAppOutputDir, "");

// 设置配置值
Config.set(Config.kAppOutputDir, newDir);

// 保存配置
Config.save();
```

---

## 文件系统布局

### 应用目录结构

```
用户主目录/
├─ .ApkToolPlus/                   # 应用配置目录
│  ├─ config.properties            # 配置文件
│  ├─ logs/                        # 日志目录
│  │  └─ apkplus.log              # 日志文件
│  ├─ temp/                        # 临时文件目录
│  │  ├─ apktool/                 # ApkTool缓存
│  │  │  └─ apktool.jar
│  │  └─ ...
│  └─ output/                      # 应用输出目录 (默认)
│     ├─ decompile_*               # 反编译结果
│     ├─ recompile_*               # 回编译结果
│     └─ ...
└─ [自定义输出目录]/               # 用户指定的输出目录
```

### 项目源码结构

```
/home/engine/project/
├─ app/                            # ★ 主应用模块
│  └─ src/com/linchaolong/
│     └─ apktoolplus/
│        ├─ Main.java              # 入口
│        ├─ Config.java            # 配置
│        ├─ core/                  # 核心
│        ├─ module/                # 功能模块
│        ├─ ui/                    # UI工具
│        └─ utils/                 # 应用工具
│
├─ lib.Utils/                      # ★★ 通用工具库 (高度使用)
│  └─ src/com/linchaolong/
│     └─ apktoolplus/utils/
│
├─ lib.ApkParser/                  # APK解析库
├─ lib.AXMLPrinter/                # XML解析库
├─ lib.JiaGu/                      # APK加固库
├─ lib.JBE/                        # 字节码编辑器
├─ lib.Jad/                        # Java反编译工具
├─ lib.Proguard/                   # 代码混淆工具
├─ lib.Res/                        # 资源库
├─ app.Builder/                    # 构建工具
├─ framework/                      # Android框架
└─ doc/                            # 文档
```

---

## 构建和运行

### 开发环境运行

```bash
# 1. 使用IntelliJ IDEA
直接Run -> app/src/com/linchaolong/apktoolplus/Main

# 或者在命令行
javac -d out src/com/linchaolong/apktoolplus/Main.java
java -cp out com.linchaolong.apktoolplus.Main
```

### 打包发布

```bash
# 1. 在IDEA中
Build -> Artifacts -> ApkToolPlus -> Build

# 2. 输出位置
out/artifacts/ApkToolPlus/ApkToolPlus.jar

# 3. 运行打包后的JAR
java -jar ApkToolPlus.jar

# 或双击jar文件 (需要配置关联)
```

### 构建APK加固库

```bash
# 运行UpdateJiaGu类
java -cp app.Builder/out com.linchaolong.apktoolplus.builder.UpdateJiaGu

# 或在IDEA中运行
Run -> app.Builder/src/UpdateJiaGu
```

---

## 配置文件说明

### config.properties

位置: `~/.ApkToolPlus/config.properties`

常见配置项:

```properties
# 应用输出目录
appOutputDir=/path/to/output

# 日志级别 (DEBUG, INFO, WARN, ERROR)
logLevel=INFO

# 是否输出到日志文件
isLogOutputFile=true

# 上次打开的页面索引
lastPageIndex=0

# Keystore配置
keystorePath=/path/to/keystore.jks
keystorePassword=password
keystoreAlias=alias
```

---

## 常见问题排查

### 问题1: ApkTool找不到

**症状**: 执行反编译时出错 "apktool not found"

**解决**:
```java
// AppManager.initApkTool() 会自动处理
// 如果问题持续，检查:
// 1. lib.Res/src/apktool/apktool.jar 是否存在
// 2. 临时目录是否有写权限
// 3. 查看日志文件获取详细信息
```

### 问题2: 任务无法执行

**症状**: 任务添加后没有反应

**解决**:
```java
// 检查TaskManager是否初始化
TaskManager.get().add(task);  // 应该工作

// 查看日志
LogUtils.e(TAG, "任务执行错误");

// 检查异常
// 在Task的onFailed()中查看错误
```

### 问题3: 内存不足

**症状**: 处理大型APK时崩溃

**解决**:
```bash
# 增加JVM内存
java -Xmx2G -jar ApkToolPlus.jar

# 或在IDEA中配置VM options
-Xmx2G -Xms512M
```

### 问题4: 加固后APK启动失败

**症状**: "签名校验失败"

**解决**:
```
1. 检查keystore文件和密码配置
   Settings -> ApkTool Settings
   
2. 确保使用的keystore与加固配置一致

3. 检查原APK的签名是否完整
```

---

## 开发者常用命令

### 清理构建

```bash
# 清理IDEA编译输出
rm -rf out/

# 清理临时文件
rm -rf ~/.ApkToolPlus/temp/
```

### 查看日志

```bash
# 查看实时日志
tail -f ~/.ApkToolPlus/logs/apkplus.log

# 搜索错误
grep ERROR ~/.ApkToolPlus/logs/apkplus.log
```

### 重置配置

```bash
# 备份配置
cp ~/.ApkToolPlus/config.properties config.properties.bak

# 删除配置，应用启动时会重新创建
rm ~/.ApkToolPlus/config.properties
```

---

## 性能优化提示

### 1. 任务管理

```java
// ✓ 好的做法: 使用TaskManager
TaskManager.get().add(task);  // 自动线程管理

// ✗ 避免: 手动创建线程
new Thread(...).start();  // 容易导致问题
```

### 2. 大文件处理

```java
// ✓ 使用流处理
InputStream is = new FileInputStream(file);
// 分块读取

// ✗ 避免: 一次性读入内存
byte[] data = Files.readAllBytes(path);
```

### 3. UI更新

```java
// ✓ 后台线程中异步更新
Platform.runLater(() -> {
    updateUI();
});

// ✗ 避免: 在后台线程直接更新UI
updateUI();  // 会导致异常
```

---

## 扩展开发指南

### 添加新的功能模块

1. **创建Module类**
```java
package com.linchaolong.apktoolplus.module.newfeature;

public class NewFeatureActivity extends BaseActivity {
    @Override
    public void setup() {
        // 初始化界面
    }
}
```

2. **创建对应的View类**
```java
public class NewFeatureView {
    // UI相关代码
}
```

3. **在MainActivity中注册**
```java
pages.addPage(new NewFeatureActivity());
```

### 添加新的工具类

1. **在lib.Utils中创建**
```java
package com.linchaolong.apktoolplus.utils;

public class NewUtils {
    public static void doSomething() {
        // 实现
    }
}
```

2. **在其他地方使用**
```java
import com.linchaolong.apktoolplus.utils.NewUtils;

NewUtils.doSomething();
```

---

## 关键依赖库

### Java标准库

- `java.io.*` - 文件操作
- `java.lang.Process` - 命令执行
- `java.util.concurrent.*` - 线程管理
- `java.nio.file.*` - NIO文件操作

### JavaFX

- `javafx.application.Application` - 应用基类
- `javafx.fxml.FXMLLoader` - 布局加载
- `javafx.scene.*` - 场景和节点
- `javafx.stage.Stage` - 窗口

### 集成的外部工具

- **ApkTool** - APK反编译/编译
- **Jad** - Java反编译
- **ProGuard** - 代码混淆
- **JBE** - 字节码编辑
- **AXMLPrinter** - XML解析

---

## 最后检查清单

开发新功能前:

- [ ] 了解项目架构
- [ ] 查看相似功能的实现
- [ ] 使用TaskManager处理异步操作
- [ ] 使用LogUtils记录日志
- [ ] 使用FileHelper处理文件
- [ ] 在后台线程中执行耗时操作
- [ ] 使用Platform.runLater()更新UI
- [ ] 添加异常处理
- [ ] 在设置中添加相关配置项
- [ ] 编写测试用例

---

## 联系方式

- **原作者**: linchaolong
- **Email**: linchaolong.dev@gmail.com
- **项目地址**: https://github.com/linchaolong/ApkToolPlus
- **许可证**: 查看LICENSE文件

