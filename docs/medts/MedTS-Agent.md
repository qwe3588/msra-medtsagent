# MedTS-Agent New

---

# Introduction

在现代重症监护和长期健康监测中，临床决策高度依赖于对多模态、纵向电子健康记录（EHR）的综合分析。尽管深度学习在EHR建模方面取得了显著进展，但如何让模型像医生一样具备时序与医学相关性结合的推理能力，仍然是一个巨大的挑战。

随着大型语言模型的发展，其在医学问答和临床文本处理上展现了强大的潜力。然而，直接将通用LLM应用于复杂的临床时序分析面临着三个核心挑战：

1. **数值感知与特征提取的精度瓶颈**：LLM擅长处理语义信息，但在处理高频生理信号（如ECG的微小ST段抬高）或精确的数值趋势时，往往不如专用算法敏感。现有的端到端方法（如Time-LLM或直接Prompting）容易丢失关键的形态学特征。
2. **缺乏长程时序与动态因果推理**：临床诊疗是一个动态演变的过程。现有的EHR建模方法，如**Foresight**和 **EHR2Path**，虽然能够对患者的长期轨迹进行建模，但它们更多关注于预测下一个事件，而非解释当前异常的成因。简单的相关性匹配无法捕捉跨时间步的病理生理学因果链（例如，“三小时前的低血压导致了当前的急性肾损伤”）。
3. **幻觉与医学知识约束的缺失**：尽管RAG等技术可以引入外部知识来减少幻觉，但现有的方法大多是静态的——即检索通用的医学知识（如教科书定义）。然而，临床诊断需要将通用的静态医学知识（MKG）**与**个体的动态患者轨迹（PTG）进行有机结合。缺乏这种结合会导致模型生成看似合理但与患者历史状态矛盾的诊断。

为了解决上述问题，受 GraphCare 构建个性化图谱以及 Tree-of-Reasoning 多智能体协作推理的启发，我们提出了 MedTS-Agent，这是一个知识引导的时序感知智能体推理框架。

本研究的核心贡献如下：

1. **层级化患者轨迹图谱**：不同于简单的序列拼接，我们构建了一个包含次内（Intra-visit）稠密连接与次间（Inter-visit）稀疏关联的动态图谱，显式地建模了临床事件的时序演变。
2. **双图谱交互机制**：我们创新性地引入了医学知识图**与**患者轨迹图谱（PTG）的交互机制。MKG提供通用的病理生理学逻辑（如PrimeKG），而PTG提供个体的实证数据，两者结合实现**理论指导数据，数据验证理论**的推理模式。
3. **迭代式假设-验证推理**：模拟人类医生的诊断思维，我们设计了一个迭代式Agent。它不进行一次性预测，而是从显性异常出发，在MKG中搜索潜在原因，再回溯PTG中的历史数据进行验证，通过“假设-搜证-调整”的闭环不断逼近真实诊断。

---

# Related Work

本节从EHR预测建模、LLM与知识图谱的结合、以及医疗智能体推理三个方面回顾相关工作。

## 1. EHR Modeling and Longitudinal Trajectory Prediction

电子健康记录（EHR）的建模是实现个性化医疗的关键。早期的工作主要依赖RNN（如RETAIN）或Transformer架构来处理时序数据。近期，**Foresight** 和 **EHRSHOT** 将患者的整个病史视为一个时间序列，利用生成式Transformer预测未来的医疗概念。**EHR2Path** 进一步引入了摘要机制来处理超长序列，以预测未来的生命体征。
然而，这些方法主要侧重于**结果预测**（如死亡率、再入院率），往往将患者数据视为扁平的序列，忽略了临床事件之间复杂的结构化关联。此外，针对高频时序数据（如ECG），**PRIME-LLM** 尝试通过可学习的嵌入层将稀疏时间序列对齐到LLM空间，但在处理多变量间的复杂因果依赖时仍显不足。我们的工作通过构建**患者轨迹图谱**，显式地建模了不同就诊次（Visit）之间以及同一就诊次内多模态数据间的结构化关系。

## 2. Integrating LLMs with Knowledge Graphs

为了解决LLM的幻觉问题并增强专业性，将KG与LLM结合已成为趋势。

