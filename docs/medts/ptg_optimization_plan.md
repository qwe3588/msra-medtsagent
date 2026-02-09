# PTG 优化实施计划

> 基于 MedTS-Agent.md 设计文档与 project_analysis.md 现状分析，制定的患者轨迹图谱 (PTG) 重构方案。
>
> 创建时间: 2025-02-09

---

## 一、目标

重构 `04-3_trajectory.ipynb`，使 PTG 符合 MedTS-Agent 设计文档对三类边的定义，同时联动上游 `04-2_knowledge.ipynb` 的数据质量优化。

**核心交付物**：

1. 重构后的 `04-3_trajectory.ipynb`
2. （可选）优化后的 `04-2_knowledge.ipynb`
3. 更新后的输出文件（trajectory graph JSON/GraphML）

---

## 二、现状回顾

### 2.1 当前 PTG 统计

| 指标 | 值 |
|------|-----|
| 节点总数 | 9,583 (Visit:34, Dx:280, Rx:1680, Lab:7589) |
| Type 1 边 | 18,349 (visit间:33, visit内事件链:~9700, contains:~8600) |
| Type 2 边 | 4,949 (仅 Dx 节点间) |
| Type 3 边 | 4,078 (限同 Visit 内) |
| 连通分量 | 362 |

### 2.2 上游数据接口现状

| 数据文件 | 当前键名/格式 | PTG 是否已适配 |
|----------|-------------|---------------|
| `instance_of_mapping.json` (本体) | 4 键: `disease`, `drug`, `lab_loinc`, `lab_hpo` | ❌ PTG 仍读旧键名 `lab` |
| `id_mapping.json` (KG) | 3 键: `disease`, `drug`, `phenotype` | ✅ 无需改 |
| `knowledge_edges.json` | 250,637 边 (drug_drug 224K 占 89.5%) | ⚠️ 数据质量问题 |
| `lab_abnormal.csv` / `lab_normal.csv` | 新版精准映射 (97.8% acc) | ❌ PTG 仍用旧版 `loinc_hpo_mapping.csv` |

### 2.3 已完成的前置工作

- ✅ P0-1: Lab HPO 映射（loinc2hpo 官方表）
- ✅ P0-2: 参考范围（MIMIC-IV 时代感知修正, 97.8% FLAG acc）
- ✅ P0-3: HPO 本体子树（299 nodes, CUI mapping `lab_loinc` + `lab_hpo`）

---

## 三、问题清单与方案

### 3.1 Type 1 边：调整 Visit 内连接方式

#### 现状分析

当前 Type 1 包含三个子类型：

| 子类型 | relation | 说明 | 边数 |
|--------|----------|------|------|
| 1.1 Visit 间时序 | `temporal_next_visit` | 相邻 Visit 之间 | 33 |
| 1.2 Visit 内事件链 | `temporal_next_event` | 同 Visit 内事件按时间串联 | ~9,700 |
| 1.3 Visit 包含 | `contains` | Visit → 其内部所有事件 | ~8,600 |

**关键洞察**：Visit 节点已经是一个天然的"代表节点/中枢节点"：通过 `contains` 边，Visit 与其内部所有事件节点形成星形连接。但子类型 1.2 **额外**将这些事件节点按时间串成长链，造成两个问题：

1. **冗余路径**：事件 A 和事件 B 之间既有 `A → B`（事件链），也有 `Visit → A` + `Visit → B`（经 Visit 中转），两种路径语义重叠
2. **超长链**：一个 Visit 内可能有数百个 Lab 事件同时发生（同一 CHARTTIME），它们被依次链接形成无意义的长链

#### 调整方案

**结论**：移除子类型 1.2（`temporal_next_event` 事件链），改为所有事件仅通过 Visit 节点连接。

**理由**：
- Visit `contains` 边已实现星形连接，提供了 Visit 内部的完整关联
- 事件间的"同类"关系由 Type 2 边负责（基于本体的同质性）
- 事件间的"医学关联"由 Type 3 边负责（基于 PrimeKG）
- 时间顺序信息已保存在每个节点的 `timestamp` 字段中，Agent 可读取

