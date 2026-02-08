# MedTS-Agent 项目综合分析与调整方案

> **文档目的**：对 MedTS-Agent 项目进行全面的现状分析，包括设计目标 vs 实际实现的对比、已发现的问题、以及具体的调整方案和优先级规划。
>
> **基于**：`MedTS-Agent.md` 设计文档 + `plan.md` 一期实现计划 + 所有 playground notebook 的实际产出

---

## 一、项目总体架构与实现对照

### 1.1 设计文档定义的三模块架构

| 模块 | 设计目标 | 一期计划状态 | 实际实现状态 |
|------|---------|-------------|-------------|
| **Module 1: 主动感知** | 高频时序信号 (ECG/ABP/SpO2) 的异常检测与特征提取 | ❌ 一期跳过 | ❌ 未实现 |
| **Module 2: PTG 构建** | 层级化患者轨迹图谱 (含三类边) | ✅ 一期核心 | ✅ 已完成但有结构性问题 |
| **Module 3: 迭代推理** | 假设-验证-调整闭环推理 | ✅ 一期核心 | ✅ 原型完成，50% 诊断覆盖率 |

### 1.2 实际项目结构

```
playground/                        # 所有实现都在 notebook 中
├── 01_deal_raw_data.ipynb         # 原始数据处理 (MIMIC-III)
├── 02_med_data.ipynb              # 医学数据提取
├── 03_mapping/                    # 实体映射管道
│   ├── 03-1_disease.ipynb         # Disease: ICD-9 → MONDO
│   ├── 03-2_medicine.ipynb        # Drug: NDC → ATC
│   └── 03-3_lab.ipynb             # Lab: ITEMID → LOINC → HPO
├── 04_graph/                      # 图谱构建
│   ├── 04-1_ontology.ipynb        # 本体图 (MONDO/ATC/LOINC)
│   ├── 04-2_knowledge.ipynb       # 知识图 (PrimeKG 子图)
│   └── 04-3_trajectory.ipynb      # 患者轨迹图 (PTG)
└── 05_reasoning/                  # 推理模块
    └── 05_reasoning.ipynb         # Agent 推理原型

src/                               # 全部为空文件
├── module2_graph/etl_mimic.py     # EMPTY
├── module2_graph/graph_builder.py # EMPTY
└── module3_reasoning/agent_core.py# EMPTY

configs/
├── schema.py                      # EMPTY
└── prompt_templates/              # EMPTY
```

**关键发现**：所有实现完全在 playground notebook 中，`src/` 模块全部为空。当前处于快速原型阶段，尚未进行代码工程化。

---

## 二、数据管道分析

### 2.1 数据处理阶段总览

```
MIMIC-III 原始数据
    ↓ 01_deal_raw_data.ipynb
    ↓ 02_med_data.ipynb
Patient 109 结构化数据 (patient_109.parquet + patient_109_meta.json)
    ↓
┌───────────────────────────────────────────┐
│         03_mapping/ 实体映射管道           │
├───────────────┬──────────────┬────────────┤
│ 03-1_disease  │ 03-2_medicine│ 03-3_lab   │
│ ICD-9→MONDO   │ NDC→ATC      │ ITEMID→LOINC│
│              │              │  (→HPO)    │
└──────┬────────┴──────┬───────┴─────┬──────┘
       ↓               ↓             ↓
┌──────────────────────────────────────────┐
│         04_graph/ 图谱构建                │
├──────────────┬──────────────┬────────────┤
│ 04-1 本体图   │ 04-2 知识图   │ 04-3 PTG  │
│ MONDO/ATC/   │ PrimeKG 子图  │ 事件轨迹图 │
│ LOINC 层级   │              │ 三类边     │
└──────┬───────┴──────┬───────┴─────┬──────┘
       ↓               ↓             ↓
┌──────────────────────────────────────────┐
│         05_reasoning/ 推理引擎            │
│ PTGNavigator + MKGNavigator              │
│ + HypothesisGenerator + MedTSAgent       │
└──────────────────────────────────────────┘
```

