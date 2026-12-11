---
title: "[02]PlayableGraph的结构设计以及合批并行计算"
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

## 3. 项目里的合批算法

合批每帧做三件事。先根据角色当前的控制器配置和特殊片段确定批次，再把同批角色的分支接到同一张共享图，最后同步各自的参数并对每个非空批次求值一次。下面是 `AnimGraph.Batch.cs` 中这三步的关键代码。

### 3.1 给控制器配置编号，生成 BatchId

`PartId` 标识一套动作控制器配置。例如，普通跑步用 `1000`，背包跑步用 `2000`。同一个 `PartId` 可以对应男女两套控制器资源，所以项目把使用的版本一起编码到 `BatchId`，用正负号区分。

| 控制器配置 | PartId | 男版 BatchId | 女版 BatchId |
| --- | ---: | ---: | ---: |
| 普通跑步 | 1000 | 1000 | -1000 |
| 背包跑步 | 2000 | 2000 | -2000 |

特殊片段的混合由原图的外层 Mixer 处理。只要 `SpecialClip` 仍在图中，包括淡出期间，就返回 `int.MaxValue`，让该角色走独立更新。片段移除后，角色恢复使用普通动画的批次编号。

```csharp
public int BatchId
{
    get
    {
        if (_specialClip != null)
        {
            return int.MaxValue;
        }

        return _animatorOverrider.IsMale
            ? _animatorOverrider.PartId
            : -_animatorOverrider.PartId;
    }
}
```

当前实现把 `Mathf.Abs(batchId) > 10000` 的角色排除在合批路径外。第二部分的截图沿用了拍摄时的编号规则，显示的是 `-9000`。表格使用当前的计算方式。

### 3.2 相同 BatchId 复用一张共享图

调度器用字典保存 `BatchId` 到 `PlayableGraph` 的映射。同编号的第一个角色创建一张手动更新的图，之后入批的角色直接取得这张图，并在上面创建自己的分支。

```csharp
if (!_batches.TryGetValue(batchId, out var graph))
{
    graph = PlayableGraph.Create($"{nameof(AnimatorJobParallel)} + {batchId}");
    graph.SetTimeUpdateMode(DirectorUpdateMode.Manual);
    graph.Play();
    _batches.Add(batchId, graph);
}
```

入批时，每个角色在共享图中创建一个独立的控制器实例和动画输出，接续原控制器的状态和播放进度。完成准备后，解除原输出的绑定，把角色的 `Animator` 绑定到批内输出。

```csharp
internal void Bind(string name, RuntimeAnimatorController asset)
{
    _controller = AnimatorControllerPlayable.Create(_graph, asset);
    _output = AnimationPlayableOutput.Create(_graph, name, null);
    _output.SetSourcePlayable(_controller);

    CopyState(OriginalController, _controller);

    for (int index = 0; index < OriginalController.GetParameterCount(); index++)
    {
        var parameter = OriginalController.GetParameter(index);
        if (parameter.type == AnimatorControllerParameterType.Float)
        {
            _floatParameters.Add(parameter.nameHash);
        }
    }

    OriginalOutput.SetTarget(null);
    _output.SetTarget(_animator);
}
```

### 3.3 同步参数，再按批次求值

每帧先更新角色的批次归属，再读取各自原控制器上的最新浮点参数，写到对应的批内控制器。两个同批角色即使速度不同，也会拿到各自的参数值。

```csharp
internal void SyncParameters()
{
    foreach (int key in _floatParameters)
    {
        _controller.SetFloat(key, OriginalController.GetFloat(key));
    }
}
```

所有入批角色准备完成后，主线程遍历批次，每张非空图调用一次 `Evaluate`。Unity 可以在这次求值中并行处理批内的 Animator。姿势通过各自的 `AnimationPlayableOutput` 直接送到对应角色。

```csharp
using (EvaluateMarker.Auto())
{
    foreach (var pair in _batches)
    {
        if (pair.Value.GetOutputCount() == 0)
        {
            _emptyBatches.Add(pair.Key);
        }
        else
        {
            pair.Value.Evaluate(deltaTime);
        }
    }
}
```

角色退批时，把当前状态和播放进度交还给原控制器，再恢复原图的输出绑定。这样，角色开始播放特殊片段或切换控制器配置时，就能移交给相应的更新路径。

### 3.4 AnimatorJobParallel 完整源码

源码中的 `IAnimatorGraphUpdate`、`Avatar` 和 `AnimGraph` 由项目提供。

<details>
<summary>展开 AnimatorJobParallel 源码</summary>

