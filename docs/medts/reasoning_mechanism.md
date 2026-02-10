# MedTS-Agent 迭代式验证推理机制 - 透明化展示

> 本文档详细展示 MedTS-Agent 框架中**模块三：迭代式验证推理**的完整机制，以 Patient 109 就诊 126055 (入院诊断: ABDOMINAL PAIN) 为例进行透明化说明。

---

## 目录

1. [概述](#1-概述)
2. [数据基础](#2-数据基础)
3. [Step 1: 锚点识别](#3-step-1-锚点识别)
4. [Step 2: 假设生成](#4-step-2-假设生成)
5. [Step 3: 证据搜寻](#5-step-3-证据搜寻)
6. [Step 4: 假设调整](#6-step-4-假设调整)
7. [Step 5: 报告生成](#7-step-5-报告生成)
8. [评估分析](#8-评估分析)
9. [改进方向](#9-改进方向)

---

## 1. 概述

### 1.1 核心设计理念

MedTS-Agent 的迭代式验证推理模块模拟人类医生的诊断思维，通过 **"假设-验证-调整"** 的闭环机制进行临床推理。核心思想是：

1. **双图谱交互**：
   - **MKG (Medical Knowledge Graph)**: PrimeKG 提供通用的病理生理学逻辑
   - **PTG (Patient Trajectory Graph)**: 患者个体的实证数据

2. **迭代式推理**：不进行一次性预测，而是从显性异常出发，反复验证假设

### 1.2 推理流程概览

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       MedTS-Agent 推理流程                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   Step 1              Step 2              Step 3              Step 4    │
│  ┌──────────┐       ┌──────────┐       ┌──────────┐       ┌──────────┐ │
│  │ 锚点识别  │──────▶│ 假设生成  │──────▶│ 证据搜寻  │──────▶│ 假设调整  │ │
│  │  (PTG)   │       │(PTG+MKG) │       │  (PTG)   │       │          │ │
│  └──────────┘       └──────────┘       └──────────┘       └──────────┘ │
│       │                  │                  │                  │       │
│       │                  │                  │                  │       │
│       ▼                  ▼                  ▼                  ▼       │
│  异常 Lab 事件      疾病假设列表        支持/反对证据        置信度更新   │
│                                                                         │
│                                              │                          │
│                                              ▼                          │
│                                         ┌──────────┐                    │
│                                         │ Step 5   │                    │
│                                         │ 报告生成  │                    │
│                                         └──────────┘                    │
│                                              │                          │
│                                              ▼                          │
│                                         临床推理报告                     │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.3 核心概念定义

| 概念 | 定义 | 数据来源 |
|------|------|----------|
| **锚点 (Anchor)** | 当前推理聚焦的异常现象 | PTG 中的异常 Lab 事件 |
| **假设 (Hypothesis)** | Agent 对锚点成因的理论推测 | MKG 中的疾病-表型关系 |
| **证据 (Evidence)** | PTG 中支持或反驳假设的事实 | PTG 中的关联事件 |

---

## 2. 数据基础

### 2.1 图谱统计

| 图谱 | 节点数 | 边数 | 说明 |
|------|--------|------|------|
| **PTG (患者轨迹图谱)** | 9,583 | 27,376 | Patient 109 的完整就诊轨迹 |
| **KG (知识图谱)** | 8,470 | 250,637 | 基于 PrimeKG 子图 |

### 2.2 PTG 节点分布

```
PTG 节点分布:
├── Visit:   34 个  (就诊次数)
├── Dx:     280 个  (诊断事件)
├── Rx:   1,680 个  (用药事件)
└── Lab:  7,589 个  (实验室检查)
```

### 2.3 PTG 边类型分布

| 边类型 | 数量 | 占比 | 含义 |
|--------|------|------|------|
| **Type1 (时序邻近边)** | 18,349 | 67.0% | 时间上相邻的事件 |
| **Type2 (本体同质边)** | 4,949 | 18.1% | 本体层次上相近的事件 |
| **Type3 (知识关联边)** | 4,078 | 14.9% | PrimeKG 中存在关系 |

### 2.4 KG 关系类型分布 (Top 10)

| 关系类型 | 数量 | 说明 |
|----------|------|------|
| drug_drug | 224,358 | 药物-药物交互 |
| contraindication | 9,621 | 禁忌症 |
| **disease_phenotype_positive** | **7,349** | 疾病-表型正向关联 ⭐ |
| indication | 3,044 | 适应症 |
| phenotype_phenotype | 1,874 | 表型-表型关联 |
| disease_disease | 1,403 | 疾病层级关系 |

> ⭐ `disease_phenotype_positive` 关系是假设生成的核心依据

### 2.5 索引映射

```
PTG-KG 映射统计:
├── KG→PTG 映射: 222 个 KG 节点有对应 PTG 事件
├── phenotype 节点: 1,746 个
├── disease 节点: 2,884 个
├── phenotype→disease 映射: 316 个表型, 2,523 条边
└── disease→phenotype 映射: 1,277 个疾病
```

---

## 3. Step 1: 锚点识别

### 3.1 目标

从 PTG 中识别当前就诊的**异常事件**作为推理的起点（锚点）。这些锚点通常是：
- 异常的实验室检查结果
- 异常的生命体征
- 新出现的症状/体征

### 3.2 实现机制

锚点识别通过 `PTGNavigator.get_phenotype_anchors()` 方法实现：

```python
class PTGNavigator:
    def get_phenotype_anchors(self, visit_id: str) -> List[PhenotypeAnchor]:
        """获取指定就诊的所有异常表型锚点"""
        anchors = []
        
        for node in self.nodes_by_visit.get(visit_id, []):
            # 条件1: 必须是异常事件
            if not node.get('is_abnormal'):
                continue
            
            # 条件2: 必须有 KG 节点映射
            kg_node_id = node.get('kg_node_id')
            if not kg_node_id:
                continue
            
            # 条件3: KG 节点必须是 phenotype 类型
            kg_node = self.kg_nodes.get(kg_node_id, {})
            if kg_node.get('node_type') != 'phenotype':
                continue
            
            anchor = PhenotypeAnchor(
                ptg_node_id=node['node_id'],
                kg_node_id=kg_node_id,
                entity_name=kg_node.get('name', node.get('entity_name', '')),
                entity_id=kg_node.get('hpo_id', ''),
                ...
            )
            anchors.append(anchor)
        
        # 按时间排序 + 去重
        return unique_anchors
```

### 3.3 就诊 126055 的锚点识别结果

**目标就诊信息：**
| 属性 | 值 |
|------|-----|
| 就诊 ID | 126055 |
| 入院诊断 | ABDOMINAL PAIN |
| 入院时间 | 2141-10-13T23:10:00 |
| 住院天数 | 20 |
| 异常事件总数 | 375 个 |

**识别的表型锚点（共 36 个，展示前 10 个）：**

| # | 表型名称 | HPO ID | 异常标志 | 来源 |
|---|----------|--------|----------|------|
| 1 | Low neutrophil alkaline phosphatase | HP:0041044 | abnormal | Lab |
| 2 | Decreased serum anion gap | HP:0031963 | abnormal | Lab |
| 3 | Elevated serum aspartate aminotransferase | HP:0031956 | abnormal | Lab |
| 4 | Decreased urine bicarbonate concentration | HP:0045011 | abnormal | Lab |
| 5 | Increased circulating creatine kinase MM isoform | HP:0032234 | abnormal | Lab |
| 6 | Decreased serum creatinine | HP:0012101 | abnormal | Lab |
| 7 | Increased troponin T level in blood | HP:0033483 | abnormal | Lab |
| 8 | Reduced hematocrit | HP:0031850 | abnormal | Lab |
| 9 | Increased hemoglobin | HP:0003645 | abnormal | Lab |
| 10 | Reduced prothrombin antigen | HP:0034746 | abnormal | Lab |

> **注意**: 36 个锚点中已进行去重处理，同一个表型在多个时间点出现只保留一次。

### 3.4 MedTSAgent 中的锚点选择策略

MedTSAgent 的旧版实现采用了简化的锚点选择策略：

```python
def step1_identify_anchors(self, max_anchors: int = 5) -> List[Anchor]:
    """Step 1: 确定异常事件列表（锚点）"""
    
    # 获取该次就诊的异常事件
    abnormal_events = self.ptg_tool.get_abnormal_events(self.state.visit_id)
    
    # 只选择前 5 个（按时间顺序）
    for event in abnormal_events[:max_anchors]:
        anchor = Anchor(...)
        anchors.append(anchor)
    
    return anchors
```

**实际选择的 5 个锚点：**

| # | 锚点名称 | 异常标志 |
|---|----------|----------|
| 1 | Alkaline Phosphatase | abnormal |
| 2 | Anion Gap | abnormal |
| 3 | Asparate Aminotransferase (AST) | abnormal |
| 4 | Bicarbonate | abnormal |
| 5 | Creatine Kinase (CK) | abnormal |

---

## 4. Step 2: 假设生成

### 4.1 目标

基于锚点（异常表型），在知识图谱 (MKG) 中查询可能导致这些表型的疾病，生成诊断假设列表。

### 4.2 核心算法：基于表型-疾病关系的假设生成

#### 4.2.1 特异性评分机制

核心思想：一个表型关联的疾病越少，其诊断价值越高。

**特异性公式：**
$$
\text{specificity} = \frac{1}{\log_2(\text{disease\_count} + 2)}
$$

| 表型关联疾病数 | 特异性分数 | 诊断价值 |
|----------------|------------|----------|
| 1 个疾病 | 0.6309 | 高 |
| 2 个疾病 | 0.5000 | 中高 |
| 4 个疾病 | 0.3869 | 中 |
| 13 个疾病 | 0.2560 | 低 |

#### 4.2.2 疾病评分机制

**疾病分数公式：**
$$
\text{score}_{disease} = \sum_{i \in \text{matched\_phenotypes}} \text{specificity}_i
$$

**置信度公式：**
$$
\text{confidence} = \min(0.95, 0.3 + \text{score} \times 0.13)
$$

#### 4.2.3 可选增强机制

| 增强类型 | 加分 | 说明 |
|----------|------|------|
| 药物信号增强 | +0.3 | 患者使用的药物的适应症疾病 |
| 历史诊断先验 | +0.5 | 患者的历史诊断疾病 |

### 4.3 `HypothesisGenerator` 实现

```python
class HypothesisGenerator:
    def generate_hypotheses(self, visit_id: str, top_k: int = 20, ...) -> Tuple[...]:
        """生成诊断假设"""
        
        # Step 1: 获取表型锚点
        anchors = self.ptg_nav.get_phenotype_anchors(visit_id)
        
        # Step 2: 对每个表型查询关联疾病
        disease_scores = defaultdict(lambda: {'score': 0.0, 'matched_phenotypes': []})
        
        for anchor in anchors:
            # 从 MKG 查询关联疾病
            diseases, specificity = self.mkg_nav.get_diseases_from_phenotype(anchor.kg_node_id)
            
            # 累加特异性分数
            for disease in diseases:
                disease_id = disease['disease_id']
                disease_scores[disease_id]['score'] += specificity
                disease_scores[disease_id]['matched_phenotypes'].append(anchor.entity_name)
        
        # Step 3: 药物信号增强（可选）
        if use_drug_signal:
            for drug in patient_drugs:
                indications = self.mkg_nav.get_drug_indications(drug.kg_node_id)
                for ind in indications:
                    if ind['disease_id'] in disease_scores:
                        disease_scores[ind['disease_id']]['score'] += 0.3
        
        # Step 4: 历史诊断先验（可选）
        if use_history_prior:
            for dx in historical_diagnoses:
                if dx.kg_node_id in disease_scores:
                    disease_scores[dx.kg_node_id]['score'] += 0.5
        
        # Step 5: 排序并生成假设
        sorted_diseases = sorted(disease_scores.items(), 
                                  key=lambda x: x[1]['score'], reverse=True)
        
        return [DiseaseHypothesis(...) for d in sorted_diseases[:top_k]]
```

### 4.4 就诊 126055 的假设生成结果

#### 4.4.1 表型-疾病关系查询

| 表型名称 | 关联疾病数 | 特异性 |
|----------|------------|--------|
| Low neutrophil alkaline phosphatase | 1 | 0.6309 |
| Elevated serum aspartate aminotransferase | 13 | 0.2560 |
| Decreased serum creatinine | 4 | 0.3869 |
| Increased troponin T level in blood | 2 | 0.5000 |
| Reduced hematocrit | 2 | 0.5000 |
| Increased hemoglobin | 6 | 0.3333 |
| Reduced prothrombin antigen | 2 | 0.5000 |
| Platelet anisocytosis | 1 | 0.6309 |
| Reduced CD95-induced lymphocyte apoptosis | 1 | 0.6309 |
| Increased red blood cell mass | 5 | 0.3562 |

**统计：**
- 共查询 36 个表型
- 获得 58 个疾病候选（含重复）
- 独立疾病候选：50 个

#### 4.4.2 增强信号

**药物信号增强：**
- 使用药物数：184 种
- 命中示例：Phytonadione → congenital prothrombin deficiency (+0.3)

**历史诊断先验：**
- 历史诊断数：266 个

#### 4.4.3 Top 10 假设排名

| # | 疾病名称 | 分数 | 置信度 | 匹配表型数 |
|---|----------|------|--------|------------|
| 1 | congenital prothrombin deficiency | 1.1000 | 44.30% | 1 |
| 2 | platelet-type bleeding disorder | 1.0178 | 43.23% | 2 |
| 3 | autoimmune lymphoproliferative syndrome | 0.8869 | 41.53% | 2 |
| 4 | spherocytosis | 0.7737 | 40.06% | 2 |
| 5 | primary familial polycythemia | 0.6895 | 38.96% | 2 |
| 6 | polycythemia (disease) | 0.6895 | 38.96% | 2 |
| 7 | acquired polycythemia vera | 0.6895 | 38.96% | 2 |
| 8 | Chuvash polycythemia | 0.6895 | 38.96% | 2 |
| 9 | erythrocytosis, familial | 0.6895 | 38.96% | 2 |
| 10 | specific granule deficiency | 0.6309 | 38.20% | 1 |

### 4.5 MedTSAgent 的 LLM 辅助假设生成

MedTSAgent 同时使用 LLM (GPT-4o) 进行假设生成，作为补充机制：

```python
def step2_generate_hypotheses(self, anchors: List[Anchor]) -> List[Hypothesis]:
    # 准备上下文
    anchor_text = self._format_anchors_for_llm(anchors)
    patient_context = self._format_patient_context(self.state.visit_id)
    
    prompt = f"""基于以下患者信息和结构化证据，请对候选诊断假设进行筛选和排序。
    {patient_context}
    {anchor_text}
    {kg_context}
    """
    
    response = call_llm(prompt, self.SYSTEM_PROMPT)
    # 解析并返回假设列表
```

**LLM 生成的 3 个假设：**

| 假设 ID | 原因 | 置信度 |
|---------|------|--------|
| H1 | 患者的高阴离子间隙（Anion Gap: 21 mEq/L）和低碳酸氢盐（Bicarbonate: 13 mEq/L）提示存在代谢性酸中毒。结合患者的终末期肾病（End stage renal disease），这可能是由于肾功能不全导致的酸性代谢产物排泄障碍。 | 80.0% |
| H2 | 患者的天冬氨酸氨基转移酶（AST）升高（54 IU/L），结合系统性红斑狼疮（Syst lupus erythematosus），可能提示肝脏受累或药物性肝损伤。 | 50.0% |
| H3 | 碱性磷酸酶（Alkaline Phosphatase: 182 IU/L）升高，结合患者的高甲状旁腺功能（Hyperparathyroidism NOS），提示可能存在骨代谢异常。 | 50.0% |

---

## 5. Step 3: 证据搜寻

### 5.1 目标

在患者轨迹图谱 (PTG) 中搜索支持或反驳假设的证据。

### 5.2 实现机制

```python
def step3_search_evidence(self, hypotheses: List[Hypothesis]) -> List[Evidence]:
    """Step 3: 在 PTG 中搜索证据"""
    
    # 获取该次就诊的所有事件
    visit_events = self.ptg_tool.get_visit_events(self.state.visit_id)
    
    # 准备事件摘要给 LLM
    event_summary = self._summarize_events(visit_events, all_events)
    
    # LLM 进行证据匹配
    prompt = f"""基于以下患者数据，请为每个假设寻找支持或反对的证据。
    {hypothesis_text}
    {event_summary}
    """
    
    response = call_llm(prompt, self.SYSTEM_PROMPT)
    
    # 同时收集 Type3 (知识关联边) 相关证据
    for anchor in self.state.anchors:
        related = self.ptg_tool.get_related_events(anchor.node_id, ['Type3'])
        for r in related:
            evidence = Evidence(
                node_id=r.get('node_id', ''),
                event_type=r.get('event_type', ''),
                entity_name=r.get('entity_name', ''),
                relation_to_anchor=r.get('relation', ''),
                supports_hypothesis=True,
                reasoning=f"通过 {r.get('relation', '')} 关联"
            )
            evidences.append(evidence)
```

### 5.3 就诊 126055 的证据收集结果

| 项目 | 数量 |
|------|------|
| 直接收集的证据 | 0 条 |
| Type3 边关联证据 | 待补充 |

> **注意**: 当前实现中，证据收集主要依赖 LLM 分析，结构化证据收集机制有待加强。

---

## 6. Step 4: 假设调整

### 6.1 目标

根据收集的证据，调整假设的置信度。

### 6.2 实现机制

```python
def step4_refine_hypotheses(self) -> List[Hypothesis]:
    """Step 4: 根据证据调整假设"""
    self.state.iteration += 1
    
    # 简化版：根据支持证据数量调整置信度
    for h in self.state.hypotheses:
        supporting = len([e for e in self.state.evidences if e.supports_hypothesis])
        h.confidence = min(0.9, h.confidence + 0.1 * supporting)
    
    return self.state.hypotheses
```

### 6.3 迭代状态

| 指标 | 值 |
|------|-----|
| 完成迭代次数 | 1 |
| 假设数量 | 3 |
| 证据数量 | 0 |

---

## 7. Step 5: 报告生成

### 7.1 目标

综合所有推理结果，生成结构化的临床推理报告。

### 7.2 报告模板

```python
prompt = """请根据以下推理过程，生成一份临床推理报告。

# 临床推理报告

## 1. 临床印象
[一句话总结当前主要问题]

## 2. 诊断结论
### 主要诊断
[最可能的诊断及依据]

### 次要/共病诊断
[其他相关诊断]

## 3. 推理依据
### 关键证据
[列出支撑诊断的关键发现]

### 推理路径
[描述从异常发现到诊断的推理过程]

## 4. 建议
### 进一步检查
[建议的额外检查]

### 治疗建议
[初步治疗方向]

## 5. 风险评估
[患者风险等级和注意事项]
"""
```

### 7.3 就诊 126055 的临床推理报告

---

# 临床推理报告

## 1. 临床印象
患者表现出代谢性酸中毒，可能与终末期肾病相关，同时有肝功能异常和骨代谢问题的迹象。

## 2. 诊断结论

### 主要诊断
高阴离子间隙代谢性酸中毒，可能由终末期肾病导致的酸性代谢产物排泄障碍引起。

### 次要/共病诊断
1. 肝功能异常，可能与系统性红斑狼疮或药物性肝损伤有关。
2. 骨代谢异常，可能与高甲状旁腺功能亢进相关。

## 3. 推理依据

### 关键证据
- 高阴离子间隙（21 mEq/L）和低碳酸氢盐（13 mEq/L）提示代谢性酸中毒。
- 终末期肾病病史支持肾功能不全导致的酸中毒。
- AST升高（54 IU/L）提示肝功能异常。
- 碱性磷酸酶升高（182 IU/L）提示骨代谢异常。

### 推理路径
- **代谢性酸中毒**：高阴离子间隙和低碳酸氢盐水平结合终末期肾病，提示肾功能不全导致酸性代谢产物积聚。
- **肝功能异常**：AST升高结合系统性红斑狼疮病史，提示可能的自身免疫性肝炎或药物性肝损伤。
- **骨代谢异常**：碱性磷酸酶升高结合高甲状旁腺功能亢进，提示骨吸收增加。

## 4. 建议

### 进一步检查
- 血气分析以确认代谢性酸中毒的程度。
- 肝功能全面检查，包括ALT、胆红素等，以评估肝损伤。
- 骨密度检测以评估骨代谢状态。
- 甲状旁腺激素水平测定以评估甲状旁腺功能。

### 治疗建议
- 针对代谢性酸中毒，调整透析方案以改善酸碱平衡。
- 考虑调整或更换可能导致肝损伤的药物。
- 针对高甲状旁腺功能亢进，考虑使用药物或手术干预以控制骨代谢异常。

## 5. 风险评估
患者处于中高风险状态，需密切监测肾功能、肝功能和骨代谢情况，防止并发症的发生。定期随访和调整治疗方案是必要的。

---

### 7.4 推理日志

```
[15:14:30] 初始化推理 - 患者 109, 就诊 126055
[15:14:30] Step 1: 识别异常事件锚点
[15:14:30]   发现 375 个异常事件
[15:14:30]   选择 5 个锚点进行推理
[15:14:30] Step 2: 生成诊断假设
[15:14:41]   LLM 生成假设完成
[15:14:41]   生成 3 个假设
[15:14:41] Step 3: 搜索验证证据
[15:14:54]   LLM 证据分析完成
[15:14:54]   收集 0 条证据
[15:14:54] Step 4: 根据证据调整假设
[15:14:54]   迭代 1 完成
[15:14:54] Step 5: 生成推理报告
[15:15:06]   报告生成完成
```

---

## 8. 评估分析

### 8.1 实际诊断 (Ground Truth)

该次就诊共有 **12 个诊断标签**（去重后）：

| # | SEQ | 诊断名称 | ICD9 | MONDO |
|---|-----|----------|------|-------|
| 1 | ★1 | Malignant hypertension | 4010 | MONDO:0001133 |
| 2 | 2 | End stage renal disease | 5856 | MONDO:0004375 |
| 3 | 4 | Pericardial disease NOS | 4239 | MONDO:0000474 |
| 4 | 6 | Acidosis | 2762 | MONDO:0006022 |
| 5 | 12 | Syst lupus erythematosus | 7100 | MONDO:0007915 |
| 6 | 13 | Hyperparathyroidism NOS | 25200 | MONDO:0001741 |
| 7 | 14 | Anemia NOS | 2859 | MONDO:0002280 |
| 8 | 15 | Thrombocytopenia NOS | 2875 | MONDO:0002049 |
| 9 | 16 | Esophageal reflux | 53081 | MONDO:0007186 |
| 10 | 18 | Epilep NOS w/o intr epil | 34590 | MONDO:0005027 |
| 11 | 19 | Constipation NOS | 56400 | MONDO:0002203 |
| 12 | 22 | Obstructive sleep apnea | 32723 | MONDO:0007147 |

### 8.2 基于表型的假设 vs 实际诊断

**匹配结果：**
- 假设命中实际诊断：**1/30** (Top 30)
- 实际诊断覆盖率：**1/12**

**唯一匹配：**
| 假设 | 实际诊断 | 置信度 | 匹配表型数 |
|------|----------|--------|------------|
| renal tubular acidosis | End stage renal disease | 36.50% | 1 |

### 8.3 LLM 假设 vs 实际诊断

| LLM 假设 | 可能匹配的实际诊断 | 分析 |
|----------|---------------------|------|
| 代谢性酸中毒 (H1) | Acidosis ✓ | 直接命中 |
| 肝功能异常 (H2) | - | 未在诊断列表中 |
| 骨代谢异常 (H3) | Hyperparathyroidism NOS ✓ | 间接相关 |

### 8.4 问题分析

```
┌─────────────────────────────────────────────────────────────────────┐
│                         问题分析                                    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│ 问题 1: 锚点选择不够全面                                            │
│   - 当前: 仅选择 5 个异常 Lab 事件作为锚点                          │
│   - 问题: 忽略了诊断 (Dx) 事件本身可以作为重要锚点                  │
│   - 影响: 无法直接利用已有诊断信息引导推理                          │
│                                                                     │
│ 问题 2: 假设数量过少                                                │
│   - 当前: LLM 仅生成 3 个假设                                       │
│   - 实际: 该次就诊有 12 个诊断                                      │
│   - 影响: 召回率过低，很多诊断无法被推理覆盖                        │
│                                                                     │
│ 问题 3: 知识图谱利用不充分                                          │
│   - 当前: KG 信息仅用于生成假设的上下文                             │
│   - 问题: 未充分利用 KG 中的疾病-表型-药物关系进行推理              │
│   - 影响: 推理路径不够深入                                          │
│                                                                     │
│ 问题 4: 证据收集不完整                                              │
│   - 当前: 仅收集 Type3 边相关证据                                   │
│   - 问题: 未充分利用 Type2 (本体同质) 边发现相关病史                │
│   - 影响: 历史病情关联不足                                          │
│                                                                     │
│ 问题 5: 缺乏多轮迭代                                                │
│   - 当前: 仅进行 1 次迭代                                           │
│   - 问题: 发现新锚点后未继续深入推理                                │
│   - 影响: 推理深度不够                                              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 9. 改进方向

### 9.1 锚点识别改进

| 改进项 | 当前 | 改进后 |
|--------|------|--------|
| 锚点数量 | 5 个 | 10-15 个 |
| 锚点类型 | 仅 Lab 事件 | Lab + Dx + 主诉 |
| 优先级排序 | 按时间顺序 | 按临床重要性 + LLM 排序 |

### 9.2 假设生成改进

| 改进项 | 当前 | 改进后 |
|--------|------|--------|
| 假设数量 | 3 个 | 10-15 个 |
| 生成方式 | LLM 单次生成 | 表型-疾病 + LLM 增强 |
| 按系统分组 | 无 | 按器官系统分组生成 |

### 9.3 证据搜寻改进

| 改进项 | 当前 | 改进后 |
|--------|------|--------|
| 边类型利用 | 仅 Type3 | Type1 + Type2 + Type3 |
| 时序分析 | 无 | 时序因果链追溯 |
| 历史病史 | 简单摘要 | 结构化历史证据匹配 |

### 9.4 迭代机制改进

| 改进项 | 当前 | 改进后 |
|--------|------|--------|
| 迭代次数 | 1 次 | 3-5 次 |
| 收敛判断 | 无 | 无新假设时停止 |
| 锚点扩展 | 无 | 每轮发现新锚点 |

### 9.5 评估指标

| 指标 | 说明 |
|------|------|
| Precision@K | Top K 假设中命中实际诊断的比例 |
| Recall | 实际诊断被假设覆盖的比例 |
| F1 | 综合指标 |
| NDCG | 排名质量评估 |

---

## 附录 A: 数据结构定义

### A.1 锚点 (Anchor)

```python
@dataclass
class Anchor:
    node_id: str           # PTG 节点 ID
    event_type: str        # 事件类型 (Lab/Dx/Rx)
    entity_name: str       # 实体名称
    abnormal_flag: str     # 异常标志
    timestamp: str         # 时间戳
    visit_id: str          # 就诊 ID
    content: Dict          # 详细内容
    kg_node_id: Optional[str] = None  # 知识图谱节点 ID
```

### A.2 假设 (Hypothesis)

```python
@dataclass
class Hypothesis:
    id: str                 # 假设 ID
    anchor_id: str          # 相关锚点
    cause: str              # 推测的原因
    mechanism: str          # 病理生理机制
    confidence: float       # 置信度 (0-1)
    kg_path: List[str]      # 知识图谱路径
    evidence_for: List[str] # 支持证据
    evidence_against: List[str] # 反对证据
```

### A.3 证据 (Evidence)

```python
@dataclass
class Evidence:
    node_id: str           # PTG 节点 ID
    event_type: str        # 事件类型
    entity_name: str       # 实体名称
    timestamp: str         # 时间戳
    relation_to_anchor: str  # 与锚点的关系
    supports_hypothesis: bool  # 是否支持假设
    reasoning: str         # 推理说明
```

### A.4 疾病假设 (DiseaseHypothesis)

```python
@dataclass
class DiseaseHypothesis:
    disease_id: str            # KG 中的 disease 节点 ID
    disease_name: str          # 疾病名称
    mondo_id: Optional[str]    # MONDO ID
    score: float               # 累计特异性分数
    confidence: float          # 置信度
    matched_phenotypes: List[str]  # 匹配的表型列表
    phenotype_count: int       # 匹配的表型数量
```

---

## 附录 B: 算法公式汇总

### B.1 特异性公式

$$
\text{specificity}_i = \frac{1}{\log_2(n_i + 2)}
$$

其中 $n_i$ 是表型 $i$ 关联的疾病数量。

### B.2 疾病评分公式

$$
S_d = \sum_{i \in P_d} \text{specificity}_i
$$

其中 $P_d$ 是与疾病 $d$ 匹配的表型集合。

### B.3 置信度公式

$$
\text{confidence}_d = \min(0.95, 0.3 + 0.13 \times S_d)
$$

### B.4 增强分数

$$
S'_d = S_d + 0.3 \times \mathbb{1}_{\text{drug\_indication}} + 0.5 \times \mathbb{1}_{\text{history\_diagnosis}}
$$

---

*文档生成时间: 2026-02-03*
*基于 Patient 109 就诊 126055 的实际运行数据*
