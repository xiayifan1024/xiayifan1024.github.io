---
title: "论文阅读: ThinkStream: Thinking in Streaming Video"
date: 2026-12-14
tags: ["哈工大", "文献阅读", "Chain of Thought"]
excerpt: "ThinkStream 用简短的推理记录保留历史视频信息，让模型边看边思考，并自主决定何时回答。"
render_with_liquid: false
math: true
---

## 论文信息

[ThinkStream: Thinking in Streaming Video](https://arxiv.org/abs/2603.12938v1)

- **作者：** Zikang Liu、Longteng Guo、Handong Li、Ru Zhen、Xingjian He、Ruyi Ji、Xiaoming Ren、Yanhao Zhang、Haonan Lu、Jing Liu。前三位为共同第一作者，Jing Liu 为通讯作者。
- **机构：** 中国科学院自动化研究所、中国科学院大学人工智能学院、OPPO AI Center。
- **会议：** ECCV 2026
- **项目页面：** [ThinkStream](https://github.com/CASIA-IVA-Lab/ThinkStream)

> **阅读动机：** 在同 Claude 讨论如何采用 CoT 来增强流式视频的记忆与推理的时候，Claude 提到了本篇论文，感觉挺有意思。
>
> **论文亮点：** CoT Token 可以作为紧凑的内存表示；RLVR 的流式适配；稳定内存开销
>
> 本文部分参考 [AI Paper Notes](https://papernotes.org/) 对该论文的[解读](https://papernotes.org/CVPR2025/reinforcement_learning/thinking_in_streaming_video/)

## 中文摘要

连续视频流的实时理解是交互式助手和多模态智能体的一项重要能力。现有方法大多以离线批处理的形式进行推理，带来较高的延迟和随上下文增长的计算开销。作者提出 ThinkStream，以 Watch–Think–Speak 为基本范式：随着新的视频片段到达，模型生成简短的推理更新，并判断是否已经获得足够证据进行回答。为支持长时间的视频流，作者提出 **推理压缩流式记忆**，将中间推理轨迹作为紧凑的语义记忆，替代过期的视觉 token，同时保留必要的历史上下文。训练采用 **流式可验证奖励强化学习**，通过格式、响应时间和答案正确性奖励，优化增量推理与交互行为。作者还构建了带时间标注的推理数据，并实现**高效的流式推理后端**。实验表明，ThinkStream 在多个流式视频基准上优于已有在线模型，在保持较低延迟的同时，也保留了标准离线视频理解能力。

## 1. 文章结构

| 原文章节 | 回答的问题 |
| --- | --- |
| §1 引言 | 连续视频理解面临哪些约束，为什么需要增量推理与及时交互 |
| §2 相关工作 | 流式视频理解、多模态推理与已有记忆方法分别采用什么方案 |
| §3 Streaming Watch–Think–Speak Paradigm | 如何定义逐片段观察、推理与响应的生成过程 |
| §4.1 Reasoning-Compressed Streaming Memory | 如何用推理轨迹替代过期的视觉 token |
| §4.2 Streaming-Context RLVR Training | 如何采样流式轨迹，并以正确性、格式和时间奖励训练模型 |
| §4.3 High-Efficiency Streaming Inference | 如何实现支持动态 KV 更新的高效流式推理 |
| §5 ThinkStream Dataset | 如何构建带时间标注的问答与推理数据 |
| §6.1 主实验 | ThinkStream 在在线与离线视频基准上的表现如何 |
| §6.2 消融实验 | 推理预算、视觉窗口、记忆表示与 RLVR 分别有什么影响 |
| §6.3 效率分析 | 定制后端的解码速度和流式处理延迟如何 |
| §7 结论 | 论文提出了哪些方法，实验获得了什么结果 |
| 附录 A–B | 流式推理算法、训练实现、数据来源与分布 |
| 附录 C–E | 7B 模型结果、定性案例与数据合成提示词 |

## 2. 引言与相关工作

### 2.1 研究动机

论文关注持续到达的视频流。与离线视频问答相比，这类任务需要同时满足三个要求。

| 要求 | 含义 |
| --- | --- |
| **严格因果性（Strict Causality）** | 当前推理只能使用截至当前时刻已经获得的观察 |
| **较低计算与内存开销** | 在视频持续输入的过程中控制推理成本与缓存规模 |
| **及时交互（Timely Interaction）** | 持续更新对场景的理解，并在需要时回答或采取行动 |

现有批式视频推理通常先读取较长视频上下文，再生成多步思维链。作者指出，这种方式会推迟推理开始时间；继续增加思维链长度，又会增加解码延迟与计算开销。

### 2.2 与相关工作比较

以下比较依据原文对相关工作的介绍。

| 方向 | 代表工作或已有方案 | 作者提出的区别 |
| --- | --- | --- |
| 流式视频理解 | VideoLLM-online 采用感知—响应循环；后续方法引入记忆结构、KV 压缩或剪枝 | 在逐片段观察之间加入短推理，持续更新对视频的解释 |
| 响应时机 | EgoSpeak、StreamMind 等使用分类头或外部事件触发机制 | 通过同一生成过程选择回答或保持沉默 |
| 多模态视频推理 | Video-R1 等工作主要采用离线批式推理 | 将推理组织为随视频片段到达而更新的流式过程 |
| 文本流式推理 | StreamingThinker 研究文本输入中的流式思考 | 处理连续视频的密集视觉 token、增量理解与响应时机 |
| 上下文压缩 | LightThinker 等方法压缩缓存 | 将推理轨迹保留为后续可访问的语义记忆 |

## 3. “观察-思考-表达”范式

ThinkStream 采用 **Watch–Think–Speak** 循环：

- **Watch:** 接收新的视频块（video chunk），提取视觉特征
- **Think:** 对当前视频块进行增量推理，生成推理 trace（内部思维）
- **Speak:** 当收到用户询问或触发条件时，输出可见的回答

![Figure 1](/assets/images/posts/Thinking-in-Stream-Video/Fig1-WTS.png)

### 3.1 论文中的形式化定义

令 $$v_t$$ 为第 $$t$$ 步观察到的视频片段，将输入视频表示为按时间到达的片段序列。各符号定义如下。

| 符号 | 含义 |
| --- | --- |
| $$v_t$$ | 第 $$t$$ 步观察到的视频流片段 |
| $$\mathcal V=\{v_1,v_2,\ldots,v_t,\ldots\}$$ | 输入视频流 |
| $$\mathcal I$$ | 用户指令或对话上下文 |
| $$\mathcal H_{t-1}$$ | 前面步骤积累的历史状态 |
| $$r_t$$ | 第 $$t$$ 步生成的推理内容 |
| $$a_t$$ | 第 $$t$$ 步采取的交互动作 |
| $$c_t$$ | 模型生成的回答内容 |
| $$\pi_\theta$$ | 参数为 $$\theta$$ 的策略模型 |
| $$\oplus$$ | 序列拼接 |

### 3.2 生成概率与动作空间

每步输出可表示为自回归生成：

$$
p(r_t,a_t\mid\mathcal H_{t-1},v_t,\mathcal I)
=\prod_{i=1}^{|r_t\oplus a_t|}
\pi_\theta(y_i\mid y_{\lt i},\mathcal H_{t-1},v_t,\mathcal I).
$$

其中，$$y_i$$ 是拼接序列 $$r_t\oplus a_t$$ 中的第 $$i$$ 个 token，$$y_{\lt i}$$ 是此前生成的 token。即当前输出以历史状态、当前视频片段和用户指令为条件。

动作空间被定义为：

$$
a_t\in\left\{
\langle\mathrm{silent}\rangle,
\langle\mathrm{response}\rangle\oplus c_t
\right\}.
$$

即每步输出包含推理段与 **沉默** 和 **回答** 两种交互动作：

1. `<silent>`：沉默动作下，不向用户回答，继续观察视频。

    ```text
    <think>推理内容</think><silent>
    ```

2. `<response>`：回答动作下，生成面向用户的回答。

    ```text
    <think>推理内容</think><response>回答内容
    ```

是否发言由同一生成模型决定，**不需要额外的响应分类器**，响应示例如下：

![ThinkStream 响应示例](/assets/images/posts/Thinking-in-Stream-Video/Fig6-Example.png)

## 4. ThinkStream 结构设计

![ThinkStream 框架](/assets/images/posts/Thinking-in-Stream-Video/Fig2-ThinkStream-Framework.png)

### 4.1 推理压缩流式记忆（Reasoning-Compressed Streaming Memory, RCSM）

**核心思想：** RCSM 将推理 token 作为历史视觉观察的语义表示。随着视频继续输入，旧视觉 token 从 KV cache 中移除，相应的推理和回答 token 继续保留。

#### 4.1.1 记忆组成

令 $$\operatorname{KV}(\cdot)$$ 表示 token 的键值缓存，$$W$$ 为视觉滑动窗口大小。记忆状态建模：

$$
\mathcal M_t=
\operatorname{Concat}\left(
\{\operatorname{KV}(v_\tau)\}_{\tau=\max(1,t-W+1)}^{t},
\{\operatorname{KV}(r_\tau\oplus a_\tau)\}_{\tau=1}^{t}
\right).
$$

| 组成 | 保留内容 | 作用 |
| --- | --- | --- |
| $$\{\operatorname{KV}(v_\tau)\}_{\tau=\max(1,t-W+1)}^{t}$$ | 滑动窗口内的视觉 KV | 保留近期的密集视觉上下文 |
| $$\{\operatorname{KV}(r_\tau\oplus a_\tau)\}_{\tau=1}^{t}$$ | 已生成推理与交互动作的 KV | 保留事件、时序关系、因果假设等历史解释 |

窗口向前移动，较早的视觉 token 被删除，历史推理 token 保留对早期观测的基本解读。视觉 token 的保留数量由窗口控制，推理 token 则以较慢速度累积，以较低的上下文开销维持长时间的视频理解。

作者将这一过程描述为**从密集感知记忆向压缩语义记忆的转换。**

#### 4.1.2 源码解读

每个 $$r_t$$ 都基于历史上下文和新片段生成，记录模型对当前观察的解释。作者将这些推理视为一种压缩操作：将原始视觉输入中的事件及关系转化为较紧凑的语义表示。

**对应源码：训练时的视觉窗口 mask**

源码位置：[thinkstream/model/streaming_attention.py，40–63 行](https://github.com/CASIA-IVA-Lab/ThinkStream/blob/bd5dc284f84a19d1ea822e8b2ef81f1d91f80225/thinkstream/model/streaming_attention.py#L40-L63)。

```python
q_is_valid = attention_mask[b_c, q_idx_c] > 0
k_is_valid = attention_mask[b_c, kv_idx_c] > 0
is_valid_pair = in_bounds & q_is_valid & k_is_valid

is_causal = q_idx_c >= kv_idx_c

k_is_video = video_mask[b_c, kv_idx_c]
q_block = block_ids[b_c, q_idx_c]
k_block = block_ids[b_c, kv_idx_c]
diff = q_block - k_block

is_in_window = (~k_is_video) | (diff < window_size_n)
return is_valid_pair & is_causal & is_in_window
```

这段代码位于 `generate_video_sliding_window_mask_mod()` 返回的 `sliding_window_mod()` 中。`b_c`、`q_idx_c`、`kv_idx_c` 是经过边界裁剪的索引，`block_ids` 是根据连续视觉 token 区间计算的视频块编号。最终可见性同时满足有效 token、因果顺序和窗口限制：视觉 key 还需满足 `diff < window_size_n`；文本 key 通过 `~k_is_video` 保留，但仍受有效性与因果条件约束。这里对应训练阶段的 RCSM 注意力范围。

**对应源码：推理时删除最早的视觉块**

源码位置：[thinkstream/model/inference.py，844–871 行](https://github.com/CASIA-IVA-Lab/ThinkStream/blob/bd5dc284f84a19d1ea822e8b2ef81f1d91f80225/thinkstream/model/inference.py#L844-L871)。

```python
needs_evict = self._window_count >= self.video_flex_window_size  # [B]
if not needs_evict.any():
    return

# Eviction params: oldest window's (start, end) or (0, 0) for no-op items
evict_starts = torch.where(needs_evict, self._window_starts[:, 0], 0)  # [B]
evict_ends = torch.where(needs_evict, self._window_ends[:, 0], 0)  # [B]
evict_lens = (evict_ends - evict_starts).unsqueeze(1)  # [B, 1]

# 1. Evict from KV cache
self._cache_eviction.evict(evict_starts, evict_ends)
```

`StreamingWindowInferenceEngine._maybe_evict()` 检查每个样本保留的视频块数。窗口已满时，将最早视觉块的起止位置交给 `CacheEviction.evict()`；未满的样本传入零长度区间。后续代码再移动窗口记录并更新位置。被删除的区间由视觉块边界确定，历史推理与回答的 KV 不作为这些过期视觉区间删除。`video_flex_window_size` 在这里按视频块数计数。

### 4.2 带可验证奖励的流式强化学习（Streaming Reinforcement Learning with Verifiable Rewards, RLVR）

**核心思想：** 设计 **流式 RLVR** 训练模型，采用 **GRPO 优化方法**，奖励由 **格式奖励**、**延迟奖励**、**准确性奖励** 组成，引导模型在准确性和实时性之间取得平衡。

#### 4.2.1 流式轨迹采样建模

模型在每一步接收当前片段 $$v_t$$ 与历史状态 $$\mathcal H_{t-1}$$，输出 $$o_t=(r_t,a_t)$$。历史表示建模：

$$
\mathcal H_{t-1}=\{(v_\tau,r_\tau,a_\tau)\}_{\tau=1}^{t-1}.
$$

历史状态通过 RCSM 维护。由于模型只能访问当前时间之前的视频前缀，整条轨迹的概率按步骤分解。

$$
\pi_\theta(o_{1:T}\mid\mathcal V_{1:T},\mathcal I)
=\prod_{t=1}^{T}
\pi_\theta(r_t,a_t\mid\mathcal H_{t-1},v_t,\mathcal I).
$$

每一步的生成依赖已经获得的上下文和当前片段。

#### 4.2.2 GRPO 优化

作者采用 Group Relative Policy Optimization（GRPO）。对每个流式样本采样 $$G$$ 条轨迹，通过组内相对奖励优化策略。

$$
\mathcal J(\theta)=\mathbb E\left[
\frac1G\sum_{i=1}^{G}
\min\left(
\rho_i(\theta)\hat A_i,
\operatorname{clip}(\rho_i(\theta),1-\epsilon,1+\epsilon)\hat A_i
\right)
-\beta D_{\mathrm{KL}}(\pi_\theta\|\pi_{\mathrm{ref}})
\right].
$$

| 符号 | 含义 |
| --- | --- |
| $$\rho_i(\theta)$$ | 策略更新中的概率比率 |
| $$\hat A_i$$ | 第 $$i$$ 条轨迹的相对优势 |
| $$\epsilon$$ | 裁剪范围参数 |
| $$\pi_{\mathrm{ref}}$$ | 参考策略 |
| $$\beta$$ | KL 正则项系数 |

目标由裁剪的策略优化项和 KL 正则项组成。

#### 4.2.3 奖励设计

奖励包含正确性、格式和时间三部分。

| 奖励 | 定义与作用 |
| --- | --- |
| **正确性奖励 $$\mathcal R_{\mathrm{acc}}$$** | 回答匹配标准答案时给予正奖励；RLVR 数据采用选择、判断和计数等可自动核验的格式 |
| **格式奖励 $$\mathcal R_{\mathrm{format}}$$** | 输出符合结构化交互协议时给予正奖励，否则为 0 |
| **时间奖励 $$\mathcal R_{\mathrm{time}}$$** | 根据模型回答步骤与标准回答步骤之间的差距计分 |

时间奖励采用容忍窗口内的线性衰减：

$$
\mathcal R_{\mathrm{time}}
=\max\left(0,1-\frac{|t_{\mathrm{resp}}-t_{\mathrm{gt}}|}{w}\right)
$$

其中 $$t_{\mathrm{resp}}$$ 为模型响应步骤，$$t_{\mathrm{gt}}$$ 为标准响应步骤，$$w$$ 为容忍窗口。模型越接近标准时刻回答，时间奖励越高；提前或延后都会降低奖励。

论文将三部分直接相加获得最终奖励：

$$
\mathcal R=\mathcal R_{\mathrm{format}}
+\mathcal R_{\mathrm{time}}
+\mathcal R_{\mathrm{acc}}
$$

作者使用这一奖励组合，训练模型遵循输出格式、选择响应时机并保持答案正确性。在代码中还包含 `response_efficiency` 一项。

#### 4.2.4 源码解读

**对应源码：对同一视频进行分组流式采样**

源码位置：[thinkstream/trainer/grpo.py，445–469 行](https://github.com/CASIA-IVA-Lab/ThinkStream/blob/bd5dc284f84a19d1ea822e8b2ef81f1d91f80225/thinkstream/trainer/grpo.py#L445-L469)。

```python
chunk_results: List[Dict[str, Any]] = []
for result in streaming_video_chat(
    engine=inference_engine_,
    processor=processor,
    video_path=abs_video_path,
    queries=queries,
    num_generations=group_size,
    # ...
    sample=think_budget_sample,
    sample_kwargs=sample_kwargs,
    reset_engine=True,
    model_type=model_type,
    preloaded_video=preloaded_video,
    break_on_answer=False,
):
    chunk_results.append(result)
```

训练函数 `rollout()` 调用 `streaming_video_chat()` 按视频块生成。`num_generations=group_size` 为同一样本生成一组轨迹，`chunk_results` 收集各片段的生成结果，供后续奖励计算和训练输入重建使用。`think_budget_sample` 负责采样时的思考长度控制；`break_on_answer=False` 使这次 rollout 在出现回答后继续处理后续片段。

**对应源码：时间奖励**

源码位置：[thinkstream/trainer/grpo.py，155–168 行](https://github.com/CASIA-IVA-Lab/ThinkStream/blob/bd5dc284f84a19d1ea822e8b2ef81f1d91f80225/thinkstream/trainer/grpo.py#L155-L168)。

```python
def _compute_time_reward(
    response_chunk_idx: Optional[int],
    gt_chunk_idx: int,
    window: int,
    slack_window: int = 0,
) -> float:
    if response_chunk_idx is None:
        return 0.0
    diff = abs(response_chunk_idx - gt_chunk_idx)
    if diff <= slack_window:
        return 1.0
    if diff <= slack_window + window:
        return 1.0 - (diff - slack_window) / window
    return 0.0
```

代码以视频块索引计算回答时间差。`slack_window` 范围内给满分，之后在 `window` 范围内线性衰减；没有解析到有效回答时为 0。`slack_window=0` 时，对应前面论文中的线性时间奖励；当前实现还支持额外的满分宽容区间。

**对应源码：实际采用的奖励组合**

源码位置：[thinkstream/trainer/grpo.py，483–583 行](https://github.com/CASIA-IVA-Lab/ThinkStream/blob/bd5dc284f84a19d1ea822e8b2ef81f1d91f80225/thinkstream/trainer/grpo.py#L483-L583)。

```python
DEFAULT_REWARD_WEIGHTS = {
    "format": 0.2,
    "time": 0.2,
    "correctness": 0.4,
    "response_efficiency": 0.2,
}

# ... calc_rewards() ...
weights = DEFAULT_REWARD_WEIGHTS

# ...
fmt_r = _compute_format_reward(chunk_texts)
avg_think_len = _avg_think_len_for_generation(chunk_results, g, tokenizer)
think_len_rew = _compute_think_length_factor(
    avg_think_len, rollout_max_think_tokens
)
num_response_rew = _compute_num_response_reward(num_responses)
response_eff_r = think_len_rew * num_response_rew

# ... time_r 由 _compute_time_reward() 计算 ...
corr_r = _compute_correctness_reward(model_answer, gt_content)

total_r = (
    weights["format"] * fmt_r
    + weights["time"] * time_r
    + weights["correctness"] * corr_r
    + weights["response_efficiency"] * response_eff_r
)
```

论文式写为格式、时间和正确性三项之和；此处固定版本的公开代码使用四项加权组合，另含 `response_efficiency`。它是思考长度因子与回答次数因子的乘积：前者按平均思考长度相对于目标 token 数分档计分，后者对一次回答给满分，对多次回答逐档衰减。格式项按符合协议的视频块比例计分，正确性项比较解析后的答案与标准答案。这里分别保留论文定义与源码实现的表述。

**对应源码：融合的 GRPO 损失计算**

源码位置：[thinkstream/model/patch.py，281–300 行](https://github.com/CASIA-IVA-Lab/ThinkStream/blob/bd5dc284f84a19d1ea822e8b2ef81f1d91f80225/thinkstream/model/patch.py#L281-L300)。

```python
packed_hs, packed_labels, packed_mask, packed_old, packed_ref_input = packed
grpo_loss_fn = LigerFusedLinearGRPOLoss(
    beta=grpo_beta,
    loss_type=grpo_loss_type,
    use_ref_model=True,
    compiled=True,
)
result = grpo_loss_fn(
    _input=packed_hs,
    lin_weight=self.lm_head.weight,
    selected_token_ids=packed_labels,
    attention_mask=packed_mask,
    advantages=adv,
    bias=self.lm_head.bias,
    old_per_token_logps=packed_old,
    ref_input=packed_ref_input,
    ref_weight=ref_weight,
    ref_bias=ref_bias,
)
loss = result[0] if isinstance(result, tuple) else result
```

`_grpo_lce_forward_common()` 在生成片段的 completion mask 上整理训练 token，随后调用 `LigerFusedLinearGRPOLoss`。该调用接收优势值 `adv`、选中的 token、旧策略 log-probability 参数与参考模型相关表示，并将 `grpo_beta` 传给 KL 系数。仓库通过这一融合损失接口连接前面的 GRPO 优化目标。

### 4.3 高效的流式 rollout 后端

**核心思想：** 把解码和缓存淘汰这两类固定操作预先捕获成静态 CUDA Graph，后续通过图重放执行；同时还能自己控制记忆窗口 $$W$$，旧视频块满了就删掉。

#### 4.3.1 推理后端

视频按照流式分块形式输入，KV Cache 会持续增长；自回归解码每一步都要启动 GPU kernel，会带来额外开销。

RCSM 需要在处理视频过程中直接操作 KV cache，删除过期的视觉 token。作者将解码和剪枝操作都记录到静态 CUDA 图中，消除了每步的内核启动开销，同时保留了对 KV 缓存操作的显式控制。

| 阶段 | 实现方式 |
| --- | --- |
| Prefill | 使用 Eager 模式处理新到达的可变长度视觉 token，更新 KV cache |
| Decode | 将 token 解码操作捕获为 CUDA Graph，通过重放执行 |
| Evict | 将 KV 删除与原地内存移动捕获为 CUDA Graph，通过重放执行 |

附录 A.1 还介绍了静态 KV cache、FlashAttention 的 KV cache 接口，以及 FlashInfer 的 `top_k_top_p_sampling_from_logits` 采样算子。

#### 4.3.2 源码解读

**对应源码：Eager Prefill 与静态缓存**

源码位置：[thinkstream/model/inference.py，514–525 行](https://github.com/CASIA-IVA-Lab/ThinkStream/blob/bd5dc284f84a19d1ea822e8b2ef81f1d91f80225/thinkstream/model/inference.py#L514-L525)。

```python
cache_seqlens = self.decoder.cache_seqlens
# Forward pass (Prefill)
logits = self.model(
    input_ids=input_ids,
    position_ids=position_ids,
    past_key_values=self.decoder.cache,
    use_cache=True,
    pixel_values_videos=pixel_values_videos,
    video_grid_thw=video_grid_thw,
    logits_to_keep=logits_to_keep,
    attn_cache_seqlens=cache_seqlens,
).logits
```

`StreamingInferenceEngine.prefill()` 直接调用模型处理新片段，传入已经维护的 KV cache 及各样本的有效缓存长度。视频输入通过 `pixel_values_videos` 与 `video_grid_thw` 传入。这一调用位于 Eager 路径中。

**对应源码：捕获与重放解码图**

源码位置：[thinkstream/model/inference.py，302–337 行](https://github.com/CASIA-IVA-Lab/ThinkStream/blob/bd5dc284f84a19d1ea822e8b2ef81f1d91f80225/thinkstream/model/inference.py#L302-L337)。

```python
# GraphDecoder.capture()
with torch.cuda.graph(self.graph):
    logits = model(
        input_ids=self.static_input_ids,
        position_ids=self.static_position_ids,
        past_key_values=self.cache,
        attn_cache_seqlens=self.cache_seqlens,
        use_cache=True,
    ).logits
    self.static_logits.copy_(logits)

# ... GraphDecoder.step() ...
self.static_input_ids.copy_(input_ids)
self.static_position_ids.copy_(position_ids)
self.graph.replay()
return self.static_logits
```

`GraphDecoder.capture()` 将单步模型计算捕获到 CUDA Graph。每次 `step()` 先把当前 token 和位置复制到静态输入缓冲，再重放图并读取静态 logits。`StreamingInferenceEngine.generate()` 的逐 token 循环调用该 `step()`。

**对应源码：捕获与重放缓存删除图**

源码位置：[thinkstream/model/inference.py，1075–1128 行](https://github.com/CASIA-IVA-Lab/ThinkStream/blob/bd5dc284f84a19d1ea822e8b2ef81f1d91f80225/thinkstream/model/inference.py#L1075-L1128)。

```python
# CacheEviction.capture()
with torch.cuda.graph(self.graph):
    self._evict_kernel(self.static_starts, self.static_ends)

# ... CacheEviction.evict() ...
self.static_starts.copy_(start)
self.static_ends.copy_(end)
self.graph.replay()
```

缓存删除使用独立的 CUDA Graph：`capture()` 记录 `_evict_kernel()`，`evict()` 更新需要删除区间的起止位置并重放。`_evict_kernel()` 将区间之后的 K/V 向前整理，写回原缓存，并更新有效缓存长度；这对应 RCSM 的运行时视觉块删除。

## 5. 实验

### 5.1 数据选择与训练策略

#### 5.1.1 数据选择

##### (1) 数据来源与构建流程

数据来源为 LLaVA-Video-178K 与 Tarsier2-Recap-585K 的子集。构建过程包含三个阶段。

| 阶段 | 方法 | 输出 |
| --- | --- | --- |
| **视频分段与密集描述** | 使用 PySceneDetect 划分场景，再用 Qwen3-VL-235B-A22B-Instruct 生成描述 | 带时间标注的语义描述序列 |
| **多样化指令合成** | 组合交互模式、时间范围和内容语义，并筛选有效组合 | 不同场景和格式的问答 |
| **时间对齐的 CoT 合成** | 基于带时间的描述与问答生成推理 | 连续的、受时间因果约束的推理轨迹 |

##### (2) 指令的三个维度

| 维度 | 类别 |
| --- | --- |
| **交互模式** | 实时对话、事件触发、连续输出 |
| **时间范围** | 过去、当前、未来 |
| **内容语义** | 实体与属性感知、动作与活动、空间与几何关系、因果与逻辑推理、过程状态变化、全局场景与上下文、OCR |

作者从三个维度的组合中筛选出 **39 种有效场景组合**。问答格式包含开放式、选择题、判断题和计数题。

最终构建约 **110K 冷启动样本**，配有详细推理轨迹；另有 **9K RLVR 样本**，使用适合可验证奖励的格式。

##### (3) 数据合成提示词

附录 E 给出问答与推理合成提示词。主要约束如下：

| 合成对象 | 提示词中的主要要求 |
| --- | --- |
| 问答 | 仅依据视频描述生成内容；每个对话包含一条用户消息；助手单条消息少于 20 个词；连续助手消息之间至少间隔 3 秒；时间戳按顺序排列 |
| 推理 | 当前时间的推理只能引用不晚于当前时间的描述和用户消息；相邻思考至少间隔 2 秒；没有用户提问时也继续生成推理；用户提问时生成对应推理；单段推理不超过 50 个词 |

![Fig5-Statistics-of-Dataset](/assets/images/posts/Thinking-in-Stream-Video/Fig5-Statistics-of-Dataset.png)

##### (4) 评估数据

| 类型 | 数据集 | 本文评估内容 |
| --- | --- | --- |
| 流式视频 | OVO-Bench | 实时视觉感知与历史追溯 |
| 流式视频 | StreamingBench Real-Time | 实时视频理解 |
| 离线视频 | VideoMME | 标准离线视频理解 |
| 离线视频 | LongVideoBench | 长视频理解 |

#### 5.1.2 训练策略

训练分为两个阶段：首先使用带时间标注的 CoT 数据进行冷启动监督；随后在流式上下文中采样轨迹，采用 GRPO 与可验证奖励进行强化学习。

训练配置如下：

| 项目 | 设置 |
| --- | --- |
| 主模型基座 | Qwen2.5-VL-3B |
| 扩展模型 | Qwen2.5-VL-7B（附录 C） |
| 冷启动 batch size | 64 |
| 冷启动学习率 | 1e-5 |
| RL batch size | 8 |
| GRPO group size | 8 |
| RL 学习率 | 2e-7 |
| 优化器 | AdamW |
| 视频采样 | 2 FPS |
| 图像分辨率 | 原生动态分辨率 |
| 训练硬件 | 单节点 8 张 NVIDIA H20 GPU |

### 5.2 实验结果与分析

#### 5.2.1 主实验

##### 结论

1. **流式视频理解：** ThinkStream-3B 在 OVO-Bench 上取得 59.66 的总平均分，超越更大的基线模型；在 StreamingBench Real-Time 上取得 75.00，表现高于表中已有的开源在线模型。
2. **离线视频理解：** VideoMME 为 61.9，LongVideoBench 为 56.4，据此认为流式改造后仍保留了标准离线视频理解能力。
3. **模型规模扩展：** 该框架同样能改善更大基座模型的流式视频理解表现，ThinkStream-7B 的 OVO-Bench 总平均分达到 64.90。

##### (1) 流视频评测：OVO-Bench

论文 **表1** 主要对比了 3B 和开源闭源的模型的性能，在 **附录C-表7** 中给出了扩展到 7B 后的性能。故这里直接放 **表7** 的结果。

![Performance-on-OVO-Bench](/assets/images/posts/Thinking-in-Stream-Video/Tab7-Performance-on-OvO-Bench.png)

##### (2) 流视频评测：StreamingBench Real-Time

![Performance-on-StreamingBench](/assets/images/posts/Thinking-in-Stream-Video/Tab2-Performance-on-StreamingBench.png)

##### (3) 离线视频评测

![Performance-on-Offline-Video-Benchmark](/assets/images/posts/Thinking-in-Stream-Video/Tab3-Performance-on-Offline-Video-Benchmark.png)

#### 5.2.2 消融实验与效率分析

##### 结论

1. **推理 Token 预算：** 推理 token 预算在 20 tokens/s 时达到最优平衡。此前性能显著提升，模型获得足够逻辑推理能力；超过 20 后收益有限，且会增加计算开销和解码延迟。
2. **视觉 KV 窗口：** 采用近期密集视觉信息与长期推理记忆结合的配置 20 秒视觉窗口在表中取得最好结果。
3. **记忆表示：** 使用离散描述 token 实际上削弱了整体能力，经过监督训练与 RLVR 后，推理 token 的信息密度更高，可作为长期记忆。
4. **推理效率：** 定制后端提高了解码吞吐，结合 KV cache 淘汰机制与工程优化使端到端延迟随视频长度增长保持平坦。

##### (1) 推理 Token 预算

![Reasoning-Token-Budget](/assets/images/posts/Thinking-in-Stream-Video/Tab4-Reasoning-Token-Budget.png)

##### (2) 视觉 KV 窗口

![视觉 KV 窗口](/assets/images/posts/Thinking-in-Stream-Video/Tab5-Visual-KV-Cache-Window.png)

##### (3) 记忆表示与 RLVR

![记忆表示与 RLVR](/assets/images/posts/Thinking-in-Stream-Video/Tab6-Stream-Memory-Reprsentation-RLVR.png)

注：

- **离散描述记忆：** 将过去视频转成文字描述，再作为记忆
- **冷启动 CoT 记忆：** 利用构造的流式 CoT 数据做监督训练，再保留模型逐步生成的推理作为记忆
- **RLVR 优化的 CoT 记忆：** 监督训练后继续做强化学习，仍用生成的 CoT 作为记忆

##### (4) 后端效率优化

![后端效率分析](/assets/images/posts/Thinking-in-Stream-Video/Fig3&4-Efficiency-Analysis.png)

## 6. 局限与展望

原文未单独设置局限性章节，也未列出具体的未来工作计划。下面是个人理解：

1. **各奖励的独立贡献尚未验证。** 缺少分别移除格式、时间和正确性奖励的消融，难以判断各项的必要性与贡献大小。
2. **资源分配缺少自适应机制。** 视觉窗口和推理预算采用预设参数，未根据硬件资源、视频特征动态调整。
3. **长期缓存仍持续增长。** 视觉 KV 受窗口限制，但历史推理与回答的 KV 持续累积，总缓存并非固定。
4. **语义压缩可能遗漏视觉细节。** 旧视觉 KV 删除后，若后续问题涉及推理中未记录的细节，模型难以回查。
5. **错误推理可能污染后续记忆。** 错误的空间判断一旦写入 CoT，可能成为后续推理的错误前提，影响时空跟踪与建图；论文未专门评估该风险。
6. **跨硬件实时性尚待验证。** 高效后端依赖 CUDA Graph 等优化，其在其他硬件及资源受限设备上的表现仍需测试。

## 7. 总结

论文提出 ThinkStream，以 Watch–Think–Speak 循环实现连续视频中的增量推理与交互。RCSM 保留近期视觉 KV，并将历史推理和回答作为语义记忆；流式 RLVR 通过格式、响应时间和答案正确性奖励训练模型；基于 CUDA Graph 的后端支持动态 KV 删除与高效解码。

实验中，ThinkStream-3B 的 OVO-Bench 总平均分为 59.66，StreamingBench Real-Time 为 75.00，VideoMME 与 LongVideoBench 分别为 61.9 和 56.4。作者报告，该方法在提升流式视频理解表现的同时保持较低处理延迟，并保留了标准离线视频理解能力。
