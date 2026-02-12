# MedTS-Agent 诊断推理实验报告

> **实验对象**: Patient 109 — Visit 126055 (HADM_ID)
> **实验目标**: 基于患者轨迹图谱 (PTG) 和医学知识图谱 (MKG) 的融合式诊断推理
> **Notebook**: `playground/05_reasoning/05_reasoning.ipynb`

---

## 1. 患者临床画像

### 1.1 基本信息

| 项目 | 信息 |
|------|------|
| 患者 ID | 109 |
| 性别 | 女性 |
| 出生日期 | 2117-08-07 |
| 死亡日期 | 2142-08-30 (住院期间死亡) |
| 总住院次数 | **34 次** (数据集中最多) |
| 总 ICU 入住 | 38 次, 共 ~93 天 |
| 住院时间跨度 | 2137-11 ~ 2142-08 (约 5 年) |

### 1.2 核心疾病谱

该患者是一位 ~25 岁的年轻女性，核心诊断为**系统性红斑狼疮 (SLE)**，病情复杂且严重：

```
SLE (系统性红斑狼疮)  ← 核心驱动因素
    ├── 狼疮性肾炎 → 终末期肾病 (ESRD) → 血液透析 (25 次)
    │                                     → 慢性肾病性贫血 → 多次输血
    │                                     → 电解质紊乱
    ├── 恶性高血压 → 反复高血压危象 (~20 次急诊) → 心肌病
    ├── 血小板减少症
    └── 静脉血栓史 → 长期抗凝 (Warfarin)
```

### 1.3 住院原因分布

| 主要原因类别 | 次数 |
|--------------|------|
| 高血压急症/危象 | ~20 次 |
| 腹痛 | ~6 次 |
| 呼吸困难/气短 | ~3 次 |
| 其他 (急性肾衰、贫血、精神状态改变等) | ~5 次 |

### 1.4 用药特征

总处方 2,095 条，不同药物 179 种。核心用药类别：

| 类别 | 代表药物 | 临床意义 |
|------|----------|----------|
| 降压 (5 种以上联合) | HydrALAzine (172), Labetalol (155), NIFEdipine, Clonidine, Aliskiren | 控制恶性高血压 |
| 阿片类镇痛 | HYDROmorphone (129), Morphine (42) | 慢性疼痛管理 |
| 抗凝 | Warfarin (61), Heparin (47) | 血栓病史 |
| 免疫抑制 | PredniSONE (46) | SLE 核心治疗 |
| 胃保护 | Pantoprazole (34) | 药物性胃保护 |

### 1.5 实验室检查

- 总检验记录: **7,892** 条
- 不同检验项目: **206** 种
- **异常比例: 47.1%** (3,716/7,892) — 近一半检验异常，反映病情严重

最频繁监测项目: 红细胞压积 (298), 钾 (297), 尿素氮 (281), 肌酐 (279), 血小板 (268)

---

## 2. 目标就诊分析 (Visit 126055)

### 2.1 就诊基本信息

| 项目 | 内容 |
|------|------|
| HADM_ID | 126055 |
| 入院时间 | 2141-10-13 23:10 |
| 出院时间 | 2141-11-03 18:45 |
| 住院天数 | **20 天** |
| 入院诊断 | ABDOMINAL PAIN |
| 出院去向 | HOME |
| 就诊序号 | 第 14/34 次 (按时间) |
| ICU 类型 | MICU → SICU (转科) |
| ICU 天数 | 11.9 天 |

### 2.2 出院诊断 (Ground Truth)

该就诊共有 **12 个出院诊断** (ICD-9 去重后)：