**如果需要保留时序信息**的折中方案：可在事件节点的 `content` 中增加一个 `time_rank` 字段（该 Visit 内的时间排序），而非创建显式的时序链边。

**实施细节**：

```python
# 删除整个 "1.2 Visit 内的事件时序边" 代码块
# 保留 1.1 (Visit间) 和 1.3 (contains) 不变

# 可选增强：在 contains 边的 metadata 中添加时间排序信息
for visit_id, events in visit_to_events.items():
    events_sorted = sorted(events, key=lambda n: parse_timestamp(n.timestamp))
    visit_node_id = f"visit:{visit_id}"
    
    for rank, event in enumerate(events_sorted):
        type1_edges.append(PTGEdge(
            source=visit_node_id,
            target=event.id,
            edge_type='Type1',
            relation='contains',
            weight=1.0,
            metadata={'time_rank': rank, 'total_events': len(events_sorted)}
        ))
```

**预期效果**：
- Type 1 边数从 ~18,349 → ~8,633 (33 visit间 + ~8,600 contains)
- 减少约 53% 的 Type 1 边，消除冗余路径
- 图结构更清晰：Visit 节点作为唯一的层级中枢

---

### 3.2 Type 2 边：全类型扩展 + 跨 Visit + LCA 修复

> 对应问题 P1-1, P1-2, P1-3, P1-4

#### 3.2.1 修复 LCA 算法 (P1-4)

**问题**：`find_common_ancestor()` 使用 `list(set(...))[0]`，非确定性；深度硬编码为 2。

**方案**：实现真正的 Lowest Common Ancestor

```python
from collections import deque

def find_lca(node_a: str, node_b: str, onto_graph: nx.DiGraph, max_depth: int = 5):
    """
    在本体 is_a 图上查找最近公共祖先 (LCA)。
    
    Returns: (lca_node_id, depth_a, depth_b) 或 None
    """
    if node_a == node_b:
        return (node_a, 0, 0)
    
    def get_ancestors_with_depth(node, max_d):
        ancestors = {node: 0}
        queue = deque([(node, 0)])
        while queue:
            current, depth = queue.popleft()
            if depth >= max_d:
                continue
            for parent in onto_graph.successors(current):  # is_a: child → parent
                if parent not in ancestors:
                    ancestors[parent] = depth + 1
                    queue.append((parent, depth + 1))
        return ancestors
    
    anc_a = get_ancestors_with_depth(node_a, max_depth)
    anc_b = get_ancestors_with_depth(node_b, max_depth)
    
    common = set(anc_a.keys()) & set(anc_b.keys())
    if not common:
        return None
    
    # 选择 depth_a + depth_b 最小的公共祖先；平局按 ID 排序保证确定性
    lca = min(common, key=lambda n: (anc_a[n] + anc_b[n], n))
    return (lca, anc_a[lca], anc_b[lca])
```

#### 3.2.2 扩展到全节点类型 (P1-1)

**当前**：仅 Dx 之间查找 MONDO 公共祖先。

**扩展为 4 组**：

| 组 | 节点类型 | 本体源 | 映射键 | 语义 |
|----|---------|--------|--------|------|
| A | Dx ↔ Dx | MONDO 子树 | `instance_of_mapping['disease']` | 同类疾病 |
| B | Rx ↔ Rx | ATC 子树 | `instance_of_mapping['drug']` | 同类药物 |
| C | Lab ↔ Lab | LOINC 子树 | `instance_of_mapping['lab_loinc']` | 同类检验（全部 Lab） |
| D | Lab ↔ Lab | HPO 子树 | `instance_of_mapping['lab_hpo']` | 同类异常表型（仅 abnormal） |

**不跨类型**的原因：
- Dx↔Rx 已由 Type 3 `indication` 边覆盖
- Dx↔Lab(HPO) 已由 Type 3 `disease_phenotype_positive` 边覆盖
- 各本体子树之间互不连通，LCA 天然无法跨类型

#### 3.2.3 移除同 Visit 限制 + 效率优化 (P1-2)

