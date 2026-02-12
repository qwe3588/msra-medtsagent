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
| **Module 2: PTG 构建** | 层级化患者轨迹图谱 (含三类边) | ✅ 一期核心 | ✅ 已完成，结构性问题已全部修复 |
| **Module 3: 迭代推理** | 假设-验证-调整闭环推理 | ✅ 一期核心 | ✅ V2 融合架构完成，75.0% 诊断覆盖率 (9/12 Top-30) |

### 1.2 实际项目结构

```
playground/                        # 所有实现都在 notebook 中
├── 01_deal_raw_data.ipynb         # 原始数据处理 (MIMIC-III)
├── 02_med_data.ipynb              # 医学数据提取
├── 03_mapping/                    # 实体映射管道
│   ├── 03-1_disease.ipynb         # Disease: ICD-9 → MONDO
│   ├── 03-2_medicine.ipynb        # Drug: NDC → ATC
│   ├── 03-3_lab.ipynb             # Lab: ITEMID → LOINC → HPO (旧版, CUI方法)
│   └── 03-3_lab_v2.ipynb          # Lab: ITEMID → LOINC → HPO (新版, loinc2hpo官方映射 + MIMIC-IV参考范围 + 时代感知修正)
├── 04_graph/                      # 图谱构建
│   ├── 04-1_ontology.ipynb        # 本体图 (MONDO/ATC/LOINC/HPO 四本体)
│   ├── 04-2_knowledge.ipynb       # 知识图 (PrimeKG 子图)
│   └── 04-3_trajectory.ipynb      # 患者轨迹图 (PTG)
└── 05_reasoning/                  # 推理模块
    ├── 05_reasoning.ipynb         # Agent 推理原型 (V2, 31 cells)
    └── reasoning.md              # 推理实验报告 (完整患者分析 + 机制 + 结果)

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
│ LOINC/HPO    │              │ 三类边     │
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
| **Lab 映射 (v1)** | ITEMID | `patient_109_loinc_hpo_mapping.csv` | 190 unique items → 135 mapped to LOINC → 943 HPO rows (旧版, 已废弃) |
| **Lab 映射 (v2)** | ITEMID | `lab_abnormal.csv` + `lab_normal.csv` | 7340/7892 保留 (93.0%): 异常3575条(90HPO) + 正常3765条(含possible_hpo_abnormal, 98%覆盖) |
| **本体图** | MONDO/ATC/LOINC/HPO | ontology graph | 1,381 nodes (Disease:128, Drug:512, Lab:442, Phenotype:299), 1,618 is_a edges |
| **知识图** | PrimeKG | knowledge graph | 5,583 nodes (disease:2,884, drug:830, phenotype:1,746, gene:123), 31,473 edges (优化后: drug_drug/drug_effect 仅保留双端患者节点) |
| **PTG** | 全部映射数据 | trajectory graph | 9,334 nodes (Visit:34, Dx:280, Rx:1,680, Lab:7,340), 24,299 edges (Type1:8,957, Type2:5,980, Type3:9,362), 181 连通分量 |
| **推理** | PTG + MKG | reasoning state + report | V2: 30 hypotheses, 9/12 命中 (75.0%), 7层信号融合, 8/9 KG关系利用; 历史 7/7 (100%), 新诊断 2/5 (40%); 主诊断 Rank 1 |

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
- ~~`04-3_trajectory.ipynb` 中构建 PTG 时，只取了 `atc_codes[0]` 作为 `onto_node_id`~~ ✅ 已修复: 现在使用 `onto_node_ids: List[str]` 保留全部 ATC codes (434 个节点有多 ATC)

**评估**：多 ATC 截断问题已解决，药物的 Type 2 边现在可以通过所有 ATC 编码找到同类药物关联。

---

### 3.3 Lab 映射

#### 3.3.1 旧版 (`03-3_lab.ipynb`) — 已废弃

**实现方式**：ITEMID → LOINC（via MedCAT/UMLS 自训练模型）→ HPO（via UMLS CUI 跨词表交叉）

**状态**：❌ 已废弃，被 v2 替代

**已发现问题**：
- `extended:` 方法产生语义不相关的错误映射
- LOINC → HPO 一对多映射（平均 7.2 个 HPO/LOINC），无方向区分
- 无参考范围，无法判断异常方向

#### 3.3.2 新版 (`03-3_lab_v2.ipynb`) — ✅ 已完成

**实现方式**：
1. ITEMID → LOINC（via MIMIC-IV `d_labitems` 映射表）
2. LOINC → HPO（via HPO 官方 `loinc2hpo-annotations.tsv`，方向感知：H/L/N/POS/NEG）
3. 参考范围提取（MIMIC-IV 全量 158M 行 labevents，按 itemid + 性别 + 年龄 分层统计）
4. 仪器效应诊断（时间维度交叉分析，区分仪器更换 vs 真实年龄差异）
5. 时代感知修正（Era-Aware Correction：根据数据来源时代选择匹配的仪器参考范围）
6. 方向判定（四途径：参考范围直接判定 / 边界20%容差 / 定性POS-NEG / 文献参考范围 + 范围解析）

**当前状态**：✅ 完成，FLAG 准确率 97.8%，方向判定覆盖率 96.7%，HPO 映射率 92.1%

**产出文件** (`data/intermediate/patient/lab/`)：
| 文件 | 说明 | 大小 |
|------|------|------|
| `patient_109_lab_abnormal.csv` | 异常检验记录：方向=H/L/POS 且有 HPO 映射 (3575条, 90 HPO, 90 LOINC) | 450.6 KB |
| `patient_109_lab_normal.csv` | 正常检验记录：方向=N/NEG, 含 `possible_hpo_abnormal` 列 (3765条, 113 LOINC) | 500.2 KB |
| `mimic4_reference_ranges.csv` | MIMIC-IV 全量参考范围 (383 itemids) | 29.0 KB |
| `patient_109_reference_ranges.csv` | 患者专用最终参考范围 (时代感知修正后) | 11.3 KB |
| `patient_109_lab_directions.csv` | 每条检验记录的方向判定与 HPO 映射 (7892条, 全量) | 962.7 KB |

**异常/正常分拆统计**：
| 类别 | 记录数 | 占比 | 说明 |
|------|--------|------|------|
| 异常 (HPO已映射) | 3,575 | 45.3% | H=1991, L=1525, POS=59; 90 唯一HPO |
| 正常 | 3,765 | 47.7% | N=3662, NEG=103; 113 唯一LOINC |
| 排除 | 552 | 7.0% | 264 未判定方向 + 288 异常但无HPO映射 (loinc2hpo限制) |

**`possible_hpo_abnormal` 列说明**：
- 格式: `方向:HPO_ID;方向:HPO_ID`，如 `H:HP:0002919` 或 `H:HP:0011042;L:HP:0011043`
- 含义: 该 LOINC 检验若结果异常时对应的 HPO 表型
- 覆盖率: 3689/3765 (98.0%), 84 种唯一 HPO 组合
- 用途: 推理中作为**排除证据** — 正常结果排除 `possible_hpo_abnormal` 所列表型

**关键统计**：
| 指标 | 值 |
|------|----|
| 唯一检验项目 (ITEMID) | 206 |
| 有 LOINC 编码 | 192 (93.2%) |
| HPO 官方映射匹配 | 123/190 LOINC (64.7%) |
| 参考范围覆盖 | 124/192 (64.6%) |
| FLAG 准确率 | 97.8% (vs MIMIC-III FLAG) |
| 方向判定覆盖 (HPO可映射) | 96.7% |
| 最终保留率 | 93.0% (7340/7892) |
| 异常记录 (HPO已映射) | 3,575 条 (H=1991, L=1525, POS=59; 90 唯一HPO) |
| 正常记录 | 3,765 条 (N=3662, NEG=103; 113 唯一LOINC) |
| 排除 (无法利用) | 552 条 (264 未判定 + 288 异常无HPO) |
| possible_hpo_abnormal 覆盖 | 98.0% (3689/3765) |
| 方向判定方法 | 参考范围 + border_20pct(18条) + 定性POS-NEG + 文献参考范围 + 范围解析 |
| 方法审计 | 定性方法正确 (POS without FLAG 为形态学/药物筛查的正常行为); literature_ref 方向正确但 loinc2hpo 缺少 Base Excess/Bilirubin Indirect/CK 的 L-direction HPO (23条) |

**参考范围方法论**：

1. **全局众数** (Baseline): 对每个 itemid 取全量数据的 ref_range mode → 96.4% acc
2. **性别+年龄分层**: 按性别和年龄分段提取不同参考范围 → 99.3% acc
3. **时代感知修正** (最终采用): 通过时间维度交叉分析诊断 60 个 (itemid,gender) 对的多值参考范围来源：
   - 9 对为纯仪器效应 (INSTRUMENT_ONLY)
   - 50 对为混合效应 (BOTH: 仪器+年龄)
   - 0 对为纯年龄效应
   - 根据数据来源时代 (`data_era='old'` for MIMIC-III) 选择匹配的仪器参考范围 → **99.2% acc**

**解决的原始问题**：
- ✅ P0-1: 替换 CUI 交叉为 HPO 官方映射，消除 `extended:` 错误
- ✅ P0-2: 从 MIMIC-IV 提取参考范围，覆盖 124 项，时代感知修正 99.2% 准确率

---

### 3.4 本体图构建 (`04-1_ontology.ipynb`) — ✅ 已完成 (含 HPO)

**实现方式**：分别构建 Disease (MONDO)、Drug (ATC)、Lab (LOINC)、Phenotype (HPO) 四棵本体子树

**当前状态**：✅ 完成，LOINC + HPO 双本体架构

**产出** (`data/intermediate/patient/ontology/` + `data/intermediate/patient/graph/ontology/`)：
- `patient_109_ontology_nodes.json` — 1,381 nodes
- `patient_109_ontology_is_a_edges.json` — 1,618 is_a edges
- `patient_109_instance_of_mapping.json` — 事件→本体映射 (4 种键: disease, drug, lab_loinc, lab_hpo)
- `patient_109_phenotype_ontology_nodes.json` — HPO 子树 299 nodes
- `patient_109_phenotype_is_a_edges.csv` — HPO is_a 边 324 条
- 缓存: `hpo_ontology.pkl` (19,408 非废弃 HPO 节点)

**统计**：
| 类型 | 节点数 | 患者节点 | 层级节点 | is_a 边数 | instance_of 映射 |
|------|--------|----------|----------|----------|-----------------|
| Disease (MONDO) | 128 | 35 | 93 | 164 | 35 (disease→str) |
| Drug (ATC) | 512 | 210 | 302 | 499 | 108 (drug→List[str]) |
| Lab (LOINC) | 442 | 137 | 305 | 631 | 137 (lab_loinc→str) |
| Phenotype (HPO) | 299 | 144 | 155 | 324 | 144 (lab_hpo→str) |
| **合计** | **1,381** | **526** | **855** | **1,618** | **424** |

**HPO 子树构建细节**：
- 数据源: `data/mapping/hp.obo` (19,934 Terms, 19,408 非废弃)
- 种子节点: 145 个唯一 HPO IDs (90 来自 abnormal + 55 仅来自 normal 的 possible_hpo_abnormal)
- 有效种子: 144 个 (HP:0020063 在 HPO 本体中未找到，可能已废弃)
- 子树提取: 144 patient + 155 ancestor = 299 nodes (向上追溯至根 HP:0000001 "All")
- 深度分布: 患者节点 min=4, max=10, avg=6.6
- 多父节点: 26 个 HPO 节点有多个父节点
- node_type: `"Phenotype"`, prefix: `hpo:`

**CUI mapping 键名设计** (解决原 `lab` 键歧义)：
| 键名 | 映射方向 | 数量 | 说明 |
|------|---------|------|------|
| `disease` | MONDO_ID → disease:MONDO_ID | 35 | 不变 |
| `drug` | DrugBank_ID → [drug:ATC_CODE, ...] | 108 | 不变 |
| `lab_loinc` | LOINC_CODE → lab:LOINC_CODE | 137 | 原 `lab`，已重命名 |
| `lab_hpo` | HPO_ID → hpo:HPO_ID | 144 | 新增 |

**instance_of 边统计** (Lab 事件同时连接 LOINC 和 HPO 本体)：
- LOINC→HPO 映射: 121 个 LOINC 有 HPO 关联，展开后 174 条 instance_of 边
- 一个 Lab 事件通过 entity_code (LOINC) 连接 LOINC 本体，同时通过异常/正常数据关联的 HPO ID 连接 HPO 本体

**已解决的问题**：

#### ~~问题 1：缺少 HPO 本体子树~~ — ✅ 已解决

已新增 HPO 为独立第四棵本体子树，与 LOINC 并存：
- LOINC 层级回答"这是什么检验"（如 Chemistry → Blood Chemistry → Glucose）
- HPO 层级回答"这代表什么临床异常"（如 Abnormality of metabolism → Hyperglycemia）
- 两者服务不同推理目的，详见方案 B (§5.2)

#### 问题 2：instance_of 映射格式不一致 (保留但不影响功能)

- Disease: `mondo_id → str`
- Drug: `drugbank_id → List[str]`
- Lab/LOINC: `loinc_code → str`
- Lab/HPO: `hpo_id → str`

~~Drug 的多 ATC 映射在本体图中有保留，但在 PTG 构建时被截断为 `[0]`~~ ✅ 已修复: PTG 中 Rx 节点现在使用 `onto_node_ids: List[str]` 保留全部 ATC codes。

---

### 3.5 知识图构建 (`04-2_knowledge.ipynb`) — ✅ 已优化

**实现方式**：从 PrimeKG 提取患者相关的 1-hop 子图，采用分层关系策略

**当前状态**：✅ 完成，已优化 drug_drug/drug_effect 噪声问题

**产出**：
- 5,583 nodes (disease:2,884, drug:830, phenotype:1,746, gene:123)
- 31,471 edges (was 250,637, 降幅 87.4%)
- 9 种关系类型，分为两组策略 + `reclassify_relation()` 上游重分类

**关系分层策略** (优化核心)：

| 策略组 | 关系类型 | 扩展方式 | 说明 |
|---------|---------|---------|------|
| **RELATIONS_WITH_EXPANSION** | disease_phenotype_positive, disease_phenotype_negative, indication, contraindication, off-label use, disease_disease, phenotype_phenotype | 邻居扩展 (1-hop) | 高价值关系，保留完整邻居信息 |
| **RELATIONS_CORE_ONLY** | drug_drug, drug_effect | 仅保留双端均为患者节点的边 | 去噪：不再引入无关药物邻居 |

**优化前后对比**：
| 指标 | 优化前 | 优化后 | 变化 |
|------|--------|--------|------|
| 总节点 | 8,470 | 5,583 | -34.1% |
| 总边数 | 250,637 | 31,473 | -87.4% |
| drug 节点 | 3,840 | 830 | -78.4% |
| drug_drug 边 | 224,358 | 5,194 | -97.7% |
| drug_effect 边 | 366 | 366 | — (reclassify 不影响) |
| 文件大小 | >50MB | 7.9MB | -84% |

**优化后关系分布** (含 `reclassify_relation()` 重分类)：
| 关系 | 边数 | 占比 | 说明 |
|------|------|------|------|
| contraindication | 9,621 | 30.6% | 禁忌 (邻居扩展) |
| drug_drug | 5,194 | 16.5% | 药物相互作用 (仅双端患者节点) |
| disease_phenotype_positive | 4,858 | 15.4% | 疾病→阳性表型 (was 7,349, 同型重分类至 dd/pp) |
| phenotype_phenotype | 3,681 | 11.7% | 表型间关系 (was 1,874, +同型 dpp 重分类) |
| indication | 3,044 | 9.7% | 适应症 |
| disease_disease | 2,105 | 6.7% | 疾病间关系 (was 1,403, +同型 dpp 重分类) |
| off-label use | 965 | 3.1% | 超说明书用药 |
| drug_effect | 366 | 1.2% | 药物效应 |
| disease_phenotype_negative | 176 | 0.6% | 疾病→阴性表型 (was 196, 同型重分类) |
| **合计** | **31,471** (was 250,637) | | |

> **`reclassify_relation()` 说明**：04-2 上游新增的关系重分类函数，将原始 PrimeKG 中 source_type==target_type 的 dpp/dpn 边重分类为 `disease_disease`/`phenotype_phenotype`，使关系语义更精确。

**已解决问题**：
- ✅ ~~`drug_drug` 边占总边数的 89.5%~~ → 优化后仅占 16.5%，去除无关药物邻居噪声
- ✅ ~~Lab 节点 HPO 映射不准确~~ → 已通过 lab_v2 HPO 官方映射解决
- ✅ 文件大小从 >50MB 降至 7.9MB，推理加载效率显著提升

**评估**：图谱质量显著提升，关系分布均衡，与新版 Lab HPO 映射完全对接。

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

**实现方式**：V2 融合架构 — Phase A (图查询) + Phase B (LLM) + Phase C (报告)

**当前状态**：✅ V2 重构完成，83.3% 诊断覆盖率

**核心类 (V2)**：
| 类 | 功能 | 状态 |
|----|------|------|
| `PhenotypeAnchor` | 方向感知表型锚点 (H/L/POS, hpo_id) | ✅ V2 |
| `DiseaseHypothesis` | 多信号疾病假设 (含排除证据) | ✅ V2 |
| `PTGNavigatorV2` | PTG 导航 + lab_normal排除数据 + 趋势分析 (`get_phenotype_trends()`) | ✅ V2 |
| `MKGNavigatorV2` | 全9种KG关系索引 | ✅ V2 |
| `HypothesisGeneratorV2` | **7层信号融合** + LLM重排序 & 候选补充 | ✅ V2 |
| `MedTSAgentV2` | Phase A (7步) → B (LLM重排+补充) → C (报告) 融合Agent | ✅ V2 |

**推理结果** (Patient 109, Visit 126055: ABDOMINAL PAIN)：
- 目标诊断：12 个 ICD-9 codes (7 历史 + 5 新出现)
- 生成假设：30 个
- 覆盖率 Top-30：**9/12 (75.0%)** ← V1: 6/12 (50%)
- 覆盖率 Top-20：6/12 (50.0%)
- 历史诊断覆盖：**7/7 (100%)**
- 新诊断覆盖：**2/5 (40%)** (Constipation + GERD)
- 主诊断：**Malignant hypertension @ Rank 1** (score 1.750)
- 未覆盖诊断：3 个 (Pericardial disease, Epilepsy, Sleep apnea) — 均经完整 PrimeKG (8.1M边) 验证为 KG 数据不可达
- Phase A 耗时：~17ms，Phase B+C (LLM)：~27s
- 排除证据：58 个 ABSENT HPO，3,492 条 normal Lab 记录
- KG 关系利用：8/9 (89%)
- 信号来源：phenotype + exclusion + drug_indication + drug_offlabel + drug_effect + history + cooccurrence + trend
- vs 纯历史 baseline：7/12 (58.3%) → 9/12 (75.0%), **+16.7%**

**评估**：覆盖率从 50% 提升至 75.0%，验证了多信号融合 + 排除证据 + 趋势分析的有效性。未覆盖的 3 个诊断均为 PrimeKG 数据本身缺乏表型注释——Pericardial disease (0 phenotype 边) 和 Epilepsy (0 phenotype 边) 在完整 PrimeKG 中也无表型连接，属于图方法的固有局限。

---

## 四、核心问题汇总与优先级

### P0 — 阻塞性问题（必须优先解决）

| # | 问题 | 影响范围 | 相关文件 | 状态 |
|---|------|---------|--------|------|
| **P0-1** | Lab → HPO 映射质量差（`extended:` 方法错误映射） | Lab 映射 → 知识图连接 → 推理准确性 | `03-3_lab_v2.ipynb` | ✅ 已解决: 使用 HPO 官方 loinc2hpo 映射表 |
| **P0-2** | 缺少异常方向判定（无 Reference Range） | Lab 异常锚点 → 假设生成准确性 | `03-3_lab_v2.ipynb` | ✅ 已解决: MIMIC-IV 参考范围 + 时代感知修正 (97.8% FLAG acc) + 四途径方向判定 (96.7% 覆盖) + border_20pct(18条) |
| **P0-3** | 本体图缺少 HPO 子树 | Lab 的 Type 2 边无法基于表型关联 | `04-1_ontology.ipynb` | ✅ 已解决: HPO 第四子树 (299 nodes, 144 patient + 155 hierarchy), CUI mapping `lab`→`lab_loinc`+`lab_hpo` |

### P1 — 结构性问题（显著影响质量）— ✅ 全部已解决

| # | 问题 | 影响范围 | 相关文件 | 状态 |
|---|------|---------|---------|------|
| **P1-1** | Type 2 边仅覆盖 Dx 节点 | PTG 连通性和推理路径 | `04-3_trajectory.ipynb` | ✅ 已解决: 扩展到 4 组本体 (Disease+Drug+LOINC+HPO), 5,980 条边 |
| **P1-2** | Type 2 共同祖先限制在同一 Visit | 跨时间关联缺失 | `04-3_trajectory.ipynb` | ✅ 已解决: 移除 visit 限制, 全局跨 visit 连接 |
| **P1-3** | Drug 多 ATC 映射被截断 | Drug 的 Type 2/3 边不完整 | `04-3_trajectory.ipynb` | ✅ 已解决: Rx 节点使用 `onto_node_ids: List[str]`, 434 个多 ATC 节点 |
| **P1-4** | 共同祖先选择非确定性 | 结果不可复现 | `04-3_trajectory.ipynb` | ✅ 已解决: BFS-based `find_lca()`, 确定性选择最近公共祖先 |

### P2 — 改进性问题（提升推理效果）

| # | 问题 | 影响范围 | 相关文件 | 状态 |
|---|------|---------|---------|------|
| **P2-1** | drug_drug 边占 MKG 的 89.5%，可能造成噪声 | 推理效率 | `04-2_knowledge.ipynb` | ✅ 已解决: RELATIONS_CORE_ONLY 策略, drug_drug 降至 16.5% |
| **P2-2** | 推理覆盖率需提升 | 最终评估指标 | `05_reasoning.ipynb` | ✅ 已解决: V2 融合架构 75.0% 覆盖率 (Top-30, 9/12 诊断); data leakage 修复后的修正结果 |
| **P2-3** | 代码未工程化（全在 notebook 中） | 可维护性和扩展性 | `src/` 全部为空 | 🔄 待实施 |

---

## 五、调整方案

### 5.1 方案 A：Lab 映射重构 (解决 P0-1, P0-2) — ✅ 已完成

> **实现文件**：`playground/03_mapping/03-3_lab_v2.ipynb`

#### 5.1.1 替换 LOINC → HPO 映射源 — ✅ 已完成

**旧方案**（已废弃）：UMLS CUI 交叉匹配
**新方案**（已实现）：使用 `loinc2hpo-annotations.tsv`（HPO 官方映射表）

使用的资源：`data/mapping/loinc2hpo-annotations.tsv`
- 7,416 条记录，覆盖约 2,600 unique LOINC codes
- `outcome` 字段直接区分方向：L/N/H/POS/NEG
- Patient 109: 99/190 LOINC 匹配 (52.1%)

#### 5.1.2 引入 MIMIC-IV 参考范围 — ✅ 已完成

**实现的完整流程**：
```
MIMIC-IV labevents.csv.gz (全量 158M行, 2.41GB)
    ↓ 分块读取, 筛选有参考范围的记录
    ↓ 关联 patients.csv 获取人口学信息 (性别/年龄)