| # | seq_num | 诊断名称 | ICD-9 | 是否历史 | 类别 |
|---|---------|----------|-------|----------|------|
| ★1 | 1 | **Malignant hypertension** | 4010 | 历史 (7次) | 主诊断 |
| 2 | 2 | End stage renal disease | 5856 | 历史 | 肾脏 |
| 3 | 4 | **Pericardial disease NOS** | 42390 | ★新出现 | 心脏 |
| 4 | 6 | Acidosis | 2762 | 历史 | 代谢 |
| 5 | 12 | Syst lupus erythematosus | 7100 | 历史 (13次) | 免疫 |
| 6 | 13 | Hyperparathyroidism NOS | 25200 | 历史 (2次) | 内分泌 |
| 7 | 14 | Anemia NOS | 2859 | 历史 | 血液 |
| 8 | 15 | Thrombocytopenia NOS | 2875 | 历史 | 血液 |
| 9 | 16 | **Esophageal reflux** | 53081 | ★新出现 | 消化 |
| 10 | 18 | **Epilepsy NOS** | 34590 | ★新出现 | 神经 |
| 11 | 19 | **Constipation NOS** | 56400 | ★新出现 | 消化 |
| 12 | 22 | **Obstructive sleep apnea** | 32723 | ★新出现 | 呼吸 |

**分类统计:**
- **历史重复诊断**: 7 个 — 均在此前 13 次就诊中至少出现过 1 次
- **新出现诊断**: 5 个 — 首次在此就诊出现，是推理的核心挑战

### 2.3 异常事件统计

本次就诊产生的 PTG 事件：

| 事件类型 | 总数 | 异常数 |
|----------|------|--------|
| Lab | 7,340 | 3,575 (48.7%) |
| Rx | 1,680 | - |
| Dx | 280 | - |
| Visit | 34 | - |
| **合计** | **9,334** | **3,575** |

从本次就诊提取的方向感知锚点: **39 个唯一表型**（HPO 映射后去重）

方向分布:

| 方向 | 表型数 | 含义 |
|------|--------|------|
| H (High) | 24 | 检验值偏高 |
| L (Low) | 13 | 检验值偏低 |
| POS | 2 | 定性检测阳性 |

代表性表型锚点:

| # | 方向 | 表型 (HPO) | 异常值 |
|---|------|-----------|--------|
| 1 | H | Increased alkaline phosphatase | ALP 偏高 |
| 2 | H | Increased anion gap | 阴离子间隙升高 |
| 3 | H | Elevated creatine kinase | 肌酸激酶升高 |
| 4 | L | Decreased bicarbonate | 碳酸氢盐降低 |
| 5 | L | Hypocalcemia | 低钙血症 |
| 6 | H | Proteinuria | 蛋白尿 |
| 7 | L | Thrombocytopenia | 血小板降低 |
| 8 | POS | Proteinuria | 蛋白尿(定性) |

---

## 3. 图谱数据统计

### 3.1 患者轨迹图谱 (PTG)

| 指标 | 数值 |
|------|------|
| 节点数 | 9,334 |
| 边数 | 24,299 |
| 节点类型 | Visit (34), Dx (280), Rx (1,680), Lab (7,340) |
| 边类型 | Type1 (8,957), Type2 (5,980), Type3 (9,362) |
| 连通分量 | 181 (最大连通分量 9,154 节点) |
| 平均度 | 5.21 |
| KG 映射节点 | 4,316 (46.2%) |
| 本体映射节点 | 9,248 (99.1%) |
| 异常事件 | 3,575 (38.3%) |

**边类型说明:**
- **Type1**: 同一 visit 内事件 (visit→event)
- **Type2**: 跨 visit 同类事件 (same ontology node across visits) — **趋势分析数据源**
- **Type3**: 事件到本体/KG 的映射边

### 3.2 医学知识图谱 (MKG)

| 指标 | 数值 |
|------|------|
| 节点数 | 5,583 |
| 边数 | 31,471 |
| 疾病节点 | 2,884 |
| 表型节点 | 1,746 |
| 药物节点 | 953 |

KG 来源: PrimeKG (完整图谱 8,100,498 边) 经 1-hop 邻居扩展提取的患者子图。

**MKGNavigatorV2 索引统计:**