- **KG增强LLM**：**medIKAL** 提出利用KG作为助手，通过加权实体识别和路径重排序来辅助LLM进行诊断。**EMERGE** 则通过从EHR中提取实体并对齐到PrimeKG，生成增强的患者摘要。
- **LLM增强KG**：**GKG-LLM** 利用LLM构建包含事件和常识的广义知识图谱。
- **协同系统**：**ChatDoctor** 和 **Med-PaLM** 展示了微调LLM在医学问答中的能力，但往往缺乏显式的知识推理路径。

现有的结合方法大多是**静态检索**，即根据输入检索一次KG，然后生成答案。这忽略了诊断过程的动态性。相比之下，我们的 MedTS-Agent 采用**双图谱交互**策略，让Agent在通用的医学知识（MKG）和个体的动态数据（PTG）之间反复跳转，以确保证据链的完整性。

## 3. Clinical Agents and Reasoning Frameworks

随着Agent技术的发展，研究者开始探索利用LLM Agent解决复杂的医疗任务。**Tree-of-Reasoning** 提出了一个多智能体框架，通过构建证据树让不同角色的Agent（如放射科医生、病理科医生）协作推理。**AURA** 引入了一个多模态Agent，集成了外部工具（如分割模型）来分析胸部X光片。**Learning to Be a Doctor** 则尝试通过神经架构搜索来优化Agent的工作流。
然而，现有的Agent工作大多是**线性执行**或基于**静态规划**的，缺乏在推理过程中根据新发现的证据动态调整假设的能力。MedTS-Agent 引入了**迭代式推理机制**，允许Agent在发现证据不足或矛盾时（例如，“假设是心梗，但PTG中无ST段抬高记录”），主动调整搜索方向或修正假设，从而实现更鲁棒的临床诊断。

# Method

## 1. 问题定义

临床回顾性分析：在层级化患者轨迹时空图谱上的迭代式推理过程

### 1.1 就诊序列结构

患者 P 的病程由按时间排序的就诊序列组成 $\mathcal{H} = \{V_1, V_2, \dots, V_t\}$。

任意就诊 $V_k$ 被定义为一个三元组 $V_k = (\mathcal{I}_k, \mathcal{D}_k, \mathcal{P}_k)$：

- **$\mathcal{I}_k$ (Information)**: 多模态事件集合 $\{e_{t0},e_{t1},...,e_{now}\}$（包含 EHR 事件 + 波形特征事件）。
- **$\mathcal{D}_k$ (Diagnosis)**: 确诊结果（ICD Codes）。
- **$\mathcal{P}_k$ (Prognosis)**: 预后结局（如出院去向、死亡风险、**处理手段**）。

**设定**：

- **历史 ($V_{1 \dots t-1}$)**: $\mathcal{I}, \mathcal{D}, \mathcal{P}$ 全部已知。
- **当前 ($V_t$Target)**: 仅 $\mathcal{I}_t$ 部分已知（波形需动态获取），推导 $\mathcal{D}_t, \mathcal{P}_t$。

### 1.2 任务定义

1. 感知能力
    - 对高频时序变量异常位置的定位能力
        - 输入MedTS序列数据 → 输出异常波形的具体位置
    - Baseline: Statistical Tools, DL Models, MedTsLLM(ECG) 等
        - todo 待确定除ECG外，ABP、SpO2等其他高频时序变量选用什么样的baseline
    - Metric: Macro F1-score, AUROC
2. ~~图构建质量~~（ablation study）
    - ~~证明 $\mathcal{G}_{PTG}$ 的图结构是有逻辑的，而不仅是沿着时间的堆叠~~
    - ~~Baseline: Graphcare等，或Time-Chain等仅按时间连接的图~~
    - `~~todo` 设计：数据构建和指标评测~~
3. 诊断能力
    - 诊断结果（多标签）的全面性与准确性
        - ~~3.5 干预：治疗（用药等）~~
    - Baseline:
        - *EHR-only*: **GraphCare**, **Med-BERT**
        - *Multimodal*: **EMERGE** (Multi-modal RAG)
        - *Agent*: **MedAgents** (Zero-shot framework)
    - Metrics: Macro-F1, Micro-F1 等多标签分类指标