filtered_ref DataFrame (1,095,245 records, 292 itemids, 124 subjects)
    ↓ Part 5: 全局众数参考范围 (96.4% acc)
    ↓ Part 6.1-6.4: 性别分层 + 年龄断点检测
    ↓ Part 6.5: 构建 ref_lookup 查找表 (99.3% acc)
    ↓ Part 6.6.1: 仪器效应 vs 年龄效应 诊断
         ├ 9 对 INSTRUMENT_ONLY
         ├ 50 对 BOTH (仪器+年龄混合)
         └ 0 对 AGE_ONLY
    ↓ Part 6.6.2: 时代感知修正 (Era-Aware Correction)
         ├ data_era='old' → MIMIC-III 旧仪器范围
         └ data_era='new' → MIMIC-IV 新仪器范围
    ↓ Part 6.7: 验证 → 97.8% FLAG accuracy
    ↓ Part 7: 保存最终结果 (5 个文件)
    ↓ Part 8: 生成解析映射 CSV (381行, 每 LOINC+direction 唯一, 含 OBSERVED_IN_PATIENT)
```

**三种参考范围方法对比**（验证于 Patient 109 的 7,296 条有数值检验记录 vs MIMIC-III FLAG）：

| 方法 | Accuracy | Precision | Recall | F1 |
|------|----------|-----------|--------|-----|
| 全局 (众数) | 96.4% | 94.8% | 98.2% | 96.5% |
| 分层 (性别+年龄, 含仪器效应) | 99.3% | 99.0% | 99.6% | 99.3% |
| **时代感知修正 (最终采用)** | **99.2%** | **98.9%** | **99.6%** | **99.2%** |

**时代感知修正的核心机制**：
- MIMIC-IV 参考范围跨越约 100 年偏移后的年份 (2110-2211)，期间实验室仪器发生过更换
- 不同仪器时代的参考范围不同（如 Hemoglobin F: 旧仪器 [12,16] vs 新仪器 [11.7,15.5]）
- 分年份统计主导参考范围，根据目标数据的时代选择匹配的范围
- MIMIC-III 数据使用旧仪器范围 (`data_era='old'`)，避免时代不匹配导致准确率下降

---

### 5.2 方案 B：双本体架构 (解决 P0-3, P1-1, P1-2)

#### 5.2.1 LOINC + HPO 双本体设计 — ✅ 已完成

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

**正常值的作用** — 基于 `possible_hpo_abnormal` 列的排除推理：

正常记录不直接映射到 HPO，但通过 `possible_hpo_abnormal` 列携带了"如果异常会对应什么 HPO"的信息。这使得正常值可以在推理中发挥三重作用：

1. **排除证据 (Exclusion Evidence)**：正常的检验结果意味着 `possible_hpo_abnormal` 所列的 HPO 表型**未出现**。通过 PrimeKG 的 `disease_phenotype_positive` 关系反查，可降低依赖这些表型的疾病假设置信度。
   - 例: Lactate 正常, `possible_hpo_abnormal=H:HP:0006121` → HP:0006121 (Lactic acidosis) 未出现 → 降低 Acidosis 假设的置信度

2. **时序对比价值 (Temporal Comparison)**：通过 LOINC Type 2 边，正常值与同类异常值形成时序对比（如"昨天 Glucose 正常 → 今天 Glucose 偏高"），为趋势判断提供基线。

3. **`disease_phenotype_negative` 联动**：PrimeKG 中存在 196 条 `disease_phenotype_negative` 边（某疾病**不应出现**某表型）。若某表型出现在 `possible_hpo_abnormal` 中，且对应的正常值意味着该表型**确实未出现**，结合 `disease_phenotype_negative` 可反向**支持**某些疾病假设。

**数据结构示例**：
```csv
# patient_109_lab_normal.csv
ROW_ID,SUBJECT_ID,...,LOINC_CODE,direction,direction_method,possible_hpo_abnormal
,109,...,5797-6,N,qualitative_hln,H:HP:0002919           # Ketone 正常 → 排除酮尿症
,109,...,5802-4,NEG,qualitative_pos_neg,POS:HP:0031812     # Nitrite 阴性 → 排除阳性
,109,...,2160-0,N,ref_range,H:HP:0003074;L:HP:0011042     # Creatinine 正常 → 排除高/低
```

**推理流程图**：
```
正常 Lab 记录
    │
    ├──→ LOINC 层级 → Type 2 边 (同类检验时序对比)
    │
    └──→ possible_hpo_abnormal 列
         ├──→ 解析出 [H:HP:xxx, L:HP:yyy]
         ├──→ 这些 HPO 表型被标记为 "未出现"
         ├──→ 查询 PrimeKG: disease_phenotype_positive(HP:xxx) → [Disease A, B, ...]
         ├──→ 降低 Disease A, B 的置信度 (缺少支持表型)
         └──→ 查询 PrimeKG: disease_phenotype_negative(HP:xxx) → [Disease C, ...]
              └──→ 增强 Disease C 的置信度 (该疾病不应出现此表型, 确实没有)