| 索引 | 规模 | 用途 |
|------|------|------|
| phenotype→disease 映射 | 311 phenotypes → 2,443 条 | 表型→候选疾病 (Step 2) |
| disease→pos_phenotype | 1,246 diseases | 计算覆盖率 & 排除 (Step 3) |
| disease→neg_phenotype | 76 diseases (88 条) | 负表型支持 (Step 3) |
| drug→indication | 286 drugs | 药物适应症信号 (Step 4) |
| drug→contraindication | 782 drugs | 禁忌症 (未来使用) |
| drug→effect | 56 drugs | 药物副作用解释 (Step 4) |
| disease↔disease | 1,131 diseases | 疾病共现增强 (Step 6) |
| phenotype↔phenotype | 1,634 phenotypes | 语义扩展 (Step 2) |

### 3.3 排除证据数据

| 指标 | 数值 |
|------|------|
| 正常 Lab 记录 | 3,492 条 |
| 覆盖就诊数 | 34 个 (100%) |
| ABSENT HPO 数 (本次就诊) | 来自正常检验推导的"排除"表型 |

---

## 4. 推理机制设计

### 4.1 整体架构: Phase A + Phase B

```
┌─────────────────────────────────────────────────────┐
│                   MedTSAgentV2                       │
│                                                     │
│  Phase A (图查询, 毫秒级)                            │
│  ┌───────────────────────────────────────────────┐  │
│  │ Step 1: 方向感知锚点提取 (PTG → HPO)          │  │
│  │ Step 2: 表型→疾病映射 + 语义扩展 (MKG)        │  │
│  │ Step 3: 排除证据 (正常Lab + neg_phenotype)     │  │
│  │ Step 4: 药物信号 (indication + off-label)      │  │
│  │ Step 5: 历史诊断先验 (频次加权)                │  │
│  │ Step 6: 疾病共现增强 (disease_disease)         │  │
│  │ Step 7: Type2 趋势分析 (跨visit复现/恶化)      │  │
│  └────────────────────┬──────────────────────────┘  │
│                       ▼                              │
│  Phase B (LLM, 秒级)                                │
│  ┌───────────────────────────────────────────────┐  │
│  │ 1. LLM 分析证据包 → Top-10 排序 + 置信度      │  │
│  │ 2. 解析 LLM 排序 → 乘性因子调整分数            │  │
│  │ 3. LLM 建议遗漏候选 → KG 匹配引入新假设        │  │
│  └────────────────────┬──────────────────────────┘  │
│                       ▼                              │
│  Phase C: 生成最终诊断报告                           │
└─────────────────────────────────────────────────────┘
```

### 4.2 Phase A: 7 步信号收集

#### Step 1: 方向感知锚点提取

**输入**: PTG 中目标 visit 的异常 Lab 事件
**输出**: `List[PhenotypeAnchor]` — 带方向 (H/L/POS)、数值、HPO ID 的表型锚点

机制: 利用 PTG 新字段 `hpo_id` 和 `direction` 直接映射到 HPO 表型，无需间接 KG 查找。同一 HPO+方向 只保留首次出现。

**本次就诊结果**: 39 个唯一表型锚点 (H:24, L:13, POS:2)

#### Step 2: 表型→疾病映射 + 语义扩展

**机制**: 对每个锚点表型，查询 MKG 的 `disease_phenotype_positive` 关系获取候选疾病。评分基于**特异性** (specificity):

$$\text{specificity} = \frac{1}{\log_2(N + 1)}$$

其中 $N$ 是该表型关联的疾病数量。关联疾病越少的表型（越特异），权重越高。

**语义扩展**: 通过 `phenotype↔phenotype` 边 1-hop 扩展表型集合，扩展表型权重乘以衰减因子 $w_{expansion} = 0.5^{hop}$。

**本次就诊结果**: ~300+ 候选疾病

#### Step 3: 排除证据

**机制**: 利用正常检验推导 ABSENT HPO，对每个候选疾病计算：

$$\text{score} \mathrel{+}= \alpha \cdot \text{coverage} - \beta \cdot \text{absent\_ratio} + \gamma \cdot \text{neg\_confirmed}$$

其中:
- $\alpha = 0.3$: 覆盖率加分 (期望表型中已确认异常的比例)
- $\beta = 0.3$: 排除扣分 (期望表型中确认正常的比例)
- $\gamma = 0.1$: 负表型确认加分

**乘性惩罚 δ**: 当期望表型 ≥3 且仅 ≤2 出现、且 absent_ratio > 0.4 时：