**设计文档要求**：Type 2 连接"不管隔了多久"的同质事件。

**效率挑战**：若全局两两比较，Lab ~7,500 节点 → $O(n^2) \approx 56M$ 对。

**分桶优化策略**：

```python
def build_type2_edges_optimized(nodes_with_onto, onto_graph, category_name, 
                                 max_lca_depth=3):
    """
    按本体节点 ID 分桶，桶级别预计算 LCA，避免节点级 O(n²)。
    """
    # Step 1: 分桶
    buckets = defaultdict(list)  # onto_node_id → [EventNode, ...]
    for node, onto_id in nodes_with_onto:
        buckets[onto_id].append(node)
    
    edges = []
    onto_ids = list(buckets.keys())
    
    # Step 2: 同桶 — 相同实体在不同 Visit 的复发
    #   同桶内仅连接时间相邻对，避免全组合爆炸
    for onto_id, bucket_nodes in buckets.items():
        sorted_by_time = sorted(bucket_nodes, key=lambda n: n.timestamp)
        for k in range(len(sorted_by_time) - 1):
            na, nb = sorted_by_time[k], sorted_by_time[k + 1]
            if na.visit_id != nb.visit_id:
                edges.append(PTGEdge(
                    na.id, nb.id, 'Type2',
                    f'same_{category_name}_recurrence',
                    weight=1.0,
                    metadata={'onto_node': onto_id}
                ))
    
    # Step 3: 跨桶 — 预计算桶间 LCA（桶数量远小于节点数）
    lca_cache = {}
    for i in range(len(onto_ids)):
        for j in range(i + 1, len(onto_ids)):
            oid_a, oid_b = onto_ids[i], onto_ids[j]
            result = find_lca(oid_a, oid_b, onto_graph, max_depth=5)
            if result and (result[1] + result[2]) <= max_lca_depth:
                lca_cache[(oid_a, oid_b)] = result
    
    # Step 4: 对有 LCA 关系的桶对，仅连接时间最近的跨 Visit 节点对
    for (oid_a, oid_b), (lca, da, db) in lca_cache.items():
        nodes_a = sorted(buckets[oid_a], key=lambda n: n.timestamp)
        nodes_b = sorted(buckets[oid_b], key=lambda n: n.timestamp)
        
        # 每对桶最多取最新一个节点对建边
        if nodes_a and nodes_b:
            # 选各桶中最后出现的节点
            na, nb = nodes_a[-1], nodes_b[-1]
            if na.visit_id != nb.visit_id:
                edges.append(PTGEdge(
                    na.id, nb.id, 'Type2',
                    f'ontology_related_{category_name}',
                    weight=0.8 / (da + db),
                    metadata={'lca': lca, 'depth_a': da, 'depth_b': db}
                ))
    
    return edges
```

**复杂度**：LCA 预计算 $O(U^2 \times D)$，$U$ = unique onto_ids（最大 ~137 LOINC），$D$ = max_depth。远优于 $O(N^2)$。

#### 3.2.4 Drug 多 ATC 处理 (P1-3)

**问题**：`instance_of_mapping['drug']` 的值是数组（如 `["drug:A11DA01", "drug:A11DA02"]`），当前只取 `[0]`。

**方案**：

1. `EventNode` 新增字段 `onto_node_ids: List[str]` 保存完整 ATC 列表
2. Rx 节点参与 Type 2 构建时，对每个 ATC code 分别放入对应桶
3. 同一 Rx 节点可能出现在多个桶中，这是正确的——它同时属于多个 ATC 分类

```python
# Rx 节点的 Type 2 构建
rx_onto_pairs = []
for node in rx_nodes.values():
    for onto_id in node.onto_node_ids:  # 遍历所有 ATC
        rx_onto_pairs.append((node, onto_id))
type2_edges += build_type2_edges_optimized(rx_onto_pairs, onto_graph, 'drug')
```

---

### 3.3 Type 3 边：机制分析与上游优化

#### 3.3.1 当前 Type 3 构成机制（完整链路）