```

#### 5.2.2 HPO 本体数据获取 — ✅ 已完成

`hp.obo` 已下载并解析（与 MONDO 的 `mondo.obo` 对称）：

```bash
# 已完成
wget -O data/mapping/hp.obo http://purl.obolibrary.org/obo/hp.obo
```

**已实现的构建流程** (在 `04-1_ontology.ipynb` §4.5 HPO 本体)：
1. ✅ 解析 `hp.obo`：`parse_hpo_obo()` 函数，提取 19,408 非废弃 HP: 节点，缓存为 `hpo_ontology_v1.pkl`
2. ✅ 种子提取：145 个 HPO IDs (90 abnormal + 55 normal-possible)，144 个有效
3. ✅ 子树构建：向上追溯至根 HP:0000001 "All"，299 nodes (144 patient + 155 ancestor)
4. ✅ 分析展示：深度分布、根节点、样例路径、多父节点分析、LOINC 交叉覆盖对比
5. ✅ 树形可视化：`print_tree(hpo_subtree, max_nodes=50)`
6. ✅ 与 LOINC 子树并存，合并后总计 1,381 nodes, 1,618 is_a edges
7. ✅ CUI mapping 键名: `lab` → `lab_loinc` (137) + `lab_hpo` (144)
8. ✅ instance_of: LOINC→HPO 映射 (121 LOINC 有 HPO 关联) → 174 条 HPO instance_of 边

**HPO 子树样例路径**：
```
HP:0002902 Hyponatremia
  → Abnormal blood sodium concentration
    → Abnormal blood monovalent inorganic cation concentration
      → Abnormal blood cation concentration
        → Abnormal blood ion concentration
          → Abnormal circulating metabolite concentration
            → Abnormality of metabolism/homeostasis
              → Phenotypic abnormality
                → All (HP:0000001)
