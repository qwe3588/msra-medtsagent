# D_ITEMS 表分析报告

生成时间: 2026-01-15 01:12:55

---

## 📝 表说明

[字典表] 项目字典（CHARTEVENTS 项目定义）

## 📁 文件信息

- **文件路径**: `/mnt/storage_wzh2/mimic-iii_v1.4.0/D_ITEMS.csv`
- **文件大小**: 0.00 GB

## 🔍 数据加载

## 📈 基本信息

- **总行数**: 12,487
- **总列数**: 10
- **样本行数**: 10000

- **总列数**: 10
- **样本行数**: 10000

## 📋 列信息

| 列名 | 数据类型 | 样本唯一值 | 缺失值 |
|------|----------|------------|--------|
| ROW_ID | Int64 | 10000 | 0/10000 |
| ITEMID | Int64 | 10000 | 0/10000 |
| LABEL | String | 9671 | 0/10000 |
| ABBREVIATION | String | 1017 | 8974/10000 |
| DBSOURCE | String | 2 | 0/10000 |
| LINKSTO | String | 6 | 0/10000 |
| CATEGORY | String | 79 | 6409/10000 |
| UNITNAME | String | 29 | 9509/10000 |
| PARAM_TYPE | String | 8 | 8974/10000 |
| CONCEPTID | String | 1 | 10000/10000 |

## � 列说明

- **ROW_ID**: 表中的行标识符，每行的唯一整数
- **ITEMID**: 项目的唯一标识符，用于关联CHARTEVENTS等表
- **LABEL**: 项目标签/名称
- **ABBREVIATION**: 项目缩写
- **DBSOURCE**: 数据来源（CareVue或MetaVision）
- **LINKSTO**: 该项目链接到的表（如chartevents、inputevents_cv等）
- **CATEGORY**: 项目类别（如生命体征Vital Signs、实验室Lab等）
- **UNITNAME**: 单位名称
- **PARAM_TYPE**: 参数类型（Numeric数值型、Text文本型等）
- **CONCEPTID**: 概念标识符（用于标准化映射）

## �📄 数据样例（前 5 行）

```
shape: (5, 10)
┌────────┬────────┬─────────────────────────────────────────────┬──────────────┬──────────┬─────────────┬──────────┬──────────┬────────────┬───────────┐
│ ROW_ID ┆ ITEMID ┆ LABEL                                       ┆ ABBREVIATION ┆ DBSOURCE ┆ LINKSTO     ┆ CATEGORY ┆ UNITNAME ┆ PARAM_TYPE ┆ CONCEPTID │
│ ---    ┆ ---    ┆ ---                                         ┆ ---          ┆ ---      ┆ ---         ┆ ---      ┆ ---      ┆ ---        ┆ ---       │
│ i64    ┆ i64    ┆ str                                         ┆ str          ┆ str      ┆ str         ┆ str      ┆ str      ┆ str        ┆ str       │
╞════════╪════════╪═════════════════════════════════════════════╪══════════════╪══════════╪═════════════╪══════════╪══════════╪════════════╪═══════════╡
│ 457    ┆ 497    ┆ Patient controlled analgesia (PCA) [Inject] ┆ null         ┆ carevue  ┆ chartevents ┆ null     ┆ null     ┆ null       ┆ null      │
│ 458    ┆ 498    ┆ PCA Lockout (Min)                           ┆ null         ┆ carevue  ┆ chartevents ┆ null     ┆ null     ┆ null       ┆ null      │
│ 459    ┆ 499    ┆ PCA Medication                              ┆ null         ┆ carevue  ┆ chartevents ┆ null     ┆ null     ┆ null       ┆ null      │
│ 460    ┆ 500    ┆ PCA Total Dose                              ┆ null         ┆ carevue  ┆ chartevents ┆ null     ┆ null     ┆ null       ┆ null      │
│ 461    ┆ 501    ┆ PCV Exh Vt (Obser)                          ┆ null         ┆ carevue  ┆ chartevents ┆ null     ┆ null     ┆ null       ┆ null      │
└────────┴────────┴─────────────────────────────────────────────┴──────────────┴──────────┴─────────────┴──────────┴──────────┴────────────┴───────────┘

```

## 🔑 关键字段分析

- **唯一项目类型 (ITEMID)**: 12,487

**最常见的 ITEMID (样本中)**:

  - 134: 1 次
  - 268: 1 次
  - 225336: 1 次
  - 45630: 1 次
  - 41688: 1 次

## 📊 数值型字段统计摘要

```
shape: (9, 3)
┌────────────┬───────────────────┬───────────────────┐
│ statistic  ┆ ROW_ID            ┆ ITEMID            │
│ ---        ┆ ---               ┆ ---               │
│ str        ┆ f64               ┆ f64               │
╞════════════╪═══════════════════╪═══════════════════╡
│ count      ┆ 10000             ┆ 10000             │
│ null_count ┆ 0                 ┆ 0                 │
│ mean       ┆ 6216.3131         ┆ 42061.0034        │
│ std        ┆ 4351.906730352496 ┆ 64851.45883249858 │
│ min        ┆ 1                 ┆ 1                 │
│ 25%        ┆ 2501              ┆ 3595              │
│ 50%        ┆ 5001              ┆ 8539              │
│ 75%        ┆ 9762              ┆ 44700             │
│ max        ┆ 15661             ┆ 228647            │
└────────────┴───────────────────┴───────────────────┘

```

