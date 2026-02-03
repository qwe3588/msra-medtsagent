# MedTS-Agent 第一阶段快速跑通计划

**目标**: 跳过模块1（基于约束的主动感知），快速跑通模块2（患者轨迹图构建）和模块3（迭代式验证推理）

---

## 一、项目架构分析

### 1.1 整体框架回顾

```
MedTS-Agent Framework
├── 模块1: 基于约束的主动感知 [本阶段跳过]
│   └── 处理高频时序数据（ECG等）的按需获取和特征提取
│
├── 模块2: 患者轨迹图构建 (PTG) [本阶段实现]
│   ├── 节点：事件节点（诊断、用药、实验室检查等）
│   ├── 边类型1：时序邻近边（同一住院内 + 跨住院）
│   ├── 边类型2：本体同质边（基于MedCAT/SNOMED）
│   └── 边类型3：知识关联边（基于PrimeKG）
│
└── 模块3: 迭代式验证推理 [本阶段实现]
    ├── 假设生成（基于MKG + PTG中的知识边）
    ├── 证据搜寻（利用三种边的不同查询能力）
    └── 迭代调整（ReAct风格，针对不同边类型的专用工具）
```

### 1.2 第一阶段简化策略

| 模块 | 原设计 | 简化方案 |
|------|--------|----------|
| **模块1** | 处理高频时序（ECG/ABP等） | **完全跳过**，假设所有异常已以文本形式存在 |
| **模块2** | 10+种事件类型，3种边类型 | **简化为3种事件类型**（诊断、用药、实验室），保留3种边类型，强化边的构建逻辑 |
| **模块3** | 完整的多轮迭代推理 | **保留完整ReAct框架**，针对三种边设计专用工具，区分PTG边查询和MKG实时查询 |

### 1.3 关键设计原则

1. **实体归一化**：所有事件（诊断、用药、Lab）都归一化到UMLS CUI，从而与PrimeKG对接
2. **异常方向无关**：Lab检查不区分高/低，只提取实体本身（如"Hemoglobin"而非"Low Hemoglobin"）
3. **双向图处理**：PrimeKG是完全双向图（100%双向存储），实际唯一边数 ≈ 405万条，查询时只需检查一端
4. **高效索引查询**：PrimeKG查询必须使用预构建索引（加速10000倍+），禁止DataFrame遍历
5. **边的价值体现**：模块3的工具设计要体现预构建边的价值，而不仅仅是属性过滤

> **性能验证结论**（来自 03_med_data.ipynb）:
> - PrimeKG 810万边，DataFrame遍历查询：~3,700ms/次
> - 索引查询：~0.2ms/次，**加速比 10,000-20,000 倍**
> - 索引构建时间：~30s（应用启动时一次性构建）

---

## 二、模块2：患者轨迹图构建 (PTG) - 简化版

### 2.1 实体归一化策略

**核心问题**：如何将MIMIC-III中的事件与PrimeKG中的实体对应起来？

**解决方案**：使用MedCAT模型进行实体识别和归一化

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         实体归一化流程                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  MIMIC事件文本 ──→ MedCAT (SNOMED模型) ──→ SNOMED CT Concept            │
│       │                                           │                     │
│       │                                           ↓                     │
│       │                                     UMLS CUI                    │
│       │                                           │                     │
│       │                                           ↓                     │
│       └──────────────────────────────────→ PrimeKG 节点匹配              │
│                                                                         │
│  关键点：                                                                │
│  • Lab检查只提取实体（如"Hemoglobin"），不包含异常方向                      │
│  • 使用SNOMED概念的层级关系实现本体同质边                                  │
│  • 通过UMLS CUI与PrimeKG的HPO/MONDO/DrugBank ID建立映射                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**MedCAT模型信息**：
- 路径：`data/models/v2_Snomed2025_MIMIC_IV_bbe806e192df009f`
- 版本：MedCAT 2.1.0
- 概念数：820,134 个SNOMED CT概念
- 名称数：3,272,745 个
- 训练样本：251,983,311 个（基于MIMIC-IV训练）

### 2.2 节点定义（简化版）

只保留3种核心事件类型：

```python
@dataclass
class EventNode:
    """事件节点"""
    node_id: str                    # 唯一标识符
    timestamp: datetime             # 事件时间
    event_type: str                 # "Diagnosis" | "Medication" | "LabTest"
    
    # 原始信息
    entity_code: str                # ICD9代码 / 药物名称 / ITEMID
    entity_name: str                # 原始实体名称
    
    # 归一化信息（通过MedCAT提取）
    snomed_cui: Optional[str]       # SNOMED CT Concept ID
    umls_cui: Optional[str]         # UMLS CUI (用于跨本体映射)
    normalized_name: str            # 归一化后的名称
    
    # 附加信息
    value: Optional[str] = None     # 检验值（仅LabTest使用）
    is_abnormal: bool = False       # 是否异常（来自FLAG字段）
    hadm_id: int = 0                # 关联的住院ID
    content: str = ""               # 原始描述文本
```

**关键设计**：
- `normalized_name`：去除异常方向信息，只保留实体本身（如"Platelet count"而非"Low platelet count"）
- `snomed_cui`：用于本体同质边的构建
- `umls_cui`：用于与PrimeKG的跨本体映射

### 2.3 边定义（增强版）

| 边类型 | 条件 | 实现方式 | 模块3中的价值 |
|--------|------|----------|---------------|
| **Type 1: 时序邻近边** | 时间上相邻的事件 | 同一HADM_ID内 + 相邻HADM_ID之间 | 支持时序因果推理，体现事件演变链 |
| **Type 2: 本体同质边** | UMLS本体中相近的实体 | 使用优化后的UMLS层次树（见2.3.2详细说明） | 支持本体扩展查询，找到相似类型的事件 |
| **Type 3: 知识关联边** | PrimeKG中存在关系的实体对 | 预计算并缓存PrimeKG路径 | 避免实时查询MKG，加速推理 |

> **设计原则：区分本体层次(is_a)与知识图谱(因果关系)**
> - **Type 2 本体同质边**：基于 UMLS 分类学层次（is_a 关系），用于发现"同类事件"
> - **Type 3 知识关联边**：基于 PrimeKG 因果/机理关系，用于发现"因果链"
> - 两者互补：本体边回答"还有哪些类似的事件"，知识边回答"这个事件可能导致什么"

#### 2.3.1 时序邻近边 (Temporal Edge) - 增强设计

```python
def build_temporal_edges(ptg: PatientTrajectoryGraph):
    """
    构建时序邻近边
    
    规则:
    1. 同一HADM_ID内：按时间顺序连接相邻事件
    2. 跨HADM_ID：连接前一次住院的最后事件 → 后一次住院的第一个事件
    
    边属性:
    - time_delta: 时间间隔（小时）
    - same_admission: 是否同一次住院
    """
    # 按HADM_ID分组
    nodes_by_hadm = group_by_hadm(ptg.nodes)
    hadm_ids = sorted(nodes_by_hadm.keys(), key=lambda h: get_admit_time(h))
    
    for i, hadm_id in enumerate(hadm_ids):
        nodes = sorted(nodes_by_hadm[hadm_id], key=lambda n: n.timestamp)
        
        # 同一HADM_ID内的时序连接
        for j in range(len(nodes) - 1):
            ptg.add_edge(
                source=nodes[j].node_id,
                target=nodes[j+1].node_id,
                edge_type="temporal",
                attrs={
                    "time_delta": (nodes[j+1].timestamp - nodes[j].timestamp).total_seconds() / 3600,
                    "same_admission": True
                }
            )
        
        # 跨HADM_ID的时序连接
        if i > 0:
            prev_hadm = hadm_ids[i-1]
            prev_nodes = sorted(nodes_by_hadm[prev_hadm], key=lambda n: n.timestamp)
            if prev_nodes and nodes:
                ptg.add_edge(
                    source=prev_nodes[-1].node_id,  # 前一次住院最后一个事件
                    target=nodes[0].node_id,         # 当前住院第一个事件
                    edge_type="temporal",
                    attrs={
                        "time_delta": (nodes[0].timestamp - prev_nodes[-1].timestamp).total_seconds() / 3600,
                        "same_admission": False,
                        "cross_admission": True
                    }
                )
```

#### 2.3.2 本体同质边 (Ontology Edge) - 基于UMLS层次树（优化版）

> **关键优化**：基于 04-1_ontology.ipynb 的分析，原始 UMLS 层次树存在以下问题需要解决：
> 1. 路径过深（平均8层），很多中间层级无临床意义
> 2. 化学结构分类（如 Organic compound → Hydrocarbon → Phenols）对临床推理无用
> 3. 词汇源元数据节点（如 MeSH、LOINC Root）需要剪掉

**优化策略：三步剪枝法**

```python
# 词汇源优先级选择
ONTOLOGY_SOURCE_PRIORITY = {
    "Disease": ["ICD10CM", "ICD10", "CCS", "SNOMEDCT_US"],  # 临床分类优先
    "Drug": ["ATC", "SNOMEDCT_US"],                          # 药理分类优先，排除MSH化学结构
    "Lab": ["LNC", "HPO", "SNOMEDCT_US"],                    # LOINC Class 优先
}

# 需要剪掉的无意义节点
NODES_TO_PRUNE = {
    # 词汇源根节点（无医学意义）
    "MeSH", "MeSH Descriptors", "Topical Descriptor",
    "LOINC Root", "LOINCPARTS", "LOINCCLASSTYPES",
    "SNOMED CT Concept", "NCI Thesaurus", "MedDRA",
    "ICD-10-CM TABULAR LIST of DISEASES and INJURIES",
    # 过于抽象的节点
    "Entity", "Physical entity", "Substance",
    # 化学结构分类（非临床）
    "Organic compound", "Hydrocarbon", "Hydrocarbons, Cyclic",
    "Aromatic hydrocarbon", "Benzene Derivatives", "Phenols",
    "Heterocyclic compound", "Heterocyclic Compounds, 1-Ring",
}

# 最大保留深度（剪枝后）
MAX_DEPTH_AFTER_PRUNING = {
    "Disease": 4,  # 如: 循环系统疾病 → 心脏病 → 心力衰竭 → CHF
    "Drug": 4,     # 如: 神经系统药物 → 麻醉药 → 全身麻醉药 → Propofol
    "Lab": 3,      # 如: Chemistry → Enzyme → LDH
}
```

**优化后的层次树示例**：

| 原始路径（12层） | 优化后路径（4层） |
|-----------------|------------------|
| MeSH → Descriptors → Topical → Chemicals → Organic compound → Hydrocarbon → Cyclic → Aromatic → Benzene → Phenols → **Propofol** | NERVOUS SYSTEM DRUGS → Anesthetic → General anesthetic → **Propofol** |

**实现代码**：