Type 3 边的生成经过两个 notebook 的流水线：

```
04-2_knowledge.ipynb (上游)                 04-3_trajectory.ipynb (下游)
─────────────────────────                  ──────────────────────────
Step 1: 提取患者实体 ID                     Step A: 加载 knowledge_edges.json
  disease: MONDO → PrimeKG数字ID             → 250,637 条 KG 边
  drug: DrugBank ID                        
  phenotype: HPO → PrimeKG数字ID           Step B: 构建 kg_node_id → event 索引
                                             有 KG 连接的事件节点 → 按 visit 分组
Step 2: PrimeKG 过滤                       
  mask: x_id ∈ 患者IDs ∣ y_id ∈ 患者IDs   Step C: 遍历每个 Visit
  → patient_edges_df                         对每个 Visit, 遍历全量 kg_edges
                                             若边两端 kg_node_id 都在该 Visit 内
Step 3: 两端都匹配 → 核心子图                → 建立 Type 3 边
  patient_subgraph_df: 8,143 条              结果: 4,078 条 Type 3 边
                                           
Step 4: 一端匹配 + 关系过滤 → 扩展子图      
  RELEVANT_RELATIONS (9种关系)              
  → 242,494 条扩展边 (含邻居节点)           
                                           
Step 5: 合并 → knowledge_edges.json         
  核心 8,143 + 扩展 242,494 = 250,637      
```

#### 3.3.2 Type 3 边为什么只有 4,078 条？

尽管 `knowledge_edges.json` 有 250,637 条，但 Type 3 边只有 4,078 条，原因是**三重过滤**：

1. **KEY_RELATIONS 过滤**：只保留 9 种关系（排除了 `protein_protein`, `anatomy_*` 等生物学底层关系）
2. **同 Visit 限制**：边的两端 KG 节点必须在**同一 Visit** 中都有事件节点映射
3. **事件节点必须有 `kg_node_id`**：只有 Dx（有 MONDO→PrimeKG 映射）、Rx（有 DrugBank ID，部分在 PrimeKG 中）、Lab（有 HPO→PrimeKG phenotype 映射）才能参与

**各关系在 Type 3 中的实际分布**：

| 关系 | KG 中边数 | Type 3 中边数 | 比率 | 说明 |
|------|----------|-------------|------|------|
| drug_drug | 224,358 | ~3,200 (估) | 1.4% | 同 Visit 内药物对的 DDI |
| contraindication | 9,621 | ~400 (估) | 4.2% | 同 Visit 内药物-疾病禁忌 |
| disease_phenotype_positive | 7,349 | ~200 (估) | 2.7% | 同 Visit 内疾病-表型 |
| indication | 3,044 | ~100 (估) | 3.3% | 同 Visit 内药物适应症 |
| 其他 5 种 | 6,265 | ~178 (估) | 2.8% | — |

**关键发现**：即使在 Type 3 中，`drug_drug` 仍然是最大的组成部分（估计 ~80%），因为同一 Visit 内通常有数十种药物共存，两两配对产生大量 DDI 边。

#### 3.3.3 drug_drug 边的价值分析

| 维度 | 分析 |
|------|------|
| **数据量** | KG 中 224K 条（89.5%），其中 97.7% 来自邻居扩展 |
| **Type 3 贡献** | 估计占 Type 3 的 ~80%，但信息密度低 |
| **推理价值** | 药物相互作用检测 (DDI)，理论上有用但当前推理模块未使用 |
| **噪声风险** | 同 Visit 内 30 种药物 → $C^2_{30} = 435$ 对 → 极大膨胀 |
| **邻居节点问题** | 3,763 个药物节点中绝大部分是邻居——即非患者使用的药物，仅因与患者药物有 DDI 关系而被拉入图中 |

#### 3.3.4 上游 `04-2_knowledge.ipynb` 优化方案

**核心调整**：将 `drug_drug` 从 `RELEVANT_RELATIONS` 中移除（邻居扩展时不扩展 DDI 关系的邻居节点）。

**具体实施**：