### 2.2 各阶段产出统计

| 阶段 | 输入 | 输出 | 关键统计 |
|------|------|------|---------|
| **Disease 映射** | ICD-9 codes | `patient_109_disease_records.csv` | 35 unique diseases → MONDO mapped |
| **Drug 映射** | NDC codes | `patient_109_drug_mapping.csv` | 108 unique drugs → ATC mapped |
| **Lab 映射** | ITEMID | `patient_109_loinc_hpo_mapping.csv` | 190 unique items → 135 mapped to LOINC → 943 HPO rows |
| **本体图** | MONDO/ATC/LOINC | ontology graph | 1,064 nodes (Disease:128, Drug:512, Lab:424), 1,270 is_a edges |
| **知识图** | PrimeKG | knowledge graph | 8,470 nodes (disease:2884, drug:3840, phenotype:1746), 250,637 edges |
| **PTG** | 全部映射数据 | trajectory graph | 9,583 nodes (Visit:34, Dx:280, Rx:1680, Lab:7589), 27,376 edges |
| **推理** | PTG + MKG | reasoning state + report | 30 hypotheses, 7/30 命中, 6/12 诊断覆盖 (50%) |

---

## 三、各模块详细分析

### 3.1 Disease 映射 (`03-1_disease.ipynb`)

**实现方式**：ICD-9 → UMLS CUI → MONDO

**当前状态**：✅ 基本完成

**产出**：
- `data/intermediate/patient/disease/patient_109_disease_records.csv`
- 35 unique diseases 成功映射到 MONDO

**已知问题**：
- 依赖 UMLS CUI 作为中间桥梁，可能存在一对多映射
- 映射质量未做系统验证

**评估**：问题不大，映射路径标准且成熟。

---

### 3.2 Drug 映射 (`03-2_medicine.ipynb`)

**实现方式**：NDC → RxNorm → ATC

**当前状态**：✅ 基本完成

**产出**：
- `data/intermediate/patient/medicine/patient_109_drug_mapping.csv`
- 108 unique drugs 映射到 ATC

**已知问题**：
- 一个药物可能映射到**多个 ATC code**（不同治疗用途有不同分类）
- `04-3_trajectory.ipynb` 中构建 PTG 时，**只取了 `atc_codes[0]`** 作为 `onto_node_id`，丢失了多 ATC 信息

**代码定位**：`04-3_trajectory.ipynb` 中 Rx 节点构建逻辑
```python
# 问题：只取第一个 ATC code
onto_node_id = drug_mapping.get(ndc, [None])[0]
```

**影响**：药物的 Type 2 边连接不完整，可能遗漏同类药物关联。

---

### 3.3 Lab 映射 (`03-3_lab.ipynb`) ⚠️ 核心问题

**实现方式**：ITEMID → LOINC（via MedCAT/UMLS 自训练模型）→ HPO（via UMLS CUI 跨词表交叉）

**当前状态**：❌ 存在严重的映射质量问题

**产出**：
- `data/intermediate/patient/lab/patient_109_loinc_hpo_mapping.csv`
- 190 unique ITEMID → 135 mapped to LOINC → 943 HPO mapping rows (442 unique HPO)

**已发现问题**：

#### 问题 1：LOINC → HPO 映射使用 UMLS CUI 交叉，`extended:` 方法产生错误映射

当 `exact:` 方法找不到直接 CUI 匹配时，回退到 `extended:` 方法（通过 CUI 扩展匹配），会产生**语义不相关**的映射：

| LOINC Code | LOINC Name | HPO Term | 合理性 |
|-----------|------------|----------|--------|
| 2637-3 | Haptoglobin | Prolonged prothrombin time | ❌ 无关 |
| 2157-6 | CK (Creatine Kinase) | Elevated hepatic transaminase | ❌ 无关 |