```python
def build_ontology_edges(ptg: PatientTrajectoryGraph, umls_hierarchy: 'UMLSHierarchy'):
    """
    构建本体同质边（使用优化后的UMLS层次树）
    
    核心逻辑:
    1. 为每个患者节点的CUI查找其优化后的祖先链
    2. 通过共同祖先连接相似事件
    3. 只使用临床有意义的层次（ATC药理分类、ICD疾病章节等）
    
    输入数据（来自 04-1_ontology.ipynb 预处理）:
    - ontology_nodes_eng.json: 英语本体节点（2,460个）
    - is_a_edges_eng.csv: is_a 层次边（1,554条）
    - instance_of_edges_eng.csv: 患者节点到本体节点的映射（9,050条）
    """
    # 加载预处理的本体数据
    ontology_nodes = load_json("data/intermediate/patient/ontology/patient_109_ontology_nodes_eng.json")
    is_a_edges = load_csv("data/intermediate/patient/ontology/patient_109_is_a_edges_eng.csv")
    instance_of_edges = load_csv("data/intermediate/patient/ontology/patient_109_instance_of_edges_eng.csv")
    
    # 构建 CUI → 祖先 CUI 集合的映射（已剪枝）
    cui_to_ancestors = build_pruned_ancestor_map(is_a_edges, NODES_TO_PRUNE, MAX_DEPTH_AFTER_PRUNING)
    
    # 为每对患者节点检查是否有共同祖先
    all_nodes = list(ptg.nodes.values())
    ontology_edge_count = 0
    
    for i, node1 in enumerate(all_nodes):
        ancestors1 = cui_to_ancestors.get(node1.umls_cui, set())
        if not ancestors1:
            continue
            
        for node2 in all_nodes[i+1:]:
            ancestors2 = cui_to_ancestors.get(node2.umls_cui, set())
            if not ancestors2:
                continue
            
            # 找共同祖先
            common_ancestors = ancestors1 & ancestors2
            
            if common_ancestors:
                # 选择最近的（最具体的）共同祖先
                nearest_ancestor = find_nearest_common_ancestor(
                    common_ancestors, cui_to_ancestors
                )
                
                ptg.add_edge(
                    source=node1.node_id,
                    target=node2.node_id,
                    edge_type="ontology",
                    attrs={
                        "common_ancestor_cui": nearest_ancestor,
                        "common_ancestor_name": ontology_nodes[nearest_ancestor]["name"],
                        "node1_distance": get_distance(node1.umls_cui, nearest_ancestor),
                        "node2_distance": get_distance(node2.umls_cui, nearest_ancestor),
                    }
                )
                ontology_edge_count += 1
    
    return ontology_edge_count
```

**本体边的查询接口设计**（服务于模块3推理）：

```python
class OntologyQueryInterface:
    """本体层次查询接口"""
    
    def find_common_ancestor(self, cui1: str, cui2: str) -> Optional[Dict]:
        """查找两个概念的最近公共祖先"""
        pass
    
    def get_siblings(self, cui: str) -> List[str]:
        """获取同一父节点下的兄弟概念"""
        pass
    
    def get_related_by_ontology(self, cui: str, max_distance: int = 2) -> List[str]:
        """获取本体距离在 max_distance 内的相关概念"""
        pass
    
    def get_ancestor_chain(self, cui: str, max_depth: int = 4) -> List[Dict]:
        """获取优化后的祖先链（已剪枝）"""
        pass
```

#### 2.3.3 知识关联边 (Knowledge Edge) - 基于PrimeKG

```python
def build_knowledge_edges(ptg: PatientTrajectoryGraph, primekg_adapter: 'PrimeKGAdapter'):
    """
    构建知识关联边（使用高效索引查询）
    
    核心逻辑:
    1. 将节点的UMLS CUI映射到PrimeKG的实体ID
    2. 使用 primekg_adapter.find_relations() 进行O(1)边存在性检查
    3. PrimeKG是100%双向存储，只需检查一个方向
    
    性能说明:
    - 使用索引查询: O(1) 每对节点，总复杂度 O(n²) 其中n=节点数
    - 避免DataFrame遍历，节省数万倍时间
    
    关系类型（针对我们的事件类型）:
    - Diagnosis <-> Diagnosis: parent-child (疾病层级)
    - Drug <-> Disease: indication, contraindication, off-label use
    - Drug <-> Phenotype: side effect
    - Disease <-> Phenotype: phenotype present/absent
    """
    # 构建UMLS CUI到PrimeKG ID的映射
    cui_to_primekg = build_cui_mapping(primekg_adapter)
    
    all_nodes = list(ptg.nodes.values())
    knowledge_edge_count = 0
    
    for i, node1 in enumerate(all_nodes):
        primekg_id1 = cui_to_primekg.get(node1.umls_cui)
        if not primekg_id1:
            continue
            
        for node2 in all_nodes[i+1:]:
            primekg_id2 = cui_to_primekg.get(node2.umls_cui)
            if not primekg_id2:
                continue
            
            # 使用索引进行O(1)关系查询
            relations = primekg_adapter.find_relations(primekg_id1, primekg_id2)
            
            if relations:
                ptg.add_edge(
                    source=node1.node_id,
                    target=node2.node_id,
                    edge_type="knowledge",
                    attrs={
                        "relations": relations,  # 可能有多种关系
                        "primekg_path": True,
                        "source_primekg_id": primekg_id1,
                        "target_primekg_id": primekg_id2
                    }
                )
                knowledge_edge_count += 1
    
    return knowledge_edge_count
```

### 2.4 数据来源映射

| 事件类型 | MIMIC-III表 | 提取字段 | 归一化方式 |
|----------|-------------|----------|------------|
| **Diagnosis** | DIAGNOSES_ICD | SUBJECT_ID, HADM_ID, ICD9_CODE, SEQ_NUM | ICD9 → SNOMED (通过UMLS映射) |
| **Medication** | PRESCRIPTIONS | SUBJECT_ID, HADM_ID, STARTDATE, DRUG, DRUG_TYPE | 药物名 → MedCAT识别 → SNOMED/RxNorm |
| **LabTest** | LABEVENTS + D_LABITEMS | SUBJECT_ID, HADM_ID, CHARTTIME, ITEMID, VALUE, FLAG, LABEL | LOINC/LABEL → MedCAT识别（提取实体，忽略异常方向） |

**实体提取示例**：

| 原始数据 | 提取的实体 | 归一化结果 |
|----------|------------|------------|
| Hemoglobin = 7.2 (FLAG=abnormal) | "Hemoglobin" | SNOMED: 38082009, UMLS: C0019046 |
| Platelet Count = 450000 (high) | "Platelet count" | SNOMED: 61928009, UMLS: C0032181 |
| ICD9: 2875 (Thrombocytopenia NOS) | "Thrombocytopenia" | SNOMED: 302215000, UMLS: C0040034 |

### 2.5 与PrimeKG的对接

**PrimeKG节点类型与ID格式**：

| 节点类型 | 来源 | ID格式 | 与UMLS的映射 |
|----------|------|--------|--------------|
| disease | MONDO | MONDO ID (可能是grouped) | MONDO → UMLS CUI |
| drug | DrugBank | DB开头的ID (如DB00180) | DrugBank → UMLS CUI |
| effect/phenotype | HPO | HPO ID数字部分 (如107 = HP:0000107) | HPO → UMLS CUI |

**PrimeKG中与我们相关的关系类型**：

```python
# Disease相关关系
DISEASE_RELATIONS = {
    "parent-child": "疾病层级关系 (64,388条)",      # disease <-> disease
    "phenotype present": "疾病表型 (150,317条)",   # disease <-> effect/phenotype
    "phenotype absent": "疾病不表现的表型 (1,193条)", # disease <-> effect/phenotype
    "associated with": "关联 (160,822条)",         # gene/protein <-> disease
}

# Drug相关关系  
DRUG_RELATIONS = {
    "indication": "适应症 (18,776条)",             # drug <-> disease
    "contraindication": "禁忌症 (61,350条)",       # drug <-> disease
    "off-label use": "超说明书使用 (5,136条)",     # drug <-> disease
    "side effect": "副作用 (129,568条)",           # drug <-> effect/phenotype
}

# 注意：PrimeKG是完全双向图，每种关系都存储了正向和反向边
```

**UMLS CUI映射策略**：

```python
def build_cui_mapping(primekg_adapter) -> Dict[str, str]:
    """
    构建 UMLS CUI → PrimeKG实体ID 的映射
    
    数据来源:
    1. 使用UMLS API查询 (需要UMLS_KEY)
    2. 使用本地映射文件 (需要预先下载)
    
    映射链:
    - SNOMED CT → UMLS CUI → MONDO/HPO/DrugBank → PrimeKG ID
    """
    # 加载或构建映射
    mapping = {}
    
    # 方法1: 使用UMLS API (在线)
    # umls_api = UMLSApi(api_key=os.getenv("UMLS_KEY"))
    
    # 方法2: 使用本地预计算的映射文件
    # 需要预先从UMLS下载：
    # - MRCONSO.RRF (概念名称)
    # - MRREL.RRF (概念关系)
    
    return mapping
```

### 2.6 实现步骤

```
Step 0: 本体层次预处理（一次性，基于 04-1_ontology.ipynb）
├── 从 UMLS META 文件提取层次结构
│   ├── MRHIER.RRF: 层次路径
│   ├── MRCONSO.RRF: 概念名称（只保留英语 LAT=ENG）
│   └── 高质量词汇源过滤: SNOMEDCT_US, LNC, ICD10CM, ATC, MSH, NCI, HPO
├── 层次树剪枝（三步法）
│   ├── 剪掉词汇源元数据节点（MeSH, LOINC Root 等）
│   ├── 剪掉化学结构分类（Organic compound, Phenols 等）
│   └── 限制最大深度（Disease: 4层, Drug: 4层, Lab: 3层）
└── 输出预处理文件
    ├── data/intermediate/patient/ontology/patient_109_ontology_nodes_eng.json (2,460 节点)
    ├── data/intermediate/patient/ontology/patient_109_is_a_edges_eng.csv (1,554 条)
    └── data/intermediate/patient/ontology/patient_109_instance_of_edges_eng.csv (9,050 条)

Step 1: 数据加载与环境配置（含索引构建）
├── 从 .env 加载 UMLS_KEY 和 OPENAI_KEY
├── 从MIMIC-III加载指定患者的数据
├── 加载MedCAT模型 (SNOMED 2025)
├── 加载PrimeKG知识图谱
├── ⚡ 构建PrimeKG高效查询索引 (~30s，仅启动时执行一次)
│   ├── name_to_rows: 128,550 个唯一名称
│   ├── id_to_rows: 129,375 个唯一ID
│   └── edge_set: 8,097,180 条边 (用于O(1)存在性检查)
└── ⚡ 加载预处理的本体层次数据

Step 2: 实体归一化
├── 使用MedCAT处理所有事件文本
├── 提取SNOMED Concept ID
├── 映射到UMLS CUI
└── 构建与PrimeKG的映射表

Step 3: 节点构建
├── 解析DIAGNOSES_ICD → Diagnosis节点
├── 解析PRESCRIPTIONS → Medication节点
└── 解析LABEVENTS → LabTest节点（提取实体，保留is_abnormal标记）

Step 4: 边构建
├── Type 1: 时序邻近边（同一住院 + 跨住院）
├── Type 2: 本体同质边（⚡使用预处理的UMLS层次树，基于共同祖先）
└── Type 3: 知识关联边（⚡使用索引O(1)查询PrimeKG）

Step 5: 图存储与索引
├── 使用NetworkX存储图结构
├── 构建节点索引（按类型、时间、UMLS CUI）
└── 构建边索引（按类型快速查询）
```