```python
# 方案: 将 RELEVANT_RELATIONS 分为两组

# 组 1: 需要邻居扩展的高价值关系 (用于假设生成)
RELATIONS_WITH_EXPANSION = {
    'disease_phenotype_positive',   # 7,289 条 → 核心:疾病→异常表型
    'disease_phenotype_negative',   # 196 条   → 核心:疾病→排除表型
    'indication',                    # 2,936 条 → 药物→适应症
    'contraindication',             # 9,209 条 → 药物→禁忌
    'off-label use',                # 951 条   → 超说明书用药
    'disease_disease',              # 1,381 条 → 疾病关联
    'phenotype_phenotype',          # 1,368 条 → 表型关联
}

# 组 2: 仅保留核心边（两端都是患者实体），不扩展邻居
RELATIONS_CORE_ONLY = {
    'drug_drug',     # 核心 5,194 条保留, 不扩展 219K 条邻居边
    'drug_effect',   # 核心 366 条保留 (side effect)
}
```

**预期效果**：

| 指标 | 当前 | 优化后 |
|------|------|--------|
| 邻居 drug 节点 | ~3,700 | ~200 (估, 仅 indication/contraindication 带出的 disease 邻居) |
| drug_drug 边 | 224,358 | ~5,194 (仅核心) |
| 总边数 | 250,637 | ~26,000–31,000 |
| 总节点数 | 8,470 | ~4,700–5,000 |
| knowledge_edges.json 文件大小 | >50 MB | ~5 MB |

**为什么这样做是合理的**：

1. **drug_drug 邻居节点无实际用途**：这些邻居药物节点（~3,500）不是患者使用的药物，在 PTG 中没有对应的事件节点，因此 Type 3 边永远不会通过它们建立。它们存在于 KG 中，但在 PTG→KG 交互查询时是死节点。

2. **核心 drug_drug 边已足够**：5,194 条核心 DDI 边覆盖了患者**实际使用的**药物之间的相互作用，这才是临床推理需要的。

3. **drug_effect (side effect) 同理**：366 条核心边已覆盖患者药物的已知副作用，足够推理。额外邻居节点扩展只会引入患者未使用的药物的副作用信息。

4. **其他关系保留邻居扩展的理由**：
   - `disease_phenotype_positive`：邻居 phenotype 节点是假设生成的关键——通过患者疾病查找所有可能的异常表型
   - `indication`：邻居 disease 节点可作为"药物→曾治疗的疾病"的推理线索
   - `contraindication`：邻居 disease 节点提供禁忌症检查
   - `disease_disease`：邻居 disease 节点提供共病信息

#### 3.3.5 下游 Type 3 构建优化

**问题 1: 同 Visit 限制**

设计文档中 Type 3 的例子（Digoxin 1 月前 → Rapid AFib 当前）明确跨 Visit。但无限制跨 Visit 会导致边数爆炸。

**方案**：分层跨 Visit 策略

```python
# 核心关系: 允许跨 Visit（数量有限，医学价值高）
CROSS_VISIT_RELATIONS = {
    'indication',              # 用药→历史诊断
    'contraindication',        # 用药→历史疾病禁忌
    'disease_phenotype_positive',  # 疾病→跨 visit 表型
    'disease_phenotype_negative',
    'drug_effect',             # 药物→跨 visit 表现
}

# 其他关系: 仅限同 Visit
SAME_VISIT_ONLY_RELATIONS = {
    'drug_drug',              # DDI 仅在同时用药时有意义
    'disease_disease',        # 同次就诊的共病
    'phenotype_phenotype',    # 同期表型
    'off-label use',
}
```

**问题 2: $O(V \times E_{kg})$ 遍历效率**

当前对每个 Visit 遍历全部 250K 条 KG 边。

**方案**：KG 节点反向索引

