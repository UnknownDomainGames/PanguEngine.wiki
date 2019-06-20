# 未知之域游戏开发者指南（第九版修订1版）

## 项目描述
本游戏为**开放式3D沙盒游戏**，游戏暂定名为"**UnknownDomain**"，中文暂定名为"**未知之域**"，所用语言及其版本为**Java 11**；所用渲染类库及其版本为**LWJGL 3**，**OpenGL 3.0**。

## 游戏概要
你不慎来到一片未知的大陆，那里充满了未知与危险。你需要收集材料制作工具，建造家园抵御敌人。深入漆黑的地底，登上险峻的高峰；建造巍峨的巨构，设计巧妙的机关；制作精美的装备，击败强大的敌人；创造有趣的事物，分享你的作品。只要你想，你就能在这个世界上做任何事情！

## 游戏大纲
玩家需要不断收集材料制作装备和建筑来提升自己，抵御强大的敌人的袭击，在世界的不同地方冒险。游戏没有终极目标，一切由玩家自由发挥。游戏中基本元素以方块为主，玩家可以使用方块自由的搭建建筑、机关。玩家可以将自己的作品分享给其他人。同时游戏还提供优秀的模组接口供玩家扩展游戏玩法。

## 版权声明
本项目所有源代码如无特殊说明，均以**LGPL**开源协议开源。

本项目所有艺术作品如无特殊说明，均以**CC BY-NC-ND 4.0**协议共享。

任何提交给本项目的所有资源（包括但不限于源代码、纹理、模型、音乐、文档等）不得存在版权纠纷。经本项目接受的所有资源，未经许可不得撤回提交的资源。

向本项目提供任何资源视为同意以上协议。

最终解释权归UnknownDomainGame组织所有。

Copyright © 2018-2019 UnknownDomainGame

## 补充介绍
1. 项目玩法受游戏《MineCraft》启发，与其相似。
2. 项目主要目标为提供一个**稳定、易用、扩展性强**的API。
3. 项目主要收入来源为**赞助**、**官方服务器盈利**、**广告收入**。
4. 项目将具有**宽松的用户政策**。
5. 项目将建立**统一的用户（包括玩家、创作者、服务器提供者）社区**，帮助并规范用户正确发展。
6. 项目将提供一个**高性能、异步、多线程**的游戏引擎。

## 源码仓库
[GitHub](https://github.com/UnknownDomainGame/UnknownDomain)

## 代码规范
有关该项目的代码规范请阅读以下文档：
- [Google Java 编程风格指南](http://www.hawstein.com/posts/google-java-style.html)
- [Clean Code（代码简洁之道）](https://pan.baidu.com/share/link?shareid=4048172583&uk=3675119384#list/path=%2FJava%E9%AB%98%E7%BA%A7)

本项目分为`Engine`和`GameContent`两部分，所有关于`Engine`的源代码均位于`unknowndomain.engine`包下，关于`GameContent`的源代码的位置未定。

此外仍需遵守以下规范：
1. 对于文件路径，**禁止**使用`File`，应使用`Path`或`URL`。
2. 当方法参数可能为`null`时，应添加`@javax.annotation.Nullable`注解。
3. 当方法返回值可能为`null`时，应使用`Optional`作为返回值。
4. 当方法参数、返回值不可能为`null`时，应添加`@javax.annotation.Nonnull`，并使用`Validate.notNull()`检查参数值。
5. 任何确认为线程安全的类或认为必须为线程安全的类需注解为`@ThreadSafe`。
6. 当方法使用JOML库的向量或矩阵类时，除非需要修改传入参数，否则应当使用其接口（即后带c的类型，如`Vector3fc`，`Matrix4fc`）作为传入类型

## 相关资料
- [OpenGL 3中文教程](https://learnopengl-cn.github.io/)
- [Lwjgl 3中文教程](http://lwjglbook-cn-translation.readthedocs.io/)
- [Java 7 并发编程指南中文版](http://ifeve.com/java-7-concurrency-cookbook/)
- [大话设计模式](https://pan.baidu.com/share/link?shareid=4048172583&uk=3675119384#list/path=%2FJava%E9%AB%98%E7%BA%A7)
- [ASM4使用指南](https://pan.baidu.com/share/link?shareid=4048172583&uk=3675119384#list/path=%2FJava%E9%AB%98%E7%BA%A7)
- [Netty权威指南](https://pan.baidu.com/share/link?shareid=4048172583&uk=3675119384#list/path=%2FJava%E9%AB%98%E7%BA%A7)
- [Effective Java](https://pan.baidu.com/share/link?shareid=4048172583&uk=3675119384#list/path=%2FJava%E9%AB%98%E7%BA%A7)