---

## 三、模块3：迭代式验证推理 - ReAct实现

### 3.1 基于Patient 109的数据特点分析

**Patient 109 典型特征**（用于指导通用设计）：

| 特征 | 描述 | 对推理框架的要求 |
|------|------|------------------|
| **长期慢性病** | SLE导致的多系统损害 | 需要追溯远期病史，理解疾病演变链 |
| **频繁住院** | 34次住院，5年跨度 | 跨住院时序边很重要，需要关联前次住院 |
| **多种并发症** | ESRD、心肌病、血小板减少等 | 需要本体边发现相似类型的诊断 |
| **复杂用药** | 多药联合（降压、抗凝、免疫抑制） | 需要知识边发现药物-疾病-表型关系 |
| **反复异常指标** | 47%实验室检查异常 | 需要区分急性vs慢性异常，利用时序边 |

### 3.2 工具设计：针对三种边类型

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          工具设计架构                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐             │
│  │   时序边工具     │  │   本体边工具     │  │   知识边工具     │             │
│  ├─────────────────┤  ├─────────────────┤  ├─────────────────┤             │
│  │ • 时序路径追溯   │  │ • 本体扩展查询   │  │ • PTG知识边查询  │             │
│  │ • 事件演变链     │  │ • 相似事件发现   │  │ • MKG实时查询    │             │
│  │ • 跨住院关联     │  │ • 层级关系探索   │  │ • 关系路径解释   │             │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘             │
│           │                    │                    │                       │
│           └────────────────────┼────────────────────┘                       │
│                                ↓                                            │
│                    ┌─────────────────────┐                                  │
│                    │  统一的节点详情工具  │                                  │
│                    └─────────────────────┘                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### 工具1: 时序边工具 - `trace_temporal_path`

**设计目的**：体现时序边构建的价值，而不仅仅是按时间过滤

```python
def trace_temporal_path(
    anchor_node_id: str,
    direction: str = "backward",  # "backward" | "forward" | "both"
    max_hops: int = 5,
    cross_admission: bool = True
) -> str:
    """
    沿时序边追溯事件演变链
    
    核心价值：
    - 利用预构建的时序边，而不是简单的时间范围查询
    - 能够发现跨住院的因果链
    - 返回带时间间隔的事件序列
    
    示例应用场景：
    - "当前低血压的前序事件是什么？"
    - "这次心衰加重之前的住院发生了什么？"
    """
    pass
```

**示例输出**：
```
时序路径（向后追溯，起点：Hypotension 2142-08-28）:
1. [当前] Hypotension (2142-08-28 19:48)
   ↑ 时间间隔: 12天, 跨住院
2. Dyspnea (2142-08-13, HADM: 155726)
   ↑ 时间间隔: 3天, 同一住院
3. Pulmonary Edema (2142-04-20, HADM: 137510)
   ↑ 时间间隔: 119天, 跨住院
4. Hemodialysis (2142-03-31, HADM: 124398)
```

#### 工具2: 本体边工具 - `find_ontology_related`

**设计目的**：利用优化后的UMLS层次树发现相似类型的事件

> **优化说明**：基于 04-1_ontology.ipynb 的分析，本体边工具使用剪枝后的层次树，
> 只保留临床有意义的层级（ATC药理分类、ICD疾病章节、LOINC检查类别等）

```python
def find_ontology_related(
    anchor_node_id: str = None,
    anchor_concept: str = None,  # 也可以直接用概念名或CUI
    query_type: str = "siblings",  # "siblings" | "same_category" | "ancestor_chain"
    max_distance: int = 2,  # 本体距离阈值
    include_ptg_nodes: bool = True
) -> str:
    """
    基于优化后的本体层次查找相关事件
    
    核心价值：
    - 使用剪枝后的临床层次（非化学结构分类）
    - 通过共同祖先发现相似事件
    - 返回医生可理解的分类信息
    
    query_type 说明：
    - "siblings": 同一父节点下的兄弟概念（最严格）
    - "same_category": 共享任意祖先的概念（更宽泛）
    - "ancestor_chain": 返回当前概念的祖先链（用于解释）
    
    示例应用场景：
    - "患者历史上还有哪些类似的心脏问题？"
    - "当前使用的药物属于哪个药理类别？同类药物有哪些？"
    - "这个实验室指标属于哪个检查类别？"
    """
    pass
```

**示例输出**（优化后，使用ATC分类而非化学结构）：
```
与 "Propofol" 本体相关的PTG节点:

【祖先链】（剪枝后的临床分类）:
  Propofol → General anesthetic → Anesthetic → NERVOUS SYSTEM DRUGS

【同类药物】（同一父节点"General anesthetic"下）:
- [Drug] Fentanyl (8次使用, 最近: 2142-07-23)
  共同祖先: General anesthetic
- [Drug] Midazolam (5次使用, 最近: 2142-06-15)  
  共同祖先: General anesthetic

【同大类药物】（同属"NERVOUS SYSTEM DRUGS"）:
- [Drug] Morphine (12次使用) - 镇痛药
- [Drug] Lorazepam (3次使用) - 抗焦虑药
```

**与原设计的对比**：

| 方面 | 原设计（化学结构分类） | 优化后设计（临床分类） |
|------|----------------------|----------------------|
| Propofol 分类 | Phenols → Benzene Derivatives → ... | General anesthetic → Anesthetic → NERVOUS SYSTEM DRUGS |
| 临床意义 | ❌ 医生不关心化学结构 | ✅ 医生关心药理作用 |
| 推理价值 | "这是苯酚类化合物" | "这是全麻药，需关注神经系统" |

#### 工具3: 知识边工具 - `query_knowledge_relations`

**设计目的**：区分何时使用PTG中预构建的知识边，何时需要实时查询MKG

> **性能说明**: MKG查询使用预构建索引，单次查询 ~0.2ms（非DataFrame遍历）

```python
def query_knowledge_relations(
    entity: str,
    relation_types: List[str] = None,
    source: str = "auto"  # "ptg" | "mkg" | "auto"
) -> str:
    """
    查询知识关联关系（使用高效索引）
    
    source 策略:
    - "ptg": 只查询PTG中预构建的知识边（O(1)，适合验证已知关系）
    - "mkg": 查询PrimeKG索引（~0.2ms，适合探索新假设）
    - "auto": 先查PTG，不足时再查MKG
    
    核心价值：
    - PTG知识边：O(1) 哈希查询，毫秒级响应
    - MKG查询：使用 primekg_adapter 的索引，~0.2ms/查询
    
    ⚠️ 禁止使用DataFrame遍历（会导致~3700ms延迟）
    
    示例应用场景：
    - "Digoxin与这个患者的哪些情况有关？"（用PTG边）
    - "还有什么药物可能导致Thrombocytopenia？"（用MKG）
    """
    pass
```

**示例输出（source="ptg"）**：
```
PTG中与 "Digoxin" 相关的知识边:
- Digoxin --[indication]--> Heart Failure (PTG中存在)
- Digoxin --[side effect]--> Arrhythmia (PTG中存在证据: CCU入住)
- Digoxin --[contraindication]--> Renal Failure (PTG中存在: ESRD)
```

**示例输出（source="mkg"）**：
```
PrimeKG中 "Digoxin" 的完整关系:
[indication] → Heart Failure, Atrial Fibrillation, Atrial Flutter...
[contraindication] → Ventricular Fibrillation, AV Block...
[side effect] → Nausea, Visual Disturbance, Arrhythmia...
[enzyme] → CYP3A4, P-glycoprotein...

建议关注（与PTG中未发现但可能相关的）:
- Visual Disturbance: 患者有过"Altered Mental Status"入院，可能相关
```

#### 工具4: 节点详情工具 - `get_node_details`

```python
def get_node_details(node_id: str) -> str:
    """获取节点的完整信息，包括其三种边的连接情况"""
    pass
```

### 3.3 ReAct推理流程

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          ReAct 推理循环（增强版）                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Thought 1: 识别当前异常，确定需要解释的锚点事件                               │
│      ↓                                                                      │
│  Action 1: trace_temporal_path(anchor, "backward") → 追溯时序因果链           │
│      ↓                                                                      │
│  Observation 1: 时序路径上的前序事件                                          │
│      ↓                                                                      │
│  Thought 2: 识别时序路径上的潜在相关事件，需要查找相似模式                      │
│      ↓                                                                      │
│  Action 2: find_ontology_related(event, "siblings") → 本体扩展查询            │
│      ↓                                                                      │
│  Observation 2: 本体上相似的历史事件                                          │
│      ↓                                                                      │
│  Thought 3: 形成假设，需要验证医学逻辑                                         │
│      ↓                                                                      │
│  Action 3: query_knowledge_relations(entity, source="ptg") → 先查PTG知识边   │
│      ↓                                                                      │
│  Observation 3: PTG中预构建的知识关系                                         │
│      ↓                                                                      │
│  Thought 4: PTG知识边不足，需要MKG补充                                        │
│      ↓                                                                      │
│  Action 4: query_knowledge_relations(entity, source="mkg") → MKG完整查询     │
│      ↓                                                                      │
│  Observation 4: MKG中的完整知识                                               │
│      ↓                                                                      │
│  ... (继续迭代直到收敛)                                                       │
│      ↓                                                                      │
│  Final Answer: 综合诊断结论 + 推理路径（标注使用了哪种边）                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.4 Prompt模板设计

**文件位置**: `configs/prompt_templates/`

```
configs/prompt_templates/
├── system_prompt.txt           # 系统提示词
├── tool_descriptions.txt       # 工具描述
├── reasoning_examples.txt      # 推理示例 (Few-shot)
└── output_format.txt           # 输出格式要求
```

#### system_prompt.txt