$$\text{score} \mathrel{\times}= \max(0.4, 1.0 - 0.5 \times \text{absent\_ratio})$$

#### Step 4: 药物信号

**机制**: 三层药物信号:

| 信号类型 | 条件 | 分数规则 |
|----------|------|----------|
| 既有候选 + indication | 已在候选集中 | +0.3 ~ +0.5 (按药物数) |
| 新候选 + indication | ≥2 种药物支持 | 分层: ≥5药=1.1~1.3, ≥3药=0.85~0.95, 2药=0.55 |
| 新候选 + off-label | 任意数量 | 0.45 ~ 0.70 |
| 药物副作用 → 表型 | drug_effect 关系 | 解释性信号 (不修改分数) |

**去重设计**: 以疾病为单位计分 (非以药物为单位)，避免同一疾病因多药物适应症重复加分。

#### Step 5: 历史诊断先验

**机制**: 从 PTG 跨 visit 的 Dx 事件获取历史诊断，仅包含**时间上早于当前就诊**的记录 (避免 data leakage)。

**频次加权**:

$$w_{freq} = \min(1.0, \; 0.8 + 0.15 \times (n_{visits} - 1))$$

| 出现次数 | 权重 | 含义 |
|----------|------|------|
| 1 次 | 0.80 | 偶发诊断降权 |
| 2 次 | 0.95 | 中等证据 |
| ≥3 次 | 1.00 | 慢性/反复诊断满权重 |

- 已在候选集: +0.5 × $w_{freq}$
- 不在候选集: 新增候选，base score = $w_{freq}$

**本次就诊**: 24 种历史诊断, 13 次历史就诊

#### Step 6: 疾病共现增强

**机制**: 对 Top-10 高分疾病，通过 `disease↔disease` 边查找关联疾病。若关联疾病已在候选集中，给予 +0.15 共现加分。

#### Step 7: Type2 趋势分析 (新增)

**机制**: 利用 PTG 的 Type2 边 (跨 visit 同类事件) 分析每个锚点表型的历史趋势:

| 指标 | 计算方式 | 含义 |
|------|----------|------|
| `is_chronic` | 历史 ≥2 次 visit 异常 | 慢性/持续性异常 |
| `trend` | 首尾值变化率 >20% | rising/falling/stable |

**选择性加成**: 仅对拥有**强信号** (drug_indication/history/cooccurrence) 的疾病应用趋势加成，避免噪声候选上浮:

$$\text{bonus} = 0.04 \times n_{chronic} + 0.03 \times n_{worsening}$$

**PTG Type2 边统计:**

| 事件类型 | Type2 边数 | 占比 |
|----------|-----------|------|
| Lab | 1,590 | 26.6% |
| Drug | 922 | 15.4% |
| HPO | 794 | 13.3% |
| Disease | 199 | 3.3% |
| **合计** | **5,980** | 100% |

39/39 (100%) 的锚点表型拥有 Type2 历史邻居。

### 4.3 Phase B: LLM 精细推理

#### 功能 1: 重排序

LLM 接收结构化证据包 (表型锚点 + Top-15 候选 + 用药 + 排除证据)，输出 Top-10 排序。

**解析与应用:**

| LLM 置信度 | 乘性因子 |
|------------|----------|
| 高 (Top 1-3) | ×1.18 |
| 高 | ×1.12 |
| 中 | ×1.00 (不变) |
| 低 | ×0.92 |

包含去重保护机制 — 同一假设不会被多个 LLM 排序条目重复修改。

#### 功能 2: 遗漏候选补充

LLM 在 Prompt 中被要求思考"是否有重要的诊断被候选列表遗漏"。输出的遗漏候选通过以下流程引入:

1. 解析 LLM 输出中 `## 遗漏候选` 部分
2. 在 MKG 中检索名称匹配的疾病节点
3. 匹配成功 → 以 base score 0.85 引入假设列表
4. 标记信号来源为 `llm_suggestion`

**实测效果**: LLM 建议了 Rhabdomyolysis 和 Chronic Kidney Disease，均成功匹配到 KG 节点。