```python
# 预处理: kg_node_id → List[EventNode]
kg_to_events = defaultdict(list)
for node in all_event_nodes.values():
    if node.kg_node_id:
        kg_to_events[node.kg_node_id].append(node)

relevant_kg_nodes = set(kg_to_events.keys())

# 只遍历两端在 relevant_kg_nodes 中的 KG 边
for edge in kg_edges:
    src, tgt, rel = edge['source'], edge['target'], edge['relation']
    if rel not in KEY_RELATIONS:
        continue
    if src not in relevant_kg_nodes or tgt not in relevant_kg_nodes:
        continue
    
    for event_a in kg_to_events[src]:
        for event_b in kg_to_events[tgt]:
            if event_a.id == event_b.id:
                continue
            # 判断同 Visit / 跨 Visit 规则
            if rel in SAME_VISIT_ONLY_RELATIONS:
                if event_a.visit_id != event_b.visit_id:
                    continue
            # 建边 ...
```

**复杂度**：$O(E_{kg})$（单次遍历 KG 边），优于原有 $O(V \times E_{kg})$。

**问题 3: 边去重**

当前无去重，同一对事件节点可能因多条 KG 边产生重复 Type 3 边。

```python
seen_type3 = set()
for edge in type3_edges:
    key = (edge.source, edge.target, edge.relation)
    if key in seen_type3:
        continue
    seen_type3.add(key)
    unique_type3_edges.append(edge)
```

---

### 3.4 数据源与接口适配（前置步骤）

#### 3.4.1 切换 Lab 数据源

**当前**：从 `patient_109_loinc_hpo_mapping.csv`（旧版）构建 `loinc_to_info`。

**改为**：
```python
lab_abnormal = pd.read_csv('.../patient_109_lab_abnormal.csv')
lab_normal = pd.read_csv('.../patient_109_lab_normal.csv')
lab_all = pd.concat([lab_abnormal, lab_normal], ignore_index=True)
```

Lab 节点直接从 `lab_all` 构建，`is_abnormal` 和 `hpo_id` 从新列中读取。

#### 3.4.2 更新本体映射键名

```python
onto_id_mapping = json.load(f)
onto_loinc_map = onto_id_mapping.get('lab_loinc', {})  # 137 条
onto_hpo_map = onto_id_mapping.get('lab_hpo', {})      # 144 条
onto_disease_map = onto_id_mapping['disease']            # 35 条
onto_drug_map = onto_id_mapping['drug']                  # 108 条
```

#### 3.4.3 EventNode 结构升级

新增字段：

| 字段 | 类型 | 说明 | 影响 |
|------|------|------|------|
| `onto_hpo_id` | `Optional[str]` | HPO 本体节点 ID | Lab |
| `onto_node_ids` | `List[str]` | 完整 ATC 列表 | Rx |
| `direction` | `Optional[str]` | `H/L/POS/N/NEG` | Lab |
| `hpo_id` | `Optional[str]` | 原始 HPO ID | Lab |

#### 3.4.4 Lab 节点构建重构

```python
for _, row in lab_all.iterrows():
    loinc_code = str(row['LOINC_CODE'])
    hadm_id = safe_parse_hadm_id(row['HADM_ID'])
    
    is_abnormal = row['direction'] in ('H', 'L', 'POS')
    hpo_id = row.get('hpo_id') if is_abnormal else None
    
    kg_node_id = kg_id_mapping['phenotype'].get(hpo_id) if hpo_id else None
    onto_node_id = onto_loinc_map.get(loinc_code)
    onto_hpo_id = onto_hpo_map.get(hpo_id) if hpo_id else None
    
    # ... 构建节点 ...
```

#### 3.4.5 is_abnormal 判定修正

**删除** `is_abnormal_flag()` 函数。异常判定已在 `lab_v2.ipynb` 中以 97.8% 准确率完成，直接使用 `direction` 列：

```python
is_abnormal = row['direction'] in ('H', 'L', 'POS')
```

#### 3.4.6 parse_timestamp 加固

```python
def parse_timestamp(ts_str):
    if pd.isna(ts_str) or ts_str is None:
        return pd.Timestamp.min
    try:
        return pd.to_datetime(ts_str)
    except (ValueError, TypeError) as e:
        print(f"warn: 无法解析时间戳: {ts_str!r}")
        return pd.Timestamp.min
```

---

## 四、实施依赖图