#### 问题 2：LOINC → HPO 一对多映射，无方向区分

平均 1 个 LOINC 映射到 7.2 个 HPO 术语，混合了高值(H)、低值(L)、正常(N)三个方向的 HPO 术语。例如：
- `2345-7 Glucose` → 同时映射到 `HP:0003074 Hyperglycemia (高)` 和 `HP:0001943 Hypoglycemia (低)`
- 当前系统**无法区分**具体是哪个方向的异常

#### 问题 3：缺乏参考范围 (Reference Range)

- MIMIC-III 的 `LABEVENTS` 表**不包含** `ref_range_lower` / `ref_range_upper` 列
- 当前仅在 notebook 中硬编码了约 10 个常见检验项目的参考范围
- 无法系统性地判断异常方向 (H/L/N)

**影响**：
- 本体图中 Lab 节点使用 LOINC 层级（正确但不完整）
- Lab 节点的 `primekg_id`（HPO ID）可能映射错误
- MKG 中 Lab→phenotype 的连接可能基于错误的 HPO 映射
- 推理时无法精确锚定异常方向

---

### 3.4 本体图构建 (`04-1_ontology.ipynb`)

**实现方式**：分别构建 Disease (MONDO)、Drug (ATC)、Lab (LOINC) 三棵本体树

**当前状态**：✅ 结构完整，但缺少 HPO 本体子树

**产出**：
- `patient_109_ontology_nodes.json` — 1,064 nodes
- `patient_109_ontology_is_a_edges.json` — 1,270 is_a edges
- `patient_109_instance_of_mapping.json` — 事件→本体映射

**统计**：
| 类型 | 节点数 | is_a 边数 | instance_of 映射 |
|------|--------|----------|-----------------|
| Disease | 128 | 164 | 35 (disease→str) |
| Drug | 512 | 499 | 108 (drug→List[str]) |
| Lab | 424 | 607 | 135 (lab→str) |
| **合计** | **1,064** | **1,270** | **278** |

**已发现问题**：

#### 问题 1：缺少 HPO 本体子树

当前 Lab 节点的本体层级使用 LOINC 分类（检验项目分类），而非 HPO（临床表型分类）。
- LOINC 层级回答的是"这是什么检验"（如 Chemistry → Blood Chemistry → Glucose）
- HPO 层级回答的是"这代表什么临床异常"（如 Abnormality of metabolism → Hyperglycemia）
- 对临床推理而言，HPO 语义更直接

`04-1_ontology.ipynb` 中明确注释（约第 2211 行）：
> "Lab: HPO ID（但我们这里使用 LOINC 作为本体）"

#### 问题 2：instance_of 映射不一致

- Disease: `disease_name → mondo_id` (str)
- Drug: `ndc_code → [atc_code_1, atc_code_2, ...]` (List[str])
- Lab: `loinc_code → loinc_code` (str)

Drug 的多 ATC 映射在本体图中有保留，但在 PTG 构建时被截断为 `[0]`。

---

### 3.5 知识图构建 (`04-2_knowledge.ipynb`)

**实现方式**：从 PrimeKG 提取患者相关的 1-hop 子图

**当前状态**：✅ 完成且质量较好

**产出**：
- 8,470 nodes (disease:2,884, drug:3,840, phenotype:1,746)
- 250,637 edges
- 9 种关系类型被选为 RELEVANT_RELATIONS

**关系分布**：
| 关系 | 边数 | 说明 |
|------|------|------|
| drug_drug | 224,358 | 药物相互作用（占绝大多数） |
| contraindication | 9,621 | 禁忌 |
| disease_phenotype_positive | 7,349 | 疾病→阳性表型 |
| indication | 3,044 | 适应症 |
| phenotype_phenotype | 1,874 | 表型间关系 |
| disease_disease | 1,403 | 疾病间关系 |
| off-label use | 965 | 超说明书用药 |
| drug_effect | 366 | 副作用 |
| disease_phenotype_negative | 196 | 疾病→阴性表型 |