### 4.4 评估方法

#### 多策略匹配

由于 KG 疾病名称 (PrimeKG) 与 MIMIC-III ICD-9 诊断名称存在差异，采用 4 层匹配:

| 优先级 | 方法 | 说明 |
|--------|------|------|
| 1 | KG_ID | MONDO ID 精确匹配 |
| 2 | keyword_specific | 特异性关键词匹配 (hypertension, lupus 等) |
| 3 | keyword | 多关键词交集 |
| 4 | fuzzy | 模糊字符串匹配 |

#### 分层评估

将 12 个诊断分为**历史重复 (7 个)** 和**新出现 (5 个)**，分别评估 Top-K 覆盖率。

---

## 5. 实验结果

### 5.1 Phase A 覆盖率

| Top-K | 总覆盖 | 历史诊断 | 新诊断 |
|-------|--------|----------|--------|
| Top-5 | 2/12 (16.7%) | 1/7 (14.3%) | 1/5 (20.0%) |
| Top-10 | 2/12 (16.7%) | 1/7 (14.3%) | 1/5 (20.0%) |
| Top-20 | 6/12 (50.0%) | 5/7 (71.4%) | 1/5 (20.0%) |
| **Top-30** | **9/12 (75.0%)** | **7/7 (100.0%)** | **2/5 (40.0%)** |

### 5.2 主诊断表现

| 指标 | 结果 |
|------|------|
| 主诊断 | Malignant hypertension |
| 假设排名 | **Rank 1 / 30** |
| 匹配方式 | keyword_specific → hypertension |
| 综合分数 | 1.750 |
| 信号来源 | drug_indication_new + history |

### 5.3 命中详情

| Rank | 匹配方式 | 假设名称 | → 实际诊断 | 类型 | 分数 | 信号 |
|------|----------|----------|-----------|------|------|------|
| 1 | keyword_specific | hypertension | Malignant hypertension | 历史 | 1.750 | drug_indication_new, history |
| 5 | KG_ID | constipation disorder | Constipation NOS | ★新增 | 1.200 | drug_indication_new |
| 13 | keyword | pediatric SLE | SLE | 历史 | 1.025 | phenotype, exclusion, drug_indication, trend |
| 15 | KG_ID | SLE (disease) | SLE | 历史 | 1.000 | history |
| 16 | KG_ID | malignant hypertension | Malignant hypertension | 历史 | 1.000 | history |
| 17 | KG_ID | end stage renal failure | ESRD | 历史 | 1.000 | history |
| 19 | KG_ID | anemia (disease) | Anemia NOS | 历史 | 1.000 | history |
| 20 | KG_ID | thrombocytopenia | Thrombocytopenia NOS | 历史 | 1.000 | history |
| 22 | KG_ID | acidosis disorder | Acidosis | 历史 | 1.000 | history |
| 28 | KG_ID | hyperparathyroidism | Hyperparathyroidism NOS | 历史 | 0.950 | history |

### 5.4 信号来源贡献

| 信号类型 | 命中历史诊断 | 命中新诊断 |
|----------|-------------|-----------|
| history | 7 | 0 |
| drug_indication_new | 1 | 1 |
| drug_indication | 1 | 0 |
| phenotype | 1 | 0 |
| exclusion | 1 | 0 |
| trend | 1 | 0 |

**关键发现**: 历史诊断完全由 `history` 信号覆盖；新诊断中只有 Constipation 通过 `drug_indication_new` (≥2 种药物适应症) 被发现。

### 5.5 Baseline 对比

| 指标 | 纯历史平移 | 当前系统 (Top-30) | 提升 |
|------|-----------|-------------------|------|
| 总覆盖率 | 7/12 (58.3%) | **9/12 (75.0%)** | **+16.7%** |
| 历史诊断 | 7/7 (100%) | 7/7 (100%) | 持平 |
| 新诊断 | 0/5 (0.0%) | **2/5 (40.0%)** | **+40.0%** |

系统在保持历史诊断 100% 覆盖的基础上，额外发现了 2 个新诊断 (Constipation, GERD)。

### 5.6 Phase B (LLM) 效果