1. 预后能力
    - 对之后患者会发生的情况的预测
        1. **In-hospital Mortality**: 预测 48小时内死亡率
        2. **Length of Stay (LOS)**: 预测剩余住院天数 > 3天 or < 3天
    - Baseline: 与诊断能力部分相同
    - Metrics: AUROC (针对死亡率), Accuracy (针对 LOS)

统一baseline

- 通用LLM（大小接近、base架构不同），时序LLM，医学LLM（包括医学时序），专门任务（医学回顾分析）LLM/框架
    - **`todo` 列出**
- 确定任务名称（医学回顾分析）
- 上下文长度够长baseline、baselien输入是所有的信息、QA格式用json提前定义好
    - 上下文：下采样 / 没有这个能力 （写到补充材料）
- 格式输出遵循能力（解析）指标

5. 推理逻辑能力

- 证明 Agent 的推理逻辑医生能看懂
- Baseline: `todo` baseline列出
- Metrics: 随机抽取 50 个 Case，由 3 位 LLM/临床医生/医学生 打分
    1. Logical Coherence: 推理路径是否合理？(1-5分)
    2. Multimodal Utilization: 是否有效地结合了波形和病历？(1-5分)
    3. Actionability: 给出的下一步建议（如“查某指标/吃某药”）是否有价值？(1-5分)
- LLM打分、医生抽样打分、相关性

## 2. 模块设计

## 2.1模块一：基于约束的主动感知

**目标**：解决就诊 $\mathcal{I}_t$ 中高频信息的按需获取（考虑计算量和时序数据提取的必要性），提取高频时间序列信息

**预备条件**：1）大模型；2) 预构建的一个生理指标字典（可选）

**流程梳理**：

1. **大模型数据输入**: 文本事件 $e \in \mathcal{I}_k, k=0,..,t$  (如 "HR 140")、生理指标词典
2. 大模型判断是否需要调用Tools（大模型提示词）：
    1. 若 $Value(e) \notin \mathbb{C}_{age,gender}$，则认为异常、需要调用Tools
    2. 若 e 提及“心律异常”但无更具体的异常描述，则认为需要调用Tools
3. 对于异常，调用工具：
    - 输入：与异常指标对应的波形序列数据
    - 调用Statistical Tools，得到各项数值指标【如：心率：160bpm、PR间期：140 ms、ST段幅值：+0.4mV】
    - 使用预训练好的Encoder编码波形序列数据，得到数值向量
    - 将二者组合得到的感知聚合结果元组：(TS指标信息， TS编码向量)，输入大模型，让其进行对这个波形进行详细的异常描述
4. 将更加详细的波形异常描述替换 $\mathcal{I}_t$ 中对应的部分。

---

## 2.2 模块二：患者轨迹图构建

**目标**：构建一个高度连通的患者轨迹图 (PTG)，在时间、性质相同和医学关联三个层面。

**预备条件**：1）大模型；2）医学本体（Ontology）数据库（病与病之间的分类关系）；3）医学知识图谱PrimeKG （疾病、用药、疾病表征等之间的医学逻辑关系）

### 2.2.1 节点定义

图中只有一种核心节点：**Event Node (事件节点)** v。

- `{Timestamp: t, Type: (Dx/Rx/Lab/Wave), Entity: "ICD-428.0", Content: "..."}`

### 2.2.2 边定义

对于新插入的事件节点 $v_{new}$ (比如当前的“低血压”)，遍历历史节点 $v_{old} \in \mathcal{G}_{PTG}$，按以下规则连线：

- **Type 1: 时序邻近边**
    - **逻辑**：连接时间上相邻的事件。
    - **操作**：$v_{new}$ 连接到 $v_{prev}$ (上一个发生的任何事件)。
    - 目的：保留基本的叙事顺序。
- **Type 2: 本体同质边**
    - **逻辑**：连接“性质接近”的事件（不管隔了多久）。
    - **操作**：若 `CCS_Category(v_new) ～= CCS_Category(v_old)`，则连线。
    - **例子**：当前的 `Rapid AFib` (CCS 106) 直接连到 3 个月前的 `CHF` (CCS 108) —— 都是心脏病。