```python
SYSTEM_PROMPT = """
你是一个医学诊断推理Agent，负责根据患者的历史记录分析当前的临床问题。

## 可用工具

你可以使用以下4种工具，它们对应患者轨迹图(PTG)中的三种边类型：

### 1. 时序边工具 - trace_temporal_path
用途：沿时序边追溯事件演变链，发现因果关系
参数：
  - anchor_node_id: 起点节点ID
  - direction: "backward"(追溯) | "forward"(预测) | "both"
  - max_hops: 最大跳数 (默认5)
  - cross_admission: 是否跨住院追溯 (默认True)
适用场景：
  ✓ 追溯当前异常的前序事件
  ✓ 发现跨住院的病情演变
  ✓ 理解事件的时间顺序和间隔

### 2. 本体边工具 - find_ontology_related
用途：基于SNOMED本体查找相似类型的事件
参数：
  - anchor_node_id 或 anchor_concept: 起点
  - relation_type: "siblings"(同级) | "parent"(父类) | "children"(子类) | "same_type"(同语义类型)
  - include_ptg_nodes: 是否只返回PTG中存在的节点
适用场景：
  ✓ 查找"所有类似的心脏问题"
  ✓ 发现相同类别的既往诊断
  ✓ 扩展搜索范围到语义相关的概念

### 3. 知识边工具 - query_knowledge_relations
用途：查询医学知识关系
参数：
  - entity: 查询实体
  - relation_types: 关系类型列表 (可选)
  - source: "ptg"(PTG预构建边) | "mkg"(PrimeKG实时查询) | "auto"(自动选择)
适用场景：
  ✓ source="ptg": 快速验证患者数据中已存在的知识关联
  ✓ source="mkg": 探索新假设，获取完整的医学知识
  ✓ source="auto": 先查PTG，不足时自动查MKG

### 4. 节点详情工具 - get_node_details
用途：获取节点的完整信息
参数：
  - node_id: 节点ID

## 推理原则

1. **时序优先**：从时序边开始，理解事件的演变顺序
2. **本体扩展**：使用本体边发现可能遗漏的相似事件
3. **知识验证**：先用PTG知识边快速验证，再用MKG补充
4. **证据完整**：每个结论都需要有PTG中的证据支持
5. **矛盾处理**：发现矛盾时，调整假设并继续搜索

## 输出格式

Thought: [分析当前状态，选择下一步行动]
Action: [工具调用，格式：tool_name(param1=value1, param2=value2)]
Observation: [工具返回结果，由系统填充]
... (重复直到得出结论)

Final Answer:
## 诊断结论
### 主要诊断
- [诊断1]: [证据来源 - 时序边/本体边/知识边]
### 次要诊断
- [诊断2]: [证据来源]

## 推理路径
[标注每一步使用了哪种边类型的信息]

## 建议
[后续检查或治疗建议]
"""
```

#### 配置定义位置

**文件位置**: `configs/schema.py`

```python
# configs/schema.py

from pathlib import Path
import os
from dotenv import load_dotenv

# 加载环境变量
load_dotenv()

# ============== API Keys ==============
UMLS_KEY = os.getenv("UMLS_KEY")
OPENAI_KEY = os.getenv("OPENAI_KEY")

# ============== 数据路径 ==============
DATA_ROOT = Path("/data2/wzh/ms")
MIMIC_PATH = DATA_ROOT / "mimic-iii_v1.4/filtered_visitnum_5"
PRIMEKG_PATH = DATA_ROOT / "primekg/kg.csv"
UMLS_META_PATH = DATA_ROOT / "umls/2025AB/META"  # UMLS META 文件路径
MEDCAT_MODEL_PATH = Path("data/models/v2_Snomed2025_MIMIC_IV_bbe806e192df009f")

# ============== 本体层次数据路径 ==============
ONTOLOGY_DATA_PATH = Path("data/intermediate/patient/ontology")

# ============== PrimeKG 关系类型 ==============
DISEASE_RELATIONS = {
    "parent-child": "疾病层级关系",
    "phenotype present": "疾病表型",
    "phenotype absent": "疾病不表现的表型",
    "associated with": "关联",
}

DRUG_RELATIONS = {
    "indication": "适应症",
    "contraindication": "禁忌症",
    "off-label use": "超说明书使用",
    "side effect": "副作用",
}

ALL_RELATIONS = {**DISEASE_RELATIONS, **DRUG_RELATIONS}

# ============== 节点类型 ==============
NODE_TYPES = ["Diagnosis", "Medication", "LabTest"]

# ============== 边类型 ==============
EDGE_TYPES = {
    "temporal": "时序邻近边",
    "ontology": "本体同质边", 
    "knowledge": "知识关联边",
}

# ============== 本体层次配置（剪枝策略） ==============
# 高质量词汇源（用于层次树构建）
ONTOLOGY_HIGH_QUALITY_SABS = {
    'SNOMEDCT_US', 'NCI', 'MSH',           # 医学术语
    'ICD10CM', 'ICD10', 'ICD9CM',          # 疾病分类
    'CCS', 'CCSR_ICD10CM',                 # 临床分类
    'RXNORM', 'ATC', 'DRUGBANK', 'VANDF',  # 药物
    'LNC', 'HPO',                           # 实验室/表型
    'OMIM', 'ORPHANET',                     # 遗传病
    'MDR',                                  # MedDRA (不良事件)
}

# 词汇源优先级选择（按节点类型）
ONTOLOGY_SOURCE_PRIORITY = {
    "Disease": ["ICD10CM", "ICD10", "CCS", "SNOMEDCT_US"],  # 临床分类优先
    "Drug": ["ATC", "SNOMEDCT_US"],                          # 药理分类优先
    "Lab": ["LNC", "HPO", "SNOMEDCT_US"],                    # LOINC Class 优先
}

# 需要剪掉的无意义节点
ONTOLOGY_NODES_TO_PRUNE = {
    # 词汇源根节点（无医学意义）
    "MeSH", "MeSH Descriptors", "Topical Descriptor",
    "LOINC Root", "LOINCPARTS", "LOINCCLASSTYPES",
    "SNOMED CT Concept", "NCI Thesaurus", "MedDRA",
    # 过于抽象的节点
    "Entity", "Physical entity", "Substance",
    # 化学结构分类（非临床）
    "Organic compound", "Hydrocarbon", "Hydrocarbons, Cyclic",
    "Aromatic hydrocarbon", "Benzene Derivatives", "Phenols",
}

# 最大保留深度（剪枝后）
ONTOLOGY_MAX_DEPTH = {
    "Disease": 4,  # 如: 循环系统疾病 → 心脏病 → 心力衰竭 → CHF
    "Drug": 4,     # 如: 神经系统药物 → 麻醉药 → 全身麻醉药 → Propofol
    "Lab": 3,      # 如: Chemistry → Enzyme → LDH
}

# ============== LLM配置 ==============
LLM_CONFIG = {
    "model": "gpt-4o",
    "temperature": 0.2,
    "max_tokens": 4096,
}

# ============== Agent配置 ==============
AGENT_CONFIG = {
    "max_iterations": 10,
    "verbose": True,
}
```

### 3.5 推理示例（以Patient 109最后一次住院为例）

```
=== 推理过程示例 ===
=== 患者: 109, 住院: HADM_ID 189332 (2142-08-28), 主诉: SHORTNESS OF BREATH ===

Thought 1: 患者当前主诉为"呼吸困难"(SHORTNESS OF BREATH)。
这是一个非特异性症状，可能有多种病因。
我需要首先沿时序边追溯，看看之前发生了什么。

Action 1: trace_temporal_path(anchor_node_id="Dx-189332-SOB", direction="backward", max_hops=10, cross_admission=True)

Observation 1:
时序路径（向后追溯）:
1. [当前] Shortness of Breath (2142-08-28 19:48, HADM: 189332)
   ↑ 时间间隔: 12天, 跨住院
2. Dyspnea (2142-08-13, HADM: 155726) [本体边: 与当前同类]
   ↑ 时间间隔: 20天, 跨住院  
3. Hemodialysis (2142-07-23, HADM: 196721)
   ↑ 时间间隔: 4天, 同一住院
4. CCU Admission (2142-07-17, HADM: 196721) [知识边: 心脏相关]
   ↑ 时间间隔: 5天, 同一住院
5. Shortness of Breath (2142-07-12, HADM: 196721)

Thought 2: 时序追溯发现了重要信息：
1. 患者最近频繁因呼吸困难入院（12天前、20天前都有）
2. 7月份有CCU（心脏ICU）入住，提示心脏问题
3. 有规律的透析记录，提示ESRD背景

我需要使用本体边工具，查找与"呼吸困难"本体相关的其他诊断。

Action 2: find_ontology_related(anchor_concept="Dyspnea", relation_type="siblings", include_ptg_nodes=True)

Observation 2:
与 "Dyspnea" 本体相关的PTG节点:
共同父概念: "Respiratory symptom" → "Clinical finding"

同级概念在PTG中的事件:
- [Diagnosis] Pulmonary Edema (5次出现, 最近: 2142-04-20, HADM: 137510)
  本体相似度: 0.78, SNOMED层级距离: 2
- [Diagnosis] Respiratory Failure (2次, 最近: 2141-10-25)
  本体相似度: 0.72

相关语义类型 "Cardiovascular Finding":
- [Diagnosis] Heart Failure/Cardiomyopathy (17次, 最近: 2142-07-12)
  通过本体边连接

Thought 3: 本体边揭示了重要模式：
1. 患者反复出现呼吸相关问题（肺水肿、呼吸衰竭）
2. 与心脏疾病（心衰/心肌病）通过本体边关联
3. 这符合"心源性呼吸困难"的模式

现在我需要验证心脏问题与当前呼吸困难的知识关系。
先查PTG中预构建的知识边。

Action 3: query_knowledge_relations(entity="Cardiomyopathy", source="ptg")

Observation 3:
PTG中与 "Cardiomyopathy" 相关的知识边:
[disease-disease] 
- Cardiomyopathy --[parent-child]--> Heart Failure (PTG中同时存在)
- Cardiomyopathy --[parent-child]--> Cardiac Disease (层级关系)

[disease-phenotype]
- Cardiomyopathy --[phenotype present]--> Dyspnea (当前症状!)
- Cardiomyopathy --[phenotype present]--> Edema

[drug-disease]
- Furosemide --[indication]--> Cardiomyopathy (PTG中有用药记录)
- Digoxin --[indication]--> Cardiomyopathy (PTG中有用药记录)

Thought 4: PTG知识边确认了心肌病与呼吸困难的关系。
但我还需要检查其他可能的原因，特别是考虑到患者有ESRD。
让我查询MKG获取更完整的信息。

Action 4: query_knowledge_relations(entity="Dyspnea", relation_types=["phenotype present"], source="mkg")

Observation 4:
PrimeKG中 "Dyspnea" 作为表型的完整关系:
相关疾病 (phenotype present):
- Heart Failure (已在PTG中确认 ✓)
- Anemia (需要检查!)
- Pulmonary Hypertension
- COPD
- Renal Failure (已知ESRD ✓)

建议关注（与PTG中可能相关的）:
- Anemia: 患者有CKD-related Anemia诊断史，可能加重呼吸困难

Thought 5: MKG提示贫血也是呼吸困难的重要原因。
患者有慢性肾病相关贫血的诊断史。
让我追溯最近的实验室检查。

Action 5: trace_temporal_path(anchor_concept="Hemoglobin", direction="backward", max_hops=5)

Observation 5:
时序路径（Hemoglobin相关节点）:
1. [LabTest] Hemoglobin = 7.2 g/dL (2142-08-28, ABNORMAL ↓)
   ↑ 时间间隔: 2天
2. [LabTest] Hemoglobin = 7.8 g/dL (2142-08-26, ABNORMAL ↓)
   ↑ 时间间隔: 10天
3. [LabTest] Hemoglobin = 8.1 g/dL (2142-08-16, ABNORMAL ↓)

趋势分析: 血红蛋白持续下降，当前严重贫血 (正常值: 12-16 g/dL)

Thought 6: 发现关键证据：
1. 当前血红蛋白仅7.2 g/dL，严重贫血
2. 呈下降趋势
3. 这可以解释呼吸困难的加重

让我查看最近的输血记录。

Action 6: query_knowledge_relations(entity="Anemia", source="ptg")

Observation 6:
PTG中与 "Anemia" 相关的知识边:
[disease-disease]
- Anemia --[associated with]--> End Stage Renal Disease (ESRD) ✓

[procedure-disease]  
- Packed Cell Transfusion --[treats]--> Anemia
  最近记录: 2142-06-18 (70天前，可能需要再次输血)

[drug-disease]
- Epoetin Alfa --[indication]--> Anemia
  PTG中无此药物记录

Thought 7: 现在我可以整合所有证据了：
1. 时序边：反复呼吸困难入院，7月有CCU入住
2. 本体边：呼吸困难与肺水肿、心衰在本体上相关
3. 知识边（PTG）：心肌病→呼吸困难，贫血→呼吸困难
4. 知识边（MKG）：确认贫血是呼吸困难的独立原因
5. 实验室：血红蛋白7.2，严重贫血且呈下降趋势

可以得出结论了。

Final Answer:

## 诊断结论

### 主要诊断
1. **急性心力衰竭加重** 
   - 证据来源：
     - [时序边] 7月CCU入住，之后反复呼吸困难
     - [本体边] 与既往肺水肿、心肌病诊断本体相关
     - [知识边-PTG] Cardiomyopathy → phenotype present → Dyspnea

### 次要诊断
2. **严重贫血** (Hgb 7.2 g/dL)
   - 证据来源：
     - [时序边] 血红蛋白呈下降趋势
     - [知识边-MKG] Anemia → phenotype present → Dyspnea
     - [知识边-PTG] ESRD → associated with → Anemia

3. **终末期肾病 (ESRD)**
   - 证据来源：
     - [时序边] 规律透析记录
     - [知识边-PTG] 与贫血、心肌病均有关联

## 推理路径

```
呼吸困难 (当前)
    │
    ├──[时序边追溯]──→ 发现反复入院模式，CCU入住史
    │
    ├──[本体边扩展]──→ 关联到肺水肿、心衰（同类症状）
    │
    ├──[知识边-PTG]──→ 确认心肌病→呼吸困难的关系
    │
    ├──[知识边-MKG]──→ 发现贫血也是重要原因
    │
    └──[时序边追溯]──→ 确认血红蛋白下降趋势