```
A: 数据源适配 (3.4)
├── A1: 切换 Lab 数据源 (3.4.1)
├── A2: 更新本体映射键名 (3.4.2)
├── A3: EventNode 升级 (3.4.3)
├── A4: Lab 节点重构 (3.4.4)
├── A5: is_abnormal 修正 (3.4.5)
└── A6: parse_timestamp 加固 (3.4.6)

B: Type 1 调整 (3.1)
└── 依赖: A (节点构建完成)

C: Type 2 重构 (3.2)
├── C1: LCA 算法 (3.2.1) — 无依赖
├── C2: 全类型扩展 (3.2.2) — 依赖 A, C1
├── C3: 跨 Visit + 分桶 (3.2.3) — 依赖 C2
└── C4: Drug 多 ATC (3.2.4) — 依赖 A3

D: Type 3 优化 (3.3)
├── D1: 上游 KG 优化 (3.3.4) — 独立，可先做
├── D2: 跨 Visit 策略 (3.3.5) — 依赖 A
├── D3: 反向索引 (3.3.5) — 依赖 A
└── D4: 边去重 (3.3.5) — 依赖 D2, D3
```

---

## 五、实施步骤（按执行顺序）

### Phase 0: 上游 KG 优化（可选，独立执行）

| Step | 内容 | 修改文件 | 工时 |
|------|------|---------|------|
| 0.1 | 将 `RELEVANT_RELATIONS` 分为"需要邻居扩展"和"仅保留核心"两组 | `04-2_knowledge.ipynb` | 0.5h |
| 0.2 | 重新执行 notebook，生成优化后的 `knowledge_edges.json` | — | 0.5h |
| 0.3 | 验证：总边数从 250K → ~26K-31K，drug 节点从 3,840 → ~300 | — | 0.25h |

### Phase 1: 数据适配（PTG 前置）

| Step | 内容 | 工时 |
|------|------|------|
| 1.1 | EventNode dataclass 升级（新增 4 字段） | 0.5h |
| 1.2 | 数据加载：替换 lab_df → lab_abnormal + lab_normal | 0.5h |
| 1.3 | 本体映射键名更新 (`lab` → `lab_loinc` + `lab_hpo`) | 0.25h |
| 1.4 | Lab 节点构建重构 + is_abnormal 修正 | 1h |
| 1.5 | Rx 节点多 ATC 处理 | 0.25h |
| 1.6 | parse_timestamp 加固 | 0.1h |

### Phase 2: 三类边重构

| Step | 内容 | 工时 |
|------|------|------|
| 2.1 | Type 1：删除 visit 内事件链，保留 visit间 + contains | 0.25h |
| 2.2 | Type 2：实现 `find_lca()` | 0.5h |
| 2.3 | Type 2：实现 `build_type2_edges_optimized()` 分桶算法 | 1h |
| 2.4 | Type 2：4 组调用（Dx/Rx/Lab-LOINC/Lab-HPO） | 0.5h |
| 2.5 | Type 3：反向索引 + 跨 Visit 分层策略 + 去重 | 1h |

### Phase 3: 验证与保存

| Step | 内容 | 工时 |
|------|------|------|
| 3.1 | 统计对比（边数、连通分量、节点覆盖率） | 0.5h |
| 3.2 | 重新保存 trajectory graph + summary | 0.25h |
| 3.3 | 更新 project_analysis.md | 0.25h |

**总计**：~7.5h（约 1 天）

---

## 六、预期效果

### 6.1 图谱结构变化

| 指标 | 当前 | 预期 |
|------|------|------|
| **Type 1 边** | 18,349 | ~8,633 (↓53%, 删除事件链) |
| **Type 2 边** | 4,949 (仅 Dx) | ~8,000–15,000 (4 本体 × 跨 Visit) |
| **Type 3 边** | 4,078 | ~3,000–6,000 (KG 精简后 + 跨 Visit 核心关系) |
| **总边数** | 27,376 | ~20,000–30,000 |
| **连通分量** | 362 | < 50 (Type 2 跨 Visit 大幅增强连通性) |
| **KG 文件大小** | >50MB | ~5MB |