**已知问题**：
- `drug_drug` 边占总边数的 89.5%，可能在推理时造成噪声
- PrimeKG 中 phenotype 使用 HPO ID，Lab 节点需要正确的 HPO 映射才能有效连接
- 当前 Lab 节点的 `primekg_id` 基于可能错误的 HPO 映射（见 3.3 节问题）

**评估**：图谱构建本身完善，但其有效性高度依赖 Lab → HPO 映射质量。

---

### 3.6 PTG 构建 (`04-3_trajectory.ipynb`) ⚠️ 多个结构问题

**实现方式**：构建三类边连接事件节点

**当前状态**：✅ 已产出，但存在多个结构性问题

**产出**：
- 9,583 nodes (Visit:34, Dx:280, Rx:1680, Lab:7,589)
- 27,376 edges (Type1:18,349, Type2:4,949, Type3:4,078)
- 362 connected components (最大组件 9,209 节点)

**已发现问题**：

#### 问题 1：Type 2 边仅处理 Dx 节点

当前 `find_common_ancestor()` 函数仅在 **Dx (Disease)** 节点之间查找共同祖先。Lab 和 Rx 节点的 Type 2 边**完全缺失**。

**设计文档要求**：Type 2 应连接"性质接近"的所有事件，包括：
- 两个相关的检验项目（如 ALT 和 AST，都是肝功能指标）
- 两种同类药物（如两种 β-blocker）
- 不同类型的同类事件（如用药和相关检验）

**影响**：4,949 条 Type 2 边仅覆盖 Dx 之间的连接，遗漏了占比最大的 Lab 和 Rx 之间的本体关联。

#### 问题 2：共同祖先受限于同一 Visit

`find_common_ancestor()` 的实现中，限制了只比较**同一 Visit 内**的节点。这违背了 Type 2 边的设计初衷——连接跨时间的"性质接近"事件。

**设计文档原文**：
> Type 2: 本体同质边 — 连接"性质接近"的事件（**不管隔了多久**）

#### 问题 3：Drug onto_node_id 截断

如 3.2 节所述，Rx 节点的 `onto_node_id` 只取了 `atc_codes[0]`，丢失多 ATC 信息。

#### 问题 4：非确定性祖先选择

```python
common = set(ancestors_a) & set(ancestors_b)
if common:
    return list(common)[0]  # 非确定性：set 无序
```

当存在多个共同祖先时，取的是 `set` 的任意元素，结果不可复现。

---

### 3.7 推理模块 (`05_reasoning.ipynb`)

**实现方式**：ReAct 架构，GPT-4o 驱动

**当前状态**：✅ 原型完成，效果有待提升

**核心类**：
| 类 | 功能 |
|----|------|
| `Anchor` / `PhenotypeAnchor` | 异常事件锚点 |
| `Hypothesis` / `DiseaseHypothesis` | 疾病假设 |
| `Evidence` | 证据项 |
| `ReasoningState` | 推理状态管理 |
| `PTGNavigator` / `PTGQueryTool` | PTG 查询工具 |
| `MKGNavigator` / `KGQueryTool` | MKG 查询工具 |
| `HypothesisGenerator` | 假设生成器 |
| `MedTSAgent` | 主 Agent 控制器 |

**推理结果** (Patient 109, Visit 126055: ABDOMINAL PAIN)：
- 目标诊断：12 个 ICD-9 codes
- 生成假设：30 个
- 命中率：7/30 (23.3%)
- 覆盖率：6/12 (50%)
- 未覆盖诊断：6 个

**评估**：50% 的覆盖率说明框架方向正确，但需提升。核心瓶颈在于上游数据质量（Lab 映射不准）和 PTG 结构不完整（Type 2 边缺失）。

---

## 四、核心问题汇总与优先级

