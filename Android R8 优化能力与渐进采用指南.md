# Android R8 优化能力与渐进采用指南

> 本文基于 Google 官方 Android Developers 文档和 Google R8 官方源码整理。  
> 资料检索日期：2026-07-28。  
> 关键 Android 官方文档最近更新时间：2026-05-19 至 2026-07-15。

## 1. 文档目的

本文回答两个问题：

1. Android 的 R8 会优化哪些内容？
2. 已有项目应该如何逐步采用 R8 优化，降低一次性开启全部优化带来的风险？

本文中的结论分为两类：

- **对外能力**：Android Developers 文档明确说明的 R8 行为。
- **当前实现**：Google R8 主干源码中可以验证的优化器模块。源码中存在某个模块，不代表它会在每个 R8 版本或每次构建中执行。

R8 的实际优化结果由 Android Gradle Plugin（AGP）和 R8 版本、full/compat mode、keep rules、程序结构、反射和 JNI 使用情况以及构建配置共同决定。[Android 官方 R8 概览](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#overview)

## 2. R8 的定位

R8 不只是一个名称混淆工具。R8 官方仓库将其定义为以缩减程序体积为重点的全程序优化编译器，它读取 Java 字节码，并可输出优化后的 DEX。[R8 官方 README](https://r8.googlesource.com/r8/+/refs/heads/main/README.md)

从 Android 应用开发者能够观察到的结果看，R8 主要包括以下四类能力：

| 类别 | 作用 | Google 官方依据 |
| --- | --- | --- |
| 代码缩减 | 分析程序入口和引用关系，删除不可达代码 | [Code shrinking](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#overview) |
| 代码逻辑优化 | 重写代码以降低运行时开销，官方明确举例包括方法内联和类合并 | [Logical optimizations](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#overview) |
| 混淆/标识符压缩 | 缩短类、字段和方法名称，减少 DEX 体积 | [Obfuscation](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#overview) |
| 资源缩减 | 删除不可达资源；新版能够联合分析代码与资源的引用关系 | [Optimized resource shrinking](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#optimize-resource-shrinking) |

## 3. R8 会优化哪些内容

### 3.1 删除不可达的类、字段和方法

R8 从应用入口开始建立引用图。入口包括 Manifest 中声明的 `Activity`、`Service` 等组件。应用代码和依赖库中没有从入口到达的代码可以被删除。[Code shrinking](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#overview)

R8 的修改范围包括类、字段和方法的删除、移动与重命名。如果动态使用没有通过代码引用或 keep rule 表达，R8 可能认为对应代码不可达。[About keep rules](https://developer.android.com/topic/performance/app-optimization/keep-rules-overview)

代码缩减包含两个层次：

- **Tree shaking**：删除整个不可达类、字段或方法。
- **方法内部死代码消除**：继续删除存活方法中的无效指令、无用 Phi、冗余基本块和不再需要的异常处理器。该过程可以在 Google R8 源码的 [`DeadCodeRemover`](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/DeadCodeRemover.java) 中验证。

### 3.2 方法内联

方法内联会用被调用方法的方法体替换调用位置。Android 官方说明，这可以消除函数调用开销，并让 R8 继续执行其他优化。[Method inlining](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#overview)

当前实现位于 Google R8 官方源码的 [`Inliner.java`](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/Inliner.java)。

### 3.3 类合并与类内联

Android 官方文档说明，R8 会将符合条件的一组类或接口合并为一个类，以减少应用中的类数量、降低内存压力并改善启动速度。[Class merging](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#overview)

R8 官方源码中可以验证以下实现：

- [水平类合并](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/horizontalclassmerging/)
- [垂直类合并](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/verticalclassmerging/)
- [类内联](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/classinliner/)

类是否能够合并或内联取决于继承关系、访问权限、动态使用和 keep rules 等条件，因此不能认为所有类都会执行这些优化。[Keep rules best practices](https://developer.android.com/topic/performance/app-optimization/keep-rules-best-practices)

### 3.4 调用去虚拟化

R8 会尝试把能够确定具体目标的接口调用或虚调用改写为更具体的调用目标。这种改写还可能为后续方法内联创造条件。

该算法及其适用条件直接写在 Google R8 官方源码 [`Devirtualizer.java`](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/Devirtualizer.java) 的实现注释中。

### 3.5 常量、数据流和局部指令优化

当前 R8 主干源码可以验证以下优化器模块：

- [常量规范化](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/ConstantCanonicalizer.java)
- [成员值传播](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/membervaluepropagation/)
- [冗余加载和存储消除](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/RedundantLoadAndStoreElimination.java)
- [窥孔优化](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/peepholes/)
- 分支简化和无效控制流删除；[`DeadCodeRemover`](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/DeadCodeRemover.java) 会调用 `BranchSimplifier`。

以上清单表示当前主干源码包含相应实现，不是 Google 对所有版本和所有构建作出的固定执行承诺。

### 3.6 枚举拆箱

R8 官方源码包含枚举候选分析、枚举拆箱和相关代码改写模块。[Enum unboxing source](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/enums/)

需要区分的是，当前源码中的普通 Number unboxing 由测试开关 `appView.testing().enableNumberUnboxer` 控制，因此不能把它表述为所有生产构建的默认优化。[`NumberUnboxer.java`](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/numberunboxer/NumberUnboxer.java)

### 3.7 部分反射调用改写

当类型、可访问性和类初始化语义能够确定时，R8 会尝试把部分 `getClass()` 和 `Class.forName()` 调用改写为 `const-class`。[`ReflectionOptimizer.java`](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/ReflectionOptimizer.java)

这不代表 R8 能够自动理解所有反射。通过字符串查找的反射调用以及 JNI 调用通常无法从静态代码引用图中识别，需要开发者提供准确的 keep rules。[Common scenarios that require keep rules](https://developer.android.com/topic/performance/app-optimization/keep-rules-overview#common-scenarios)

### 3.8 名称缩短、类重打包和访问权限调整

R8 会缩短类、字段和方法名称以减少 DEX 体积。[Obfuscation](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#overview)

R8 还提供以下全局优化：

- `-repackageclasses`：把类移动到单一包或默认包，减少 DEX 中重复的包名前缀；AGP 9.1 起应用默认启用。
- `-allowaccessmodification`：允许 R8 扩大类、字段和方法的可见性，以执行更多优化；AGP 8.2 起在 R8 full optimization 中默认启用。
- `-processkotlinnullchecks`：处理 Kotlin Intrinsics null check；AGP 9.0 起支持，R8 默认使用 `remove_message`。

这些行为和版本条件均来自 [Global options for additional optimization](https://developer.android.com/topic/performance/app-optimization/global-options#global-options)。

### 3.9 代码与资源联合缩减

AGP 8.12 引入 optimized resource shrinking。在此之前，AAPT2 生成的 keep rules 会使代码和资源缩减相对独立，可能保留彼此引用但实际上不可达的代码或资源。[Optimized resource shrinking](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#optimize-resource-shrinking)

新的处理流程把资源视为程序引用图的一部分。当一组代码或资源都不可达，并且没有被 keep rule 保护时，它们可以一起删除。AGP 9.0 起，在开启资源缩减后默认应用 optimized resource shrinking。[AGP and R8 behavior changes](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#agp-r8-behavior-changes)

### 3.10 DEX 布局优化

配合 Startup Profile，构建系统可以改善启动路径中的类和方法在 APK DEX 文件中的布局。官方要求开启 R8；DEX layout optimization 从 AGP 8.3 起默认启用。[Create Startup Profiles](https://developer.android.com/topic/performance/startupprofiles/dex-layout-optimizations)

因此，DEX 启动布局优化需要 Startup Profile 等输入，不能简单理解为只要打开 R8 就一定获得完整的启动布局优化。

### 3.11 优化能力的作用与主要收益汇总

下表集中说明每项优化能力解决的问题及其主要作用。表中的“主要收益”表示该优化直接针对的目标，不代表每个应用都能获得相同幅度的结果；实际收益必须通过优化前后 Benchmark 和 Release 构建测试确认。[Test the optimization](https://developer.android.com/topic/performance/app-optimization/test-the-optimization)

| 优化能力 | 具体作用 | 主要收益与依据 |
| --- | --- | --- |
| 代码缩减 / Tree shaking | 从 Manifest 组件等入口建立引用图，删除不可达的类、字段和方法 | 直接减少 DEX 和 APK/AAB 体积，也可能减少类加载和安装成本。[Code shrinking](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#overview) |
| 方法内部死代码消除 | 删除没有结果使用者的指令、无效 Phi、冗余基本块和无用异常处理器 | 减少最终指令数量，并为后续控制流优化创造条件。[`DeadCodeRemover.java`](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/DeadCodeRemover.java) |
| 方法内联 | 把被调用方法的方法体放入调用位置 | 消除部分方法调用开销，并暴露更多上下文，使后续优化成为可能。[Method inlining](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#overview) |
| 类合并 | 将符合条件的类或接口合并 | 减少类数量和相关 DEX 元数据；Google 指出可降低内存压力并改善启动速度。[Class merging](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#overview) |
| 类内联 | 将符合安全条件、局部使用的类结构和行为并入使用位置 | 可以消除部分对象或类结构开销；是否执行取决于逃逸、继承和 keep 条件。[Class inliner source](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/classinliner/) |
| 调用去虚拟化 | 将能够确定目标的接口调用或虚调用改写到更具体的调用目标 | 使调用关系更明确，并可能进一步触发方法内联。[`Devirtualizer.java`](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/Devirtualizer.java) |
| 常量规范化 | 将方法中可复用的相同常量统一到规范形式 | 减少重复常量定义并简化后续数据流分析；实际体积收益取决于代码结构。[`ConstantCanonicalizer.java`](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/ConstantCanonicalizer.java) |
| 成员值传播 | 将已知的字段值和方法返回值等信息传播到使用位置 | 使部分条件能够进一步化简，并为无效分支和不可达代码删除提供条件。[Member value propagation source](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/membervaluepropagation/) |
| 冗余加载和存储消除 | 删除可以证明重复或没有必要的字段、数组加载和存储 | 减少 DEX 指令和不必要的内存访问。[`RedundantLoadAndStoreElimination.java`](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/RedundantLoadAndStoreElimination.java) |
| 窥孔优化 | 在较小的局部指令窗口内识别并改写冗余指令模式 | 减少局部冗余指令并简化生成的 DEX。[Peephole optimizer source](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/peepholes/) |
| 枚举拆箱 | 对满足条件的 enum 进行候选分析和拆箱改写 | 减少部分 enum 对象、类结构和相关方法调用开销；只有满足安全条件的 enum 才能执行。[Enum unboxing source](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/enums/) |
| 部分反射调用改写 | 在语义安全时，将部分 `getClass()`、`Class.forName()` 改写为 `const-class` | 避免部分运行时反射调用，并使类型信息能够被后续优化继续利用。[`ReflectionOptimizer.java`](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/ReflectionOptimizer.java) |
| 标识符压缩 / 混淆 | 缩短类、字段和方法名称 | 主要用于减少 DEX 中名称字符串占用。[Obfuscation](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#overview) |
| 类重打包 | 将类移动到单一包或默认包，减少完整包名前缀 | 进一步压缩 DEX；AGP 9.1 起应用默认启用。[Global options](https://developer.android.com/topic/performance/app-optimization/global-options#global-options) |
| 访问权限调整 | 允许扩大类、字段或方法的可见性 | 减少访问边界对编译器的限制，使更多跨类优化成为可能。[Global options](https://developer.android.com/topic/performance/app-optimization/global-options#global-options) |
| Kotlin null check 处理 | 删除 Kotlin Intrinsics null check 的错误消息，或在显式配置下删除检查 | 减少检查相关代码；默认 `remove_message` 保留检查效果但移除错误消息。AGP 9.0 起支持。[Global options](https://developer.android.com/topic/performance/app-optimization/global-options#global-options) |
| 资源缩减 | 删除未被引用的布局、图片、字符串等资源 | 直接减少 APK/AAB 和下载体积。[R8 optimization overview](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#overview) |
| 代码与资源联合缩减 | 将代码和资源放入同一个引用图，删除彼此引用但整体不可达的代码与资源 | 相比旧的独立缩减流程，可以发现更多实际不可达内容。AGP 9.0 起在开启资源缩减时默认应用。[Optimized resource shrinking](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#optimize-resource-shrinking) |
| DEX 布局优化 | 根据 Startup Profile 改善启动路径中的类和方法在 DEX 中的排列 | 改善启动代码布局。Google 文档称，配合 Startup Profile，启动通常比仅使用 Baseline Profile 快 15% 至 30%。[Create Startup Profiles](https://developer.android.com/topic/performance/startupprofiles/dex-layout-optimizations) |

按主要收益可以进一步归纳为：

- **主要减少体积**：Tree shaking、标识符压缩、类重打包、资源缩减和类合并。
- **主要改善运行效率**：方法内联、去虚拟化、值传播、冗余加载和存储消除以及部分反射调用改写。
- **同时影响体积和运行效率**：类内联、枚举拆箱、死代码消除以及代码与资源联合缩减。
- **主要改善启动布局**：Startup Profile 驱动的 DEX 布局优化。

以上分类用于说明每项优化的主要目标。Google 对 R8 的整体用户收益描述包括更快的启动、更低的内存使用、改善渲染和运行性能以及更少的 ANR，但单项优化的实际贡献需要通过应用自身的 Benchmark 和监控确定。[Enable app optimization with R8](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization)

## 4. 采用前的版本和配置边界

### 4.1 Full mode

R8 full mode 从 AGP 8.0 起默认启用，能够执行更强的优化。迁移期间可以临时使用 compatibility mode，但最终应回到 full mode，以获得更完整的体积和性能收益。[Use R8 in full mode](https://developer.android.com/topic/performance/app-optimization/full-mode)

### 4.2 默认优化规则文件

旧项目可能仍然使用 `proguard-android.txt`。该文件包含阻止多数代码优化的旧配置，Google 要求迁移到 `proguard-android-optimize.txt`。[About keep rules](https://developer.android.com/topic/performance/app-optimization/keep-rules-overview)

### 4.3 AGP 9.3 以下的启用配置

对于使用旧 DSL 的项目，Google 推荐同时开启代码和资源优化：[Enable optimization](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#legacy-optimization-dsl)

```kotlin
android {
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true

            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}
```

### 4.4 AGP 9.3 及以上

AGP 9.3 的新 DSL 使用 `optimization.enable = true` 同时开启代码和资源优化，并默认包含等价于 `proguard-android-optimize.txt` 的 Android 平台规则。[Enable optimization](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#optimization-dsl)

Kotlin DSL（`build.gradle.kts`）：

```kotlin
android {
    buildTypes {
        release {
            optimization {
                // 同时开启代码优化和资源优化。
                enable = true
            }
        }
    }
}
```

Groovy DSL（`build.gradle`）：

```groovy
android {
    buildTypes {
        release {
            optimization {
                // 同时开启代码优化和资源优化。
                enable = true
            }
        }
    }
}
```

使用新 DSL 时，自定义 keep rules 应写入 `src/<variant>/keepRules` 目录中以 `.keep` 结尾的文件。例如：

```text
app/
└── src/
    ├── main/
    │   └── keepRules/
    │       └── custom-rules.keep
    └── release/
        └── keepRules/
            └── release-rules.keep
```

- `src/main/keepRules/custom-rules.keep`：应用到所有包含 `main` source set 的变体。
- `src/release/keepRules/release-rules.keep`：只应用到 `release` 变体。
- 新 DSL 默认包含 Android 平台 keep rules，一般不需要再显式调用 `getDefaultProguardFile("proguard-android-optimize.txt")`。
- AGP 9.3 仍支持旧 DSL；以上配置只演示新的 `optimization` DSL。

keep rule 文件示例：

```proguard
# 该类由名称反射构造，因此保留类名和无参构造方法，同时允许方法体优化。
-keep,allowoptimization class com.example.reflection.JsonModel {
    public <init>();
}
```

新 DSL、`.keep` 文件位置和默认 Android 平台规则均来自 [Enable app optimization with R8](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#optimization-dsl) 和 [About keep rules](https://developer.android.com/topic/performance/app-optimization/keep-rules-overview#optimization-dsl)。

## 5. 渐进采用前先建立基线

在改变 R8 配置前，应先完成以下准备：

1. 对未优化版本执行 Benchmark，记录应用体积、启动时间和关键性能指标。
2. 列出必须验证的关键用户旅程（Critical User Journeys，CUJ），例如启动、登录、支付、深链、序列化和数据库迁移。
3. 保留一份未优化的 Release APK/AAB，用于对比体积和行为。
4. 确保 Release 构建能够被自动化测试覆盖。

Google 要求通过优化前后的 Benchmark 衡量性能收益，并建议使用 UI Automator 验证 Release 构建中的 CUJ。[Test the optimization](https://developer.android.com/topic/performance/app-optimization/test-the-optimization)

## 6. 路径一：逐项开启优化

该路径适用于已经启用 R8 的项目，也适用于不满足 `packageScope` 条件的项目。

### 阶段 1：代码侧先只采用 Tree Shaking

在启用 R8 后，在 `proguard-rules.pro` 中临时加入：

```proguard
-dontobfuscate
-dontoptimize
```

此时：

- 代码缩减仍然启用，可以删除不可达代码。
- 标识符混淆暂时关闭，堆栈更容易阅读。
- 方法内联等代码改写暂时关闭。

Google 推荐先处理 tree shaking，因为这是最直接的优化类型。[Enable tree shaking only](https://developer.android.com/topic/performance/app-optimization/adopt-optimizations-incrementally#tree-shaking-only)

`-dontobfuscate` 和 `-dontoptimize` 只能作为迁移阶段的临时配置。Google 明确不建议将其长期保留在正式生产配置中，因为它们会大幅限制 R8 的优化能力。[Enable tree shaking only](https://developer.android.com/topic/performance/app-optimization/adopt-optimizations-incrementally#tree-shaking-only)

完成该阶段后，应运行全部 Release CUJ，重点检查反射、JNI、序列化、动态加载、XML 回调和第三方 SDK。

### 阶段 2：必要时暂时使用 Compatibility Mode

大型项目首次迁移时，如果 full mode 暴露的问题过多，可以临时添加：

```properties
android.enableR8.fullMode=false
```

Compatibility mode 会限制部分激进优化，但体积和性能收益也低于 full mode。它只能作为过渡措施。[Use compat mode](https://developer.android.com/topic/performance/app-optimization/adopt-optimizations-incrementally#use-compat)

### 阶段 3：只隔离出问题的包

如果某个使用反射、序列化或 JNI 的区域出现问题，不应关闭整个应用的 R8。Google 建议临时使用包级 keep rule 隔离问题区域：[Limit the optimization scope](https://developer.android.com/topic/performance/app-optimization/adopt-optimizations-incrementally#limit-optimization)

```proguard
-keep class com.example.app.json.** { *; }
-keep class com.some.library.** { *; }
```

包级 keep rule 是临时绕过措施，不是最终配置。Google 明确警告不要使用以下全应用规则：

```proguard
-keep **
-keep class com.example.app.** { *; }
```

这种规则会阻止大范围优化，使项目承担 R8 构建成本，却几乎得不到优化收益。[Use package-wide keep rules](https://developer.android.com/topic/performance/app-optimization/adopt-optimizations-incrementally#use-package-wide)

### 阶段 4：逐渐收紧 Keep Rules

应用稳定后，应逐条处理临时包级规则：

- 替换为只保留具体类、字段或方法的规则。
- 按基类、接口或运行时注解限制匹配范围。
- 移除不再需要的反射，优先使用代码生成方案。
- 更新或替换没有提供正确 consumer rules 的依赖库。
- 删除不再需要的包级 keep rule。

Google 要求在应用稳定后回到有问题的包，将包级规则替换为有针对性的规则，或者消除产生 keep 需求的反射和依赖。[Remove package-wide keep rules](https://developer.android.com/topic/performance/app-optimization/adopt-optimizations-incrementally#remove-package-wide)

### 阶段 5：开启混淆、代码改写和 Full Mode

确认 tree shaking 和 keep rules 稳定后，删除以下临时限制：

```proguard
# 删除
-dontobfuscate
-dontoptimize
```

```properties
# 删除
android.enableR8.fullMode=false
```

删除后将重新启用：

- 标识符混淆。
- 方法内联、类合并等代码改写。
- R8 full mode。

这是 Google 官方给出的最终迁移方向。[Enable the rest of the optimizations](https://developer.android.com/topic/performance/app-optimization/adopt-optimizations-incrementally#enable-rest)

工程上可以将删除动作拆成独立阶段，每个阶段都重新执行 Benchmark、Release CUJ 和崩溃检查，以便准确定位是哪一类优化暴露了问题。Google 要求每次更新优化范围后全面测试应用。[Test the optimization](https://developer.android.com/topic/performance/app-optimization/test-the-optimization)

### 阶段 6：灰度发布并监控

Google 对生产阶段的要求包括：

- 通过 Google Play staged rollout 灰度发布。
- 通过 Android vitals 或 Google Play Developer Reporting API 监控指标。
- 重点检查新增崩溃、ANR 以及 keep rules 导致的回归。

依据：[Test the optimization](https://developer.android.com/topic/performance/app-optimization/test-the-optimization)

## 7. 路径二：使用 `packageScope` 渐进扩大优化范围

`packageScope` 是 Google 提供的实验性渐进启用方式，只适用于：

- 应用尚未使用 R8。
- AGP 9.0 或更高版本。
- R8 使用 full mode，而不是 compatibility mode。
- 项目能够接受实验性功能。

如果应用已经使用 R8，Google 明确不推荐引入 `packageScope`，因为它在应用体积和性能方面属于次优配置。此时应改进 keep rules，或从 compatibility mode 迁移到 full mode。[Consider whether to use packageScope](https://developer.android.com/topic/performance/app-optimization/optimize-specified-packages#consider-whether-to-use)

### 阶段 1：启用渐进支持

在 `gradle.properties` 中添加：

```properties
android.r8.gradual.support=true
```

该配置来自 [Enable support for using R8 with packageScope](https://developer.android.com/topic/performance/app-optimization/optimize-specified-packages#enable-support)。

### 阶段 2：从 AndroidX 和 Kotlin 开始

```kotlin
android {
    buildTypes {
        release {
            optimization {
                enable = true
                packageScope = setOf(
                    "androidx.**",
                    "kotlin.**",
                    "kotlinx.**"
                )
            }
        }
    }
}
```

Google 推荐首先选择 AndroidX、Kotlin 和 Kotlinx，因为这些库稳定且已经针对 R8 兼容性进行了配置。[Choose libraries to optimize](https://developer.android.com/topic/performance/app-optimization/optimize-specified-packages#choose-libraries)

### 阶段 3：逐步增加依赖包

Google 给出的扩展原则是：

1. 优先选择稳定且较少使用反射、序列化和 JNI 的依赖。
2. 可考虑 `com.google.**`、`okhttp3.**` 和 `okio.**` 等候选包。
3. 使用 APK Analyzer 分析未启用 R8 的 Release APK/AAB，优先处理 DEX 中体积最大的包。
4. 每增加一个包前缀，都完整执行测试并解决行为回归。

依据：[Transition from optimizing specified packages to optimizing your entire app](https://developer.android.com/topic/performance/app-optimization/optimize-specified-packages#transition-optimizing)

### 阶段 4：最后加入应用代码

依赖库稳定后，再将应用自身包加入 `packageScope`。如果应用大量使用反射，可以暂时为必要区域添加包级 keep rules，然后逐渐收紧规则。[Transition to optimizing your entire app](https://developer.android.com/topic/performance/app-optimization/optimize-specified-packages#transition-optimizing)

### 阶段 5：移除 `packageScope`

当大部分依赖和应用代码已经纳入 `packageScope`，并且应用保持稳定后，删除 `packageScope`，让 R8 以 full mode 优化整个应用。[Move to using R8 in your entire app](https://developer.android.com/topic/performance/app-optimization/optimize-specified-packages#transition-optimizing)

## 8. 推荐的完整迁移顺序

对于大多数已经存在的项目，推荐使用路径一：

```text
建立性能和行为基线
  -> 在 Release 构建启用 R8
  -> 代码侧先只保留 Tree Shaking
  -> 必要时临时使用 Compatibility Mode
  -> 用包级 Keep Rules 隔离问题区域
  -> 将包级规则收紧为精确规则
  -> 开启标识符混淆
  -> 开启代码改写
  -> 恢复 Full Mode
  -> 开启并验证资源联合缩减
  -> 使用 Startup Profile 验证 DEX 布局优化
  -> 灰度发布并监控 Android vitals
```

对于尚未启用 R8 且使用 AGP 9.0+ 的项目，可以选择：

```text
建立基线
  -> 启用 packageScope
  -> AndroidX/Kotlin/Kotlinx
  -> 稳定依赖库
  -> 大体积依赖包
  -> 应用自身包
  -> 收紧 Keep Rules
  -> 删除 packageScope
  -> 全应用 Full Mode
  -> 灰度发布并监控
```

## 9. 验证清单

每一个迁移阶段都应至少验证：

- Release APK/AAB 能正常安装和启动。
- 所有关键用户旅程正常运行。
- 反射、序列化、JNI 和动态加载路径正常。
- 深链、通知入口和后台组件正常。
- 崩溃堆栈可以使用 `mapping.txt` 正确 retrace。
- 优化前后 APK/AAB 体积有记录。
- 优化前后性能使用相同 Benchmark 比较。
- 灰度发布期间持续观察崩溃、ANR 和 Android vitals。

本地 Benchmark、CUJ 测试、生产指标监控和 staged rollout 均来自 Google 的 [Test the optimization](https://developer.android.com/topic/performance/app-optimization/test-the-optimization) 指南。反射和 JNI 风险来自 [Common scenarios that require keep rules](https://developer.android.com/topic/performance/app-optimization/keep-rules-overview#common-scenarios)。

## 10. 结论

R8 优化覆盖整个应用和依赖库中的代码可达性、类与方法结构、调用关系、控制流、数据流、标识符、部分元数据、资源引用关系，以及有条件的 DEX 布局。

Google 没有提供一份“所有版本、每次构建都会执行”的固定优化 pass 清单。开发者可以确认 R8 具备哪些对外能力，也可以从官方源码确认当前实现中包含哪些优化器，但不能据此假设每个优化器都会在自己的构建中触发。

采用 R8 时，最稳妥的官方路径不是长期关闭优化，而是先限制优化类型或范围，逐步修正 keep rules，最终移除临时限制，回到全应用 full-mode 优化。[Adopt optimizations incrementally](https://developer.android.com/topic/performance/app-optimization/adopt-optimizations-incrementally)

## 11. Google 官方资料

### Android Developers

1. [Enable app optimization with R8](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization)
2. [Adopt optimizations incrementally](https://developer.android.com/topic/performance/app-optimization/adopt-optimizations-incrementally)
3. [Optimize specified packages with packageScope](https://developer.android.com/topic/performance/app-optimization/optimize-specified-packages)
4. [Use R8 in full mode](https://developer.android.com/topic/performance/app-optimization/full-mode)
5. [About keep rules](https://developer.android.com/topic/performance/app-optimization/keep-rules-overview)
6. [Global options](https://developer.android.com/topic/performance/app-optimization/global-options)
7. [Keep rules best practices](https://developer.android.com/topic/performance/app-optimization/keep-rules-best-practices)
8. [Test the optimization](https://developer.android.com/topic/performance/app-optimization/test-the-optimization)
9. [Create Startup Profiles](https://developer.android.com/topic/performance/startupprofiles/dex-layout-optimizations)

### Google R8 官方源码

1. [R8 repository and README](https://r8.googlesource.com/r8/+/refs/heads/main/README.md)
2. [R8 IR optimizer source tree](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/ir/optimize/)
3. [Horizontal class merging](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/horizontalclassmerging/)
4. [Vertical class merging](https://r8.googlesource.com/r8/+/refs/heads/main/src/main/java/com/android/tools/r8/verticalclassmerging/)
5. [R8 compatibility FAQ](https://r8.googlesource.com/r8/+/refs/heads/main/compatibility-faq.md)