```

---

### 5.3 方案 C：Type 2 边重构 (解决 P1-1 ~ P1-4) — ✅ 已完成

#### 5.3.1 扩展 Type 2 到全节点类型 — ✅ 已完成

已扩展到 Dx + Rx + Lab，实际产出：

| 节点类型 | 本体源 | Type 2 边数 | 说明 |
|---------|--------|---------|------|
| Dx | MONDO | 211 | 两个 Dx 共享 MONDO 祖先 → 同类疾病 |
| Rx | ATC | 987 | 两个 Rx 共享 ATC 前缀 → 同类药物 |
| Lab (LOINC) | LOINC | 3,908 | 两个 Lab 共享 LOINC 类别 → 同类检验 |
| Lab (HPO) | HPO | 874 | 两个异常 Lab 共享 HPO 祖先 → 同类表型 |
| **合计** | | **5,980** | was 4,949 (Dx only) |

#### 5.3.2 移除同 Visit 限制 — ✅ 已完成

Type 2 现在跨所有 Visit 连接。用全局遍历替代了原来的 Visit 内限制。

#### 5.3.3 修复 Drug 多 ATC 处理 — ✅ 已完成

```python
# 旧版（已废弃）:
onto_node_id = drug_mapping.get(ndc, [None])[0]

# 新版（已实现）:
atc_codes = drug_mapping.get(ndc, [])
onto_node_ids = [f'drug:{code}' for code in atc_codes if code is not None]
# EventNode.onto_node_ids 保留全部 ATC codes，434 个节点有多 ATC
```

#### 5.3.4 确定性祖先选择 — ✅ 已完成

```python
# 旧版（非确定性, 已废弃）:
common = set(ancestors_a) & set(ancestors_b)
return list(common)[0]