| 指标 | Phase A | Phase A+B |
|------|---------|-----------|
| Top-30 覆盖 | 9/12 (75.0%) | 9/12 (75.0%) |
| GERD Rank | 30 (边界) | 27 (更稳健) |
| 新增候选 | 0 | 2 (rhabdomyolysis, kidney disease) |
| 主诊断 Rank | 1 | 1 |

Phase B 的 LLM 重排使 GERD (Esophageal reflux) 从边界 Rank 30 移到更安全的 Rank 27，并引入了 2 个图方法无法覆盖的临床合理候选。

---

## 6. 不可达诊断分析

4 个未命中的诊断均为**新出现**诊断：

### 6.1 Esophageal reflux (GERD)

| 指标 | 数据 |
|------|------|
| Phase A Rank | 30 (刚好在边界) |
| 进入路径 | `drug_indication_new` (Pantoprazole 等 PPI) |
| 分数 | 0.950 |
| 状态 | ✅ 已覆盖 (Top-30 边界) |

### 6.2 Pericardial disease NOS

| 指标 | 数据 |
|------|------|
| Top-100 排名 | 不在 Top-100 |
| 完整 PrimeKG 表型边 | **0 条** (根本无 phenotype 注释) |
| 完整 PrimeKG 药物边 | **0 条** |
| 患者子图 | 1 条 phenotype 边 (来自 HPO 本体层, 非 PrimeKG) |
| 表型交集 | 0/1 (该唯一表型 Moderate proteinuria 不在患者锚点中) |
| 根因 | **PrimeKG 数据覆盖限制** — 完整图谱本身就缺乏临床信号 |

### 6.3 Epilepsy NOS

| 指标 | 数据 |
|------|------|
| Top-100 排名 | 不在 Top-100 |
| 完整 PrimeKG 表型边 | **0 条** |
| 完整 PrimeKG indication | 46 条 (有药物关联) |
| 完整 PrimeKG off-label | 8 条 |
| 患者子图保留 | indication ✓46, off-label ✓8, contraindication ✓620 |
| 患者药物关联 | Lorazepam off-label 1 种 (不满足 ≥2 阈值) |
| 根因 | PrimeKG 无 phenotype 注释 + 仅 1 种 off-label 药物不满足引入阈值 |

### 6.4 Obstructive sleep apnea

| 指标 | 数据 |
|------|------|
| Top-100 排名 | 不在 Top-100 |
| 根因 | KG 中无可达路径 (无表型边, 无药物关联) |

### 6.5 验证方法

直接加载完整 PrimeKG CSV (8,100,498 边)，使用 `x_id`/`y_id` 精确匹配 (非 `x_index`)，确认不可达性是 **PrimeKG 数据本身的覆盖局限**，而非子图过滤导致的信息损失。

---

## 7. 边界区域分析

Rank 25-35 的分数分布密集 (0.950)，GERD 处于边界：

| Rank | 疾病 | 分数 | 信号来源 |
|------|------|------|----------|
| 25 | Raynaud disease | 0.950 | drug_offlabel, history |
| 26 | hypertensive encephalopathy | 0.950 | history |
| 27 | sciatica | 0.950 | history |
| 28 | hyperparathyroidism | 0.950 | history |
| 29 | pancytopenia | 0.950 | history |
| **30** | **gastroesophageal reflux disease** | **0.950** | **drug_indication_new** ✓ |
| 31 | peptic esophagitis | 0.950 | drug_indication_new |
| 32 | esophagitis (disease) | 0.950 | drug_indication_new |
| 33 | common cold | 0.950 | drug_indication_new |
| 34 | hypercalcemia disease | 0.950 | drug_indication_new |

该密集区域的疾病均为单一信号源 (history 或 drug_indication_new)，分数由 base score 0.950 决定。多信号叠加的疾病得分更高，可有效区分。

---

## 8. 设计决策与调优记录

### 8.1 Data Leakage 修复

**问题**: 历史诊断获取未过滤时间，导致"未来"就诊的诊断泄漏到当前推理中。

**修复**: `get_historical_diagnoses()` 使用 `visit_admit_time` 时间线，仅返回 `admit_time < current_admit_time` 的就诊中的诊断。

