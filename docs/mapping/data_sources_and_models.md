# 数据源与模型说明文档

本文档详细说明项目中使用的医学术语标准数据源和NER模型的结构、内容和区别。

---

## 目录

1. [MedCAT 模型](#1-medcat-模型)
   - [v2_Snomed2025_MIMIC_IV 模型](#11-v2_snomed2025_mimic_iv-模型)
   - [umls_self_train_model 模型](#12-umls_self_train_model-模型)
   - [模型对比](#13-模型对比)
2. [原始数据源](#2-原始数据源)
   - [UMLS 2025AB](#21-umls-2025ab)
   - [SNOMED CT US Edition](#22-snomed-ct-us-edition)
   - [数据源对比](#23-数据源对比)
3. [四者关系图](#3-四者关系图)

---

## 1. MedCAT 模型

MedCAT (Medical Concept Annotation Tool) 是用于医学文本实体识别和归一化的工具。项目中有两个预训练模型。

### 1.1 v2_Snomed2025_MIMIC_IV 模型

**路径**: `data/models/v2_Snomed2025_MIMIC_IV_bbe806e192df009f/`

**大小**: 2.2 GB

#### 目录结构

```
v2_Snomed2025_MIMIC_IV_bbe806e192df009f/
├── .schema.json                           # 序列化schema定义
├── .serialised_by                         # 序列化工具信息
├── model_card.json                        # 模型元数据
├── cdb/                                   # Concept Database (新格式)
│   ├── .schema.json
│   ├── .serialised_by
│   ├── config/                            # 配置目录
│   └── raw_dict.dat                       # 概念数据
├── vocab/                                 # 词汇表
│   ├── .schema.json
│   ├── .serialised_by
│   └── raw_dict.dat                       # 词汇数据
└── tokenizer_internals_en_core_web_md/    # SpaCy分词器内部文件
```

#### 模型属性

| 属性 | 值 |
|------|-----|
| Model ID | `bbe806e192df009f` |
| MedCAT 版本 | **2.1.0** |
| 最后修改 | 2025-10-07 |
| 概念数量 | 820,134 |
| 名称数量 | 3,272,745 |
| 训练概念数 | 64,015 |
| 训练样本总数 | **251,983,311** (约2.52亿) |
| 平均每概念样本 | 3,936.3 |
| **父子关系 (pt2ch)** | **385,693** |
| ICD-10 映射 (cui2icd10) | 128,675 |
| OPCS-4 映射 (cui2opcs4) | 37,760 |

#### 源本体

基于以下 SNOMED CT 版本构建：

- SnomedCT_UKClinicalRF2_PRODUCTION_20250604T000001Z
- SnomedCT_InternationalRF2_PRODUCTION_20250201T120000Z
- SnomedCT_UKEditionRF2_PRODUCTION_20250702T000001Z
- SnomedCT_UKClinicalRefsetsRF2_PRODUCTION_20250604T000001Z
- SnomedCT_UKEditionRF2_PRODUCTION_20250604T000001Z
- SnomedCT_UKDrugRF2_PRODUCTION_20250702T000001Z

#### 关键配置参数

| 参数 | 值 | 说明 |
|------|-----|------|
| `min_name_len` | 2 | 最小检测长度 |
| `upper_case_limit_len` | 3 | 短于此长度的词必须大写 |
| `similarity_threshold` | 0.3 | 置信度阈值 |
| `spell_check` | true | 启用拼写检查 |
| `spell_check_len_limit` | 7 | 拼写检查最小词长 |

---

### 1.2 umls_self_train_model 模型

**路径**: `data/models/umls_self_train_model_pt2ch_3760d588371755d0/`

**大小**: 4.0 GB

#### 目录结构

```
umls_self_train_model_pt2ch_3760d588371755d0/
├── model_card.json      # 模型元数据
├── cdb.dat              # Concept Database (旧格式，单文件)
├── vocab.dat            # 词汇表 (旧格式，单文件)
└── en_core_web_md/      # SpaCy模型
```

#### 模型属性

| 属性 | 值 |
|------|-----|
| Model ID | `3760d588371755d0` |
| MedCAT 版本 | **1.3.1.dev315** |
| 最后修改 | 2023-06-07 |
| 概念数量 | **4,551,756** |
| 名称数量 | 7,735,467 |
| 训练概念数 | 62,796 |
| 训练样本总数 | 44,327,653 (约4433万) |
| 平均每概念样本 | 705.9 |
| 训练迭代次数 | 19次 |

#### 源本体

- 基于完整 UMLS 构建
- 包含 UMLS 中所有 200+ 源词汇表

#### 训练历史

模型经过19次迭代训练，ID历史：
```
0d4ccc7b9ae1ecd2 → 17d2e290b00f11e8 → d0b9d8d803ef3ab0 → ... → 3760d588371755d0
```

---

### 1.3 模型对比

| 维度 | SNOMED模型 (v2) | UMLS模型 (v1.3) |
|------|-----------------|-----------------|
| **MedCAT版本** | 2.1.0 (新API) | 1.3.1 (旧API) |
| **存储格式** | 分离式 (cdb/vocab目录) | 单文件式 (.dat) |
| **本体来源** | 仅SNOMED CT | 全UMLS (200+词汇表) |
| **概念规模** | 82万 | **455万** (5.5倍) |
| **训练强度** | 3936样本/概念 | 706样本/概念 |
| **覆盖范围** | 临床术语为主 | 综合医学概念 |
| **模型大小** | 2.2 GB | 4.0 GB |
| **更新时间** | 2025-10 | 2023-06 |
| **推荐用途** | 临床NER (更精准) | 广谱医学概念识别 |

#### 选择建议

- **使用 SNOMED 模型**：需要精准的临床术语识别，对接 SNOMED CT 标准
- **使用 UMLS 模型**：需要广泛的医学概念覆盖，跨标准映射

---

## 2. 原始数据源

### 2.1 UMLS 2025AB

**路径**: `/data2/wzh/ms/umls/2025AB/META/`

**大小**: 36 GB

#### 什么是 UMLS？

UMLS (Unified Medical Language System) 是美国国家医学图书馆(NLM)维护的**医学术语集成系统**，整合了200多个源词汇表，提供统一的概念标识符(CUI)。

#### 目录结构

```
META/
├── *.RRF                    # Rich Release Format 数据文件 (管道分隔)
│   ├── MRCONSO.RRF (2.2GB)  # 概念-名称映射 (核心文件)
│   ├── MRHIER.RRF (6.3GB)   # 层级关系
│   ├── MRREL.RRF            # 概念间关系
│   ├── MRDEF.RRF (138MB)    # 概念定义
│   ├── MRSTY.RRF            # 语义类型
│   ├── MRSAT.RRF            # 属性
│   ├── MRAUI.RRF            # 原子信息
│   ├── MRCUI.RRF            # CUI信息
│   ├── MRXW_*.RRF           # 多语言词索引 (ENG, SPA, FRE等)
│   └── ...
├── *.ctl                    # Oracle SQL*Loader 控制文件
├── mysql_tables.sql         # MySQL 建表脚本
├── mysql_indexes.sql        # MySQL 索引脚本
├── oracle_tables.sql        # Oracle 建表脚本
├── oracle_indexes.sql       # Oracle 索引脚本
├── populate_*.sh            # 数据导入脚本
├── CHANGE/                  # 版本变更记录
├── indexes/                 # 索引目录
└── release.dat              # 版本信息
```

#### RRF 与 CTL 文件说明

| 文件类型 | 格式 | 用途 |
|----------|------|------|
| `.RRF` | 管道分隔符 (`\|`) 的文本文件 | 实际数据存储 |
| `.CTL` | Oracle SQL*Loader 控制文件 | 定义列结构和导入规则 |

#### 核心文件 MRCONSO.RRF

MRCONSO 是最重要的文件，包含所有概念和术语的映射关系。

**列定义** (18列):

| 列号 | 列名 | 说明 | 示例 |
|------|------|------|------|
| 0 | CUI | UMLS概念唯一标识符 | C0018801 |
| 1 | LAT | 语言 | ENG |
| 2 | TS | 术语状态 | P |
| 3 | LUI | 词汇唯一标识符 | L0018801 |
| 4 | STT | 字符串类型 | PF |
| 5 | SUI | 字符串唯一标识符 | S0046911 |
| 6 | ISPREF | 是否首选 | Y |
| 7 | AUI | 原子唯一标识符 | A0027166 |
| 8 | SAUI | 源原子标识符 | - |
| 9 | **SCUI** | **源概念ID** (SNOMED CT ID) | 84114007 |
| 10 | SDUI | 源描述符ID | - |
| 11 | **SAB** | **源词表缩写** | SNOMEDCT_US |
| 12 | TTY | 术语类型 | PT |
| 13 | CODE | 源代码 | 84114007 |
| 14 | **STR** | **术语字符串** | Heart failure |
| 15 | SRL | 源限制级别 | 0 |
| 16 | SUPPRESS | 抑制标志 | N |
| 17 | CVF | 内容视图标志 | - |

**关键用途**: 通过 `SAB=SNOMEDCT_US` 过滤，使用 `SCUI` 列可建立 **SNOMED CT → UMLS CUI** 的映射。

#### 包含的源词汇表 (部分)

| 缩写 | 全称 | 说明 |
|------|------|------|
| SNOMEDCT_US | SNOMED CT US Edition | 系统化医学命名法 |
| ICD10CM | ICD-10-CM | 国际疾病分类第10版 |
| ICD9CM | ICD-9-CM | 国际疾病分类第9版 |
| RXNORM | RxNorm | 药物命名标准 |
| LOINC | LOINC | 实验室检查代码 |
| MESH | MeSH | 医学主题词表 |
| HPO | Human Phenotype Ontology | 人类表型本体 |
| OMIM | OMIM | 人类孟德尔遗传在线 |
| DRUGBANK | DrugBank | 药物数据库 |
| ... | ... | 共200+个源 |

---

### 2.2 SNOMED CT US Edition

**路径**: `/data2/wzh/ms/SNOMED/SnomedCT_ManagedServiceUS_PRODUCTION_US1000124_20250901T120000Z/`

**大小**: 3.9 GB

**版本**: US Edition 2025-09-01

#### 什么是 SNOMED CT？

SNOMED CT (Systematized Nomenclature of Medicine - Clinical Terms) 是全球最全面的临床术语标准，专注于临床概念的层级本体结构。

#### 目录结构

```
SnomedCT_..._20250901T120000Z/
├── Readme_en_20250901.txt                # 版本说明
├── release_package_information.json      # 发布包信息
├── Full/                                 # 完整历史版本
│   ├── Terminology/                      # 核心术语文件
│   │   ├── sct2_Concept_Full*.txt (43MB)        # 概念定义
│   │   ├── sct2_Description_Full*.txt (388MB)   # 概念描述
│   │   ├── sct2_Relationship_Full*.txt (754MB)  # 概念关系
│   │   ├── sct2_Identifier_Full*.txt            # 标识符
│   │   └── sct2_RelationshipConcreteValues*.txt # 具体值关系
│   └── Refset/                           # 参考集
│       ├── Language/ (462MB)             # 语言参考集
│       ├── Map/                          # 映射集
│       │   ├── der2_iisssccRefset_ExtendedMap*.txt (228MB)  # ICD-10映射
│       │   └── der2_sRefset_SimpleMap*.txt (57MB)           # 简单映射
│       ├── Content/                      # 内容参考集
│       │   ├── der2_cRefset_Association*.txt    # 关联参考集
│       │   └── der2_cRefset_AttributeValue*.txt # 属性值参考集
│       └── Metadata/                     # 元数据
│           ├── der2_cciRefset_RefsetDescriptor*.txt
│           ├── der2_sssssssRefset_MRCMDomain*.txt
│           └── ...
└── Snapshot/                             # 当前快照版本 (结构同Full)
```

#### Full vs Snapshot

| 类型 | 说明 | 用途 |
|------|------|------|
| **Full** | 包含所有历史版本的完整记录 | 审计、历史追溯 |
| **Snapshot** | 仅包含当前有效的记录 | 日常使用、NER模型训练 |

#### RF2 文件格式

SNOMED CT 使用 RF2 (Release Format 2) 格式，与 UMLS 的 RRF 不同：

| 特性 | RF2 (SNOMED) | RRF (UMLS) |
|------|--------------|------------|
| 分隔符 | Tab (`\t`) | 管道 (`\|`) |
| 文件扩展名 | `.txt` | `.RRF` |
| ID类型 | SCTID (数字) | CUI (C+数字) |

#### 核心文件说明

**sct2_Concept_Full.txt** - 概念定义

| 列名 | 说明 |
|------|------|
| id | SNOMED CT Concept ID |
| effectiveTime | 生效时间 |
| active | 是否有效 (1/0) |
| moduleId | 所属模块 |
| definitionStatusId | 定义状态 |

**sct2_Description_Full.txt** - 概念描述

| 列名 | 说明 |
|------|------|
| id | 描述ID |
| conceptId | 所属概念ID |
| languageCode | 语言代码 |
| typeId | 类型 (FSN/Synonym) |
| term | 术语文本 |

**sct2_Relationship_Full.txt** - 概念关系

| 列名 | 说明 |
|------|------|
| sourceId | 源概念ID |
| destinationId | 目标概念ID |
| typeId | 关系类型ID |
| characteristicTypeId | 特征类型 |

#### 映射文件 (Refset/Map)

`der2_iisssccRefset_ExtendedMap*.txt` 提供 **SNOMED CT → ICD-10** 映射：

| 列名 | 说明 |
|------|------|
| referencedComponentId | SNOMED CT Concept ID |
| mapTarget | ICD-10 代码 |
| mapGroup | 映射组 |
| mapPriority | 优先级 |
| mapRule | 映射规则 |
| mapAdvice | 映射建议 |

---

### 2.3 数据源对比

| 维度 | UMLS 2025AB | SNOMED CT US 2025 |
|------|-------------|-------------------|
| **性质** | 元词库 (术语集成器) | 单一术语标准 |
| **维护方** | 美国NLM | SNOMED International |
| **规模** | 36 GB | 3.9 GB |
| **概念数** | ~1700万 | ~82万 |
| **来源** | 整合200+词汇表 | 独立本体 |
| **ID体系** | CUI (C0000001) | SCTID (纯数字) |
| **文件格式** | RRF (管道分隔) | RF2 (Tab分隔) |
| **层级结构** | 通过关系表表达 | 内建is-a层级 |
| **主要用途** | 跨标准映射/统一 | 临床编码/EHR |

#### 关系

```
UMLS 包含 SNOMED CT
├── UMLS 将 SNOMED CT 作为源词汇表之一收录
├── UMLS 为每个 SNOMED CT 概念分配 CUI
└── 可通过 MRCONSO.RRF 建立双向映射
```

---

## 3. 四者关系图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           原始数据源                                      │
│                                                                          │
│   ┌─────────────────────────┐      ┌─────────────────────────────────┐  │
│   │     SNOMED CT (4GB)     │      │        UMLS (36GB)              │  │
│   │   ─────────────────     │      │   ───────────────────────       │  │
│   │   • 82万临床概念        │ 包含于 │   • 1700万概念                 │  │
│   │   • RF2格式 (Tab分隔)   │ ────→ │   • RRF格式 (管道分隔)         │  │
│   │   • 独立层级本体        │      │   • 整合200+源词汇表            │  │
│   │   • SCTID标识          │      │   • CUI统一标识                  │  │
│   └───────────┬─────────────┘      └──────────────┬──────────────────┘  │
│               │                                    │                     │
│               │ 训练                               │ 训练                │
│               ↓                                    ↓                     │
├─────────────────────────────────────────────────────────────────────────┤
│                           MedCAT 模型                                    │
│                                                                          │
│   ┌─────────────────────────┐      ┌─────────────────────────────────┐  │
│   │  SNOMED模型 (2.2GB)     │      │     UMLS模型 (4.0GB)            │  │
│   │   ─────────────────     │      │   ───────────────────────       │  │
│   │   • MedCAT v2.1.0       │      │   • MedCAT v1.3.1               │  │
│   │   • 82万概念            │      │   • 455万概念                   │  │
│   │   • 2.52亿训练样本      │      │   • 4433万训练样本              │  │
│   │   • 临床NER专精         │      │   • 广谱医学概念                │  │
│   │   • 分离式存储          │      │   • 单文件存储                  │  │
│   └─────────────────────────┘      └─────────────────────────────────┘  │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘

                              ↓ 应用于

┌─────────────────────────────────────────────────────────────────────────┐
│                         映射流程 (03_mapping.ipynb)                      │
│                                                                          │
│   MIMIC文本 → MedCAT识别 → SNOMED CT → UMLS CUI → PrimeKG              │
│              (SNOMED模型)   (概念ID)   (本地映射)   (知识图谱)           │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 附录

### A. 常用查询示例

#### 从 MRCONSO.RRF 提取 SNOMED → UMLS 映射

```python
# 只加载 SNOMEDCT_US 相关记录
snomed_to_umls = {}
with open("MRCONSO.RRF", "r") as f:
    for line in f:
        parts = line.strip().split("|")
        if parts[11] == "SNOMEDCT_US":  # SAB
            scui = parts[9]   # SNOMED CT ID
            cui = parts[0]    # UMLS CUI
            name = parts[14]  # Term name
            if scui and scui not in snomed_to_umls:
                snomed_to_umls[scui] = {"cui": cui, "name": name}
```

#### 读取 SNOMED CT 概念

```python
import pandas as pd
concepts = pd.read_csv(
    "sct2_Concept_Full_US1000124_20250901.txt",
    sep="\t",
    dtype=str
)
# 只保留有效概念
active_concepts = concepts[concepts["active"] == "1"]
```

### B. 文件大小参考

| 文件/目录 | 大小 | 说明 |
|-----------|------|------|
| UMLS META/ | 36 GB | 完整UMLS元词库 |
| MRCONSO.RRF | 2.2 GB | 核心概念映射 |
| MRHIER.RRF | 6.3 GB | 层级关系 |
| SNOMED CT/ | 3.9 GB | US Edition完整包 |
| sct2_Relationship_Full | 754 MB | 关系定义 |
| sct2_Description_Full | 388 MB | 描述定义 |
| SNOMED模型 | 2.2 GB | MedCAT v2 |
| UMLS模型 | 4.0 GB | MedCAT v1.3 |

---

## 4. PrimeKG 知识图谱

### 4.1 概述

**PrimeKG (Precision Medicine Knowledge Graph)** 是一个大规模的生物医学知识图谱，专为精准医学设计。

**路径**: `/data2/wzh/ms/primekg/kg.csv`

**文件格式**: CSV

### 4.2 统计概览

| 指标 | 值 |
|------|-----|
| **总边数** | 8,100,498 |
| **唯一节点数** | 129,375 |
| **节点类型数** | 10 |
| **关系类型数 (原始)** | 30 |
| **关系类型数 (显示)** | 18 |
| **数据源数量** | 9 |
| **平均节点度** | 125.23 |
| **重复边** | 370 |
| **自环边** | 0 |
| **缺失值** | 无 |

### 4.3 表结构

| 列名 | 说明 | 示例 |
|------|------|------|
| `relation` | 关系内部标识符 | `protein_protein` |
| `display_relation` | 显示用关系名称 | `ppi` |
| `x_index` | 源节点索引 | `0` |
| `x_id` | 源节点外部ID | `9796` |
| `x_type` | 源节点类型 | `gene/protein` |
| `x_name` | 源节点名称 | `PHKA2` |
| `x_source` | 源节点数据来源 | `NCBI` |
| `y_index` | 目标节点索引 | `1` |
| `y_id` | 目标节点外部ID | `5836` |
| `y_type` | 目标节点类型 | `gene/protein` |
| `y_name` | 目标节点名称 | `PYGL` |
| `y_source` | 目标节点数据来源 | `NCBI` |

### 4.4 节点类型分布

| 节点类型 | 数量 | 占比 | 数据来源 | 说明 |
|----------|------|------|----------|------|
| **biological_process** | 28,642 | 22.14% | GO | 生物过程 (Gene Ontology BP) |
| **gene/protein** | 27,671 | 21.39% | NCBI | 基因和蛋白质 |
| **disease** | 17,080 | 13.20% | MONDO | 疾病实体 |
| **effect/phenotype** | 15,311 | 11.83% | HPO | 表型效应 |
| **anatomy** | 14,035 | 10.85% | UBERON | 解剖学结构 |
| **molecular_function** | 11,169 | 8.63% | GO | 分子功能 (GO MF) |
| **drug** | 7,957 | 6.15% | DrugBank | 药物 |
| **cellular_component** | 4,176 | 3.23% | GO | 细胞组分 (GO CC) |
| **pathway** | 2,516 | 1.94% | REACTOME | 生物通路 |
| **exposure** | 818 | 0.63% | CTD | 环境暴露因素 |

### 4.5 关系类型详解

所有关系均为**双向存储**（每条边存储 A→B 和 B→A 两次）。

#### 4.5.1 按边数量排序

| 关系类型 | 边数量 | 说明 |
|----------|--------|------|
| expression present | 3,036,406 | 基因在解剖结构中表达 |
| synergistic interaction | 2,672,628 | 药物协同作用 |
| interacts with | 686,550 | 蛋白与GO术语关联 |
| ppi | 642,150 | 蛋白-蛋白相互作用 |
| phenotype present | 300,634 | 疾病伴随表型 |
| parent-child | 281,744 | 本体层级关系 |
| associated with | 167,482 | 基因-疾病关联 |
| side effect | 129,568 | 药物副作用 |
| contraindication | 61,350 | 药物禁忌症 |
| expression absent | 39,774 | 基因不表达 |
| target | 32,760 | 药物靶点 |
| indication | 18,776 | 药物适应症 |
| enzyme | 10,634 | 代谢酶 |
| transporter | 6,184 | 转运蛋白 |
| off-label use | 5,136 | 超说明书用药 |
| linked to | 4,608 | 暴露-疾病关联 |
| phenotype absent | 2,386 | 疾病不伴随表型 |
| carrier | 1,728 | 载体蛋白 |

#### 4.5.2 关系分类

**药物相关关系**:
- `synergistic interaction`: 药物-药物协同
- `indication`: 适应症
- `contraindication`: 禁忌症
- `off-label use`: 超说明书使用
- `side effect`: 副作用
- `target`: 药物靶点
- `carrier`: 载体蛋白
- `enzyme`: 代谢酶
- `transporter`: 转运蛋白

**蛋白相关关系**:
- `ppi`: 蛋白-蛋白相互作用
- `interacts with`: 蛋白与GO术语关联

**表达关系**:
- `expression present`: 表达存在
- `expression absent`: 表达缺失

**疾病-表型关系**:
- `phenotype present`: 表型存在
- `phenotype absent`: 表型缺失
- `associated with`: 基因/蛋白与疾病关联

**层级关系**:
- `parent-child`: 本体父子关系

**暴露关系**:
- `linked to`: 暴露因素与疾病关联

### 4.6 数据来源

| 数据源 | 边数量 | 对应节点类型 | 说明 |
|--------|--------|--------------|------|
| DrugBank | 2,805,696 | drug | 药物数据库 |
| NCBI | 2,631,229 | gene/protein | 基因蛋白数据库 |
| UBERON | 1,566,154 | anatomy | 跨物种解剖学本体 |
| GO | 442,027 | biological_process, molecular_function, cellular_component | 基因本体 |
| MONDO | 268,349 | disease | 疾病本体 |
| HPO | 257,096 | effect/phenotype | 人类表型本体 |
| MONDO_grouped | 72,895 | disease | 疾病分组 |
| REACTOME | 47,716 | pathway | 通路数据库 |
| CTD | 9,336 | exposure | 比较毒理基因组学数据库 |

### 4.7 疾病节点分析

疾病节点是项目中的核心关注点。

**涉及疾病的边**: 618,100 条

**疾病相关关系分布**:
| 关系类型 | 边数量 |
|----------|--------|
| phenotype present | 300,634 |
| associated with | 160,822 |
| parent-child | 64,388 |
| contraindication | 61,350 |
| indication | 18,776 |
| off-label use | 5,136 |
| linked to | 4,608 |
| phenotype absent | 2,386 |

**疾病连接的节点类型**:
| 连接方向 | 边数量 |
|----------|--------|
| disease → effect/phenotype | 151,510 |
| disease → gene/protein | 80,411 |
| disease → disease (层级) | 64,388 |
| disease → drug | 42,631 |
| disease → exposure | 2,304 |

### 4.8 重要特性

#### ⚠️ 双向边存储

PrimeKG 中**所有 18 种关系类型都是双向存储**的：

```
A --[relation]--> B
B --[relation]--> A
```

这意味着：
- 实际唯一关系数 ≈ 总边数 / 2 ≈ 405万
- 无法从边方向判断语义方向（如谁是父类）
- 需要依赖外部本体或 relation 标识符区分

#### ID 体系

| 节点类型 | ID来源 | 示例 |
|----------|--------|------|
| gene/protein | NCBI Gene ID | `9796` |
| drug | DrugBank ID | `DB00001` |
| disease | MONDO ID | `MONDO:0005015` |
| effect/phenotype | HPO ID | `HP:0001250` |
| anatomy | UBERON ID | `UBERON:0000948` |
| pathway | REACTOME ID | `R-HSA-109582` |
| GO术语 | GO ID | `GO:0008150` |
| exposure | MESH ID | `MESH:D000393` |

### 4.9 与映射流程的关系

在 [03_mapping.ipynb](playground/03_mapping.ipynb) 中的映射流程：

```
MIMIC文本 → MedCAT → SNOMED CT → UMLS CUI → PrimeKG
```

**PrimeKG 匹配策略**:
1. **精确匹配**: 使用实体名称在 `x_name`/`y_name` 中匹配
2. **包含匹配**: 部分字符串匹配作为后备
3. **ID映射**: 通过 UMLS CUI 查找对应的 MONDO/HPO/DrugBank ID

**匹配挑战**:
- PrimeKG 使用 MONDO 作为疾病标准，而非 SNOMED CT
- 需要通过 UMLS 建立 SNOMED → MONDO 的映射桥梁
- 药物需要 SNOMED → RxNorm → DrugBank 的映射链

---

## 5. 四者完整关系图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           原始数据源                                      │
│                                                                          │
│   ┌─────────────────────────┐      ┌─────────────────────────────────┐  │
│   │     SNOMED CT (4GB)     │      │        UMLS (36GB)              │  │
│   │   ─────────────────     │      │   ───────────────────────       │  │
│   │   • 82万临床概念        │ 包含于 │   • 1700万概念                 │  │
│   │   • RF2格式 (Tab分隔)   │ ────→ │   • RRF格式 (管道分隔)         │  │
│   │   • 独立层级本体        │      │   • 整合200+源词汇表            │  │
│   │   • SCTID标识          │      │   • CUI统一标识                  │  │
│   └───────────┬─────────────┘      └──────────────┬──────────────────┘  │
│               │                                    │                     │
│               │ 训练                               │ 训练                │
│               ↓                                    ↓                     │
├─────────────────────────────────────────────────────────────────────────┤
│                           MedCAT 模型                                    │
│                                                                          │
│   ┌─────────────────────────┐      ┌─────────────────────────────────┐  │
│   │  SNOMED模型 (2.2GB)     │      │     UMLS模型 (4.0GB)            │  │
│   │   ─────────────────     │      │   ───────────────────────       │  │
│   │   • MedCAT v2.1.0       │      │   • MedCAT v1.3.1               │  │
│   │   • 82万概念            │      │   • 455万概念                   │  │
│   │   • 2.52亿训练样本      │      │   • 4433万训练样本              │  │
│   │   • 临床NER专精         │      │   • 广谱医学概念                │  │
│   └─────────────────────────┘      └─────────────────────────────────┘  │
│                                                                          │
├─────────────────────────────────────────────────────────────────────────┤
│                         知识图谱                                         │
│                                                                          │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                    PrimeKG (CSV, ~500MB)                         │   │
│   │   ───────────────────────────────────────────────────────────    │   │
│   │   • 810万条边 (双向存储)                                         │   │
│   │   • 12.9万节点 (10种类型)                                        │   │
│   │   • 18种关系类型                                                  │   │
│   │   • 9个数据源 (DrugBank, MONDO, HPO, NCBI, GO, UBERON等)         │   │
│   │   • 用途: 药物重定位、副作用预测、疾病-基因分析                   │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘

                              ↓ 应用于

┌─────────────────────────────────────────────────────────────────────────┐
│                      完整映射流程 (03_mapping.ipynb)                     │
│                                                                          │
│   MIMIC文本                                                              │
│      ↓                                                                   │
│   MedCAT (SNOMED模型) → 识别实体,返回SNOMED CT ID                        │
│      ↓                                                                   │
│   UMLS (MRCONSO.RRF) → SNOMED→UMLS CUI 映射                             │
│      ↓                                                                   │
│   PrimeKG → 查找实体关系边,支撑知识推理                                  │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 附录

### A. 常用查询示例

#### 从 MRCONSO.RRF 提取 SNOMED → UMLS 映射

```python
# 只加载 SNOMEDCT_US 相关记录
snomed_to_umls = {}
with open("MRCONSO.RRF", "r") as f:
    for line in f:
        parts = line.strip().split("|")
        if parts[11] == "SNOMEDCT_US":  # SAB
            scui = parts[9]   # SNOMED CT ID
            cui = parts[0]    # UMLS CUI
            name = parts[14]  # Term name
            if scui and scui not in snomed_to_umls:
                snomed_to_umls[scui] = {"cui": cui, "name": name}
```

#### 读取 SNOMED CT 概念

```python
import pandas as pd
concepts = pd.read_csv(
    "sct2_Concept_Full_US1000124_20250901.txt",
    sep="\t",
    dtype=str
)
# 只保留有效概念
active_concepts = concepts[concepts["active"] == "1"]
```

#### 加载 PrimeKG 并查询疾病关系

```python
import pandas as pd
primekg = pd.read_csv("/data2/wzh/ms/primekg/kg.csv", low_memory=False)

# 查询糖尿病相关边
diabetes_edges = primekg[
    primekg['x_name'].str.contains('diabetes', case=False, na=False) |
    primekg['y_name'].str.contains('diabetes', case=False, na=False)
]

# 查看疾病-基因关联
disease_gene = primekg[
    (primekg['x_type'] == 'disease') & 
    (primekg['y_type'] == 'gene/protein') &
    (primekg['display_relation'] == 'associated with')
]
```

### B. 文件大小参考

| 文件/目录 | 大小 | 说明 |
|-----------|------|------|
| UMLS META/ | 36 GB | 完整UMLS元词库 |
| MRCONSO.RRF | 2.1 GB | 核心概念映射 |
| MRHIER.RRF | 6.3 GB | 层级关系 |
| SNOMED CT/ | 3.9 GB | US Edition完整包 |
| sct2_Relationship_Full | 754 MB | 关系定义 |
| sct2_Description_Full | 388 MB | 描述定义 |
| SNOMED模型 | 2.2 GB | MedCAT v2 |
| UMLS模型 | 4.0 GB | MedCAT v1.3 |
| PrimeKG (kg.csv) | **936 MB** | 知识图谱边列表 |

### C. 实际验证统计 (from 03_med_data.ipynb)

以下数据来自 `playground/03_med_data.ipynb` 的实际运行结果：

#### SNOMED CT US Edition 2025-09-01
| 指标 | 值 |
|------|-----|
| 活跃概念数 | 382,170 |
| 活跃描述数 | 1,390,653 |
| is-a 层级关系 | 1,233,909 |

#### UMLS 2025AB
| 指标 | 值 |
|------|-----|
| MRCONSO 总记录数 | 17,390,109 |
| 源词汇表 (SAB) 数 | 190 |
| SNOMEDCT_US 记录数 | 1,707,735 |
| 唯一 SNOMED→UMLS 映射 | 532,287 |

**UMLS Top 10 源词汇表:**
1. SNOMEDCT_US: 1,707,735
2. SCTSPA: 1,451,131
3. NCBI: 1,100,193
4. MEDCIN: 1,055,750
5. MSH: 1,032,970
6. LNC: 763,410
7. NCI: 501,583
8. RXNORM: 357,589
9. ICD10PCS: 352,618
10. RCD: 347,568

#### MedCAT SNOMED 模型
| 指标 | 值 |
|------|-----|
| 概念数 (cui2info) | 820,134 |
| 名称数 (name2info) | 3,272,745 |
| 父子关系 (pt2ch) | 385,693 |
| ICD-10 映射 (cui2icd10) | 128,675 |
| OPCS-4 映射 (cui2opcs4) | 37,760 |
| 本体类型数 (type_id2name) | 58 |

#### PrimeKG
| 指标 | 值 |
|------|-----|
| 总边数 | 8,100,498 |
| 唯一节点数 | 129,375 |
| 节点类型数 | 10 |
| 关系类型数 | 18 |
| 双向存储 | 是 (所有关系) |

### D. 主要应用场景

1. **药物重定位 (Drug Repurposing)**: 发现已有药物的新适应症
2. **副作用预测 (Side Effect Prediction)**: 预测药物可能的不良反应
3. **疾病-基因关联分析**: 识别疾病相关的遗传因素
4. **药物相互作用预测**: 分析多药联用的协同或拮抗效应
5. **精准医学研究**: 基于患者基因型的个性化治疗
6. **知识图谱问答**: 基于图结构的医学问答系统

### E. 映射链路验证结论 (from 03_med_data.ipynb)

基于 `playground/03_med_data.ipynb` 的实际测试:

| 映射路径 | 可行性 | 备注 |
|----------|--------|------|
| 临床文本 → SNOMED CT | ✓ 可行 | MedCAT SNOMED 模型，平均置信度 0.988 |
| SNOMED CT → UMLS CUI | ✓ 可行 | MRCONSO.RRF 映射，53.2万映射 |
| UMLS CUI → PrimeKG | △ 部分可行 | 名称匹配方式有效，但需 MONDO/HPO ID 映射 |
| 药物 SNOMED → DrugBank | △ 部分可行 | 需 SNOMED→RxNorm→DrugBank 多跳映射 |

**测试案例:**
- "heart failure" → SNOMED 84114007 → UMLS C0018801 → PrimeKG disease:5252 ✓
- "diabetes mellitus" → SNOMED 73211009 → UMLS C0011860 → PrimeKG disease:5015 ✓
- "metformin" → SNOMED 372567009 → UMLS → PrimeKG drug:DB00331 ✓

---

*文档更新时间: 2025-01-29*
*数据验证来源: playground/03_med_data.ipynb*
