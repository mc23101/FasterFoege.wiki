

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

### 工具

Mixin提供了一个[注解处理器](https://github.com/SpongePowered/Mixin/wiki/Using-the-Mixin-Annotation-Processor)，用于处理混淆任务。它在编译时工作，为您的工具链生成混淆映射，以供应用。

如果使用Gradle 5或更高版本，注解处理器不再自动从`compile`配置中加载，而必须通过`annotationProcessor`配置显式指定。为此，Mixin提供了包含所有所需依赖项的“fat.jar”构件，通过`:processor`分类器进行标识。例如，如果您的构建使用依赖项`org.spongepowered:mixin:1.2.3`，那么您的`annotationProcessor`配置应指定依赖项`org.spongepowered:mixin:1.2.3:processor`。

如果您在[Minecraft Forge](https://minecraftforge.net/)项目中使用Mixin，则可以使用[MixinGradle](https://github.com/SpongePowered/MixinGradle)插件来简化Mixin注解处理器的配置。它提供了一个简单的语法来配置您的项目的Mixin AP，请参阅[MixinGradle README](https://github.com/SpongePowered/MixinGradle/blob/master/README.md)以了解如何配置MixinGradle。

### 与Eclipse集成

When developing using **Mixin**, you can use the **Mixin Annotation Processor**
within Eclipse to provide context-sensitive errors and warnings to help you more
easily troubleshoot your mixins. To do so:

1. Run the `gradle build` command to generate the mixin jar
2. Open the properties of your eclipse project and navigate to `Java Compiler`
    -> `Annotation Processing` -> `Factory Path`  
3. Check the `Enable project specific settings` checkbox
4. Click the `Add External JARs` button and select the generated mixin jar with
 the suffix **-processor** (hint: it should be in `Mixin/build/libs`)
5. Navigate up one level to `Java Compiler` -> `Annotation Processing`
6. Check the `Enable project specific settings` checkbox
7. Check the `Enable annotation processing` checkbox
8. Click the `New...` button next to the `Processor options` box
 * Set `Key` to **reobfSrgFile**
 * Set `Value` to the fully-qualified path to the `mcp-srg.srg` file (the
   location of the mapping file varies by platform, if you are unsure where to
   find it please follow the discord link below). 
9. Click `OK` to apply the changes

### 与IDEA集成

Enhanced functionality for working with **Mixin** in IntelliJ IDEA is available
via the [Minecraft Development for IntelliJ IDEA](https://plugins.jetbrains.com/idea/plugin/8327)
plugin developed by [DemonWav](https://github.com/demonwav).  

### Mixin中文wiki