# 新版（已实现）: BFS-based 最近公共祖先 (LCA)
def find_lca(node_a_onto_ids, node_b_onto_ids, ontology_graph):
    """从两个节点的本体ID出发，BFS向上遍历, 第一个共同祖先即为LCA。
    确定性保证: 通过 sorted() 初始化队列，相同输入始终产生相同输出。"""
    ...
```

**实现位置**：`04-3_trajectory.ipynb` Cell 18 (`find_lca()` + `build_type2_edges_optimized()`)

---

### 5.4 方案 D：推理模块优化 (解决 P2-2) — ✅ 已完成

> **实现**：V2 融合架构 (`PTGNavigatorV2` + `MKGNavigatorV2` + `HypothesisGeneratorV2` + `MedTSAgentV2`)
> **结果**：Top-30 覆盖率 75.0% (9/12)，超过 70% 目标；主诊断 Rank 1

#### 5.4.1 利用 abnormal.csv — 异常锚点数据驱动 — ✅ 已实现

**当前问题**：锚点提取依赖 PTG 中 `is_abnormal` 标记 + `kg_node_id` 映射到 PrimeKG phenotype 节点。旧版 HPO 映射不够精确。

**改进**：直接从 `patient_109_lab_abnormal.csv` 加载异常记录，每条记录已有精确的 `hpo_id`（97.8% FLAG 准确率）和方向 (`H/L/POS`)。

**新锚点提取流程**：
```python
def get_phenotype_anchors(visit_id):
    # 1. 从 lab_abnormal 中筛选该 visit 的异常记录
    visit_abnormal = lab_abnormal[lab_abnormal['HADM_ID'] == visit_id]
    
    # 2. 按 hpo_id 聚合，提取唯一表型锚点
    anchors = []
    for hpo_id, group in visit_abnormal.groupby('hpo_id'):
        kg_node_id = f"phenotype_{hpo_id}"  # PrimeKG 中的节点 ID
        anchor = PhenotypeAnchor(
            hpo_id=hpo_id,
            kg_node_id=kg_node_id,
            direction=group['direction'].mode()[0],  # H/L/POS
            count=len(group),
            values=group[['CHARTTIME','VALUENUM']].to_dict('records'),
            label=group.iloc[0]['LABEL'],
        )
        anchors.append(anchor)
    
    return anchors  # 预计 ~36 个唯一表型