### P0 — 阻塞性问题（必须优先解决）

| # | 问题 | 影响范围 | 相关文件 |
|---|------|---------|---------|
| **P0-1** | Lab → HPO 映射质量差（`extended:` 方法错误映射） | Lab 映射 → 知识图连接 → 推理准确性 | `03-3_lab.ipynb` |
| **P0-2** | 缺少异常方向判定（无 Reference Range） | Lab 异常锚点 → 假设生成准确性 | `03-3_lab.ipynb`, MIMIC-III/IV |
| **P0-3** | 本体图缺少 HPO 子树 | Lab 的 Type 2 边无法基于表型关联 | `04-1_ontology.ipynb` |

### P1 — 结构性问题（显著影响质量）

| # | 问题 | 影响范围 | 相关文件 |
|---|------|---------|---------|
| **P1-1** | Type 2 边仅覆盖 Dx 节点 | PTG 连通性和推理路径 | `04-3_trajectory.ipynb` |
| **P1-2** | Type 2 共同祖先限制在同一 Visit | 跨时间关联缺失 | `04-3_trajectory.ipynb` |
| **P1-3** | Drug 多 ATC 映射被截断 | Drug 的 Type 2/3 边不完整 | `04-3_trajectory.ipynb` |
| **P1-4** | 共同祖先选择非确定性 | 结果不可复现 | `04-3_trajectory.ipynb` |

### P2 — 改进性问题（提升推理效果）

| # | 问题 | 影响范围 | 相关文件 |
|---|------|---------|---------|
| **P2-1** | drug_drug 边占 MKG 的 89.5%，可能造成噪声 | 推理效率 | `04-2_knowledge.ipynb` |
| **P2-2** | 推理 50% 覆盖率需提升 | 最终评估指标 | `05_reasoning.ipynb` |
| **P2-3** | 代码未工程化（全在 notebook 中） | 可维护性和扩展性 | `src/` 全部为空 |

---

## 五、调整方案

### 5.1 方案 A：Lab 映射重构 (解决 P0-1, P0-2)

#### 5.1.1 替换 LOINC → HPO 映射源

**当前方案**（有问题）：UMLS CUI 交叉匹配
**新方案**：使用 `loinc2hpo-annotations.tsv`（HPO 官方映射表）

已获取的资源：`data/mapping/loinc2hpo-annotations.tsv`
- 7,416 条记录
- 7 列：`loincId, loincScale, outcome, hpoTermId, supplementalTermId, curation, comment`
- `outcome` 字段直接区分方向：`L` (Low), `N` (Normal), `H` (High), `POS` (Positive), `NEG` (Negative)
- 覆盖约 2,600 unique LOINC codes

**核心优势**：
1. **方向感知**：每个 LOINC + direction 组合映射到**唯一**的 HPO term（解决一对多问题）
2. **官方维护**：由 HPO 项目直接维护，质量有保证
3. **消除 `extended:` 错误**：不再依赖 UMLS CUI 跨词表扩展

**覆盖率**：Patient 109 的 135 个 LOINC 中约 99 个（~73%）有 loinc2hpo 映射

#### 5.1.2 引入 MIMIC-IV 参考范围

**问题**：MIMIC-III 没有 `ref_range_lower` / `ref_range_upper`
**方案**：从 MIMIC-IV 提取参考范围，通过共享 `itemid` 交叉应用

MIMIC-IV 数据位置：`/data2/wzh/ms/mimic-iv_v3.1/hosp/filtered_visitnum_50/labevents.csv.gz`
- 包含 `ref_range_lower`, `ref_range_upper` 列
- MIMIC-III itemid → LOINC 映射已有

**流程**：
```
MIMIC-IV labevents.csv.gz
    ↓ 提取 (itemid, ref_range_lower, ref_range_upper) 的统计值
    ↓ 按 itemid 聚合 (取 mode/median)
Reference Range 表 (itemid → lower, upper)
    ↓ 应用到 MIMIC-III 数据
Patient 109 Lab events + 异常方向 (H/L/N)
    ↓ 查表 loinc2hpo-annotations.tsv
每个异常事件 → 精确的 HPO term
```