```csharp
using System.Collections.Generic;
using Unity.Profiling;
using UnityEngine;
using UnityEngine.Animations;
using UnityEngine.Playables;

namespace FitnessAvatar
{
    /// <summary>
    /// 按 BatchId 集中绑定动画输出，每个批次由 Unity 统一求值
    /// </summary>
    internal sealed class AnimatorJobParallel : IAnimatorGraphUpdate
    {
        #region [私有字段]

        // 达到此 ID 的角色由 Avatar 自行更新
        internal const int AutomaticUpdateBatchId = 10000;

        // 每张共享图对本批 Animator 执行一次求值
        private static readonly ProfilerMarker EvaluateMarker = new("AnimatorJobParallel.Evaluate");

        // 每个 BatchId 对应一张共享手动图
        private readonly Dictionary<int, PlayableGraph> _batches = new();

        // 记录已移交给共享图的角色分支
        private readonly Dictionary<Avatar, Branch> _branches = new();

        // 枚举结束后移除本帧离场的角色
        private readonly List<Avatar> _removed = new();

        // 枚举结束后释放没有输出的批次
        private readonly List<int> _emptyBatches = new();

        #endregion

        #region [更新与释放]

        /// <summary>
        /// 更新角色归属，并对每个非空批次求值一次
        /// </summary>
        /// <param name="avatars">本帧需要更新的角色</param>
        /// <param name="deltaTime">本批次共同推进的游戏时间</param>
        public void Tick(List<Avatar> avatars, float deltaTime)
        {
            if (avatars != null)
            {
                // 只有活动角色可以移交动画输出
                foreach (var avatar in avatars)
                {
                    if (avatar != null && avatar.gameObject.activeInHierarchy)
                        UpdateBranch(avatar);
                }
            }

            // 归还本帧已经离开渲染名单的角色
            foreach (var pair in _branches)
            {
                if (!pair.Value.InUse) _removed.Add(pair.Key);
                pair.Value.InUse = false;
            }
            foreach (var avatar in _removed)
            {
                _branches[avatar].Release(avatar);
                _branches.Remove(avatar);
            }
            _removed.Clear();

            using (EvaluateMarker.Auto())
            {
                foreach (var pair in _batches)
                {
                    if (pair.Value.GetOutputCount() == 0) _emptyBatches.Add(pair.Key);
                    else pair.Value.Evaluate(deltaTime);
                }
            }

            // 空批次可以在后续遇到同 ID 时重新创建
            foreach (int batchId in _emptyBatches)
            {
                _batches[batchId].Destroy();
                _batches.Remove(batchId);
            }
            _emptyBatches.Clear();
        }

        /// <summary>
        /// 归还所有角色的输出并释放各批次
        /// </summary>
        public void Release()
        {
            foreach (var pair in _branches) pair.Value.Release(pair.Key);
            _branches.Clear();
            _removed.Clear();

            foreach (var graph in _batches.Values) graph.Destroy();
            _batches.Clear();
            _emptyBatches.Clear();
        }

        #endregion

        #region [批次管理]

        /// <summary>
        /// 按当前 ID 接管、迁移或归还一个角色的输出
        /// </summary>
        /// <param name="avatar">当前在场的角色</param>
        private void UpdateBranch(Avatar avatar)
        {
            // 重置可能在同一个 Avatar 上生成一张新的原图
            var source = avatar.AnimationGraph;
            // 原图尚未建立时走 Avatar 自动更新
            int batchId = source?.BatchId ?? AutomaticUpdateBatchId;
            if (_branches.TryGetValue(avatar, out var branch) &&
                (branch.Source != source || branch.BatchId != batchId || !branch.OriginalOutput.IsOutputValid() ||
                 !branch.OriginalController.IsValid()))
            {
                branch.Release(avatar);
                _branches.Remove(avatar);
                branch = null;
            }

            if (Mathf.Abs(batchId) > AutomaticUpdateBatchId) return;
            if (branch == null)
            {
                if (!avatar.enabled) return;
                branch = Attach(avatar, source, batchId);
                if (branch == null) return;
                _branches.Add(avatar, branch);
            }

            branch.SyncParameters();
            branch.InUse = true;
        }

        /// <summary>
        /// 为角色在对应共享图中创建独立的控制器和输出
        /// </summary>
        /// <param name="avatar">具备原图的角色</param>
        /// <param name="source">角色当前使用的原图</param>
        /// <param name="batchId">该角色当前的合批 ID</param>
        /// <returns>已接管的分支，无法接管时返回空</returns>
        private Branch Attach(Avatar avatar, AnimGraph source, int batchId)
        {
            // 原图的首个动画输出绑定角色的 Animator
            var originalGraph = source.Graph;
            if (!originalGraph.IsValid() || originalGraph.GetOutputCount() == 0) return null;
            // 记录接管前的输出以便离组时恢复
            var originalOutput = (AnimationPlayableOutput)originalGraph.GetOutput(0);
            // 独立播放时接收原图姿势的 Animator
            var animator = originalOutput.GetTarget();
            if (animator == null) return null;

            // 原混合器端口 0 是角色自己的控制器实例
            var originalController = (AnimatorControllerPlayable)originalOutput.GetSourcePlayable().GetInput(0);
            if (!originalController.IsValid()) return null;
            // 沿用角色原图使用的控制器资源
            var controllerAsset = source.MainController;
            if (controllerAsset == null) return null;

            // 同 ID 的分支复用同一张手动图
            if (!_batches.TryGetValue(batchId, out var graph))
            {
                graph = PlayableGraph.Create($"{nameof(AnimatorJobParallel)} + {batchId}");
                graph.SetTimeUpdateMode(DirectorUpdateMode.Manual);
                graph.Play();
                _batches.Add(batchId, graph);
            }

            // 只有成功切换输出后才暂停 Avatar 自己的 Update
            var branch = new Branch(source, batchId, graph, originalOutput, originalController, animator);
            try
            {
                branch.Bind(avatar.name, controllerAsset);
                avatar.enabled = false;
                return branch;
            }
            finally
            {
                if (avatar.enabled) branch.Release(avatar);
            }
        }

        #endregion

        #region [角色分支]

        /// <summary>
        /// 记录单个角色从原图移交到共享图所用的节点
        /// </summary>
        private sealed class Branch
        {
            // 接管时的原图，用于检测 Avatar.Reset 换图
            internal readonly AnimGraph Source;

            // 当前所属的共享图编号
            internal readonly int BatchId;

            // 用于退出合批时恢复绑定的原图输出
            internal AnimationPlayableOutput OriginalOutput;

            // 提供角色当前参数和初始播放状态的原控制器
            internal AnimatorControllerPlayable OriginalController;

            // 标记角色本帧仍需合批
            internal bool InUse;

            // 持有该角色分支的共享图
            private PlayableGraph _graph;

            // 接收此分支姿势的 Animator
            private readonly Animator _animator;

            // 共享图上的独立控制器
            private AnimatorControllerPlayable _controller;

            // 将批内姿势输出到角色的节点
            private AnimationPlayableOutput _output;

            // 当前控制器支持的浮点参数哈希
            private readonly List<int> _floatParameters = new();

            /// <summary>
            /// 保存输出交接所需的原图节点
            /// </summary>
            /// <param name="source">当前角色的原图</param>
            /// <param name="batchId">角色所属批次的 ID</param>
            /// <param name="graph">所属批次的共享图</param>
            /// <param name="originalOutput">接管前的动画输出</param>
            /// <param name="originalController">接管前的控制器节点</param>
            /// <param name="animator">接收姿势的 Animator</param>
            internal Branch(AnimGraph source, int batchId, PlayableGraph graph, AnimationPlayableOutput originalOutput,
                AnimatorControllerPlayable originalController, Animator animator)
            {
                Source = source;
                BatchId = batchId;
                _graph = graph;
                OriginalOutput = originalOutput;
                OriginalController = originalController;
                _animator = animator;
            }

            /// <summary>
            /// 建立批内节点并将姿势输出绑定到原角色
            /// </summary>
            /// <param name="name">共享图中的输出名称</param>
            /// <param name="asset">角色当前使用的控制器资源</param>
            internal void Bind(string name, RuntimeAnimatorController asset)
            {
                _controller = AnimatorControllerPlayable.Create(_graph, asset);
                _output = AnimationPlayableOutput.Create(_graph, name, null);
                _output.SetSourcePlayable(_controller);

                // 从同一份控制器资源接续各层播放，并记录待同步的参数
                CopyState(OriginalController, _controller);
                for (int index = 0; index < OriginalController.GetParameterCount(); index++)
                {
                    // 筛出求值前需要同步的浮点参数
                    var parameter = OriginalController.GetParameter(index);
                    if (parameter.type == AnimatorControllerParameterType.Float)
                        _floatParameters.Add(parameter.nameHash);
                }

                OriginalOutput.SetTarget(null);
                _output.SetTarget(_animator);
            }

            /// <summary>
            /// 将此角色最新的浮点参数同步到批内控制器
            /// </summary>
            internal void SyncParameters()
            {
                foreach (int key in _floatParameters) _controller.SetFloat(key, OriginalController.GetFloat(key));
            }

            /// <summary>
            /// 将输出和当前层进度归还原图，恢复 Avatar 自己的 Update
            /// </summary>
            /// <param name="avatar">需要恢复自动更新的角色</param>
            internal void Release(Avatar avatar)
            {
                if (_output.IsOutputValid())
                {
                    if (OriginalController.IsValid() && _output.GetTarget() == _animator && _animator != null)
                        CopyState(_controller, OriginalController);
                    _output.SetTarget(null);
                    _graph.DestroyOutput(_output);
                }

                if (OriginalOutput.IsOutputValid() && _animator != null && OriginalOutput.GetTarget() == null)
                    OriginalOutput.SetTarget(_animator);
                if (_controller.IsValid()) _graph.DestroyPlayable(_controller);
                if (avatar != null) avatar.enabled = true;
            }

            /// <summary>
            /// 复制控制器各层当前状态、归一化播放时间和权重
            /// </summary>
            /// <param name="from">提供播放状态的控制器</param>
            /// <param name="to">接收播放状态的控制器</param>
            private static void CopyState(AnimatorControllerPlayable from, AnimatorControllerPlayable to)
            {
                for (int layer = 0; layer < from.GetLayerCount(); layer++)
                {
                    // 各层分别接续当前状态的归一化进度
                    var state = from.GetCurrentAnimatorStateInfo(layer);
                    if (state.fullPathHash != 0) to.Play(state.fullPathHash, layer, state.normalizedTime);
                    if (layer > 0) to.SetLayerWeight(layer, from.GetLayerWeight(layer));
                }
            }
        }

        #endregion
    }
}
```