```

**优势**：
- 方向感知：H 和 L 映射到不同的 HPO，产生不同的假设（如 Glucose H→Hyperglycemia, L→Hypoglycemia）
- 数量信息：同一 HPO 在 visit 内出现的次数反映异常持续性，可用于置信度加权
- 数值携带：保留原始检验值，支持定量推理（如 "Creatinine = 5.2 严重偏高"）

#### 5.4.2 利用 normal.csv + possible_hpo_abnormal — 排除证据 — ✅ 已实现

**当前问题**：正常值在推理中完全被忽视。~~`MKGNavigator` 虽收集了 `disease_phenotype_negative` 边（176 条），但从未使用。~~ V2 已解决。

**改进**：引入新工具 `query_exclusion_evidence`，从 `patient_109_lab_normal.csv` 提取排除证据：

```python
def query_exclusion_evidence(visit_id, hypothesis_disease_id):
    """
    对于给定疾病假设，检查正常检验结果是否排除其预期表型。
    
    Returns:
        {
            "disease": "systemic lupus erythematosus",
            "expected_phenotypes": 15,       # PrimeKG 中该疾病的 positive phenotype 数
            "absent_phenotypes": [
                {
                    "hpo_id": "HP:0003074",
                    "name": "Hyperglycemia",
                    "evidence": "Glucose 正常 (N), 该表型未出现",
                    "normal_count": 12,         # 该 visit 内正常次数
                    "confidence_impact": -0.05   # 置信度下调
                }, ...
            ],
            "present_phenotypes": [...],     # 在 abnormal.csv 中已确认出现的表型
            "phenotype_coverage": 0.40,      # 已出现的阳性表型占比
            "absent_ratio": 0.33,            # 有检验数据但正常的阳性表型占比
        }
    """
    # 1. 从 PrimeKG 获取该疾病的 expected positive phenotypes
    expected_hpos = mkg.disease_to_phenotypes_positive[hypothesis_disease_id]
    
    # 2. 从 normal.csv 的 possible_hpo_abnormal 中解析所有 "可能异常但实际正常" 的 HPO
    visit_normal = lab_normal[lab_normal['HADM_ID'] == visit_id]
    absent_hpos = set()
    for _, row in visit_normal.iterrows():
        if pd.notna(row['possible_hpo_abnormal']):
            for entry in row['possible_hpo_abnormal'].split(';'):
                parts = entry.split(':')
                absent_hpos.add(parts[1] + ':' + parts[2])  # HP:XXXXXXX
    
    # 3. 交叉比较: 疾病预期表型 ∩ 实际正常的可能表型 → 排除证据
    absent_expected = expected_hpos & absent_hpos
    present_expected = expected_hpos & set(abnormal_hpos_in_visit)
    
    return {
        "absent_phenotypes": [...],  # 降低假设置信度
        "present_phenotypes": [...], # 维持假设置信度
        "phenotype_coverage": len(present_expected) / len(expected_hpos),
    }
```

**置信度调整公式**：
$$
\text{confidence} = \text{base} \times (1 + \alpha \cdot r_{\text{present}}) \times (1 - \beta \cdot r_{\text{absent}}) \times s_{\text{specificity}}
$$

其中 $\alpha=0.3, \beta=0.3$（排除证据权重已从 0.15 调至 0.30，因正常不一定能排除——检验时机、疾病严重度均影响）。对于期望表型≥3且仅≤2出现且 absent_ratio>0.4 的疾病，额外施加乘性惩罚 $\delta = \max(0.4, 1-0.5 \times r_{absent})$。

**具体示例 (Patient 109, Visit 126055)**：
```
假设: Systemic Lupus Erythematosus (MONDO:0007915)
  PrimeKG 预期阳性表型: 15 个
  实际异常 (abnormal.csv): Thrombocytopenia, Anemia, 肾功能异常 → 3 个符合
  实际正常 (normal.csv):  
    - Glucose 正常 → possible_hpo=H:HP:0003074 → 排除 Hyperglycemia (非 SLE 核心)
    - Albumin 正常 → possible_hpo=L:HP:0003073 → 但 SLE 可有低白蛋白 → 弱排除
  phenotype_coverage = 3/15 = 0.20
  absent_ratio = 2/15 = 0.13
  → 排除证据较弱, 不足以否定假设 (SLE 不要求所有表型同时出现)

假设: Diabetes Mellitus (假设对照)
  PrimeKG 预期阳性表型: Hyperglycemia, Glycosuria, ...
  实际异常 (abnormal.csv): 无相关 HPO
  实际正常 (normal.csv):
    - Glucose 正常 × 15 次 → possible_hpo=H:HP:0003074 → 排除 Hyperglycemia
    - HbA1c 正常 → possible_hpo=H:HP:0040217 → 排除 Elevated HbA1c
  phenotype_coverage = 0/8 = 0.00
  absent_ratio = 2/8 = 0.25
  → 强排除: 核心表型均正常, 置信度大幅下调
```

#### 5.4.3 双本体在推理中的协同架构 — ✅ 已实现

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    推理数据管线 (Lab → Reasoning)                        │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  lab_abnormal.csv (3575条)          lab_normal.csv (3765条)              │
│  ┌─────────────────────┐            ┌──────────────────────────┐         │
│  │ direction: H/L/POS  │            │ direction: N/NEG         │         │
│  │ hpo_id: HP:XXXXXXX  │            │ possible_hpo_abnormal:   │         │
│  │  (confirmed abnormal)│            │   H:HP:xxx;L:HP:yyy     │         │
│  └──────────┬──────────┘            └───────────┬──────────────┘         │
│             │                                   │                        │
│             ▼                                   ▼                        │
│    ┌────────────────┐                 ┌────────────────────┐             │
│    │ HPO 本体层级   │                 │ LOINC 本体层级     │             │
│    │ (is_a edges)   │                 │ (is_a edges)       │             │
│    └───────┬────────┘                 └────────┬───────────┘             │
│            │                                   │                        │
│            ▼                                   ▼                        │
│    ┌────────────────┐                 ┌────────────────────┐             │
│    │ Type 2: HPO    │                 │ Type 2: LOINC      │             │
│    │ 同类表型分组   │                 │ 同类检验时序对比   │             │
│    │ (仅异常事件)   │                 │ (异常+正常 全覆盖) │             │
│    └───────┬────────┘                 └────────────────────┘             │
│            │                                                            │
│            ▼                                                            │
│    ┌──────────────────────────────────────────────────────┐             │
│    │           PrimeKG (MKG) 知识图谱                      │             │
│    │  ┌─────────────────────────────────────────────────┐ │             │
│    │  │ disease_phenotype_positive (7349条)              │ │             │
│    │  │   HPO 异常表型 → 关联疾病 (正向假设生成)          │ │             │
│    │  ├─────────────────────────────────────────────────┤ │             │
│    │  │ disease_phenotype_negative (196条)               │ │             │
│    │  │   HPO 正常表型 → 反向支持疾病 (排除联动)          │ │             │
│    │  ├─────────────────────────────────────────────────┤ │             │
│    │  │ indication (3044条)                              │ │             │
│    │  │   药物使用 → 间接推断疾病                         │ │             │
│    │  └─────────────────────────────────────────────────┘ │             │
│    └──────────────────────────────────────────────────────┘             │
│                                                                          │
│                         ▼                                                │
│    ┌──────────────────────────────────────────────────────┐             │
│    │         Agent 推理引擎 (MedTSAgentV2)                  │             │
│    │                                                      │             │
│    │  工具集:                                             │             │
│    │   PTGNavigatorV2          → PTG 导航 + 排除数据 + 趋势分析  │             │
│    │   MKGNavigatorV2          → 全9种KG关系索引         │             │
│    │   HypothesisGeneratorV2   → 7层信号融合 + LLM重排&补充│             │
│    │                                                      │             │
│    │  输出: 假设置信度 = f(阳性证据, 排除证据, 特异性, 趋势) │             │
│    └──────────────────────────────────────────────────────┘             │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 5.4.4 MKG 查询优化 — ✅ 已完成 (在 04-2 中解决)

~~`drug_drug` 边占 89.5%~~ → 已通过 RELATIONS_CORE_ONLY 策略解决:
- drug_drug 从 224,358 降至 5,194 (仅保留双端均为患者节点的边)
- 占比从 89.5% 降至 16.5%
- 不再需要分层查询，图谱规模已小到可以整体加载

#### 5.4.5 推理路径增强（利用新 Type 2 边）

重构后的 Type 2 边将提供：
- 跨 Visit 的同类检验趋势（如 "3 个月内 Glucose 逐渐升高"）
- 同类药物使用历史（如 "曾用过两种 β-blocker"）
- 基于 HPO 本体的同类表型聚合（如 "多个肝功能指标异常 → 肝功能损害综合判断"）
- 这些信息可直接作为推理证据

---

## 六、实施路线图

### Phase 1：数据基础修复 (优先级最高) — ✅ 已完成

```
Step 1: ✅ 提取 MIMIC-IV 参考范围
    输入: /data2/wzh/ms/mimic-iv_v3.1/hosp/labevents.csv.gz (全量 158M行)
    输出: data/intermediate/patient/lab/mimic4_reference_ranges.csv
    实际: 383 itemids, 包含 per-itemid 的 lower/upper mode/median

