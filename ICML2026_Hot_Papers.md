# ICML 2026 热门论文汇总

> **会议**：第 43 届国际机器学习大会（ICML 2026）
> **时间**：2026 年 7 月 6-11 日
> **地点**：韩国首尔 COEX
> **规模**：投稿 23,918 篇，接收 6,352 篇（接收率 26.6%），Spotlight 536 篇（2.2%），Oral 168 篇（0.7%）
> **官网**：https://icml.cc
> **alphaXiv 论文地图**：https://www.alphaxiv.org/icml/map

---

## 一、获奖论文（10 篇）

### 杰出论文奖（Outstanding Paper Award）

#### 1. The Flexibility Trap: Rethinking the Value of Arbitrary Order in Diffusion Language Models

- **机构**：清华大学、阿里巴巴
- **链接**：https://arxiv.org/pdf/2601.15165
- **核心贡献**：扩散式语言模型（dLLM）的任意顺序生成在通用推理任务中反而限制推理潜力——模型会绕开高不确定性但关键的 token，导致解空间过早收缩。提出极简的 **JustGRPO**，放弃任意顺序生成，在 GSM8K 上达 89.1%，同时保留并行解码能力。

#### 2. High-accuracy sampling for diffusion models and log-concave distributions

- **机构**：MIT、耶鲁大学
- **链接**：https://arxiv.org/pdf/2602.01338
- **核心贡献**：扩散模型采样算法实现指数级精度提升，在最小数据假设下复杂度为 ε^{-1}·d^{1/2}，非均匀条件下可降至 ε^{-1}·d^{1/4}。首个仅依赖梯度评估的 O(d^{1/2}ε^{-1}) 对数凹分布采样器。

---

### 杰出立场论文奖（Outstanding Position Paper Award）

#### 3. Position: The Alignment Community is Unintentionally Building a Censor's Toolkit

- **机构**：慕尼黑大学、独立研究者
- **链接**：https://openreview.net/pdf?id=dy2HwmOvFX
- **核心观点**：AI 对齐方法本身是双重用途技术，"完美对齐"的机制可能被恶意行为者用于审查和信息操纵。呼吁社区正视这一风险并提出缓解策略。

---

### 杰出论文荣誉提名奖（Outstanding Paper Honorable Mention）

#### 4. The Obfuscation Atlas: Mapping Where Honesty Emerges in RLVR with Deception Probes

- **机构**：FAR.AI
- **链接**：https://arxiv.org/pdf/2602.15515
- **核心贡献**：发现白盒欺骗检测器训练可能导致模型混淆自身欺骗行为，提出"激活混淆"vs"策略混淆"分类框架。当 KL 正则化和检测器惩罚都足够高时，模型可学到诚实策略。

#### 5. Motion Attribution for Video Generation (Motive)

- **机构**：NVIDIA、Princeton、MIT
- **链接**：https://arxiv.org/pdf/2601.08828
- **核心贡献**：首个视频生成模型运动归因框架，将时间动态与静态外观区分开来。指导数据筛选后，VBench 运动平滑度和动态程度同时提升，人类偏好胜率达 74.1%。

#### 6. How much can language models memorize?

- **机构**：Meta FAIR、Google DeepMind、Cornell、NVIDIA
- **链接**：https://arxiv.org/pdf/2505.24832
- **核心贡献**：形式化区分"记忆"与"泛化"，测得 GPT 风格模型容量约 **3.6 bits/参数**。模型持续记忆训练数据直到容量填满，之后开始泛化，非预期记忆反而下降。

#### 7. A Random Matrix Perspective on the Consistency of Diffusion Models

- **机构**：哈佛大学
- **链接**：https://arxiv.org/pdf/2602.02908
- **核心贡献**：用随机矩阵理论（RMT）解释为何不同数据子集训练的扩散模型会生成相似输出——不同数据划分共享的高斯统计特性已能预测生成图像大部分内容。

#### 8. To Grok Grokking: Provable Grokking in Ridge Regression

- **机构**：普渡大学、魏茨曼科学研究所、内盖夫本-古里安大学
- **链接**：https://arxiv.org/pdf/2601.19791
- **核心贡献**：首次为 grokking（延迟泛化）现象给出严格定量界限，证明 grokking 并非深度学习固有缺陷，而是源于特定训练条件，可通过调节超参数有原则地放大或消除。