</details>

## 4. 203 个角色的性能对比

### 4.1 串行模式的主线程基线

在 203 个角色的场景中，串行模式逐个推进角色的动画图。Profiler Timeline 上，红框圈出主线程逐个求值的时间段。按横轴估读，它从约 **11.75 ms** 开始，到约 **16.18 ms** 结束，跨度约 **4.4 ms**。其中 `Animators.Update` 标记在这一帧的主线程上共出现 **408 次**，累计约 **3.3 ms**。

![203 个角色在串行模式下的 Unity Profiler Timeline，主线程上的 Animators.Update 标记密集排列](/img/unity-playablegraph-batched-evaluation/profiler-203-serial.png)

*图 4　红框标出 203 个角色在主线程逐图求值的时间范围。横轴跨度约 4.4 ms，提示框里的约 3.3 ms 是同名标记的累计耗时。*

### 4.2 合批模式的工作线程求值

同样是 203 个角色，合批模式下，`PlayerAnimatorComponent.Update` 占 **2.19 ms**，其中 `AnimatorJobParallel.Evaluate` 占 **1.94 ms**。前者覆盖这一帧的集中动画更新，包含批次维护、参数同步和求值。后者对应其中的共享图求值循环。

![203 个角色在合批模式下的 Unity Profiler Timeline，多个 Worker 同时执行 Animator.ProcessGraph 和 Animator.ProcessAnimations](/img/unity-playablegraph-batched-evaluation/profiler-203-batched.png)