**实现位置**：新建 `03-3_lab_v2.ipynb` 或重构现有 `03-3_lab.ipynb`

---

### 5.2 方案 B：双本体架构 (解决 P0-3, P1-1, P1-2)

#### 5.2.1 LOINC + HPO 双本体设计

**核心思想**：两套本体系统服务不同目的

| 本体 | 覆盖对象 | 功能定位 | 用途 |
|------|---------|---------|------|
| **LOINC** | 所有 Lab 事件（含正常值） | 检验项目分类（"是什么检验"） | Type 2 边、事件分类 |
| **HPO** | 仅异常 Lab 事件 | 临床表型语义（"代表什么异常"） | Type 3 边、假设生成、MKG 连接 |

**架构图**：
```
Lab 事件 (e.g., Glucose = 250 mg/dL)
    │
    ├──→ LOINC 层级: Chemistry > Blood Chemistry > Glucose
    │    用于: Type 2 边（同类检验关联）
    │    覆盖: 所有 Lab 事件
    │
    └──→ HPO 层级: Abnormality of metabolism > Hyperglycemia
         用于: Type 3 边（通过 PrimeKG phenotype 连接）
         用于: 推理锚点（异常表型驱动假设）
         覆盖: 仅异常事件
```

**正常值的作用**：
- 正常值不映射到 HPO
- 但通过 LOINC 层级仍可建立 Type 2 边（如"昨天的 Glucose 正常 → 今天的 Glucose 异常"，有时序比较价值）
- 正常值在推理中作为**排除证据**（如"乳酸正常 → 排除乳酸酸中毒"）

#### 5.2.2 HPO 本体数据获取

需要下载 `hp.obo`（与 MONDO 的 `mondo.obo` 对称）：

```bash
# 下载 HPO ontology
wget -O data/mapping/hp.obo http://purl.obolibrary.org/obo/hp.obo
```

**构建流程**：
1. 解析 `hp.obo`，提取 HPO 术语和 is_a 关系
2. 以 Patient 109 的实际 HPO 术语为种子
3. 向上追溯至根节点，构建剪枝后的 HPO 子树
4. 与现有 LOINC 子树并存

**实现位置**：修改 `04-1_ontology.ipynb`，新增 HPO 子树构建section

---

### 5.3 方案 C：Type 2 边重构 (解决 P1-1 ~ P1-4)

#### 5.3.1 扩展 Type 2 到全节点类型

当前 Type 2 仅处理 Dx 节点，需扩展到 Dx + Rx + Lab：

| 节点类型 | 本体源 | Type 2 连接逻辑 |
|---------|--------|----------------|
| Dx | MONDO | 两个 Dx 共享 MONDO 祖先 → 同类疾病 |
| Rx | ATC | 两个 Rx 共享 ATC 前缀 → 同类药物 |
| Lab (LOINC) | LOINC | 两个 Lab 共享 LOINC 类别 → 同类检验 |
| Lab (HPO) | HPO | 两个异常 Lab 共享 HPO 祖先 → 同类表型 |

#### 5.3.2 移除同 Visit 限制

Type 2 应跨所有 Visit 连接。用全局遍历替代当前的 Visit 内限制。

#### 5.3.3 修复 Drug 多 ATC 处理

```python
# 当前（错误）:
onto_node_id = drug_mapping.get(ndc, [None])[0]

# 修改为:
atc_codes = drug_mapping.get(ndc, [])
onto_node_ids = [code for code in atc_codes if code is not None]
# 为每个 ATC code 都建立 instance_of 映射和 Type 2 边
```

#### 5.3.4 确定性祖先选择