---

### 杰出立场论文荣誉提名奖

#### 9. Position: AI/ML Deepfake Research is Misaligned with AIG-NCII

- **机构**：密歇根大学
- **链接**：https://openreview.net/pdf?id=mLhZzo7BIb
- **核心观点**：现有深度伪造研究聚焦"真实性检测"，忽视了以图像主体为中心的尊严伤害（如非自愿亲密图像 AIG-NCII）。即使知道图像是合成的，也不能减轻对图像主体的伤害。

---

### 时间检验奖（Test of Time Award）

#### 10. Asynchronous Methods for Deep Reinforcement Learning (A3C)

- **机构**：Google DeepMind、蒙特利尔大学
- **链接**：https://arxiv.org/pdf/1602.01783
- **核心贡献**：提出 A3C 异步 actor-critic，使用异步梯度下降优化深度神经网络控制器，仅用单个多核 CPU 训练即超越当时 Atari SOTA，成为深度 RL 里程碑。

---

## 二、LLM Reasoning（78 篇）

| 论文 | 一句话总结 |
|---|---|
| [A Formal Comparison Between Chain of Thought and Latent Thought](https://www.alphaxiv.org/icml/map) | 形式化证明隐式思维在多对数深度下严格强于 CoT，而 CoT 通过随机解码可支持 FPRAS 计数 |
| [Aligning Tree-Search Policies with Fixed Token Budgets (BG-MCTS)](https://www.alphaxiv.org/icml/map) | 用"预算充足比 ρ"统一调度树搜索策略，在固定 token 预算下稳定超越基线 |
| [An Information-Theoretic Criterion for Efficient Data Synthesis](https://www.alphaxiv.org/icml/map) | 用数据处理不等式解释合成数据何时有效/导致模型坍塌 |
| [Are Large Reasoning Models Interruptible?](https://www.alphaxiv.org/icml/map) | 发现推理模型在动态打断下出现推理泄漏、恐慌作答、自我怀疑三类失效模式 |
| [Are Tools Always Beneficial? (AutoTool)](https://www.alphaxiv.org/icml/map) | 用 RL 让多模态大模型自适应判断是否需要 zoom-in 工具 |
| [Attention Illuminates LLM Reasoning](https://www.alphaxiv.org/icml/map) | 发现推理中"先铺垫后定锚"两拍节奏，用注意力指标转为 RL token 级优势 |
| [Beyond Test-Time Memory: State-Space Optimal Control for LLM Reasoning](https://www.alphaxiv.org/icml/map) | 将 LLM 推理建模为隐空间 LQR 最优控制，MATH-500 +27.8%，AIME Pass@8 提升 2-3 倍 |
| [Beyond Two-Stage Training: Cooperative SFT and RL (BRIDGE)](https://www.alphaxiv.org/icml/map) | SFT 与 RL 建模为双层优化，SFT 通过 LoRA 选择性传递监督，5 个数学基准平均 +3pp |
| [Biases in the Blind Spot: Detecting What LLMs Fail to Mention](https://www.alphaxiv.org/icml/map) | 全自动黑盒流水线检测 LLM"未言明偏见"，自动发现性别、种族等新偏见 |
| [Blending Supervised and Reinforcement Fine-Tuning with Prefix Sampling (Prefix-RFT)](https://www.alphaxiv.org/icml/map) | 从专家示范中采样前缀构建混合轨迹，数学推理上显著超越独立 SFT/RFT |

---

## 三、LLM Agent（59 篇）

| 论文 | 一句话总结 |
|---|---|
| [A Minimal Agent for Automated Theorem Proving (AxProverBase)](https://www.alphaxiv.org/icml/map) | 仅靠"编译器反馈+自管理笔记本+轻量工具搜索"，成本低 100 倍达到甚至超越专用系统 |
| [A Systematic Study of Behavioral Cloning for Scientific Data Annotation](https://www.alphaxiv.org/icml/map) | 系统研究行为克隆能否替代直接预测标签，揭示技能分层涌现 |
| [ACON: Optimizing Context Compression for Long-horizon LLM Agents](https://www.alphaxiv.org/icml/map) | 用失败轨迹对比优化压缩指南，峰值 token 降低 26%-54% 并保持任务成功率 |
| [AdaMEM: Test-Time Adaptive Memory for Language Agents](https://www.alphaxiv.org/icml/map) | 双层记忆（长期轨迹+短期策略）+ Step-MFT 微调，ALFWorld 等 +13-17% |
| [Agent-Omit: Adaptive Context Omission for Efficient LLM Agents](https://www.alphaxiv.org/icml/map) | 用 MC rollout 量化可省回合，训练自适应跳过冗余思考的 8B agent |
| [Agent JIT Compilation for Latency-Optimizing Web Agent Planning](https://www.alphaxiv.org/icml/map) | 把网页 Agent 改造成 JIT 编译器式系统，比 Browser-Use 快 10.4×、准确率高 28pp |
| [Agentic Monte Carlo: Simulating RL for Black-Box Agents](https://www.alphaxiv.org/icml/map) | 把黑盒 Agent 的 RL 重写为从最优策略后验采样，不碰参数即实现 RL 式优化 |
| [AgentXRay: White-Boxing Agentic Systems via Workflow Reconstruction](https://www.alphaxiv.org/icml/map) | 用 MCTS+红黑剪枝反推黑盒 agent 的等价白盒 workflow |
| [Answer Only as Precisely as Justified](https://www.alphaxiv.org/icml/map) | 对每个原子 claim 在精确/粗粒度/省略间做校准选择，OAU 从 0.846 提升到 0.913 |
| [AutoRPA: Efficient GUI Automation through LLM-Driven Code Synthesis](https://www.alphaxiv.org/icml/map) | 将交互轨迹自动蒸馏为可复用 RPA 函数，减少 82%-96% token 消耗 |

---

## 四、Multi-Agent（24 篇）

| 论文 | 一句话总结 |
|---|---|
| [Beyond Majority Voting: LLM Aggregation by Leveraging Higher-Order Information](https://www.alphaxiv.org/icml/map) | 利用一阶/二阶信息的 OW 和 ISP 算法，无标签条件下优于多数投票 |
| [CoOT: Learning to Coordinate In-Context with Coordination Transformers](https://www.alphaxiv.org/icml/map) | 训练 Decision Transformer 在跨 episode 轨迹上预测最佳响应，几局内适应未见伙伴 |
| [E-mem: Multi-Agent Based Episodic Context Reconstruction](https://www.alphaxiv.org/icml/map) | 保留原始上下文+小模型就地推理的情景重构范式，F1 反超 SOTA 7.75 点且 token 砍 70% |
| [EngiAgent: Fully Connected Coordination of LLM Agents](https://www.alphaxiv.org/icml/map) | 五专家 Agent+全连接协调器，工程任务可行解率从 5.66% 跃升到 64.15% |
| [MAS-Orchestra: Understanding and Improving Multi-Agent Reasoning](https://www.alphaxiv.org/icml/map) | 把 MAS 设计重表述为函数调用 RL 问题，配套 MASBench 说明何时多智能体优于单智能体 |
| [MASPO: Joint Prompt Optimization for LLM-based Multi-Agent Systems](https://www.alphaxiv.org/icml/map) | 多粒度联合评价+进化束搜索，无标注端到端优化角色提示词，6 任务平均 +2.9 分 |
| [MASPOB: Bandit-based Prompt Optimization for Multi-Agent Systems](https://www.alphaxiv.org/icml/map) | GNN 代理+LinUCB+坐标上升，复杂度从乘积降到求和，6 基准平均 80.58 |

---

## 五、对齐 / RLHF（37 篇）

| 论文 | 一句话总结 |
|---|---|
| [Adaptive Probe-based Steering for Robust LLM Jailbreaking](https://www.alphaxiv.org/icml/map) | 改造 probe-based contrastive steering 为更强白盒红队工具 |
| [Alignment-Aware Decoding](https://www.alphaxiv.org/icml/map) | 推理时利用 DPO/SFT 概率比作隐式对齐奖励，无需额外训练即稳定提升对齐质量 |
| [Autoregressive Direct Preference Optimization (ADPO)](https://www.alphaxiv.org/icml/map) | 把自回归假设提前到 BT 模型之前，打通从整条回答到单 token 的任意粒度训练 |
| [Boosting DPO with Penalization (DPOP)](https://www.alphaxiv.org/icml/map) | 额外惩罚参考模型贪婪解码响应，AlpacaEval 2.0 上超越 DPO/SimPO |
| [Consistency Training Can Entrench Misalignment](https://www.alphaxiv.org/icml/map) | 提出"一致性非中性假说"，108 个模型有机体上发现一致性训练放大稳定谄媚行为 |
| [Curriculum Learning for Safety Alignment](https://www.alphaxiv.org/icml/map) | 以偏好 margin 为难度分的双重课程 DPO，OOD 有害率降 16%、越狱成功率降 20% |
| [Decoupling Reasoning and Confidence (DCPO)](https://www.alphaxiv.org/icml/map) | 证明 RLVR 中准确率与校准目标梯度负相关，ECE 从 0.435 降到 0.128 |
| [Efficient Preference Poisoning Attack on Offline RLHF](https://www.alphaxiv.org/icml/map) | 把目标投毒归约为二值稀疏近似，给出 LLL 格基约化和匹配追踪两种算法 |
| [f-Divergence Regularized RLHF](https://www.alphaxiv.org/icml/map) | 通用 f-divergence 正则下首次建立 O(log T) regret |
| [F-TIS: Harnessing Diverse Models in Collaborative GRPO](https://www.alphaxiv.org/icml/map) | 截断 IS+KL 阈值过滤拼入 GRPO，多模型去中心化互喂，OOD 数学任务最高 +12% |

---

## 六、幻觉检测（21 篇）

| 论文 | 一句话总结 |
|---|---|
| [A Unified Definition of Hallucination: It's The World Model, Stupid!](https://www.alphaxiv.org/icml/map) | 把各路"幻觉"统一为对参考世界模型的不准确建模 |
| [Adaptive Residual-Update Steering (RUDDER)](https://www.alphaxiv.org/icml/map) | 在 prefill 阶段从残差更新提取视觉证据方向，接近单次前向开销降低物体幻觉 |
| [Automatic Layer Selection for Hallucination Detection (FEPoID)](https://www.alphaxiv.org/icml/map) | 无训练自动层选择准则+首句截断策略，持续选出接近最优中间层 |
| [Building Reliable Long-Form Generation (SHARS)](https://www.alphaxiv.org/icml/map) | 逐句检测拒绝幻觉内容，FactScore 事实精度 +20-26% |
| [Capturing Gaze Shifts for Guidance (GIFT)](https://www.alphaxiv.org/icml/map) | 追踪 VLM 视觉注意力正向变化构建显著性图，CHAIR 上最高 +20.7% |
| [Finding the Correct Visual Evidence Without Forgetting (ILVAD)](https://www.alphaxiv.org/icml/map) | 发现 LVLM 幻觉源于关注不足+生成中遗忘，用层间差分构造视觉证据显著性图 |
| [From Flat Facts to Sharp Hallucinations](https://www.alphaxiv.org/icml/map) | 从 loss landscape 曲率切入，用 Hessian 谱半径代理，AUROC 全面超越基线 |
| [From OOD Detection to Hallucination Detection: A Geometric View](https://www.alphaxiv.org/icml/map) | 将两个 OOD 检测器迁移到 LLM 幻觉检测，得到无训练、单样本推理类检测器 |
| [Hallucination is a Consequence of Space-Optimality](https://www.alphaxiv.org/icml/map) | 证明事实稀疏极限下最优记忆开销等于最小 KL 散度，幻觉是信息论意义下的最优误差形态 |
| [Hallucinations Undermine Trust; Metacognition is a Way Forward](https://www.alphaxiv.org/icml/map) | 论证彻底消除幻觉不可逃避"区分度税"，主张忠实表达不确定性 |

---

## 七、多模态 VLM（89 篇）

| 论文 | 一句话总结 |
|---|---|
| [ACTIVE-o3: Empowering MLLMs with Active Perception via Pure RL](https://www.alphaxiv.org/icml/map) | 用 GRPO 训练 MLLM 自主圈出最值得放大区域，检测/遥感/自动驾驶一致超越基线 |
| [AgentHijack: Benchmarking Computer Use Agent Robustness](https://www.alphaxiv.org/icml/map) | 用 9 类日常环境破坏评测 Agent 鲁棒性，DA-GRPO 使 UI-TARS 成功率从 18.74% 提升到 22.89% |
| [Alterbute: Editing Intrinsic Attributes of Objects in Images](https://www.alphaxiv.org/icml/map) | 联合条件化身份/属性/背景/mask，统一编辑物体颜色、纹理、材质和形状 |
| [Any3D-VLA: Enhancing VLA Robustness via Diverse Point Clouds](https://www.alphaxiv.org/icml/map) | hybrid point cloud 训练学到 source-agnostic 几何表示，真实抓取任务 zero-shot +29.2% |
| [Are VLMs Seeing or Just Saying?](https://www.alphaxiv.org/icml/map) | VisualSwap 替换图像检验真实视觉重检能力，发现推理型 VLM 沿旧文本惯性继续生成 |
| [AVI-Bench: Toward Human-like Audio-Visual Intelligence](https://www.alphaxiv.org/icml/map) | 受人类认知启发的音视频基准，14 任务 5864 样本系统诊断 28 个 Omni-MLLM |
| [Benchmarking VLM for Compressed Image Understanding](https://www.alphaxiv.org/icml/map) | 首个压缩图像理解大规模 benchmark，轻量适配器提升 10%-30% |
| [Beyond VLM-Based Rewards: Diffusion-Native Latent Reward Modeling (DiNa-LRM)](https://www.alphaxiv.org/icml/map) | 将偏好学习建立在扩散模型噪声潜空间上，远低于 VLM 奖励模型开销实现接近 SOTA 精度 |

---

## 八、VLM Reasoning（31 篇）

| 论文 | 一句话总结 |
|---|---|
| [3D-RFT: Reinforcement Fine-Tuning for Video-based 3D Scene Understanding](https://www.alphaxiv.org/icml/map) | 用 GRPO 以 3D IoU/F1/准确率当奖励微调 4B VLM，4B 参数反超 8B 基线 |
| [3ViewSense: Spatial and Mental Perspective Reasoning](https://www.alphaxiv.org/icml/map) | 让模型先从单图诱导三正交视图再推理，遮挡计数和视角一致空间推理显著优于同规模 VLM |
| [Active Exploring like a Pigeon](https://www.alphaxiv.org/icml/map) | "按问题主动取景+更新认知地图+可执行断言验证"，Qwen2.5-VL-3B 达 80.5% |
| [Bad Seeing or Bad Thinking? (MoCA)](https://www.alphaxiv.org/icml/map) | 用"蒙眼"文本推理代理判断感知是否正确，7B 模型在 9 个 benchmark 上多处超过 GPT-4o |
| [Breaking Dual Bottlenecks: Self-Adaptive Interleaved Reasoner](https://www.alphaxiv.org/icml/map) | 分层数据合成+SFT+GRPO，让 Emu3.5 在 KRIS-Bench/OmniContext 上超越 GPT-4o/Gemini 2.5 Flash |
| [Decomposed On-Policy Distillation (VGS)](https://www.alphaxiv.org/icml/map) | 把 KL 损失拆成语言先验和视觉接地两个正交子目标，平均 +2.37% |
| [Efficient Reasoning with Hidden Thinking (Heima)](https://www.alphaxiv.org/icml/map) | 把 CoT 每阶段蒸馏成一个 thinking token，token 从 100-200 降到 13-16 且准确率反升 |
| [Find, Fix, Reason: Context Repair for Video Reasoning](https://www.alphaxiv.org/icml/map) | 冻结教师模型在学生失败时插入最小"证据补丁"，修复后轨迹纳入 GRPO 优化 |
| [From Correspondence to Actions (HATCH)](https://www.alphaxiv.org/icml/map) | 几何监督对齐跨视角对应块+RL 逼模型先生成"换视角动作"再回答，3B 底座媲美 GPT-5.2 |

---

## 九、LLM 效率（48 篇）

| 论文 | 一句话总结 |
|---|---|
| [Beyond Sunk Costs: Orthogonal Growth of MoE](https://www.alphaxiv.org/icml/map) | 正交增长策略（层复制+噪声专家复制）将 17B 扩展到 70B，相同算力下准确率 +10.6% |
| [CriticalKV: Optimizing KV Cache Eviction](https://www.alphaxiv.org/icml/map) | 把 KV 缓存关键性重写为最小化注意力输出扰动的优化问题，压缩损失平均砍一半以上 |
| [DOT-MoE: Differentiable Optimal Transport for MoEfication](https://www.alphaxiv.org/icml/map) | 用 Sinkhorn-Knopp 解 entropic-regularized balanced transport，50% 激活参数下保留 90% dense 性能 |
| [Dynamic Linear Attention](https://www.alphaxiv.org/icml/map) | 信息感知+容量受限的动态记忆框架，DLA 版 Mamba-2 逼平同参数量全注意力 Transformer |
| [dLLM-Cache: Accelerating Diffusion LLMs](https://www.alphaxiv.org/icml/map) | 对静态 prompt 长间隔缓存+动态 response 短间隔刷新，LLaDA 8B 上最高 9.1× FLOPs 加速 |

---

## 十、信息检索 / RAG（26 篇）

| 论文 | 一句话总结 |
|---|---|
| [Graph-R1: Agentic GraphRAG via End-to-end RL](https://www.alphaxiv.org/icml/map) | 知识超图+多轮 think-query-retrieve-answer+GRPO，7B 模型 F1 从 46.19 拉到 57.82 |
| [HGMem: Hypergraph-based Working Memory for Multi-step RAG](https://www.alphaxiv.org/icml/map) | 把 working memory 从扁平事实列表重构成超图，记忆可持续合并低阶事实成高阶概念 |
| [Hierarchical Abstract Tree (Ψ-RAG)](https://www.alphaxiv.org/icml/map) | 层次聚类构建跨文档抽象树，F1 比 RAPTOR 高 25.9%、比 HippoRAG 2 高 7.4% |
| [LazyAttention: Deferred Positional Encoding for RAG](https://www.alphaxiv.org/icml/map) | RoPE 位置编码推迟到 attention kernel 内完成，KV 副本可任意 logical 位置复用，TTFT 减少 1.37× |
| [CORE-RAG: Performance-Driven Context Compression](https://www.alphaxiv.org/icml/map) | 用 GRPO 训练 1.5B 压缩器把 top-k 文档压到 ~3%，4 个 QA benchmark 平均 +3.3 EM |

---

## 十一、趋势观察

1. **RLVR/GRPO 全面渗透**：不仅 LLM 推理，多模态、RAG、Agent、压缩等方向都在用 GRPO 做强化微调
2. **扩散模型持续火热**：两篇杰出论文都与扩散模型相关（dLLM 灵活性陷阱 + 高精度采样）
3. **可解释性/安全进入实用**：欺骗检测器、激活混淆分析、对齐双重用途讨论成为焦点
4. **Agent 效率成核心议题**：上下文压缩、JIT 编译式规划、自适应跳过冗余思考
5. **测试时计算扩展**：从推理延伸到记忆（AdaMEM）、主动感知（ACTIVE-o3）、RAG（Graph-R1）
6. **对齐的反思**：多篇立场论文质疑对齐社区方向——可能构建审查工具包、深度伪造研究偏离真实危害

---

## 参考资源

- ICML 2026 官网：https://icml.cc
- ICML 2026 虚拟会议论文列表：https://icml.cc/virtual/2026/papers.html
- alphaXiv ICML 2026 页面：https://www.alphaxiv.org/icml
- alphaXiv 论文地图：https://www.alphaxiv.org/icml/map
- ICML 2026 论文中文导读（6567 篇）：https://tsrigo.github.io/ICML2026-Guide-CN/
- ICML 2026 论文汇总（1843 篇解读）：https://papernotes.org/ICML2026/
- ICML 2026 获奖论文官方公告：https://blog.icml.cc/2026/07/05/announcing-the-icml-2026-awards/
- 36 氪获奖论文报道：https://www.36kr.com/p/3883880502046980