```

## 建议
1. **紧急输血**：Hgb 7.2严重偏低，上次输血70天前
2. **利尿剂调整**：控制心衰相关容量负荷
3. **检查心功能**：考虑复查超声心动图
4. **透析评估**：确认透析充分性

---
```

### 3.6 实现步骤

```
Step 1: 构建工具函数
├── trace_temporal_path(): 时序边追溯工具
├── find_ontology_related(): 本体边扩展工具
├── query_knowledge_relations(): 知识边查询工具（支持PTG/MKG切换）
└── get_node_details(): 节点详情工具

Step 2: 设计Prompt模板
├── configs/prompt_templates/system_prompt.txt: 定义Agent角色和工具
├── configs/prompt_templates/tool_descriptions.txt: 工具描述
├── configs/prompt_templates/reasoning_examples.txt: Few-shot推理示例
└── configs/prompt_templates/output_format.txt: 输出格式要求

Step 3: 实现ReAct循环
├── 解析LLM输出 (Thought/Action/Observation)
├── 执行工具调用（区分三种边类型的工具）
├── 注入Observation到上下文
└── 判断是否结束 (Final Answer)

Step 4: 输出格式化
├── 提取诊断结论
├── 生成推理报告（标注每步使用的边类型）
└── 可视化证据路径
```

---

## 四、技术实现细节

### 4.1 项目结构

```
MedTSAgent/
├── configs/
│   ├── schema.py                    # 常量、路径、关系类型等配置
│   └── prompt_templates/
│       ├── system_prompt.txt        # 系统提示词
│       ├── tool_descriptions.txt    # 工具描述
│       ├── reasoning_examples.txt   # 推理示例
│       └── output_format.txt        # 输出格式要求
│
├── data/
│   ├── models/                      # MedCAT模型
│   │   └── v2_Snomed2025_MIMIC_IV_bbe806e192df009f/
│   ├── mappings/                    # ID映射文件（生成）
│   │   ├── snomed_to_umls.pkl       # SNOMED → UMLS CUI
│   │   └── umls_to_primekg.pkl      # UMLS CUI → PrimeKG实体ID
│   └── intermediate/                # 中间数据
│       ├── ptg_cache/               # PTG缓存
│       └── patient/
│           └── ontology/            # 本体层次预处理数据 (来自 04-1_ontology.ipynb)
│               ├── patient_109_ontology_nodes_eng.json    # 英语本体节点 (2,460个)
│               ├── patient_109_is_a_edges_eng.csv         # is_a 层次边 (1,554条)
│               └── patient_109_instance_of_edges_eng.csv  # 患者节点→本体节点 (9,050条)
│
├── src/
│   ├── module2_graph/
│   │   ├── __init__.py
│   │   ├── entity_normalizer.py     # MedCAT实体归一化
│   │   ├── node_builder.py          # 节点构建（3种类型）
│   │   ├── edge_builder.py          # 边构建（3种类型）
│   │   ├── ontology_hierarchy.py    # UMLS本体层次处理（剪枝、查询）
│   │   ├── ptg.py                   # 患者轨迹图类
│   │   └── primekg_adapter.py       # PrimeKG适配器
│   │
│   ├── module3_reasoning/
│   │   ├── __init__.py
│   │   ├── tools/
│   │   │   ├── temporal_tool.py     # trace_temporal_path
│   │   │   ├── ontology_tool.py     # find_ontology_related (使用剪枝后层次树)
│   │   │   ├── knowledge_tool.py    # query_knowledge_relations
│   │   │   └── node_tool.py         # get_node_details
│   │   ├── react_agent.py           # ReAct Agent实现
│   │   └── output_formatter.py      # 输出格式化
│   │
│   └── utils/
│       ├── mimic_loader.py          # MIMIC数据加载
│       └── umls_mapper.py           # UMLS映射工具
│
├── tests/
│   └── test_patient_109.py          # Patient 109端到端测试
│
├── .env                             # 环境变量（UMLS_KEY, OPENAI_KEY）
└── pyproject.toml
```

### 4.2 关键数据结构

```python
# 患者轨迹图 (PTG)
class PatientTrajectoryGraph:
    def __init__(self, subject_id: int):
        self.subject_id = subject_id
        self.nodes: Dict[str, EventNode] = {}
        self.edges: List[Edge] = []
        self.graph: nx.DiGraph = nx.DiGraph()
        
        # 三种边类型的索引
        self.temporal_edges: Dict[str, List[str]] = {}  # node_id -> [connected_node_ids]
        self.ontology_edges: Dict[str, List[str]] = {}
        self.knowledge_edges: Dict[str, List[Dict]] = {}  # 包含关系类型
    
    def add_node(self, node: EventNode):
        """添加事件节点"""
        pass
    
    def add_edge(self, source_id: str, target_id: str, edge_type: str, **metadata):
        """添加边，支持三种类型和元数据"""
        pass
    
    def trace_temporal(self, anchor_id: str, direction: str, max_hops: int, cross_admission: bool) -> List[Dict]:
        """沿时序边追溯"""
        pass
    
    def find_ontology_related(self, anchor_id: str, relation_type: str) -> List[Dict]:
        """查找本体相关节点"""
        pass
    
    def query_knowledge(self, entity: str, source: str = "ptg") -> List[Dict]:
        """查询知识边"""
        pass

# 事件节点
@dataclass
class EventNode:
    node_id: str
    timestamp: datetime
    event_type: str  # "Diagnosis" | "Medication" | "LabTest"
    
    # 归一化后的实体信息
    snomed_cui: str           # MedCAT提取的SNOMED Concept ID
    umls_cui: str             # 映射到的UMLS CUI
    entity_name: str          # 标准化实体名称
    
    # 原始信息
    original_code: str        # ICD9/LOINC/药物名
    original_text: str        # 原始文本描述
    
    # 上下文
    hadm_id: int
    value: Optional[str] = None
    is_abnormal: bool = False

# ReAct Agent
class MedicalReActAgent:
    def __init__(self, llm, ptg: PatientTrajectoryGraph, mkg_adapter):
        self.llm = llm
        self.ptg = ptg
        self.mkg = mkg_adapter
        self.tools = self._register_tools()
        self.max_iterations = AGENT_CONFIG["max_iterations"]
    
    def _register_tools(self) -> Dict[str, Callable]:
        """注册四种工具"""
        return {
            "trace_temporal_path": TemporalTool(self.ptg).execute,
            "find_ontology_related": OntologyTool(self.ptg).execute,
            "query_knowledge_relations": KnowledgeTool(self.ptg, self.mkg).execute,
            "get_node_details": NodeDetailTool(self.ptg).execute,
        }
    
    def run(self, patient_info: str) -> ReasoningResult:
        """执行推理，返回包含三种边使用情况的结果"""
        pass
```

### 4.3 依赖项

```toml
# pyproject.toml 需要添加的依赖
[project.dependencies]
pandas = ">=2.0"
networkx = ">=3.0"        # 图存储
openai = ">=1.0"          # LLM调用
python-dotenv = ">=1.0"   # 环境变量
medcat = ">=1.10"         # 实体归一化
requests = ">=2.28"       # UMLS API调用
rich = ">=13.0"           # 输出美化

[project.optional-dependencies]
dev = [
    "pytest>=7.0",
    "jupyter>=1.0",
]
```

---

## 五、实施计划

### 5.1 时间线

| 阶段 | 任务 | 预计时间 |
|------|------|----------|
| **Phase 1** | 基础设施与配置 | 1.5天 |
| Phase 1.1 | 创建configs/schema.py和.env | 0.25天 |
| Phase 1.2 | MIMIC数据加载器 | 0.5天 |
| Phase 1.3 | MedCAT模型加载与测试 | 0.5天 |
| Phase 1.4 | UMLS CUI映射工具 | 0.25天 |
| **Phase 2** | 模块2: PTG构建 | 4天 |
| Phase 2.1 | 实体归一化器 (entity_normalizer.py) | 1天 |
| Phase 2.2 | 节点构建 (3种类型 + SNOMED/UMLS归一化) | 1天 |
| Phase 2.3 | 边构建 - 时序边 (同一住院 + 跨住院) | 0.5天 |
| Phase 2.4 | 边构建 - 本体边 (SNOMED层级) | 0.75天 |
| Phase 2.5 | 边构建 - 知识边 (预查询PrimeKG) | 0.75天 |
| **Phase 3** | 模块3: ReAct推理 | 4.5天 |
| Phase 3.1 | PrimeKG适配器 (含UMLS CUI查询) | 0.75天 |
| Phase 3.2 | 工具实现 - trace_temporal_path | 0.5天 |
| Phase 3.3 | 工具实现 - find_ontology_related | 0.75天 |
| Phase 3.4 | 工具实现 - query_knowledge_relations | 0.75天 |
| Phase 3.5 | Prompt模板设计与configs/prompt_templates/ | 0.5天 |
| Phase 3.6 | ReAct循环实现 | 1天 |
| Phase 3.7 | 输出格式化与可视化 | 0.25天 |
| **Phase 4** | 测试与调优 | 2天 |
| Phase 4.1 | Patient 109 端到端测试 | 1天 |
| Phase 4.2 | 工具调用调试与Prompt优化 | 1天 |