```python
# 当前（非确定性）:
common = set(ancestors_a) & set(ancestors_b)
return list(common)[0]

# 修改为: 选择最近公共祖先 (Lowest Common Ancestor)
def find_lca(ancestors_a, ancestors_b, ontology_graph):
    common = set(ancestors_a) & set(ancestors_b)
    if not common:
        return None
    # 选择在本体树中深度最大的共同祖先（最近）
    return max(common, key=lambda n: ontology_graph.nodes[n].get('depth', 0))
```

**实现位置**：重构 `04-3_trajectory.ipynb` 中的 Type 2 构建逻辑

---

### 5.4 方案 D：推理模块优化 (解决 P2-2)

#### 5.4.1 利用双本体增强锚点选择

当前锚点选择基于 LLM 判断。新增：
- 基于 HPO 映射的**自动锚点提取**：异常值 + 方向 → HPO term → 临床含义
- 正常值通过 LOINC 提供排除证据

#### 5.4.2 MKG 查询优化

`drug_drug` 边占 89.5%，可考虑：
- 按关系类型分层查询
- 优先使用 `disease_phenotype_positive/negative` 和 `indication` 关系
- 将 `drug_drug` 作为辅助信息而非主要推理路径

#### 5.4.3 推理路径增强（利用新 Type 2 边）

重构后的 Type 2 边将提供：
- 跨 Visit 的同类检验趋势（如 "3 个月内 Glucose 逐渐升高"）
- 同类药物使用历史（如 "曾用过两种 β-blocker"）
- 这些信息可直接作为推理证据

---

## 六、实施路线图

### Phase 1：数据基础修复 (优先级最高)

```
Step 1: 提取 MIMIC-IV 参考范围
    输入: /data2/wzh/ms/mimic-iv_v3.1/hosp/filtered_visitnum_50/labevents.csv.gz
    输出: data/mapping/mimic4_reference_ranges.csv
    工作量: ~0.5 天

Step 2: 重构 Lab 映射
    输入: MIMIC-III lab data + reference ranges + loinc2hpo-annotations.tsv
    输出: patient_109_lab_mapping_v2.csv (含方向和精确HPO)
    工作量: ~1 天

Step 3: 下载并解析 hp.obo
    输入: HPO ontology file
    输出: data/mapping/hp.obo
    工作量: ~0.5 天
```

### Phase 2：图谱重构

```
Step 4: 重构本体图（新增 HPO 子树）
    修改: 04-1_ontology.ipynb
    输出: 更新的 ontology graph (LOINC + HPO dual)
    工作量: ~1 天

Step 5: 重构 PTG（Type 2 边全类型 + 跨 Visit）
    修改: 04-3_trajectory.ipynb
    输出: 更新的 trajectory graph
    工作量: ~1.5 天
```

### Phase 3：推理优化

```
Step 6: 更新 Agent 工具以适配双本体
    修改: 05_reasoning.ipynb (PTGNavigator, HypothesisGenerator)
    工作量: ~1 天

Step 7: 重新评估推理效果
    目标: 覆盖率从 50% 提升至 70%+
    工作量: ~0.5 天
```

### Phase 4：工程化 (可延后)

```
Step 8: 将 notebook 代码迁移到 src/
    - etl_mimic.py: 数据提取和映射
    - graph_builder.py: 图谱构建
    - agent_core.py: 推理 Agent
    - schema.py: 数据模型定义
    工作量: ~2 天
```

---

## 七、外部资源与参考

### 7.1 已获取/定位的关键资源

| 资源 | 位置 | 用途 |
|------|------|------|
| MONDO ontology | `data/mapping/mondo.obo` | Disease 本体 |
| loinc2hpo 映射 | `data/mapping/loinc2hpo-annotations.tsv` | LOINC + 方向 → HPO |
| MIMIC-IV labevents | `/data2/wzh/ms/mimic-iv_v3.1/hosp/filtered_visitnum_50/labevents.csv.gz` | 参考范围来源 |
| PrimeKG | `/data2/wzh/ms/primekg/kg.csv` | 知识图谱 |
| HPO ontology | **待下载** `hp.obo` | HPO 本体 |
| LOINC→ITEMID 映射 | `/home/wzh/local/msra/meds_etl/src/meds_etl/mimic/concept_map/d_labitems_to_loinc.csv` | 外部参考 |

