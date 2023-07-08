

![Mixin Logo](https://raw.githubusercontent.com/SpongePowered/Mixin/master/docs/javadoc/resources/logo.png)

**Mixin** 是Java的一个trait/Mixin框架它使用 [ASM](https://asm.ow2.io/)，并通过一组可插入的内置或用户提供的服务与运行时类加载过程挂钩。
内置服务目前支持`Mojang`的`LegacyLauncher`系统，尽管这已经被cpw的`ModLauncher`所取代，后者具有更大的可扩展性，并且支持Java 8及更高版本。

### 英文文档

**Mixin**的英文文档可以在 [Wiki](https://github.com/SpongePowered/Mixin/wiki)中查看。

关于各个特性和注释的附加文档可以在 扩展的[Javadoc](http://jenkins.liteloader.com/job/Mixin/javadoc/)**中查看**。

其他帮助请使用使用频道 [`#mixin` on the Sponge Discord Server](https://discord.gg/tBcwxz2).

### 二进制文件

Mixin二进制文件可通过[Jenkins](https://jenkins.liteloader.com/view/Other/job/Mixin/)获得。并发布到以下maven存储库:

* https://repo.spongepowered.org/repository/maven-public/ - SNAPHOT和RELEASE版本
* https://files.minecraftforge.net/maven/ - 只有RELEASE版本

### 开发工具

Mixin提供了一个[注解处理器](https://github.com/SpongePowered/Mixin/wiki/Using-the-Mixin-Annotation-Processor)，用于处理混淆任务。它在编译时工作，为您的工具链生成混淆映射，以供应用。

如果使用Gradle 5或更高版本，注解处理器不再自动从`compile`配置中加载，而必须通过`annotationProcessor`配置显式指定。为此，Mixin提供了包含所有所需依赖项的“fat.jar”构件，通过`:processor`分类器进行标识。例如，如果您的构建使用依赖项`org.spongepowered:mixin:1.2.3`，那么您的`annotationProcessor`配置应指定依赖项`org.spongepowered:mixin:1.2.3:processor`。

如果您在[Minecraft Forge](https://minecraftforge.net/)项目中使用Mixin，则可以使用[MixinGradle](https://github.com/SpongePowered/MixinGradle)插件来简化Mixin注解处理器的配置。它提供了一个简单的语法来配置您的项目的Mixin AP，请参阅[MixinGradle README](https://github.com/SpongePowered/MixinGradle/blob/master/README.md)以了解如何配置MixinGradle。

### 与Eclipse集成

在使用Mixin进行开发时，您可以在Eclipse中使用Mixin注解处理器来提供上下文敏感的错误和警告，以帮助您更轻松地排查Mixin中的问题。操作如下：

1. 运行`gradle build`命令来导入mixin.jar包。
2. 打开Eclipse项目的属性，然后导航到`Java Compiler`-> `Annotation Processing` -> `Factory Path`  
3. 勾选`Enable project specific settings` 复选框
4. 点击`Add External JARs`按钮，然后选择带有后缀**-processor**的生成的mixin.jar文件（提示：应该在`Mixin/build/libs`目录下）
5. 在当前页面导航到上一级 `Java Compiler` -> `Annotation Processing`
6. 勾选 `Enable project specific settings` 复选框
7. 勾选 `Enable annotation processing` 复选框
8. 点击  `Processor options` 旁边的`New...`按钮
 * 将`键（Key）`设置为 **reobfSrgFile**
 * 将`值（Value）`设置为`mcp-srg.srg`文件的完全限定路径（映射文件的位置因平台而异，如果您不确定其位置，请点击下面的Discord链接进行查找）。
9. 点击应用这些改变.

### 与IDEA集成

通过由[DemonWav](https://github.com/demonwav)开发的[Minecraft Development for IntelliJ IDEA](https://plugins.jetbrains.com/idea/plugin/8327)插件，可以获得在IntelliJ IDEA中与**Mixin**一起使用的增强功能。

### Mixin中文wiki

#### Mixin介绍

按顺序阅读这些主题旨在提供对Mixin功能的概述，从基础知识开始逐步深入到更复杂的主题。建议您在开始使用Mixins之前阅读所有这些主题。

- [Mixin简介 - 理解Mixin架构](https://github.com/mc23101/FasterFoege/wiki/mixin%E6%95%99%E7%A8%8B1-%E7%90%86%E8%A7%A3Mixin%E6%9E%B6%E6%9E%84)
- [Mixin简介 - Mixin环境](https://github.com/mc23101/FasterFoege/wiki/mixin%E6%95%99%E7%A8%8B2-Mixin%E7%8E%AF%E5%A2%83)
- [Mixin简介 - Mixin中的混淆](https://github.com/mc23101/FasterFoege/wiki/mixin%E6%95%99%E7%A8%8B3-Mixin%E4%B8%AD%E7%9A%84%E6%B7%B7%E6%B7%86)
- [Mixin简介 - 解决方法签名冲突](https://github.com/mc23101/FasterFoege/wiki/mixin%E6%95%99%E7%A8%8B4-%E8%A7%A3%E5%86%B3%E6%96%B9%E6%B3%95%E7%AD%BE%E5%90%8D%E5%86%B2%E7%AA%81)
- [Mixin简介 - 覆盖方法](https://github.com/mc23101/FasterFoege/wiki/mixin%E6%95%99%E7%A8%8B5-%E8%A6%86%E7%9B%96%E6%96%B9%E6%B3%95)