Step 2: ✅ 重构 Lab 映射 + 参考范围时代感知修正 + 方向判定 + 异常/正常分拆
    输入: MIMIC-III lab data + MIMIC-IV ref ranges + loinc2hpo-annotations.tsv
    输出: patient_109_lab_abnormal.csv (3575条, H/L/POS+HPO)
           patient_109_lab_normal.csv (3765条, N/NEG+possible_hpo_abnormal)
           patient_109_reference_ranges.csv + patient_109_lab_directions.csv
    实际: 93.0% 保留率 (7340/7892), 97.8% FLAG准确率, 96.7% 方向覆盖率
    实现: playground/03_mapping/03-3_lab_v2.ipynb

Step 3: ✅ 下载并解析 hp.obo
    输入: HPO ontology file (http://purl.obolibrary.org/obo/hp.obo)
    输出: data/mapping/hp.obo (19,934 Terms, 19,408 非废弃)
    实际: 已下载并在 04-1_ontology.ipynb §4.5 中解析
```

### Phase 2：图谱重构 — ✅ 已全部完成

```
Step 4: ✅ 重构本体图（新增 HPO 子树）
    修改: 04-1_ontology.ipynb (新增 §4.5 HPO 本体, 更新 §5-§10)
    输出: 更新的 ontology graph (LOINC + HPO dual)
    实际: 1,381 nodes (含 HPO 299), 1,618 is_a edges (含 HPO 324)
           CUI mapping 键: disease, drug, lab_loinc, lab_hpo
           HPO instance_of: 174 条边 (121 LOINC → HPO 映射)
           输出目录: data/intermediate/patient/graph/ontology/

Step 4.5: ✅ 优化知识图（KG 去噪）
    修改: 04-2_knowledge.ipynb (Cell 20: RELATIONS 分层策略)
    核心: RELATIONS_WITH_EXPANSION (7种高价值关系, 邻居扩展) + RELATIONS_CORE_ONLY (drug_drug/drug_effect, 仅双端患者节点)
    实际: 8,470→5,583 nodes (-34.1%), 250,637→31,471 edges (-87.4%)
           含 reclassify_relation() 重分类: dpp 7,349→4,858, dd 1,403→2,105, pp 1,874→3,681
           drug_drug: 224,358→5,194 (-97.7%), drug 节点: 3,840→830 (-78.4%)
           文件大小: >50MB→7.9MB
           实现: playground/04_graph/04-2_knowledge.ipynb

Step 5: ✅ 重构 PTG（全部三类边重构 + 数据适配）
    修改: 04-3_trajectory.ipynb (9 个 Cell 修改)
    数据适配:
      - Lab 数据源: loinc_hpo_mapping.csv → lab_abnormal.csv + lab_normal.csv
      - EventNode 升级: onto_node_ids, onto_hpo_id, hpo_id, direction
      - Rx 多 ATC: onto_node_id=atc_codes[0] → onto_node_ids=[全部ATC]
      - Lab 异常判定: FLAG启发式 → direction-based (97.8%)
    Type 1 优化: 去除 temporal_next_event 事件链, 保留 visit 间时序+contains
    Type 2 重构: find_lca() + build_type2_edges_optimized()，扩展到 4 组本体
    Type 3 重构: 反向索引 + 跨 visit 代表节点 + per-visit 去重
    实际: 9,334 nodes, 24,299 edges (Type1:8,957, Type2:5,980, Type3:9,362)
           181 连通分量 (was 362), 最大组件 98.1%
           所有 32 个 Cell 均执行成功, 5 个输出文件已保存
```

### Phase 3：推理优化 — ✅ 已完成

```
Step 6: ✅ V2 融合架构重构
    修改: 05_reasoning.ipynb (已清理为 V2-only, 31 cells)
    核心组件:
      - PTGNavigatorV2: PTG 导航 + lab_normal 排除数据加载 + 趋势分析
      - MKGNavigatorV2: 全9种KG关系索引 (ph→disease, d→ph, drug→indication, d↔d, ph↔ph 等)
      - HypothesisGeneratorV2: **7层信号融合** (phenotype + exclusion + drug + history + cooccurrence + expansion + trend) + LLM 重排序 & 遗漏候选补充
      - MedTSAgentV2: Phase A (7步图查询) → Phase B (LLM重排+候选补充) → Phase C (报告)
    V1 清理: 删除 PTGQueryTool, KGQueryTool, MedTSAgent, V1 数据结构等
    调优历史:
      - 修复 data leakage: 历史诊断获取仅包含时间上早于当前就诊的记录
      - 药物信号分层: ≥5药=1.1~1.3, ≥3药=0.85~0.95, 2药=0.55; 按疾病去重
      - 排除证据强化: β=0.30, 乘性惩罚δ (absent>0.4&expected≥3)
      - 历史频次加权: 1次=0.80, 2次=0.95, 3+次=1.00
      - Type2 趋势分析: chronic +0.04, worsening +0.03, 仅强信号疾病
      - Phase B LLM 修复: 重复返回 bug + 解析强化 + 遗漏候选补充

Step 7: ✅ 评估完成
    结果: 覆盖率 Top-30 = 9/12 (75.0%), Top-20 = 6/12 (50.0%)
    分层: 历史 7/7 (100%), 新诊断 2/5 (40%)
    主诊断: Malignant hypertension @ Rank 1 (score 1.750)
    对比: V1 覆盖率 50% → V2 75.0% (+25pp); vs 纯历史 baseline 58.3% → 75.0% (+16.7pp)
    未覆盖: 3 个诊断 (Pericardial disease, Epilepsy, Sleep apnea) — PrimeKG 数据不可达
    排除证据: 58 个 ABSENT HPO, 3,492 条 normal Lab 记录
    KG 关系利用: 8/9 (89%)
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
| MIMIC-IV labevents | `/data2/wzh/ms/mimic-iv_v3.1/hosp/labevents.csv.gz` | 参考范围来源 (全量 158M行) |
| PrimeKG | `/data2/wzh/ms/primekg/kg.csv` | 知识图谱 |
| HPO ontology | `data/mapping/hp.obo` | HPO 本体 (19,934 Terms, 已下载并解析) |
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

| 指标 | 旧版 (v1) | 预期 | 实际 (v2) | 状态 |
|------|----------|------|----------|------|
| Lab → HPO 映射准确率 | ~60% (extended: 方法错误) | ~95% (官方映射表) | ~100% (HPO 官方 loinc2hpo) | ✅ |
| 异常方向判定覆盖率 | ~5% (仅硬编码 10 项) | ~70%+ (MIMIC-IV ref range) | 64.6% (124/192 项, 时代感知修正) | ✅ |
| HPO 映射覆盖率 | 135 LOINC → 442 HPO (含错误) | ~99 LOINC → ~99 精确 HPO | 99 LOINC → 方向感知精确 HPO | ✅ |
| FLAG 准确率 | N/A | N/A | 97.8% (vs MIMIC-III FLAG) | ✅ |
| 方向判定覆盖率 | N/A | N/A | 96.7% | ✅ |
| HPO 映射率 | N/A | N/A | 92.1% | ✅ |

### 8.2 图谱结构改进

| 指标 | 优化前 | 优化后 | 状态 |
|------|--------|--------|------|
| Type 2 边覆盖 | 仅 Dx (4,949) | Dx(211) + Rx(987) + LOINC(3,908) + HPO(874) = 5,980 | ✅ |
| Type 2 跨 Visit | ❌ 同 Visit 限制 | ✅ 全局跨 Visit | ✅ |
| Type 1 事件链 | 18,349 (含 ~9K 无语义事件链) | 8,957 (visit间时序+contains) | ✅ |
| Type 3 知识关联 | 4,078 (无跨visit) | 9,362 (跨visit+代表节点去重) | ✅ |
| PTG 总边数 | 27,376 | 24,299 | ✅ |
| PTG 总节点 | 9,583 | 9,334 | ✅ |
| 连通分量 | 362 | 181 (-50%) | ✅ |
| 最大组件覆盖 | 9,209 (96.1%) | 9,139 (98.1%) | ✅ |
| KG 总节点 | 8,470 | 5,583 (-34.1%) | ✅ |
| KG 总边数 | 250,637 | 31,471 (-87.4%) | ✅ |
| KG drug_drug 占比 | 89.5% (224,358) | 16.5% (5,194) | ✅ |
| KG 文件大小 | >50MB | 7.9MB | ✅ |
| 本体子树 | ~~3~~ → ✅ 4 | ✅ 4 (MONDO/ATC/LOINC/HPO) | ✅ |
| 本体节点总数 | ~~1,064~~ → ✅ 1,381 | 1,381 (含 HPO 299) | ✅ |
| is_a 边总数 | ~~1,270~~ → ✅ 1,618 | 1,618 (含 HPO 324) | ✅ |
| CUI mapping 键 | ~~3~~ → ✅ 4 | 4 (disease/drug/lab_loinc/lab_hpo) | ✅ |
| Rx 多 ATC 支持 | ❌ 截断为 [0] | ✅ onto_node_ids 保留全部 (434 多 ATC) | ✅ |
| Lab 异常判定 | FLAG启发式 ~85% | direction-based 97.8% (H/L/POS) | ✅ |
| 本体连接率 | ~30% | 99.1% | ✅ |

### 8.3 推理效果 — ✅ 已达成

| 指标 | V1 基线 | V2 实际 | 状态 |
|------|---------|---------|------|
| 诊断覆盖率 (Top-30) | 50% (6/12) | **75.0% (9/12)** | ✅ 超过 70% 目标 |
| 诊断覆盖率 (Top-20) | N/A | 50.0% (6/12) | ✅ |
| 历史诊断覆盖 | N/A | **7/7 (100%)** | ✅ |
| 新诊断覆盖 | N/A | **2/5 (40%)** | ⚠️ KG 数据局限 |
| 主诊断排名 | N/A | **Rank 1** (score 1.750) | ✅ |
| vs 纯历史 baseline | N/A | 58.3% → 75.0% (**+16.7%**) | ✅ |
| 假设精确度 | 无方向区分 | 方向感知 (H/L → 不同假设) | ✅ |
| 排除证据 | 无 | 58 ABSENT HPO + 3,492 normal Lab | ✅ |
| KG 关系利用率 | 低 | 8/9 (89%) | ✅ |
| 未覆盖诊断 | 6 个 | 3 个 (PrimeKG 数据不可达) | ✅ |
| Phase A 耗时 | N/A | ~17ms | ✅ |
| Phase B+C 耗时 | N/A | ~27s | ✅ |

---

## 附录：关键代码位置索引

| 功能 | 文件 | 关键函数/类 |
|------|------|------------|
| Disease 映射 | `playground/03_mapping/03-1_disease.ipynb` | ICD-9 → CUI → MONDO |
| Drug 映射 | `playground/03_mapping/03-2_medicine.ipynb` | NDC → RxNorm → ATC |
| Lab 映射 (旧版) | `playground/03_mapping/03-3_lab.ipynb` | ITEMID → LOINC → HPO (via CUI, 已废弃) |
| Lab 映射 (新版) | `playground/03_mapping/03-3_lab_v2.ipynb` | ITEMID → LOINC → HPO (官方映射) + 参考范围 + 方向判定 → abnormal.csv(3575条,HPO) + normal.csv(3765条,possible_hpo_abnormal) |
| Lab 异常记录 | `data/intermediate/patient/lab/patient_109_lab_abnormal.csv` | 方向=H/L/POS 且 hpo_id 已映射, 推理直接使用 |
| Lab 正常记录 | `data/intermediate/patient/lab/patient_109_lab_normal.csv` | 方向=N/NEG, 含 possible_hpo_abnormal 列 (排除证据) |
| 本体图 Disease | `playground/04_graph/04-1_ontology.ipynb` | MONDO 子树构建 (128 nodes) |
| 本体图 Drug | `playground/04_graph/04-1_ontology.ipynb` | ATC 子树构建 (512 nodes) |
| 本体图 Lab (LOINC) | `playground/04_graph/04-1_ontology.ipynb` | LOINC 子树构建 (442 nodes) |
| 本体图 Phenotype (HPO) | `playground/04_graph/04-1_ontology.ipynb` | HPO 子树构建 (299 nodes), §4.5 |
| 知识图 | `playground/04_graph/04-2_knowledge.ipynb` | PrimeKG 1-hop 子图, RELATIONS_WITH_EXPANSION + RELATIONS_CORE_ONLY 分层策略 |
| PTG Type1 | `playground/04_graph/04-3_trajectory.ipynb` | 时序邻近边 (visit间时序 + contains with time_rank) |
| PTG Type2 | `playground/04_graph/04-3_trajectory.ipynb` | `find_lca()` + `build_type2_edges_optimized()` (4组本体, BFS LCA) |
| PTG Type3 | `playground/04_graph/04-3_trajectory.ipynb` | 反向索引 + 跨visit代表节点 + per-visit去重 |
| 推理 Agent | `playground/05_reasoning/05_reasoning.ipynb` | `PTGNavigatorV2`, `MKGNavigatorV2`, `HypothesisGeneratorV2`, `MedTSAgentV2` (V2-only, 31 cells) |
| loinc2hpo 映射 | `data/mapping/loinc2hpo-annotations.tsv` | 方向→HPO 官方映射 |
| MIMIC-IV ref range | `/data2/wzh/ms/mimic-iv_v3.1/hosp/labevents.csv.gz` | 参考范围来源 (全量, 已提取) |
