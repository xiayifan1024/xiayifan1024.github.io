---
title: "论文阅读: SpatialReasoner: Towards Explicit and Generalizable 3D Spatial Reasoning"
date: 2026-12-15
tags: ["哈工大", "文献阅读", "Spatial Intelligence", "Chain of Thought"]
excerpt: "SpatialReasoner 将物体的位置和朝向写入思维链，利用显式三维表示计算距离和夹角，进而判断空间关系。"
render_with_liquid: false
math: true
---

## 论文信息

[SpatialReasoner: Towards Explicit and Generalizable 3D Spatial Reasoning](https://papers.nips.cc/paper_files/paper/2025/hash/cdd63c6c813a6ec826051b6a49f11b5e-Abstract-Conference.html)

- **作者：** Wufei Ma、Yu-Cheng Chou、Qihao Liu、Xingrui Wang、Celso M de Melo、Jianwen Xie、Alan Yuille。前三位为共同第一作者。
- **机构：** 约翰斯·霍普金斯大学、DEVCOM Army Research Laboratory、Lambda Inc.
- **会议：** NeurIPS 2025
- **项目页面：** [SpatialReasoner](https://spatial-reasoner.github.io/) · [GitHub](https://github.com/johnson111788/SpatialReasoner)

> **阅读动机：** 在设计面向行动规划的智能体时，大模型在空间推理上还存在一些问题，尤其是根据指令生成的目的地坐标往往不够准确。基于此篇较为经典的论文调研智能体如何结合图像和文本信息，在未知场景中识别目标、判断空间关系，并确定可到达的目的地。

## 中文摘要

现有方法通过三维视觉问答数据微调视觉语言模型，提升了模型的空间推理能力。但这类模型通常隐式地处理空间关系，即使生成较长的思维链，仍可能在简单的三维空间问题上出错。作者提出 SpatialReasoner，在三维感知、计算与推理之间共享**显式三维表示（Explicit 3D Representations）**。模型先从图像中预测物体的位置和朝向，再依据问题计算距离或夹角，最后判断空间关系。作者利用推理轨迹中的三维信息分析模型的感知和计算错误。实验表明，SpatialReasoner 在 3DSRBench 上的平均准确率较 Gemini 2.0 Flash Thinking 提高了 9.2 个百分点，并在后训练阶段未见的多物体关系题上优于仅进行监督微调的模型。

## 1. 文章结构

| 原文章节 | 回答的问题 |
| --- | --- |
| §1 引言 | 现有视觉语言模型在三维空间推理中存在哪些问题 |
| §2 相关工作 | 三维空间推理、显式表示、后训练与测试时计算各有哪些研究 |
| §3.1–3.2 Overview & Learning Explicit 3D Representations | 三个阶段如何共享位置、朝向等三维信息 |
| §3.3 Training Strategies | 如何通过监督微调和强化学习训练模型，奖励如何设计 |
| §3.4 Training Data | 如何生成三维伪标注、问答数据及推理轨迹 |
| §4.1–4.2 实验设置与主实验 | 模型在 3DSRBench、CV-Bench-3D 和 GQA 上的表现如何 |
| §4.3 消融实验 | 训练方式、数据质量、显式表示和奖励设计分别有什么影响 |
| §4.4 Interpreting Failure Modes | 如何单独评估三维感知与计算能力 |
| §5 结论 | 显式表示与分阶段训练取得了哪些效果 |
| 附录 A–B | 方法的局限、各模型的训练数据与超参数 |
| 附录 C–E | 二维距离提供的捷径、补充实验及开放资源 |

## 2. 引言与相关工作

### 2.1 研究动机

“从图中男子的视角看，水瓶在他的左侧还是右侧？”水瓶位于画面左侧，男子面向镜头，因此水瓶位于男子的右侧。

![Figure 1. 从人物的视角判断水瓶在其左侧还是右侧](/assets/images/posts/SpatialReasoner/figure-1.png)

| 模型 | 判断依据 | 回答 |
| --- | --- | --- |
| Qwen2.5-VL-72B | 直接作答，未给出推理过程 | 左侧 |
| ChatGPT o3 | 根据人物手中的锡纸包装推测水瓶的位置 | 左侧 |
| Gemini 2.0 Flash Thinking | 判断人物朝向，沿人物面向的方向作假想直线，再判断水瓶位于直线的哪一侧 | 左侧 |
| SpatialReasoner | 估计人物和水瓶的位置，计算人物指向水瓶的向量与人物左向量的夹角 | 右侧 |

Gemini 2.0 Flash Thinking 已经识别出人物面向镜头，但在判断水瓶相对于人物的位置时仍然出错。SpatialReasoner 将人物自身的左方向表示为三维向量。给定这个向量和两个物体的位置，就可以单独检查后续计算。

### 2.2 与相关工作比较

| 研究方向 | 已有工作 | 本文方法 |
| --- | --- | --- |
| 三维空间问答 | SpatialVLM、SpatialRGPT、SpatialLLM 等利用深度、位置等信息构造空间问答数据 | 将解题过程中的位置、朝向及计算结果写入训练样本 |
| 显式三维表示 | PO3D 等工作在模拟环境中解析物体属性，并基于结构化表示推理 | 在真实图像问答中，由视觉语言模型根据问题生成所需的三维量 |
| 多模态推理 | 通过 CoT 将问题分解为多个自然语言步骤 | 在步骤间传递可复算的向量、距离和夹角 |

## 3. 显式三维空间推理

![Figure 2. 以人物左右判断为例，按需预测三维信息并完成计算](/assets/images/posts/SpatialReasoner/figure-2.png)

将推理过程分为三步。仍以水瓶为例。

| 阶段 | 需要回答的问题 | 中间结果 |
| --- | --- | --- |
| 3D Parsing | 人和水瓶分别在哪？人的左侧朝向哪里？ | 两个位置向量、一个方向向量 |
| 3D Computation | 从人指向水瓶的向量与人的左向量夹角多大？ | 余弦值、夹角 |
| 3D Spatial Reasoning | 该夹角大于还是小于 90°？ | 水瓶在人物右侧 |

### 3.1 校准后的相机坐标系（Calibrated Camera 3D Space）

![Figure 3. 原始相机坐标系与校准后的相机坐标系](/assets/images/posts/SpatialReasoner/figure-3.png)

相机斜向下拍摄地面。假设地面上放了两个等高的箱子，一个离相机近，一个离相机远。如果直接沿着倾斜相机的坐标轴比较两个箱子顶部的位置，前后距离的变化也会影响比较结果。

根据相机外参调整坐标系，使 $$z$$ 轴与世界坐标系的竖直方向对齐，高度零点位于地面附近。对于两个物体上的点 $$p_i=(x_i,y_i,z_i)$$ 和 $$p_j=(x_j,y_j,z_j)$$，可以直接比较 $$z_i$$ 和 $$z_j$$ 判断高低。当两点等高时，其三维距离可以简化为水平面内的二维距离。

### 3.2 三维感知、计算与推理

以 Figure 1 的模型输出为例整理计算过程。

![Figure 1. ](/assets/images/posts/SpatialReasoner/figure-1-SpatialReasoner.png)

| 符号 | 含义 | 图中数值 |
| --- | --- | --- |
| $$p$$ | 人物的位置 | $$(0.0,0.5,1.0)$$ |
| $$q$$ | 水瓶的位置 | $$(0.2,0.4,0.6)$$ |
| $$\ell$$ | 以人物为参照的左方向向量 | $$(-0.9,-0.1,0.5)$$ |
| $$d$$ | 从人物指向水瓶的向量 | 由 $$q-p$$ 计算 |

当 $$d$$ 和 $$\ell$$ 均为非零向量时，二者夹角 $$\theta$$ 满足

$$
\cos\theta=\frac{\ell^\top d}{\|\ell\|_2\|d\|_2}.
$$

因为分母恒正，只需要看分子的正负就可以判断左右。内积为正时水瓶偏左，为负时偏右，等于零时水瓶处在左右的分界面上。

### 3.3 源码解读

论文将推理划分为三维感知、计算与判断三个阶段。以 Figure 1 为例，模型给出人和水瓶的位置以后，夹角是由谁计算的？

**（1）图像和问题如何输入模型？**

[评测脚本](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/local_scripts/infer_spatialreasoner.sh#L16-L21)调用 `infer.py`。其中，`prepare_test_messages` 将问题与备选答案拼成文本，并在用户消息中留出图像的位置。[系统提示词](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/src/spatial_reasoner/prompt.py#L1-L6)要求将推理过程和最终答案分别写入 `<think>` 和 `<answer>` 标签。提示词中没有给出人物坐标、左向量或计算夹角的公式。

源码位置见 [src/eval/infer.py，第 75–92 行](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/src/eval/infer.py#L75-L92)。

```python
text = [processor.apply_chat_template(msg, tokenize=False, add_generation_prompt=True) for msg in batch_messages[0]]
# ...
image_inputs = [decode_image(image_string) for image_string in batch_messages[1]]


inputs = processor(
    text=text,
    images=image_inputs,
    padding=True,
    return_tensors="pt",
)
inputs = inputs.to(model.device)
```

这里的 `batch_messages[0]` 保存对话，`batch_messages[1]` 保存对应的图像。前者通过对话模板转换为文本，后者解码为图像，两者一起交给 `processor` 处理。

**（2）三维感知、计算与判断如何衔接？**

源码位置见 [src/eval/infer.py，第 94–109 行](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/src/eval/infer.py#L94-L109)。

```python
generated_ids = model.generate(**inputs, **generate_kwargs, use_cache=True) # do_sample=False
generated_ids_trimmed = [
    out_ids[len(in_ids):] for in_ids, out_ids in zip(inputs.input_ids, generated_ids)
]
batch_output_text = processor.batch_decode(
    generated_ids_trimmed, skip_special_tokens=True, clean_up_tokenization_spaces=False
)
return batch_output_text
```

对一个批次，脚本只调用一次 `model.generate`。生成序列的前半部分包含原始输入，因此先按每条输入的长度切掉前缀，再解码新增的 token。

回到水瓶的例子。人物位置、左向量、余弦值和最终的“右侧”都出现在同一段生成文本中。这条评测路径没有在生成坐标后暂停、调用几何函数求夹角，再把结果交还模型。§3.2.1 的复算正好可以用来检查模型写出的数值能否相互对应。

**（3）代码里哪里能看到这道题需要哪些三维量？**

在三维过程奖励的实现中，作者为不同题型列出了预期出现的内容。与 Figure 1 对应的左右判断可以查看 `REQUIRED_PHRASES` 中的这一项。

源码位置见 [src/spatial_reasoner/reward.py，第 157–167 行](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/src/spatial_reasoner/reward.py#L157-L167)。

```python
'orientation_on_the_left': [[phrases_dict["location"]], [phrases_dict["location"]], [phrases_dict["vector"]],
                            [phrases_dict["left"]], [phrases_dict["cosine"],phrases_dict["angle"]]],
```

前两组 `location` 对应两个物体的位置，`vector` 对应相对位移，`left` 对应人物的左方向。最后一组中的 `cosine` 和 `angle` 可以相互替代。这个列表用于训练时检查生成文本，推理时不会按列表逐步调用计算函数。具体评分方式见 §4.2.3。

## 4. SpatialReasoner 训练方法

![Figure 4. 第一阶段通过 SFT 学习显式三维表示，第二阶段通过 RL 训练空间问答](/assets/images/posts/SpatialReasoner/figure-4.png)

### 4.1 监督微调（Supervised Fine-Tuning，SFT）

作者在 Qwen2.5-VL-7B 上进行监督微调，训练样本由图像、问题和包含显式三维表示的推理过程及答案组成。以 Figure 1 为例，模型需要依次生成物体位置、人物左向量、相对位移、夹角和左右判断。

为说明哪些内容受到监督，将图像和问题记为 $$x$$，推理过程与答案拼接得到的目标序列记为 $$y=(y_1,\ldots,y_T)$$。只考虑回答部分时，最大似然训练对应的损失可写为

$$
\mathcal L_{\mathrm{SFT}}=-\sum_{t=1}^{T}\log \pi_\theta(y_t\mid x,y_{<t}).
$$

其中 $$\pi_\theta$$ 表示模型给出的条件概率。位置坐标和角度作为目标序列中的 token 参与训练。以角度为例，训练时模型学习生成示范中的数字，论文没有为角度单独定义回归损失。

#### 4.1.1 源码解读

**（1）显式三维信息如何进入训练样本？**

在 `collate_fn` 中，带空间问题的样本与 LLaVA 对话样本分开处理。下面截取空间问答分支。

源码位置见 [src/spatial_reasoner/sft.py，第 110–132 行](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/src/spatial_reasoner/sft.py#L110-L132)。

```python
converted_sample = [
        {"role": "user", "content": [
            {"type": "image", 'image': image},
            {"type": "text", "text": question}]
            },
        {"role": "assistant", "content": [
            {"type": "text", "text": example['answer_cot']}]},
    ]
samples.append(converted_sample)
```

用户消息包含图像和问题，助手消息直接使用 `answer_cot` 字段。以 Figure 1 为例，示范中的位置、方向、夹角和答案都随文本进入模型。要查看模型具体学了怎样的三维表示，首先应检查数据集里的 `answer_cot`。

**（2）哪些 token 参与损失计算？**

源码位置见 [src/spatial_reasoner/sft.py，第 151–166 行](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/src/spatial_reasoner/sft.py#L151-L166)。

```python
batch = processor.apply_chat_template(samples, tokenize=True, return_dict=True, return_tensors="pt", padding=True)

labels = batch["input_ids"].clone()  # Clone input IDs for labels
labels[labels == processor.tokenizer.pad_token_id] = -100  # Mask padding tokens in labels

# Ignore the image token index in the loss computation (model specific)
if isinstance(processor, Qwen2_5_VLProcessor):  # Check if the processor is Qwen2VLProcessor
    image_tokens = [151652, 151653, 151655]  # Specific image token IDs for Qwen2VLProcessor
else:
    image_tokens = [processor.tokenizer.convert_tokens_to_ids(processor.image_token)]  # Convert image token to ID

# Mask image token IDs in the labels
for image_token_id in image_tokens:
    labels[labels == image_token_id] = -100  # Mask image token IDs in labels

batch["labels"] = labels  # Add labels to the batch
```

`labels` 从完整对话的 `input_ids` 复制而来。填充位置和指定的视觉特殊 token 被标记为 `-100`，计算交叉熵时忽略这些位置。写在回答里的坐标数字仍属于文本 token。

这里要区分公式与实现。上式单独写出了回答部分的条件生成损失。作者传给 [SFTTrainer](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/src/spatial_reasoner/sft.py#L173-L179) 的这段数据整理代码没有额外屏蔽用户问题的文本，因此仅从这里不能把实际监督范围理解为只包含助手回答。

### 4.2 强化学习（Reinforcement Learning，RL）

#### 4.2.1 GRPO 优化

第二阶段以 SFT 模型为初始策略，采用组相对策略优化（Group Relative Policy Optimization，GRPO）。对同一个图像和问题，模型采样多条回答，根据组内各回答的相对奖励更新策略。该阶段使用带正确答案的空间问答样本，无需为每道题提供完整的参考推理轨迹。

#### 4.2.2 奖励设计

| 奖励 | 检查内容 | 最终模型是否使用 |
| --- | --- | --- |
| 正确性奖励 | 模型选择的答案是否正确 | 是 |
| 格式奖励 | 输出是否符合规定的结构 | 是 |
| 推理步骤奖励 | 是否出现 First、Next 等步骤标识 | 否 |
| 三维过程奖励 | 所需的位置、方向等表达及数值格式是否匹配 | 否 |

后两项用于考察缺少完整 CoT 示范时，模型能否自行组织推理步骤。三维过程奖励检查文本模式及出现次数，未逐项校验坐标和夹角。最终训练配置还移除了 GRPO 中的 KL 散度惩罚项。

#### 4.2.3 源码解读

**（1）最终模型启用了哪些奖励？**

[完整模型的启动脚本](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/local_scripts/spatialreasoner.sh#L13-L21)调用 `grpo.py`，并读取下面的配置。

源码位置见 [recipes/Qwen2.5-VL-7B-Instruct/grpo/config_demo.yaml，第 16–39 行](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/recipes/Qwen2.5-VL-7B-Instruct/grpo/config_demo.yaml#L16-L39)。

```yaml
reward_funcs: ['accuracy', 'format']
beta: 0.0
# ...
num_generations: 4
```

[奖励函数注册表](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/src/spatial_reasoner/grpo.py#L132-L139)将配置中的名称映射到相应函数。这份配置下，完整模型每题采样 4 条回答，启用 `accuracy_reward` 和 `format_reward`，KL 惩罚系数为 0。[三维过程奖励消融脚本](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/local_scripts/spatialreasoner-zero-3DRwd.sh#L13-L18)则通过命令行额外启用 `process` 和 `reasoning_steps`。

**（2）答案正确与格式正确是怎样判定的？**

源码位置见 [src/spatial_reasoner/reward.py，第 85–123 行](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/src/spatial_reasoner/reward.py#L85-L123)。

```python
def accuracy_reward(completions, question, answer, question_index, A, B, C, D, **kwargs):
    """Reward function that checks if the completion is the same as the ground truth."""
    contents = [completion[0]["content"] for completion in completions]
    rewards = []
    for content, q, sol, ind, a, b, c, d in zip(contents, question, answer, question_index, A, B, C, D):

        choices = build_choices([a, b, c, d])
        content_match = re.search(r'<answer>(.*?)</answer>', content, re.DOTALL)
        extracted_content = content_match.group(1).strip() if content_match else content.strip()
        option_not_matched = detect_not_matching(extracted_content, choices)
        if option_not_matched:
            return 0.0

        ret = can_infer(extracted_content, choices)
        reward = 1.0 if ret == sol else 0.0
        # ...
        rewards.append(reward)
    return rewards
# ...
def format_reward(completions, **kwargs):
    """Reward function that checks if the completion has a specific format."""
    pattern = r"^<think>.*?</think>\s*<answer>.*?</answer>$"
    completion_contents = [completion[0]["content"] for completion in completions]
    matches = [re.match(pattern, content, re.DOTALL | re.MULTILINE) for content in completion_contents]
    return [1.0 if match else 0.0 for match in matches]
```

正确性奖励先提取 `<answer>` 中的内容，缺少标签时回退到整段文本，再尝试匹配选项。上面保留了通常的选项匹配逻辑，省略了选项内容全部相同时的特殊处理及调试日志。格式奖励则用正则表达式检查两组标签的排列。

假设一道题的正确选项为 B。两条回答分别在 `<think>` 中写出 141° 和 148°，均在 `<answer>` 中给出 B。只要格式匹配、选项识别正确，两条回答的总奖励都是 2。

**（3）三维过程奖励是否会检查计算结果？**

源码位置见 [src/spatial_reasoner/reward.py，第 192–227 行](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/src/spatial_reasoner/reward.py#L192-L227)。

```python
for completion, cat in zip(completions, category):
    content = completion[0]["content"]
    required_groups = REQUIRED_PHRASES[cat]
    required_counter = Counter(group_key(g) for g in required_groups)
    # ...
    pattern_match_counts = {id(p): len(p.findall(content)) for p in phrases_dict.values()}
    # ...
    denom = TP + TN + FP + FN
    reward = (TP + TN) / denom if denom > 0 else 1.0
    rewards.append(reward)
```

`required_counter` 记录当前题型需要各类表达出现几次，`pattern_match_counts` 统计实际匹配次数。中间省略的代码将可相互替代的表达归组，再统计匹配、缺失和多余的次数。这里的 TP、TN、FP、FN 描述的是文本模式的匹配情况。

例如，[位置与夹角的正则表达式](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/src/spatial_reasoner/reward.py#L141-L154)会检查相应短语后有没有符合写法的数字。即使两个位置都写对了，后面的位移算错了，只要相关表达满足匹配要求，这一项也无法检出减法错误。

**（4）一条回答的奖励如何作用到推理过程？**

源码位置见 [src/spatial_reasoner/trainer/grpo_trainer.py，第 839–851 行](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/src/spatial_reasoner/trainer/grpo_trainer.py#L839-L851)。

```python
rewards = rewards_per_func.sum(dim=1)

# Compute grouped-wise rewards
mean_grouped_rewards = rewards.view(-1, self.num_generations).mean(dim=1)
std_grouped_rewards = rewards.view(-1, self.num_generations).std(dim=1)

# Normalize the rewards to compute the advantages
mean_grouped_rewards = mean_grouped_rewards.repeat_interleave(self.num_generations, dim=0)
std_grouped_rewards = std_grouped_rewards.repeat_interleave(self.num_generations, dim=0)
advantages = (rewards - mean_grouped_rewards) / (std_grouped_rewards + 1e-4)
```

`rewards_per_func` 的每一行对应一条回答，每一列对应一项奖励。先对每行的各项奖励求和得到每条回答的总分，再按题目分组。若一组四条回答的总分为 `[2, 2, 1, 1]`，组内均值为 1.5，按代码中 `std` 默认的样本标准差计算，优势值约为 `[0.866, 0.866, -0.866, -0.866]`。

源码位置见 [src/spatial_reasoner/trainer/grpo_trainer.py，第 943–954 行](https://github.com/johnson111788/SpatialReasoner/blob/adf1c0b7fa8de55f5b4bd5e6210095307f413a7a/src/spatial_reasoner/trainer/grpo_trainer.py#L943-L954)。

```python
coef_1 = torch.exp(per_token_logps - old_per_token_logps)
coef_2 = torch.clamp(coef_1, 1 - self.epsilon, 1 + self.epsilon)
per_token_loss1 = coef_1 * advantages.unsqueeze(1)
per_token_loss2 = coef_2 * advantages.unsqueeze(1)
per_token_loss = -torch.min(per_token_loss1, per_token_loss2)
if self.beta != 0.0:
    per_token_loss = per_token_loss + self.beta * per_token_kl
loss = (per_token_loss * completion_mask).sum() / completion_mask.sum()
```

`coef_1` 表示当前策略和旧策略在各 token 上的概率比，`coef_2` 是裁剪后的结果。`advantages.unsqueeze(1)` 将每条回答的优势值沿 token 维度广播，再通过 `completion_mask` 对有效生成位置求平均。

这意味着同一条回答中的坐标、夹角和选项共享一个优势值，各 token 的概率比和梯度仍可能不同。若同一题的四条回答全部格式正确且选对答案，即使它们给出的坐标不同，组内优势值也全部为 0。这与 Table 7 中值得关注的问题相呼应。仅凭最终答案给分，训练时很难区分哪一条回答中的坐标更准确。

## 5. 实验

### 5.1 数据选择与训练策略

#### 5.1.1 数据选择

##### (1) 数据来源与构建流程

作者从 OpenImages 中选取图像，借助分割、深度估计和姿态估计等模型生成物体级伪标注，再根据规则得到空间关系。漏掉一个物体或者将某个物体的朝向估反，都有可能改变最终答案。为此，作者过滤了过于拥挤的场景、难以分割或估计姿态的类别以及部分边界样本，并对其中一部分数据进行人工核验。

##### (2) 训练数据类型

基于这些标注，作者构造了三类数据。下表中的问题是为说明区别所举的例子。

| 数据 | 训练内容 | 例子 |
| --- | --- | --- |
| Basic3D-QA | 基本三维感知与计算 | 人的位置是多少？给定两个位置，计算二者的距离 |
| SR-QA | 空间关系问答 | 水瓶在人物的哪一侧？右侧 |
| SR-CoT | 带显式三维表示的分步推理 | 先给出位置和左向量，再计算夹角，最后回答右侧 |

##### (3) 评估数据

| 数据集 | 本文考察的内容 |
| --- | --- |
| 3DSRBench | 共 2,100 道题，分为高度、位置、朝向和多物体关系四类 |
| CV-Bench-3D | 深度与距离，本文仅选取 CV-Bench 中的三维任务 |
| GQA | 视觉问答与组合推理，除总分外还考察比较、查询、验证等子类 |
| 人工核验的 300 道题 | 单独评估三维感知及给定三维信息后的计算能力，见 §4.4 和 Table 7 |

#### 5.1.2 训练策略

根据附录 B 整理。下文将 SpatialReasoner-SFT、SpatialReasoner-Zero 分别简写为 SFT 和 Zero。

| 模型 | 监督微调数据 | 后续训练 | 训练脚本 |
| --- | --- | --- | --- |
| SFT | 24k SR-CoT + 24k LLaVA | 无 | `spatialreasoner-sft.sh` |
| Zero | 跳过专门的 SFT | 1.2k SR-QA，RL | `spatialreasoner-zero.sh` |
| SpatialReasoner | 同 SFT | 1.2k SR-QA，RL | `spatialreasoner.sh` |
| SFT (+HQ SFT) | 同 SFT | 1.2k SR-QA，SFT | — |

脚本名来自[作者仓库的训练说明](https://github.com/johnson111788/SpatialReasoner)，均位于 `local_scripts/` 目录。各变体的数据量和下列超参数以论文附录 B 为准。

| 参数 | SFT | RL |
| --- | ---: | ---: |
| 训练轮数 | 10 | 100 |
| Batch size（原文报告） | 6 | 12 |
| 学习率 | $$5\times10^{-6}$$ | $$5\times10^{-7}$$ |
| Warm-up 比例 | 0.1 | 0.1 |
| 学习率调度 | Cosine | Cosine |

训练使用 4 张 NVIDIA H100 80GB，RL 阶段使用其中 1 张 GPU 运行 vLLM。作者每 1,000 步评估一次，报告表现最好的检查点。

### 5.2 实验结果与分析

#### 5.2.1 主实验

##### 结论

1. SpatialReasoner 在 3DSRBench 上的平均准确率为 60.3%，较 7B 基座提升 11.9 个百分点，其中朝向类问题提升最大。
2. CV-Bench-3D 上，深度题提升 4.8 个百分点，距离题下降 9.9 个百分点。
3. GQA 的整体准确率从 58.8% 提升到 61.8%，略低于 SFT 的 62.0%。

##### (1) 3DSRBench

Table 1 中的部分结果如下，表内数值为准确率（%）。

| 模型 | Mean | Height | Location | Orientation | Multi-Object |
| --- | ---: | ---: | ---: | ---: | ---: |
| Qwen2.5-VL-7B-Instruct | 48.4 | 44.1 | 62.7 | 40.6 | 40.5 |
| Gemini 2.0 Flash | 49.8 | 49.7 | 68.9 | 32.2 | 41.5 |
| Gemini 2.0 Flash (thinking) | 51.1 | 53.0 | 67.1 | 35.8 | 43.6 |
| Zero | 54.0 | 46.4 | 67.3 | 48.4 | 47.2 |
| SFT | 58.3 | 51.9 | 73.5 | 50.7 | 50.3 |
| SpatialReasoner | **60.3** | 52.5 | **75.2** | **55.2** | **51.8** |

从基座到 SFT 提升了 9.9 个百分点，继续做 RL 又提升了 2.0 个百分点。其中朝向类问题在第二阶段的提升最大，由 50.7% 提升至 55.2%。

##### (2) CV-Bench-3D 与 GQA

下表摘录自 Table 2，数值为准确率（%）。

| 模型 | Depth | Distance | GQA Mean | GQA Compare |
| --- | ---: | ---: | ---: | ---: |
| Qwen2.5-VL-7B-Instruct | 82.5 | **83.2** | 58.8 | 71.5 |
| Zero | 77.5 | 81.8 | 60.2 | 67.9 |
| SFT | 85.2 | 71.5 | **62.0** | 72.2 |
| SpatialReasoner | **87.3** | 73.3 | 61.8 | **81.1** |

##### (3) 二维距离对三维问答的影响

![Figure 7. 左侧比较沙发和电视到参照物的距离，右侧比较两个人到狗的距离](/assets/images/posts/SpatialReasoner/figure-7.png)

看 Figure 7 左图。即便不清楚房间的布局，直接比较红框中心到蓝框、绿框中心的距离，也能选出沙发。再看右图，黑衣人的框中心在图像中离狗的框中心更近，实际离狗更近的却是红衣人。右图的框为论文展示时添加。

附录 C 中，作者直接比较参照物与两个候选物体的二维标注框中心距离，选择距离较小的物体。Table 6 将这一方法与两个模型进行比较。

| 方法 | CV-Bench-3D Distance | 3DSRBench Multi-Object-Closer-To |
| --- | ---: | ---: |
| 二维框中心距离 | 80.2% | 34.3% |
| Qwen2.5-VL-7B-Instruct | 83.2% | 49.4% |
| SpatialReasoner | 73.3% | 70.9% |

在 CV-Bench-3D 上，只用二维框中心距离就能答对八成。换到 3DSRBench，这种方法只能答对约三分之一。作者据此认为，模型在前一个数据集上可以利用二维距离与三维距离之间的相关性作答。

以相同的 7B 基座为参照，SpatialReasoner 在两个距离子集上的变化分别为 −9.9 和 +21.5 个百分点。原文 §4.2 中的 34.3% → 70.9% 采用二维框中心距离作为参照。

#### 5.2.2 泛化与消融实验

##### 结论

1. 移除多物体训练题后，Zero 在多物体题上的准确率最高，SpatialReasoner 在全部题型上的平均准确率最高。
2. 加入显式三维表示和分步计算示范后，SFT 的平均准确率提高 6.4 个百分点。
3. 在同一批人工核验数据上，第二阶段采用 RL 比继续采用 SFT 高 5.6 个百分点。

##### (1) 未见题型的泛化能力

作者将训练数据中涉及多物体关系的样本全部去掉，保留高度、位置和朝向等题型，再在原来的测试集上评估。由于训练数据减少，作者将训练轮数加倍。将 Table 1 和 Table 3 放在一起看，结果如下。

| 模型 | 保留多物体训练题时的多物体准确率 | 删除后的多物体准确率 | 删除后的全题准确率 |
| --- | ---: | ---: | ---: |
| SFT | 50.3% | 40.0% | 52.2% |
| Zero | 47.2% | **46.6%** | 53.7% |
| SpatialReasoner | **51.8%** | 43.4% | **56.4%** |

完整模型在删除前的多物体题上领先 Zero 4.6 个百分点，删除后反而落后 3.2 个百分点。SFT 下降了 10.3 个百分点，甚至略低于未做这轮后训练的基座（40.5%）。

##### (2) 显式三维表示与训练方式

| 研究问题 | 对照设置 | 3DSRBench 平均准确率 | 来源 |
| --- | --- | --- | --- |
| 显式表示及分步计算的影响 | 去掉上述内容 / 保留上述内容 | 51.9% / 58.3% | Table 4 |
| 第二阶段训练方式的影响 | SFT + SFT / SFT + RL | 54.7% / 60.3% | Table 5、Table 1 |
| KL 惩罚项的影响 | Zero 保留 KL / 移除 KL | 52.4% / 54.0% | Table 5 |
| 三维过程奖励相关实验 | Zero / Zero (w/ 3D Rwd) | 54.0% / 54.6% | Table 5 |

注意最后一组。附录 B 说明，Zero (w/ 3D Rwd) 在 RL 之前还使用了 12k 条 Basic3D-QA 和 12k 条 LLaVA 数据进行监督微调。因此，两个变体相差的 0.6 个百分点中还包含了训练数据和初始化方式变化的影响。

##### (3) 训练步数与数据规模

![Figure 5. 横轴为训练步数，纵轴为 3DSRBench 平均准确率](/assets/images/posts/SpatialReasoner/figure-5.png)

Figure 5 中，蓝线为 SFT，红线为 SFT 后接 RL。SFT 在约 4k 步时达到图中的最高点，继续训练后得分下降。RL 曲线在早期也有波动，约 4k 步后相对平稳。

![Figure 6. 在 1.2k 条人工核验样本的基础上加入未经人工核验的数据](/assets/images/posts/SpatialReasoner/figure-6.png)

Figure 6 改变了横轴的含义。作者保留 1.2k 条人工核验数据，逐步加入未经核验的数据。SFT 随样本增加逐渐提高，RL 的最高点却出现在仅使用人工核验数据时。

#### 5.2.3 三维感知与计算的错误分析

在 §4.4 中，作者又将任务拆开。第一组给图像，要求模型估计物体的位置和朝向。第二组给出三维信息，让模型计算夹角、距离和深度。附录 Table 7 的结果如下。角度类指标以 30° 为容差，误差列沿用原表数值，原表未注明长度单位。

| 环节 | 指标 | SFT | SpatialReasoner |
| --- | --- | ---: | ---: |
| 三维感知 | 朝向准确率 ↑ | 35.5% | 31.0% |
| 三维感知 | 位置平均误差 ↓ | 0.91 | 1.05 |
| 三维计算 | 夹角准确率 ↑ | 55.0% | 52.5% |
| 三维计算 | 距离平均误差 ↓ | 0.17 | 0.19 |
| 三维计算 | 深度平均误差 ↓ | 0.13 | 0.25 |

可以看到，五项指标均出现了不同程度的退化。两张表中都有一列叫 Location，Table 1 统计位置关系题答对了多少，Table 7 则直接统计预测位置与标注位置之间的误差。

具体而言，加入 RL 后，位置关系题准确率由 73.5% 提升至 75.2%，位置估计误差由 0.91 增至 1.05。朝向关系题准确率由 50.7% 提升至 55.2%，单独预测朝向的准确率则由 35.5% 降至 31.0%。

作者认为这一现象可能与奖励设计有关。以 Figure 1 为例，若两条回答的格式均符合要求，夹角分别写成 141° 和 148°，最终都选择右侧，两者得到的正确性奖励相同。

## 6. 局限与展望

附录 A 中，作者指出两点局限。

1. **对推理示范仍有依赖。** 仅使用 RL 训练的 Zero 在未见多物体题上表现较好，但难以稳定生成高质量的三维推理过程。
2. **推理步骤未根据问题难度调整。** 简单问题也会执行完整的多步计算。作者提出，可对简单问题直接利用视觉线索和常识作答，将显式三维计算用于复杂问题。

结合上述实验，还有以下几点个人理解。

1. **中间数值的准确性缺少约束。** 可以分别加入位置、朝向和计算结果奖励，比较最终问答准确率和中间量误差的变化。
2. **感知错误对最终答案的影响尚未量化。** Table 7 分别评估了感知与计算。若在同一批题上用真值替换预测位置或朝向，再统计有多少错题转为正确，可以进一步区分两类错误。
3. **跨视角定位能力仍需验证。** 相机坐标系完成竖直方向校准后，不同视角下的原点和水平朝向仍可能不同。本文的单图问答实验未考察模型能否将同一目标定位到统一地图上。

## 7. 总结

SpatialReasoner 将物体位置、朝向等三维信息显式写入推理过程，通过 SFT 学习生成并使用这些信息，再通过 GRPO 优化空间问答表现。

完整模型在 3DSRBench 上的平均准确率为 60.3%。移除多物体训练题后，Zero 在该类问题上取得了 46.6% 的准确率，高于 SFT 的 40.0% 和完整模型的 43.4%。单独评估中间结果时，加入 RL 后位置、朝向等五项指标均有退化。因此，评估空间推理时还需要区分关系判断的准确率与几何量的估计误差。

## 附. 个人思考

### 空间问答做得更好，定位就更准吗？

在[空间智能综述](/blog/论文阅读-Spatial-intelligence-in-vision-language-models-a-comprehensive-survey/)中读到过专用空间模型跨任务泛化不足的问题。[OVO-S-Bench](/blog/论文阅读-OVO-S-Bench_A-Hierarchical-Benchmark-for-Streaming-Spatial-Intelligence-in-Multimodal-LLMs/) 的 Table 5 也有类似现象。以 VST-7B-RL 为例，相较于底座，即时感知（L1）提高了约 4.9 个百分点，全局建图（L4）却下降了约 6.7 个百分点。

再看 SpatialReasoner 的 Table 1 和 Table 7，加入 RL 后，位置关系题答得更准了，直接预测物体位置时的误差反而增大了。这组实验没有评估建图能力，但让我想到一个问题。**答对一道空间关系题，究竟需要多精确的坐标？**

### 从选对椅子到走到椅子旁边

假设智能体第一次进入一间办公室，收到指令“走到离窗户最近的那把椅子旁边”。如果只问哪把椅子最近，将所有物体的位置同时平移并按正比例缩放，即 $$p_i'=a p_i+b$$，其中 $$a>0$$，则有

$$
\|p_i'-p_j'\|_2=a\|p_i-p_j\|_2.
$$

距离的大小关系保持不变，选中的椅子也不会变。但在同一张地图上，坐标整体偏移一米，就可能把停靠点从椅子旁边移到墙后。

**个人猜想：** 如果训练主要奖励最终答案，模型可能学会了判断远近，却没有学到定位和建图所需的几何精度。要验证这一点，我想先固定图像、指令和地图，在模型已经选对椅子的样本上，比较加入位置监督前后的坐标误差和实际到达率。
