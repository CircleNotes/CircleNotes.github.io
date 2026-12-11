---
title: PlayableGraph的结构设计以及合批并行计算
date: 2026-12-10 18:31:00
categories:
  - Unity动画
tags:
  - Unity
  - PlayableGraph
  - Animator
  - 动画系统
excerpt: 用运行时截图说明角色动画图如何混入特殊片段、替换状态机，以及多个 Animator 在一张图内并行求值的条件和限制。
---

## 安装 PlayableGraph Visualizer

Unity 的 PlayableGraph Visualizer 可以在运行时查看节点、连接和混合权重。文中的截图都来自这个工具。

1. 从官方 GitHub 仓库下载源码并解压。[Unity PlayableGraph Visualizer](https://github.com/Unity-Technologies/graph-visualizer)
2. 在 Unity 中打开 **Window → Package Manager**，从左上角的 **＋** 菜单选择 **Install package from disk**，选中解压目录下的 `package.json`。安装的包名是 `com.unity.playablegraph-visualizer`。
3. 打开 **Window → Analysis → PlayableGraph Visualizer**，进入 Play Mode，待动画图创建后在下拉列表中选中它。连线的明暗反映输入的混合权重。[Unity 官方手册](https://docs.unity.com/en-us/engine/6000.6/manual/animation-section/animation-mecanim/playables/examples/visualizer)

## 1. 角色动画图的结构

角色平时由状态机驱动，遇到临时动作时又需要淡入一段独立动画。我们在状态机和角色输出之间加了一级混合器，让这两路动画可以在输出前汇合。

### 1.1 常规播放

![常规动画图中，输出旁的 Animation Mixer 只有 Animator Controller 一路输入](/img/unity-playablegraph-batched-evaluation/regular-graph.png)

截图的输出在左侧。沿着最左侧的 `Animation Output` 向右找，第一个 `Animation Mixer` 就是外层混合器，绿色的 `Animator Controller` 接在它的 **输入 0**。状态机根据角色的参数推进各层状态，再把计算出的姿势经混合器送到绑定了角色 `Animator` 的输出。常规播放时，输入 0 的权重为 1，预留给特殊片段的 **输入 1** 为空。

### 1.2 混入特殊动画

![播放特殊动画时，独立的 Animation Clip 和 Animator Controller 一起接到外层 Animation Mixer](/img/unity-playablegraph-batched-evaluation/special-clip-graph.png)

对比两张图，变化在输出旁边。外层混合器多了一条直接连接到 `Animation Clip` 的支路，这就是特殊片段。播放时创建 `AnimationClipPlayable`，接到 **输入 1**。如果片段的权重是 `w`，状态机的权重就是 `1 - w`。例如，淡入到 `w = 0.3` 时，两路权重分别是 0.7 和 0.3。特殊片段淡出到 0 后，图会移除这个节点，恢复常规播放结构。

### 1.3 运行时更换状态机

外层混合器也提供了一个固定的状态机接入位置。需要换一份控制器时，用新的 `RuntimeAnimatorController` 创建 `AnimatorControllerPlayable`，把它换到 **输入 0**。连接成功后销毁旧节点，原来的 Mixer 和角色输出继续使用。同一套装配逻辑也可以接入 `AnimatorOverrideController`，复用基础状态机并替换它引用的动画片段。

常规图和特殊片段播放时的两种结构，也决定了后续的合批范围。未播放特殊片段且 `BatchId` 相同的角色可以放进同一张共享图，各自保有控制器实例和动画输出。下一部分会从这一点展开，说明如何用一次 `Evaluate` 推进一个批次。

## 2. 同一张 PlayableGraph 如何并行驱动多个角色

### 2.1 同一批里的角色可以有不同的参数

假设两个角色使用相同的跑步控制器，A 的 `Speed` 是 2，B 的 `Speed` 是 5。它们的动画分支结构一致，可以按同一种方式装配进一张 `PlayableGraph`。每个角色各有一个 `AnimatorControllerPlayable` 实例和一个绑定到自身 `Animator` 的输出。控制器资源可以共享，运行时的参数、状态和播放进度由各自的实例维护。

![批次 -9000 的运行时 PlayableGraph，图中可见三路独立的动画控制器与输出](/img/unity-playablegraph-batched-evaluation/shared-batch-graph.png)

*图 3　左上角选中的 `AnimatorJobParallel + -9000` 是一张批次图。画面可见三路角色分支，每路都有独立的控制器和动画输出。*

Visualizer 显示左上角当前选中的图。同一画面里的这三路输出都属于这一张 `PlayableGraph`。[Unity PlayableGraph Visualizer 文档](https://docs.unity.com/en-us/engine/6000.6/manual/animation-section/animation-mecanim/playables/examples/visualizer)

### 2.2 合批为什么能并行

手动推进时，先写入各角色的参数，再对共享图调用一次 `Evaluate(deltaTime)`。这次求值包含多个 Animator，Unity 可以把不同角色的状态机求值、动画采样和混合调度到工作线程。每路输出把算出的姿势送到对应的角色。[Unity Profiler 动画标记说明](https://docs.unity.com/en-us/engine/6000.6/manual/analysis/profiler/markers#animation-markers)

Unity 在 `Animator` 文档的性能说明中明确给出了这种做法。

> To manually control the execution and benefit from parallel evaluation, bundle together multiple Animators in a PlayableGraph and manually update the PlayableGraph.

[Unity 6.3 Animator 文档](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/animator#other-performance-considerations)

**拓扑一致便于统一装配。多个 Animator 在同一张图里接受一次手动求值，才是批内并行的依据。** 这样可以把逐角色的 `Evaluate` 调用收敛到每批一次，保留对时间步长的手动控制，同时让引擎有机会把动画工作分摊到多个 CPU 核心。

### 2.3 并行的限制

- **主线程仍要准备数据。** 分组、输出绑定和参数写入发生在引擎求值之前。批次过小或频繁换组时，这些开销会影响实际收益。
- **状态机回调会限制并行。** 使用 `OnStateMachineEnter` 或 `OnStateMachineExit` 时，对应的状态机求值受主线程约束。[Unity Profiler 动画标记说明](https://docs.unity.com/en-us/engine/6000.6/manual/analysis/profiler/markers#animation-markers)
- **骨骼写回受 Transform 层级约束。** 即使角色的姿势可以并行计算，同一个 `Transform.root` 下，同一时刻也只能有一个线程写入骨骼变换。实际收益要结合 Profiler Timeline 中的动画求值、写回和主线程耗时一起看。[Unity 6.3 Animator 文档](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/animator#other-performance-considerations)