**总计**: 约12天

### 5.2 里程碑

| 里程碑 | 完成标准 | 验收方式 |
|--------|----------|----------|
| **M1** | 实体归一化完成 | 能够将ICD9/药物名/LOINC归一化到SNOMED+UMLS CUI |
| **M2** | PTG构建完成 | Patient 109的图可视化，三种边类型统计 |
| **M3** | 三种工具可用 | 能够正确调用trace_temporal_path, find_ontology_related, query_knowledge_relations |
| **M4** | ReAct Agent跑通 | 对Patient 109生成完整推理过程，标注每步边类型 |
| **M5** | 端到端演示 | 输入患者ID，输出结构化诊断报告（含推理路径） |

---

## 六、示例代码框架

### 6.1 实体归一化器

```python
# src/module2_graph/entity_normalizer.py

from medcat.cat import CAT
from typing import Dict, Optional, Tuple
import os

class EntityNormalizer:
    """使用MedCAT进行实体归一化到SNOMED + UMLS CUI"""
    
    def __init__(self, model_path: str = None):
        from configs.schema import MEDCAT_MODEL_PATH
        model_path = model_path or str(MEDCAT_MODEL_PATH)
        self.cat = CAT.load_model_pack(model_path)
        
        # 加载或构建SNOMED → UMLS映射
        self._load_snomed_to_umls_mapping()
    
    def _load_snomed_to_umls_mapping(self):
        """加载SNOMED到UMLS的映射"""
        # 可以使用UMLS API或本地MRCONSO.RRF文件
        self.snomed_to_umls = {}  # 需要实现
    
    def normalize_text(self, text: str) -> Dict:
        """
        归一化文本到SNOMED + UMLS CUI
        
        返回:
        {
            "entities": [
                {
                    "text": "heart failure",
                    "snomed_cui": "84114007",
                    "snomed_name": "Heart failure",
                    "umls_cui": "C0018801",
                    "confidence": 0.95
                }
            ]
        }
        """
        doc = self.cat(text)
        entities = []
        
        for ent in doc.ents:
            snomed_cui = ent._.cui
            entities.append({
                "text": ent.text,
                "snomed_cui": snomed_cui,
                "snomed_name": ent._.name,
                "umls_cui": self.snomed_to_umls.get(snomed_cui, None),
                "confidence": ent._.context_similarity
            })
        
        return {"entities": entities}
    
    def get_snomed_hierarchy(self, snomed_cui: str) -> Dict:
        """
        获取SNOMED概念的层级信息
        
        返回:
        {
            "cui": "84114007",
            "name": "Heart failure",
            "parents": [{"cui": "xxx", "name": "Cardiac disorder"}],
            "children": [...],
            "semantic_type": "Disease"
        }
        """
        # 从MedCAT模型中提取层级信息
        cdb = self.cat.cdb
        # ... 实现层级查询
        pass
```

### 6.2 PrimeKG 适配器（支持高效索引查询）

> **性能优化说明**（基于 03_med_data.ipynb 验证结果）:
> - PrimeKG 有 **810 万条边**，DataFrame 遍历查询耗时约 3,700ms
> - 使用索引查询仅需约 0.2ms，**加速比达 10,000-20,000 倍**
> - 建议：应用启动时一次性构建索引（约 30s），后续查询使用索引

```python
# src/module2_graph/primekg_adapter.py

import pandas as pd
from typing import List, Dict, Optional, Set
from collections import defaultdict
from configs.schema import PRIMEKG_PATH, DISEASE_RELATIONS, DRUG_RELATIONS

class PrimeKGAdapter:
    """
    PrimeKG知识图谱适配器，使用高效索引查询
    
    性能指标（810万边）:
    - 索引构建时间: ~30s (仅启动时执行一次)
    - 索引查询时间: ~0.2ms (比DataFrame遍历快10000倍+)
    """
    
    def __init__(self, kg_path: str = None):
        kg_path = kg_path or str(PRIMEKG_PATH)
        self.kg = pd.read_csv(kg_path, low_memory=False)
        self._build_indices()
    
    def _build_indices(self):
        """
        构建多种高效查询索引（启动时一次性构建）
        
        索引类型:
        1. name_to_rows: 实体名称 → 行索引列表 (精确匹配)
        2. id_to_rows: 实体ID → 行索引列表
        3. edge_set: (x_id, y_id, relation) 集合 (边存在性O(1)检查)
        4. relation_to_rows: 关系类型 → 行索引列表
        """
        print("构建 PrimeKG 查询索引...")
        
        # 索引1: 按名称 (支持精确匹配和快速查询)
        self.name_to_rows: Dict[str, List[int]] = defaultdict(list)
        
        # 索引2: 按ID (支持通过MONDO/DrugBank/HPO ID查询)
        self.id_to_rows: Dict[str, List[int]] = defaultdict(list)
        
        # 索引3: 边存在性检查 (O(1)判断两实体间是否有关系)
        self.edge_set: Set[tuple] = set()
        
        # 索引4: 按关系类型
        self.relation_to_rows: Dict[str, List[int]] = defaultdict(list)
        
        for idx, row in self.kg.iterrows():
            # 名称索引 (小写化以支持大小写不敏感查询)
            x_name = str(row['x_name']).lower() if pd.notna(row['x_name']) else ""
            y_name = str(row['y_name']).lower() if pd.notna(row['y_name']) else ""
            self.name_to_rows[x_name].append(idx)
            self.name_to_rows[y_name].append(idx)
            
            # ID索引
            x_id = str(row['x_id'])
            y_id = str(row['y_id'])
            self.id_to_rows[x_id].append(idx)
            self.id_to_rows[y_id].append(idx)
            
            # 边集合
            rel = row['display_relation']
            self.edge_set.add((x_id, y_id, rel))
            
            # 关系索引
            self.relation_to_rows[rel].append(idx)
        
        print(f"索引构建完成: {len(self.name_to_rows):,} 名称, "
              f"{len(self.id_to_rows):,} ID, {len(self.edge_set):,} 边")
    
    def query_by_entity(self, entity: str, 
                        relation: Optional[str] = None,
                        direction: str = "both",
                        match_type: str = "exact") -> List[Dict]:
        """
        使用索引快速查询与实体相关的三元组
        
        参数:
        - entity: 实体名称或ID
        - relation: 关系类型（可选，用于过滤）
        - direction: "both" | "outgoing" | "incoming"
        - match_type: "exact" | "contains" (注意: contains会较慢)
        
        性能: ~0.2ms (使用索引) vs ~3700ms (DataFrame遍历)
        """
        entity_lower = entity.lower()
        results = []
        
        # 使用索引获取候选行
        if match_type == "exact":
            # 精确匹配：直接从索引获取
            candidate_rows = set(self.name_to_rows.get(entity_lower, []))
            # 也尝试ID匹配
            candidate_rows.update(self.id_to_rows.get(entity, []))
        else:
            # 模糊匹配：遍历名称索引 (仍比DataFrame遍历快很多)
            candidate_rows = set()
            for name, rows in self.name_to_rows.items():
                if entity_lower in name:
                    candidate_rows.update(rows)
        
        # 从候选行中筛选结果
        for idx in candidate_rows:
            row = self.kg.iloc[idx]
            x_name = str(row['x_name']).lower()
            y_name = str(row['y_name']).lower()
            
            # 方向过滤
            match = False
            if direction in ["both", "outgoing"] and (entity_lower == x_name or entity == str(row['x_id'])):
                match = True
            if direction in ["both", "incoming"] and (entity_lower == y_name or entity == str(row['y_id'])):
                match = True
            
            # 关系过滤
            if match and (relation is None or row['display_relation'] == relation):
                results.append({
                    'head': row['x_name'],
                    'head_type': row['x_type'],
                    'head_id': row['x_id'],
                    'relation': row['display_relation'],
                    'tail': row['y_name'],
                    'tail_type': row['y_type'],
                    'tail_id': row['y_id']
                })
        
        return results[:100]  # 限制返回数量
    
    def edge_exists(self, entity1_id: str, entity2_id: str, 
                   relation: Optional[str] = None) -> bool:
        """
        O(1) 检查两个实体间是否存在指定关系
        
        注意: PrimeKG是双向图，会检查两个方向
        """
        if relation:
            return ((entity1_id, entity2_id, relation) in self.edge_set or
                    (entity2_id, entity1_id, relation) in self.edge_set)
        else:
            # 检查是否存在任意关系 (需要遍历edge_set，稍慢)
            for r in self.relation_to_rows.keys():
                if ((entity1_id, entity2_id, r) in self.edge_set or
                    (entity2_id, entity1_id, r) in self.edge_set):
                    return True
            return False
    
    def find_relations(self, entity1_id: str, entity2_id: str) -> List[str]:
        """
        查找两个实体间的所有关系类型
        
        用于知识边构建：检查PTG中两个节点在PrimeKG中是否有关联
        """
        relations = []
        for rel in self.relation_to_rows.keys():
            if ((entity1_id, entity2_id, rel) in self.edge_set or
                (entity2_id, entity1_id, rel) in self.edge_set):
                relations.append(rel)
        return relations
    
    def query_disease_relations(self, disease_name: str) -> Dict[str, List]:
        """
        获取疾病的所有相关关系
        
        返回:
        {
            'parent_diseases': [...],     # parent-child关系
            'child_diseases': [...],
            'phenotypes': [...],          # phenotype present/absent
            'drugs': [...]                # indication/contraindication
        }
        """
        results = self.query_by_entity(disease_name)
        
        grouped = {
            'parent_diseases': [],
            'child_diseases': [],
            'phenotypes': [],
            'drugs': []
        }
        
        for r in results:
            if r['relation'] == 'parent-child':
                if r['head_type'] == 'disease' and disease_name.lower() in r['tail'].lower():
                    grouped['parent_diseases'].append(r)
                else:
                    grouped['child_diseases'].append(r)
            elif r['relation'] in ['phenotype present', 'phenotype absent']:
                grouped['phenotypes'].append(r)
            elif r['relation'] in ['indication', 'contraindication', 'off-label use']:
                grouped['drugs'].append(r)
        
        return grouped
```

### 6.3 PTG 构建器