### 6.2 信息质量变化

| 维度 | 当前 | 预期 |
|------|------|------|
| Lab 异常判定 | FLAG 字段 (~85%) | 参考范围 (97.8%) |
| Lab HPO 映射 | 旧版 UMLS 交叉映射 | loinc2hpo 官方映射 |
| Type 2 覆盖 | 仅 Dx | Dx + Rx + Lab(LOINC) + Lab(HPO) |
| Type 2 跨 Visit | ❌ | ✅ 全局 |
| Type 2 LCA 确定性 | ❌ set 随机 | ✅ 确定性 |
| Type 3 效率 | $O(V \times E_{kg})$ | $O(E_{kg})$ |
| Type 3 噪声 | drug_drug 占 89% | drug_drug 仅核心 5K |

### 6.3 对下游推理的影响

1. **更精准的锚点**：`is_abnormal` + `direction` + `hpo_id` 直接可用
2. **跨 Visit 同类检验趋势**：LOINC Type 2 边支持 "3 个月内 Glucose 变化" 查询
3. **同类表型聚合**：HPO Type 2 边支持 "多个肝功能指标异常 → 肝损害" 判断
4. **排除证据基础**：正常 Lab 携带 `possible_hpo_abnormal`，为排除推理做准备
5. **知识路径更清晰**：Type 3 去重 + 精简后，推理路径信噪比显著提升

---

## 附录 A：KG 关系类型决策矩阵

| 关系 | 当前边数 | 邻居扩展？ | PTG Type 3？ | 跨 Visit？ | 理由 |
|------|---------|-----------|-------------|-----------|------|
| `indication` | 3,044 | ✅ 扩展 | ✅ | ✅ 跨 Visit | 药物→适应症，假设生成核心 |
| `contraindication` | 9,621 | ✅ 扩展 | ✅ | ✅ 跨 Visit | 用药安全检查 |
| `off-label use` | 965 | ✅ 扩展 | ✅ | 仅同 Visit | 非标准用药信息 |
| `disease_phenotype_positive` | 7,349 | ✅ 扩展 | ✅ | ✅ 跨 Visit | 疾病表型，假设验证核心 |
| `disease_phenotype_negative` | 196 | ✅ 扩展 | ✅ | ✅ 跨 Visit | 排除证据核心 |
| `drug_drug` | 224,358 | ❌ 仅核心 | ✅ | 仅同 Visit | DDI 仅同时用药有意义 |
| `drug_effect` / `side effect` | 366 | ❌ 仅核心 | ✅ | ✅ 跨 Visit | 副作用追溯 |
| `disease_disease` | 1,403 | ✅ 扩展 | ✅ | 仅同 Visit | 共病关系 |
| `phenotype_phenotype` | 1,874 | ✅ 扩展 | ✅ | 仅同 Visit | 表型关联 |

## 附录 B：文件修改清单

| 文件 | 修改范围 | Phase |
|------|---------|-------|
| `04-2_knowledge.ipynb` Cell 16/17 | `RELEVANT_RELATIONS` 分组 + 邻居扩展逻辑 | Phase 0 |
| `04-3_trajectory.ipynb` Cell 8 | EventNode dataclass 升级 | Phase 1 |
| `04-3_trajectory.ipynb` Cell 5-6 | 数据加载 (Lab + 本体映射) | Phase 1 |
| `04-3_trajectory.ipynb` Cell 12 | Lab 节点构建 | Phase 1 |
| `04-3_trajectory.ipynb` Cell 10 | Rx 节点多 ATC | Phase 1 |
| `04-3_trajectory.ipynb` Cell 17 | Type 1 边 (删除事件链) | Phase 2 |
| `04-3_trajectory.ipynb` Cell 18 | Type 2 边 (全面重构) | Phase 2 |
| `04-3_trajectory.ipynb` Cell 19 | Type 3 边 (反向索引+去重) | Phase 2 |
| `04-3_trajectory.ipynb` Cell 24-31 | 统计+保存 (适配新结构) | Phase 3 |