- **Type 3: 知识关联边**
    - **逻辑**：连接“医学机理相关”的事件。
    - **操作**：调用 PrimeKG 接口。若 `PrimeKG.has_path(v_new.Code, v_old.Code)`，则连线。
    - **例子**：当前的 `Confusion` 连到 1 个月前的 `Digoxin`。因为 PrimeKG 里有 `Digoxin -> Side Effect -> Confusion`。

### 2.2.3 流程梳理

将按时间顺序排列好的所有事件 $\{e_{t0},e_{t1},...,e_{now}\}$，按照时间顺序依次：

1. 从 $e_k$ 的文本描述中提取出医学实体，以及相关属性，构建为节点 $v_k$= `{Timestamp: t, Type: (Dx/Rx/Lab/Wave), Entity: "ICD-428.0", Content: "..."}`
2. 对其之前的 $v_{<k}$，依次进行三种节点的连接
3. 遍历至 $e_{now}$

---

## 2.3 模块三：迭代式验证推理

**目标**：通过 **"假设-验证-调整"** 的Agent闭环设计机制，解决证据不足或冲突的问题。

预备条件：1）大模型；2）患者轨迹图谱；3）医学知识图谱

### **2.3.1 核心概念定义**

- 异常指标列表:
    - **定义**：当前推理**聚焦的异常现象**。它是 Agent 试图解释的目标。
    - *形式*：PTG 中的一个或一组节点。
    - *例子*：[Node: Hypotension (Today)], [Node: Rapid AFib (Today)].
- **假设**:
    - **定义**：Agent 对 异常指标 成因的**理论推测**。它源于 MKG（PrimeKG）。
    - *形式*：自然语言描述或结构化三元组。
    - *例子*："Hypotension is likely caused by Sepsis." 或  (Hypotension, caused_by, Sepsis).
- **证据**:
    - **定义**：在患者历史（PTG）中找到的、支持或反驳假设的**事实**。
    - *形式*：PTG 中的子图路径。
    - *例子*：Path: Hypotension <-(Time)-- Fever <-(Onto)-- Pneumonia (1 month ago).

### 2.3.2 详细交互流程

Step1: 确定当天患者的异常指标列表

- 将当天的事件列表 $\mathcal{I}_{today}=\{e_{9:00},...,e_{21:00}\}$ 输入 LLM
- 输出异常节点的列表作为锚点列表
- 例如：[ {Node1: 低血压, t1}, {Node2: 心率正常, t2}, … ] → LLM → 锚点列表：[低血压, 高血糖, …]

以**锚点**是低血压 (Hypotension)来举例：

**Step 2: 假设生成**

- **输入**：锚点 Anchor: Hypotension
- **交互对象**：**MKG (PrimeKG)**
- **Agent Instruction**：
    
    > "Consult MKG to list candidate etiologies (causes) for Hypotension, considering the context of 'ICU patient'. Return all plausible candidates ranked by specificity."
    > 
- **MKG 返回**：[Sepsis(脓毒症), Heart Failure(心力衰竭), Drug Side Effect].
- **生成的假设集合 $H_0$**：
    1. Hypothesis A: Sepsis induced.
    2. Hypothesis B: Heart Failure induced.

**Step 3: 证据搜寻**

- **输入**：假设集合 $H_0$
- **交互对象**：患者轨迹图谱**PTG**
- **Agent Instruction**：
    
    > "For Hypothesis A (Sepsis), search PTG for nodes related to 'Infection', 'Fever', or 'WBC'.
    > 
    > 
    > For Hypothesis B (Heart Failure), search PTG for nodes related to 'Cardiac History', 'Echo', or 'BNP'."
    > 
- **PTG 返回**：
    - *For A*: Found `Node: Pneumonia(肺炎) (1 month ago)`, `Node: WBC(白细胞) High (Yesterday)`. -> **Evidence A** (Strong).
    - *For B*: Found `Node: CHF(慢性心力衰竭) (3 months ago)`, `Node: AFib(心房颤动) (Today)`. -> **Evidence B** (Strong).
- **大模型判断**：两个假设都有证据，且两个假设互相冲突

**Step 4: 调整与再搜集**