```python
# src/module2_graph/ptg.py

import networkx as nx
from dataclasses import dataclass, field
from typing import List, Dict, Optional, Tuple
from datetime import datetime
from collections import defaultdict

@dataclass
class EventNode:
    node_id: str
    timestamp: datetime
    event_type: str  # "Diagnosis" | "Medication" | "LabTest"
    
    # 归一化信息
    snomed_cui: str
    umls_cui: str
    entity_name: str
    
    # 原始信息
    original_code: str
    original_text: str
    
    # 上下文
    hadm_id: int
    value: Optional[str] = None
    is_abnormal: bool = False
    
    # 本体信息（SNOMED层级）
    parent_concepts: List[str] = field(default_factory=list)
    semantic_type: str = ""

class PatientTrajectoryGraph:
    """患者轨迹图谱，包含三种边类型"""
    
    def __init__(self, subject_id: int):
        self.subject_id = subject_id
        self.nodes: Dict[str, EventNode] = {}
        self.graph = nx.MultiDiGraph()  # 支持多种边类型
        
        # 按边类型的索引
        self.temporal_index: Dict[str, List[Tuple[str, Dict]]] = defaultdict(list)
        self.ontology_index: Dict[str, List[Tuple[str, float]]] = defaultdict(list)
        self.knowledge_index: Dict[str, List[Dict]] = defaultdict(list)
    
    def add_node(self, node: EventNode):
        """添加事件节点"""
        self.nodes[node.node_id] = node
        self.graph.add_node(
            node.node_id,
            timestamp=node.timestamp,
            event_type=node.event_type,
            entity_name=node.entity_name,
            snomed_cui=node.snomed_cui,
            umls_cui=node.umls_cui,
            is_abnormal=node.is_abnormal,
            hadm_id=node.hadm_id
        )
    
    def add_temporal_edge(self, source_id: str, target_id: str, 
                          time_delta: float, cross_admission: bool):
        """添加时序邻近边"""
        self.graph.add_edge(
            source_id, target_id,
            edge_type="temporal",
            time_delta=time_delta,
            cross_admission=cross_admission
        )
        self.temporal_index[source_id].append((target_id, {
            "time_delta": time_delta,
            "cross_admission": cross_admission
        }))
    
    def add_ontology_edge(self, source_id: str, target_id: str,
                          similarity: float, common_ancestor: str):
        """添加本体同质边"""
        self.graph.add_edge(
            source_id, target_id,
            edge_type="ontology",
            similarity=similarity,
            common_ancestor=common_ancestor
        )
        self.ontology_index[source_id].append((target_id, similarity))
    
    def add_knowledge_edge(self, source_id: str, target_id: str,
                           relation: str, source_kg: str = "primekg"):
        """添加知识关联边"""
        self.graph.add_edge(
            source_id, target_id,
            edge_type="knowledge",
            relation=relation,
            source_kg=source_kg
        )
        self.knowledge_index[source_id].append({
            "target": target_id,
            "relation": relation,
            "source_kg": source_kg
        })
    
    def build_temporal_edges(self, time_window_hours: float = 24.0):
        """构建时序邻近边 (Type 1)"""
        # 按HADM_ID分组
        nodes_by_hadm = defaultdict(list)
        for node_id, node in self.nodes.items():
            nodes_by_hadm[node.hadm_id].append(node)
        
        # 住院内时序边
        for hadm, nodes in nodes_by_hadm.items():
            sorted_nodes = sorted(nodes, key=lambda x: x.timestamp)
            for i in range(len(sorted_nodes) - 1):
                time_delta = (sorted_nodes[i+1].timestamp - sorted_nodes[i].timestamp).total_seconds() / 3600
                if time_delta <= time_window_hours:
                    self.add_temporal_edge(
                        sorted_nodes[i].node_id,
                        sorted_nodes[i+1].node_id,
                        time_delta=time_delta,
                        cross_admission=False
                    )
        
        # 跨住院时序边：连接相邻住院的最后事件和第一事件
        hadm_list = sorted(nodes_by_hadm.keys())
        for i in range(len(hadm_list) - 1):
            current_hadm = hadm_list[i]
            next_hadm = hadm_list[i + 1]
            
            current_nodes = sorted(nodes_by_hadm[current_hadm], key=lambda x: x.timestamp)
            next_nodes = sorted(nodes_by_hadm[next_hadm], key=lambda x: x.timestamp)
            
            if current_nodes and next_nodes:
                last_node = current_nodes[-1]
                first_node = next_nodes[0]
                time_delta = (first_node.timestamp - last_node.timestamp).total_seconds() / 3600
                
                self.add_temporal_edge(
                    last_node.node_id,
                    first_node.node_id,
                    time_delta=time_delta,
                    cross_admission=True
                )
    
    def build_ontology_edges(self, normalizer):
        """构建本体同质边 (Type 2) - 基于SNOMED层级"""
        diagnosis_nodes = [n for n in self.nodes.values() if n.event_type == "Diagnosis"]
        
        for i, node1 in enumerate(diagnosis_nodes):
            for node2 in diagnosis_nodes[i+1:]:
                # 计算SNOMED层级相似度
                similarity = self._compute_ontology_similarity(
                    node1.snomed_cui, node2.snomed_cui,
                    node1.parent_concepts, node2.parent_concepts
                )
                
                if similarity > 0.5:  # 相似度阈值
                    common_ancestor = self._find_common_ancestor(
                        node1.parent_concepts, node2.parent_concepts
                    )
                    self.add_ontology_edge(
                        node1.node_id, node2.node_id,
                        similarity=similarity,
                        common_ancestor=common_ancestor
                    )
    
    def build_knowledge_edges(self, mkg_adapter):
        """构建知识关联边 (Type 3) - 预查询PrimeKG并缓存"""
        # 获取所有UMLS CUI
        all_cuis = set()
        for node in self.nodes.values():
            if node.umls_cui:
                all_cuis.add(node.umls_cui)
        
        # 预查询PrimeKG，找到PTG节点间的关系
        for i, node1 in enumerate(list(self.nodes.values())):
            for node2 in list(self.nodes.values())[i+1:]:
                relations = mkg_adapter.find_relations_between(
                    node1.umls_cui, node2.umls_cui
                )
                for rel in relations:
                    self.add_knowledge_edge(
                        node1.node_id, node2.node_id,
                        relation=rel['relation'],
                        source_kg="primekg"
                    )
    
    def _compute_ontology_similarity(self, cui1: str, cui2: str,
                                      parents1: List[str], parents2: List[str]) -> float:
        """计算两个SNOMED概念的本体相似度"""
        # 基于共同祖先的Jaccard相似度
        set1 = set(parents1 + [cui1])
        set2 = set(parents2 + [cui2])
        intersection = len(set1 & set2)
        union = len(set1 | set2)
        return intersection / union if union > 0 else 0.0
    
    def _find_common_ancestor(self, parents1: List[str], parents2: List[str]) -> str:
        """找到最近共同祖先"""
        for p in parents1:
            if p in parents2:
                return p
        return ""
```

### 6.4 ReAct Agent（使用四种工具）