### 7.2 外部项目分析结论

| 项目 | 结论 |
|------|------|
| **femr** | 不处理参考范围，仅做 code → concept 映射 |
| **MIMIC_IV_MEDS** | 专注药物数据，不涉及 lab 方向判断 |
| **meds_etl** | 提供 LOINC mapping 但不含方向/参考范围 |
| **loinc2hpo (Java)** | 纯查找表，FHIR 模块用三级回退但无内置参考范围库 |

---

## 八、预期效果

### 8.1 数据质量提升

| 指标 | 当前 | 预期 |
|------|------|------|
| Lab → HPO 映射准确率 | ~60% (extended: 方法错误) | ~95% (官方映射表) |
| 异常方向判定覆盖率 | ~5% (仅硬编码 10 项) | ~70%+ (MIMIC-IV ref range) |
| HPO 映射覆盖率 | 135 LOINC → 442 HPO (含错误) | ~99 LOINC → ~99 精确 HPO |

### 8.2 图谱结构改进

| 指标 | 当前 | 预期 |
|------|------|------|
| Type 2 边覆盖 | 仅 Dx | Dx + Rx + Lab (LOINC + HPO) |
| Type 2 跨 Visit | ❌ 同 Visit 限制 | ✅ 全局跨 Visit |
| 本体子树 | 3 (MONDO/ATC/LOINC) | 4 (+ HPO) |
| 连通性 | 362 components | 预计显著减少 |

### 8.3 推理效果预期

| 指标 | 当前 | 目标 |
|------|------|------|
| 诊断覆盖率 | 50% (6/12) | 70%+ |
| 假设命中率 | 23.3% (7/30) | 40%+ |
| 假设精确度 | 无方向区分 | 方向感知 (H/L → 不同假设) |

---

## 附录：关键代码位置索引

| 功能 | 文件 | 关键函数/类 |
|------|------|------------|
| Disease 映射 | `playground/03_mapping/03-1_disease.ipynb` | ICD-9 → CUI → MONDO |
| Drug 映射 | `playground/03_mapping/03-2_medicine.ipynb` | NDC → RxNorm → ATC |
| Lab 映射 | `playground/03_mapping/03-3_lab.ipynb` | ITEMID → LOINC → HPO (via CUI) |
| 本体图 Disease | `playground/04_graph/04-1_ontology.ipynb` | MONDO 子树构建 |
| 本体图 Drug | `playground/04_graph/04-1_ontology.ipynb` | ATC 子树构建 |
| 本体图 Lab | `playground/04_graph/04-1_ontology.ipynb` | LOINC 子树构建 |
| 知识图 | `playground/04_graph/04-2_knowledge.ipynb` | PrimeKG 1-hop 子图 |
| PTG Type1 | `playground/04_graph/04-3_trajectory.ipynb` | 时序邻近边 |
| PTG Type2 | `playground/04_graph/04-3_trajectory.ipynb` | `find_common_ancestor()` |
| PTG Type3 | `playground/04_graph/04-3_trajectory.ipynb` | PrimeKG path 查询 |
| 推理 Agent | `playground/05_reasoning/05_reasoning.ipynb` | `MedTSAgent`, `PTGNavigator`, `MKGNavigator` |
| loinc2hpo 映射 | `data/mapping/loinc2hpo-annotations.tsv` | 方向→HPO 官方映射 |
| MIMIC-IV ref range | `/data2/wzh/ms/mimic-iv_v3.1/hosp/filtered_visitnum_50/labevents.csv.gz` | 参考范围来源 |