- **判断标准**：当前证据是否能**唯一**解释所有锚点？
    - *分析*：Sepsis (A) 能解释低血压，但通常会导致窦性心动过速。而现在的波形显示是“房颤 (AFib)”。Sepsis 解释“房颤”有些牵强。
- **寻找新锚点**：
    - **逻辑**：找到最不符合（相对来说相关性不强）当前假设的特征。
        - 例如，Sepsis(脓毒症)与白细胞高、血压低等都符合，因此不将白细胞、血压作为新锚点。而是将例如 Rapid AFib (快速房颤，与脓毒症没什么关系) 作为新的锚点。
    - **新锚点**：`Anchor_New: [Rapid AFib]`。
- **交互对象**：**MKG + PTG** (联合查询)。
- **Agent 动作 (Instruction)**：
    
    > "We have a conflict. Focus on the new anchor 'Rapid AFib'.
    > 
    > 1. Consult MKG: Does Sepsis cause Rapid AFib? What else causes it?
    > 2. Search PTG: Do we have specific triggers for AFib (e.g. Meds, Electrolytes)?"
- **MKG 返回**："Sepsis *can* trigger AFib, but 'Digoxin Toxicity' or 'Electrolyte Imbalance' are more direct causes."
- **PTG 返回**：Found `Node: Digoxin (Rx)` and `Node: AKI (Renal Failure)`.
- **更新假设**：
    - Hypothesis C (Synthesized): **"Digoxin Toxicity"** (due to AKI) caused the **AFib**, which combined with **Sepsis** background caused the **Hypotension**.

**Step5：输出结果**

当迭代推理收敛（即假设 $H_{final}$ 得到充分验证）后，Agent 进入结果生成阶段。我们将 $H_{final}$ 及其对应的证据子图 $\mathcal{E}_{final}$ 映射为三个具体的临床任务输出。

**A. 诊断结果生成 (Diagnosis Generation - $\mathcal{D}_t$)**

**目标**：将自然语言假设转化为标准化的医学编码（ICD-9/ICD-10）。

- **输入**: $H_{final}$ (e.g., "Digoxin Toxicity superimposed on CHF").
- **机制**:
    1. **实体提取**: 从假设中提取核心疾病实体。
    2. **本体映射**: 利用 PyHealth 接口查询 UMLS/ICD 字典，找到匹配度最高的代码。
    3. **主次排序**: 根据证据的紧迫性和因果根源，区分 **主要诊断 (Primary Dx)** 和 **次要/共病诊断 (Secondary Dx)**。
- **输出示例**:
    - *Primary*: 977.8 (Poisoning by other specified drugs - Digoxin).
    - *Secondary*: 427.31 (Atrial fibrillation), 428.0 (Congestive heart failure).

**B. 预后结果生成 (Prognosis Generation - $\mathcal{P}_t$)**

**目标**：评估患者风险等级、预测住院时长 (LOS) 及死亡率，并生成个性化治疗建议。

- **输入**: $H_{final},$ $\mathcal{E}_{final}$ (包含当前生命体征严重程度 + 历史慢性病负担).
- **子任务 1: 治疗建议**
    - **机制**: **基于约束的检索**
        1. **Retrieve**: 查询 PrimeKG: `Treats(Diagnosis)`. $\to$ 得到候选药 $Rx_{cand}$.
        2. **Filter**: 检查 PTG 历史: `Has_Contraindication(Rx_{cand}, History_Disease)`. $\to$ 剔除禁忌药。
    - **输出**: 推荐药物列表 + 禁忌警告。
- **子任务 2: 风险预测**
    - **机制**: 综合急性生理相关的信息 ( $\mathcal{I}_t$  中的 HR/BP/Waveform 相关的指标和描述) 和慢性衰弱相关的信息(由历史 $V_{past}$ 得知)进行分析。
    - **输出**:
        - *Mortality Risk*: `High` (>20%) / `Medium` / `Low`.
        - *LOS Prediction*: `Long` (>7 days) vs `Short`.

### C. 综合推理报告生成

**目标**：生成一份人类医生可读的、逻辑自洽的叙述性报告