```python
# src/module3_reasoning/react_agent.py

import re
from typing import Dict, Tuple, Optional, List, Callable
from dataclasses import dataclass
from configs.schema import LLM_CONFIG, AGENT_CONFIG

@dataclass
class ReasoningStep:
    step_type: str  # "thought" | "action" | "observation"
    content: str
    edge_type_used: Optional[str] = None  # "temporal" | "ontology" | "knowledge" | None

@dataclass
class ReasoningResult:
    diagnosis: Dict
    reasoning_path: List[ReasoningStep]
    edge_usage_summary: Dict[str, int]  # 每种边类型使用次数
    raw_output: str

class MedicalReActAgent:
    """医学推理Agent (ReAct风格) - 使用三种边类型的专用工具"""
    
    def __init__(self, llm_client, ptg, mkg_adapter):
        self.llm = llm_client
        self.ptg = ptg
        self.mkg = mkg_adapter
        self.max_iterations = AGENT_CONFIG["max_iterations"]
        
        # 注册四种工具
        self.tools = {
            "trace_temporal_path": self._trace_temporal_path,
            "find_ontology_related": self._find_ontology_related,
            "query_knowledge_relations": self._query_knowledge_relations,
            "get_node_details": self._get_node_details
        }
        
        # 工具到边类型的映射
        self.tool_to_edge_type = {
            "trace_temporal_path": "temporal",
            "find_ontology_related": "ontology",
            "query_knowledge_relations": "knowledge",
            "get_node_details": None
        }
    
    def _trace_temporal_path(self, anchor_node_id: str = None, 
                              anchor_concept: str = None,
                              direction: str = "backward",
                              max_hops: int = 5,
                              cross_admission: bool = True) -> str:
        """工具1: 沿时序边追溯事件演变链"""
        # 找到锚点节点
        if anchor_node_id:
            if anchor_node_id not in self.ptg.nodes:
                return f"Node '{anchor_node_id}' not found"
            start_node = self.ptg.nodes[anchor_node_id]
        elif anchor_concept:
            # 按概念名查找最近的节点
            matching = [n for n in self.ptg.nodes.values() 
                       if anchor_concept.lower() in n.entity_name.lower()]
            if not matching:
                return f"No nodes matching '{anchor_concept}'"
            start_node = max(matching, key=lambda x: x.timestamp)
        else:
            return "Must provide anchor_node_id or anchor_concept"
        
        # 沿时序边追溯
        path = []
        current_id = start_node.node_id
        visited = set()
        
        for hop in range(max_hops):
            if current_id in visited:
                break
            visited.add(current_id)
            
            current_node = self.ptg.nodes[current_id]
            path.append({
                "node": current_node,
                "hop": hop
            })
            
            # 获取时序边连接
            temporal_neighbors = self.ptg.temporal_index.get(current_id, [])
            
            # 根据方向过滤
            candidates = []
            for neighbor_id, meta in temporal_neighbors:
                if not cross_admission and meta.get("cross_admission"):
                    continue
                neighbor = self.ptg.nodes.get(neighbor_id)
                if neighbor:
                    if direction == "backward" and neighbor.timestamp < current_node.timestamp:
                        candidates.append((neighbor_id, meta, neighbor))
                    elif direction == "forward" and neighbor.timestamp > current_node.timestamp:
                        candidates.append((neighbor_id, meta, neighbor))
                    elif direction == "both":
                        candidates.append((neighbor_id, meta, neighbor))
            
            if not candidates:
                break
            
            # 选择时间上最近的
            if direction == "backward":
                next_id, next_meta, _ = max(candidates, key=lambda x: x[2].timestamp)
            else:
                next_id, next_meta, _ = min(candidates, key=lambda x: x[2].timestamp)
            
            current_id = next_id
        
        # 格式化输出
        output_lines = [f"时序路径（{direction}追溯，起点：{start_node.entity_name}）:"]
        for i, item in enumerate(path):
            node = item["node"]
            cross_flag = " [跨住院]" if i > 0 and path[i-1]["node"].hadm_id != node.hadm_id else ""
            abnormal_flag = " [ABNORMAL]" if node.is_abnormal else ""
            output_lines.append(
                f"{i+1}. {node.entity_name}{abnormal_flag} "
                f"({node.timestamp.strftime('%Y-%m-%d')}, HADM: {node.hadm_id}){cross_flag}"
            )
        
        return "\n".join(output_lines)
    
    def _find_ontology_related(self, anchor_node_id: str = None,
                                anchor_concept: str = None,
                                relation_type: str = "siblings",
                                include_ptg_nodes: bool = True) -> str:
        """工具2: 基于SNOMED本体查找相似类型的事件"""
        # 找到锚点
        if anchor_concept:
            matching = [n for n in self.ptg.nodes.values() 
                       if anchor_concept.lower() in n.entity_name.lower()
                       and n.event_type == "Diagnosis"]
            if not matching:
                return f"No diagnosis nodes matching '{anchor_concept}'"
            anchor_node = matching[0]
        elif anchor_node_id:
            anchor_node = self.ptg.nodes.get(anchor_node_id)
            if not anchor_node:
                return f"Node '{anchor_node_id}' not found"
        else:
            return "Must provide anchor_node_id or anchor_concept"
        
        # 获取本体边连接
        related = self.ptg.ontology_index.get(anchor_node.node_id, [])
        
        output_lines = [f"与 '{anchor_node.entity_name}' 本体相关的PTG节点:"]
        
        if anchor_node.parent_concepts:
            output_lines.append(f"父概念: {' → '.join(anchor_node.parent_concepts[:3])}")
        
        output_lines.append(f"\n同类概念（{relation_type}）在PTG中的事件:")
        
        for target_id, similarity in sorted(related, key=lambda x: -x[1])[:10]:
            target_node = self.ptg.nodes.get(target_id)
            if target_node:
                output_lines.append(
                    f"- [{target_node.event_type}] {target_node.entity_name} "
                    f"(相似度: {similarity:.2f}, 最近: {target_node.timestamp.strftime('%Y-%m-%d')})"
                )
        
        return "\n".join(output_lines)
    
    def _query_knowledge_relations(self, entity: str,
                                    relation_types: List[str] = None,
                                    source: str = "auto") -> str:
        """工具3: 查询知识关联关系"""
        output_lines = []
        
        if source in ["ptg", "auto"]:
            # 先查PTG中预构建的知识边
            ptg_results = []
            for node in self.ptg.nodes.values():
                if entity.lower() in node.entity_name.lower():
                    knowledge_edges = self.ptg.knowledge_index.get(node.node_id, [])
                    for edge in knowledge_edges:
                        if relation_types is None or edge["relation"] in relation_types:
                            ptg_results.append(edge)
            
            if ptg_results:
                output_lines.append(f"PTG中与 '{entity}' 相关的知识边:")
                for edge in ptg_results[:10]:
                    target_node = self.ptg.nodes.get(edge["target"])
                    target_name = target_node.entity_name if target_node else edge["target"]
                    output_lines.append(f"- {entity} --[{edge['relation']}]--> {target_name}")
        
        if source in ["mkg", "auto"] and (source == "mkg" or not output_lines):
            # 查询PrimeKG
            mkg_results = self.mkg.query_by_entity(entity)
            if relation_types:
                mkg_results = [r for r in mkg_results if r["relation"] in relation_types]
            
            if mkg_results:
                output_lines.append(f"\nPrimeKG中 '{entity}' 的关系:")
                for r in mkg_results[:15]:
                    output_lines.append(f"- {r['head']} --[{r['relation']}]--> {r['tail']}")
        
        return "\n".join(output_lines) if output_lines else f"No relations found for '{entity}'"
    
    def _get_node_details(self, node_id: str) -> str:
        """工具4: 获取节点详情"""
        if node_id not in self.ptg.nodes:
            return f"Node '{node_id}' not found"
        
        node = self.ptg.nodes[node_id]
        
        # 统计边连接
        temporal_count = len(self.ptg.temporal_index.get(node_id, []))
        ontology_count = len(self.ptg.ontology_index.get(node_id, []))
        knowledge_count = len(self.ptg.knowledge_index.get(node_id, []))
        
        return f"""
Node ID: {node.node_id}
Type: {node.event_type}
Entity: {node.entity_name}
SNOMED CUI: {node.snomed_cui}
UMLS CUI: {node.umls_cui}
Time: {node.timestamp}
HADM_ID: {node.hadm_id}
Value: {node.value or 'N/A'}
Abnormal: {node.is_abnormal}

Edge Connections:
- Temporal edges: {temporal_count}
- Ontology edges: {ontology_count}
- Knowledge edges: {knowledge_count}
"""
    
    def _parse_action(self, text: str) -> Optional[Tuple[str, Dict]]:
        """解析Action调用"""
        pattern = r'Action(?:\s*\d+)?:\s*(\w+)\(([^)]*)\)'
        match = re.search(pattern, text)
        
        if not match:
            return None
        
        tool_name = match.group(1)
        args_str = match.group(2)
        
        args = {}
        if args_str:
            arg_pattern = r'(\w+)\s*=\s*["\']?([^"\',$\)]+)["\']?'
            for arg_match in re.finditer(arg_pattern, args_str):
                args[arg_match.group(1)] = arg_match.group(2).strip()
        
        return tool_name, args
    
    def run(self, patient_info: str, current_visit_info: str) -> ReasoningResult:
        """执行推理"""
        from pathlib import Path
        
        # 加载Prompt模板
        prompt_dir = Path("configs/prompt_templates")
        system_prompt = (prompt_dir / "system_prompt.txt").read_text()
        
        messages = [
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": f"患者: {self.ptg.subject_id}\n当前就诊: {current_visit_info}\n\n请开始推理。"}
        ]
        
        reasoning_steps = []
        edge_usage = {"temporal": 0, "ontology": 0, "knowledge": 0}
        
        for iteration in range(self.max_iterations):
            response = self.llm.chat.completions.create(
                model=LLM_CONFIG["model"],
                messages=messages,
                temperature=LLM_CONFIG["temperature"]
            )
            
            assistant_msg = response.choices[0].message.content
            messages.append({"role": "assistant", "content": assistant_msg})
            
            if "Final Answer:" in assistant_msg:
                reasoning_steps.append(ReasoningStep("final", assistant_msg))
                break
            
            action_result = self._parse_action(assistant_msg)
            
            if action_result:
                tool_name, args = action_result
                edge_type = self.tool_to_edge_type.get(tool_name)
                
                reasoning_steps.append(ReasoningStep(
                    "action", f"{tool_name}({args})", edge_type
                ))
                
                if edge_type:
                    edge_usage[edge_type] += 1
                
                if tool_name in self.tools:
                    observation = self.tools[tool_name](**args)
                else:
                    observation = f"Unknown tool: {tool_name}"
                
                reasoning_steps.append(ReasoningStep("observation", observation, edge_type))
                messages.append({"role": "user", "content": f"Observation:\n{observation}"})
            else:
                reasoning_steps.append(ReasoningStep("thought", assistant_msg))
        
        raw_output = messages[-1]["content"] if messages else ""
        
        return ReasoningResult(
            diagnosis=self._extract_diagnosis(raw_output),
            reasoning_path=reasoning_steps,
            edge_usage_summary=edge_usage,
            raw_output=raw_output
        )
    
    def _extract_diagnosis(self, text: str) -> Dict:
        """从最终输出中提取诊断结果"""
        return {
            "primary": [],
            "secondary": [],
            "reasoning": text
        }
```

---

## 七、验证与测试

### 7.1 测试用例：Patient 109

**输入**:
- Subject ID: 109
- 当前住院: HADM_ID 189332 (2142-08-28)
- 主诉: SHORTNESS OF BREATH

**预期输出**:
1. 主要诊断: 心力衰竭急性加重
2. 次要诊断: 严重贫血, ESRD, 狼疮性心肌病
3. 推理路径: 包含对PTG和MKG的查询过程

### 7.2 评估指标

| 指标 | 说明 |
|------|------|
| **推理完整性** | Agent是否完成了完整的推理循环 |
| **工具调用正确性** | 工具调用参数是否正确解析 |
| **诊断合理性** | 最终诊断是否符合医学逻辑 |
| **证据链完整性** | 是否有完整的证据支撑诊断 |

---

## 八、后续扩展

### 8.1 模块2扩展

- 添加更多事件类型: Procedure, Vitals, Notes
- 引入时间衰减权重: 近期事件权重更高
- 图嵌入: 使用GNN学习节点表示

### 8.2 模块3扩展

- 多假设并行验证
- 置信度评估
- 反事实推理 ("如果没有X，是否还会有Y？")

### 8.3 与模块1集成

- 当模块1完成后，将高频时序的感知结果作为特殊节点加入PTG
- 波形特征可以作为LabTest的扩展类型

---

## 九、参考资源

### 9.1 数据路径

```python
# 在 configs/schema.py 中定义

# MIMIC-III 数据
MIMIC_PATH = Path("/data2/wzh/ms/mimic-iii_v1.4/filtered_visitnum_5/")

# PrimeKG 数据
PRIMEKG_PATH = Path("/data2/wzh/ms/primekg/kg.csv")

# UMLS META 文件（用于本体层次构建）
UMLS_META_PATH = Path("/data2/wzh/ms/umls/2025AB/META/")
# 关键文件：MRHIER.RRF, MRCONSO.RRF, MRSTY.RRF, MRREL.RRF

# MedCAT 模型
MEDCAT_MODEL_PATH = Path("data/models/v2_Snomed2025_MIMIC_IV_bbe806e192df009f")

# 本体层次预处理数据（来自 04-1_ontology.ipynb）
ONTOLOGY_DATA_PATH = Path("data/intermediate/patient/ontology/")

# 环境变量 (在 .env 中)
# UMLS_KEY=xxx
# OPENAI_KEY=xxx
```

### 9.2 关键文件

| 文件 | 用途 |
|------|------|
| `.env` | UMLS_KEY, OPENAI_KEY |
| `configs/schema.py` | 常量、路径、关系类型、本体剪枝配置 |
| `configs/prompt_templates/` | Agent提示词模板 |
| `data/models/` | MedCAT预训练模型 |
| `data/mappings/` | SNOMED→UMLS→PrimeKG映射文件 |
| `data/intermediate/patient/ontology/` | 本体层次预处理数据（英语、已剪枝） |
| `playground/04_graph/04-1_ontology.ipynb` | 本体层次分析和预处理代码 |

### 9.3 参考论文

- ReAct: Synergizing Reasoning and Acting in Language Models
- GraphCare: Personalized Knowledge Graph for Clinical Prediction
- PrimeKG: A Knowledge Graph for Precision Medicine
- MedCAT: Medical Concept Annotation Tool

---

**文档版本**: v2.1  
**更新日期**: 2026-02-02
**主要更新**: 
- 增加实体归一化（MedCAT → SNOMED → UMLS CUI）
- 时序边支持跨住院连接
- **本体边使用优化后的UMLS层次树（三步剪枝法）**
  - 剪掉词汇源元数据节点
  - 剪掉化学结构分类（优先使用ATC药理分类）
  - 限制最大深度（Disease: 4层, Drug: 4层, Lab: 3层）
- 本体边与知识边角色区分：is_a 分类关系 vs 因果/机理关系
- 三种专用工具设计
- 配置结构（configs/schema.py, configs/prompt_templates/）
- 基于Patient 109特点优化设计
- 新增 Step 0: 本体层次预处理步骤