*图 5　合批模式的 Profiler Timeline。主线程发起求值，多个 Worker 上的动画 Job 在时间轴上重叠。*

图中可以看到 `Animator.ProcessGraph` 和 `Animator.ProcessAnimations` 分别在多个 Worker 上同时执行。选中 `Animator.ProcessGraph` 时，提示框显示它在这一帧共记录 **216 个样本，分布在 13 个线程上，累计 0.690 ms**。这是该标记跨线程相加的时间。主线程上仍可看到 `WaitForJobGroupID`，用于等待相关动画 Job 完成。[Unity Profiler 动画标记说明](https://docs.unity.com/en-us/engine/6000.6/manual/analysis/profiler/markers#animation-markers)

### 4.3 动画更新区间对比

| 指标 | 串行模式 | 合批模式 | 变化 |
| --- | ---: | ---: | ---: |
| 动画更新区间 | 约 4.4 ms | 2.19 ms | 约缩短 2.2 ms |

串行侧沿时间轴读取红框的起止时间，合批侧取动画组件的更新标记。两项分别取自一帧截图。

### 4.4 202 个候选角色的 60 帧动画更新耗时

再看动画组件的计时日志。组件对每帧的 `Tick` 计时，每累计 60 帧输出一次平均耗时，切换模式后重新累计。截图红框内的两组日志都显示 **202 个候选角色**，角色数量按动画组件收到的名单统计。

![202 个候选角色的动画更新耗时日志，上方红框为合批，下方红框为串行，每条记录是 60 帧平均值](/img/unity-playablegraph-batched-evaluation/profiler-202-animation-timing-log.png)

*图 6　上方红框是合批模式，下方红框是串行模式。每条日志对应 60 帧动画更新的平均耗时。*

| 模式 | 红框内的 60 帧窗口 | 平均每帧动画更新耗时 |
| --- | ---: | ---: |
| 串行 | 6 组 | 4.63 ms |
| 合批 | 7 组 | 2.21 ms |