- **模板结构**:
    1. **临床印象**: 一句话总结当前危急状态。
    2. **诊断结论**: 确诊结果及置信度。
    3. **推理依据**:
        - *Key Evidence*: 列出支撑诊断的关键节点（Lab, Waveform, History）。
        - *Logic Path*: 描述跨时空的因果链条（Step-by-step reasoning）。
    4. **诊疗计划**: 检查建议与治疗方案。

---

# 举例

### 0. 患者背景

年龄: 75岁 | 性别: 男

既往病史 (History):

- **3个月前:** 诊断为慢性充血性心力衰竭 (CHF, Congestive Heart Failure)。
- **1个月前:** 处方药地高辛 (Digoxin) 用于控制心率。

当前就诊场景:

患者因发热、意识模糊被送入ICU。

输入数据流  $\mathcal{I}_{t}$:

1. **文本/结构化数据:** "体温 39.1°C ", "血压 85/50 mmHg", "WBC (白细胞) 18.0 x10^9/L".
2. **原始波形数据:** 持续的ECG (心电图) 信号，尚未完全解析。

---

### 1. 模块一：基于约束的主动感知

**目标:** 解决LLM对高频波形不敏感的问题，从原始信号中提取关键特征。

- **Step 1.1: 初始扫描与触发**
    - **输入:** 文本事件流 $\mathcal{I}_{t}$。
    - **LLM 判读:** 读到 "BP 85/50 mmHg" (低血压) 和 护士记录 "心律不齐 (Irregular heart rate)"。
    - **触发规则:** 规则库判断 `Value(BP) < Threshold` 且提及模糊的 "心律不齐"，激活工具调用。
- **Step 1.2: 工具调用**
    - **动作:** 调用 `ECG_Analysis_Tool` 处理过去30分钟的原始波形数据。
    - **工具输出 (Statistical & Encoder):**
        - 心率 (HR): 150 bpm (极快)。
        - RR间期 (RR Interval): 极度不规则。
        - P波: 消失，出现f波。
        - **编码向量:** `[0.23, -0.89, ...]` (代表波形形态特征)。
    - **LLM 综合感知:** 将上述工具输出转化为自然语言描述："快速心房颤动 (Rapid Atrial Fibrillation) 伴随 ST段轻微压低"。
- **Step 1.3: 更新当前信息状态**
    - $\mathcal{I}_{t}$ 更新为：{发热, 低血压, 白细胞高, **快速房颤(Rapid AFib)**}。

---

### 2. 模块二：层级化患者轨迹图谱构建

**目标:** 将离散的当前事件与历史记录构建为关联图谱。

**图谱结构 ($G_{PTG}$):**

- 节点 (Nodes):
    - $V_{old\_1}$ (3个月前): `Type: Diagnosis`, `Entity: CHF (心衰)`.
    - $V_{old\_2}$ (1个月前): `Type: Medication`, `Entity: Digoxin (地高辛)`.
    - $V_{now\_1}$ (当前): `Type: Lab`, `Entity: High WBC`.
    - $V_{now\_2}$ (当前): `Type: Diagnosis`, `Entity: Hypotension`.
    - $V_{now\_3}$ (当前): `Type: Waveform`, `Entity: Rapid AFib`.
- 边 (Edges)构建逻辑:
    1. **Type 1 时序邻近边:** $V_{old\_1} \rightarrow V_{old\_2} \rightarrow V_{now\_1}$... (保留时间流)。
    2. **Type 2 本体同质边 (Ontology):**
        - 连接 $V_{old\_1} (CHF)$ 与 $V_{now\_3}$ (Rapid AFib)。
        - **理由:** 它们在医学本体库 (如CCS分类) 中都属于 "循环系统疾病" 。
    3. **Type 3 知识关联边 (Knowledge - via MKG):**
        - 连接 $V_{old\_2} (Digoxin)$ 与 $V_{now\_3} (Rapid AFib)$。
        - **理由:** 查询 **PrimeKG** 发现路径：`Digoxin -> treats -> AFib` 但也包含 `Digoxin -> side_effect -> Arrhythmia`

---

### 3. 模块三：迭代式验证推理

**目标:** 模拟医生"假设-搜证-调整"的思维过程，解决看似矛盾的症状。

### **第一轮迭代 (Iteration 1)**