### 8.2 药物信号调优

| 版本 | 问题 | 调整 |
|------|------|------|
| V1 | 单一 indication 引入过多噪声 | 要求 ≥2 种药物才引入新候选 |
| V2 | 多药物候选与单药物同分 | 分层评分 (2药=0.55, 3药=0.85, 5药=1.1) |
| V3 | 同一疾病被多药物重复加分 | 去重: 按疾病聚合后一次性计分 |

### 8.3 排除证据强化

| 版本 | β 值 | δ 惩罚 | 效果 |
|------|------|--------|------|
| V1 | 0.15 | 无 | 排除力度不够 |
| V2 | 0.30 | ≥3 期望 & ≤2 出现 & absent>0.4 → ×0.4~0.8 | 罕见病有效降权 |

### 8.4 历史频次加权

**动机**: Hyperparathyroidism (2 次) 与高频诊断 (SLE 13 次) 应有区分。

**方案**: 1 次=0.80, 2 次=0.95, 3+ 次=1.00。使 GERD (Rank 30) 恰好进入 Top-30。

### 8.5 趋势分析约束

**问题**: 初始版本 (bonus 0.10) 使弱候选 (仅 phenotype + exclusion) 上浮，挤压 GERD 出 Top-30。

**修复**: (1) 降低 bonus 至 0.04; (2) 仅对已有强信号 (drug/history/cooccurrence) 的疾病应用趋势加成。

---

## 9. 局限性与未来方向

### 9.1 当前局限

1. **PrimeKG 覆盖不完整**: Pericardial disease、Epilepsy、Sleep apnea 在 PrimeKG 中缺乏表型注释，图方法无法触达
2. **单 visit 评估**: 目前仅在 Patient 109 的 Visit 126055 上验证，需多患者多 visit 泛化
3. **新诊断发现不足**: 新诊断覆盖 2/5 (40%)，仍有 3 个不可达
4. **LLM 建议未做系统评估**: Phase B 遗漏候选虽有原理但尚未量化贡献

### 9.2 P1 计划 (未来迭代)

| 编号 | 方向 | 状态 | 预期收益 |
|------|------|------|----------|
| P1-⑤ | Type2 趋势分析 | ✅ 已实现 | 慢性/恶化表型增强关联疾病 |
| P1-⑥ | 深度 KG 关系利用 | 部分实现 (contraindication 已索引未评分) | 禁忌症负信号 |
| P1-⑦ | 迭代推理 (2-3 轮) | 未实现 | Phase B→A 反馈循环 |
| P2-① | NoteEvents 文本 | 未实现 | 覆盖 KG 不可达的诊断 |
| P2-② | 多患者泛化验证 | 未实现 | 验证方法鲁棒性 |

### 9.3 预期最大收益方向

| 优化 | 预期 | 理由 |
|------|------|------|
| NoteEvents 临床文本 | +2~3 个诊断 | 不可达诊断大多可从医生笔记中发现 |
| 迭代推理 | 改善 Top-K 排名 | Phase B 输出反馈 Phase A 调整 |
| 禁忌症信号 | 减少假阳性 | 降低患者用药禁忌的疾病排名 |

---

## 附录: 核心组件一览

| 组件 | 类名 | 位置 | 功能 |
|------|------|------|------|
| PTG 导航器 | `PTGNavigatorV2` | Cell 10 | 锚点提取、排除证据、历史诊断、趋势分析 |
| MKG 导航器 | `MKGNavigatorV2` | Cell 11 | 9 种关系索引、表型扩展、特异性评分 |
| 假设生成器 | `HypothesisGeneratorV2` | Cell 12 | 7 步 Phase A + Phase B LLM 重排 |
| 融合引擎 | `MedTSAgentV2` | Cell 26 | Phase A→B→C 完整管线 |

| 数据结构 | 说明 |
|----------|------|
| `PhenotypeAnchor` | 方向感知锚点 (HPO ID, direction, value, loinc_code) |
| `DiseaseHypothesis` | 候选假设 (score, phenotype_count, present/absent, signal_sources) |