- 1. 确定异常事件列表: 例如：异常列表中的核心项 —— **[Hypotension (低血压)]**。
- 2. 生成假设 (Hypothesis Generation)11:
    - **Agent 询问 MKG:** "ICU病人低血压的常见原因？"
    - **MKG 返回:** Sepsis (脓毒症), Heart Failure (心衰), Hypovolemia (低血容量)。
    - **初步假设 ($H_1$):** "患者因感染导致脓毒症 (Sepsis)，从而引发低血压。"
- 3. 证据搜寻:
    - 在 PTG 中搜索支持 Sepsis 的证据。
    - **找到:** $V_{now\_1}$ (High WBC - 白细胞高), $V_{now\_0}$  (Fever - 发热)。
    - **判定:** 证据强。
- **4. 发现矛盾/不足:**
    - Sepsis 虽然解释了低血压和发热，但**不能充分解释**为何突然出现严重的 **Rapid AFib (快速房颤)** 。心衰史可能是诱因，但也可能是药物问题。

### **第二轮迭代 (Iteration 2 - 调整与深挖)**

- 1. 调整锚点: 新增关注点 —— **[Rapid AFib (快速房颤)]** 。
- 2. 联合查询 (MKG + PTG):
    - **Agent Instruction:** "查询 MKG，除了心衰恶化，还有什么导致快速房颤？特别是结合患者用药史。"
    - **MKG 知识:** "Sepsis induced stress (脓毒症应激)" 可以诱发房颤；但 "Digoxin Toxicity (地高辛中毒)" 也是常见原因，且易在 "Renal Impairment (肾功能受损)" 时发生。
    - **PTG 回溯:** 检查历史节点。发现 $V_{old\_2}$ (Digoxin)。检查当前Lab数据，发现 "Creatinine 2.5 mg/dL" (肌酐高 -> 提示 **AKI 急性肾损伤**，这是Sepsis的常见并发症)。
- 3. 生成融合假设 (H_{final}):
    - "患者主要诊断为 **Sepsis (脓毒症)** 导致的 **AKI (急性肾损伤)**。肾功能下降导致体内的 **Digoxin (地高辛) 蓄积中毒**，进而诱发了 **Rapid AFib (快速房颤)**。这三者共同导致了严重的血液动力学不稳定 (Hypotension)。"

---

### 4. 最终输出生成

根据 $H_{final}$，Agent 生成三个维度的结果。

### A. 诊断结果生成

- **Primary (主要诊断):**
    - ICD-9: `995.91` (Sepsis - 脓毒症)
- **Secondary (次要/并发症诊断):**
    - ICD-9: `584.9` (Acute Kidney Failure - 急性肾衰竭)
    - ICD-9: `977.8` (Poisoning by Digoxin - 地高辛中毒)
    - ICD-9: `427.31` (Atrial Fibrillation - 房颤)

### B. 预后与治疗建议

- **风险预测:**
    - **死亡率:** High Risk (>20%) (基于Sepsis + 心脏并发症)。
    - **LOS (住院时长):** Long (>7 days)。
- **治疗建议 (基于约束):**
    - *推荐:* 液体复苏 (Fluid Resuscitation)、抗生素 (Antibiotics)。
    - *关键禁忌 (Contraindication):* **暂停使用地高辛 (Stop Digoxin)**。
    - *推理:* MKG 显示地高辛需经肾脏排泄，当前AKI状态下继续使用会加剧中毒。

### C.综合推理报告

> 临床印象: 患者处于感染性休克边缘，伴随复杂的心律失常和急性肾损伤。
> 
> 
> **推理逻辑链 (Logic Path):**
> 
> 1. **Sepsis确立:** 基于高热(39.1°C)和白细胞升高，确立感染源，这是低血压的主要驱动因素。
> 2. **合并症关联:** 脓毒症引发了急性肾损伤(AKI)，这从肌酐升高(2.5)得到证实。
> 3. **异常波形解释:** 患者有长期服用Digoxin的历史。由于AKI导致排泄受阻，极可能发生了Digoxin蓄积，这解释了为何在心衰控制尚可的情况下突然出现特征性的Rapid AFib。
> 
> **下一步建议:** 立即查血清地高辛浓度；停用地高辛；进行抗感染治疗并监测液体平衡。
> 

---
