# D_ICD_DIAGNOSES 表分析报告

生成时间: 2026-01-15 01:12:54

---

## 📝 表说明

[字典表] ICD-9 诊断字典（诊断码含义）

## 📁 文件信息

- **文件路径**: `/mnt/storage_wzh2/mimic-iii_v1.4.0/D_ICD_DIAGNOSES.csv`
- **文件大小**: 0.00 GB

## 🔍 数据加载

## 📈 基本信息

- **总行数**: 14,567
- **总列数**: 4
- **样本行数**: 10000

- **总列数**: 4
- **样本行数**: 10000

## 📋 列信息

| 列名 | 数据类型 | 样本唯一值 | 缺失值 |
|------|----------|------------|--------|
| ROW_ID | Int64 | 10000 | 0/10000 |
| ICD9_CODE | String | 10000 | 0/10000 |
| SHORT_TITLE | String | 9785 | 0/10000 |
| LONG_TITLE | String | 9998 | 0/10000 |

## � 列说明

- **ROW_ID**: 表中的行标识符，每行的唯一整数
- **ICD9_CODE**: ICD-9诊断代码
- **SHORT_TITLE**: 诊断的简短标题/描述
- **LONG_TITLE**: 诊断的完整标题/描述

## �📄 数据样例（前 5 行）

```
shape: (5, 4)
┌────────┬───────────┬──────────────────────────┬─────────────────────────────────────────────────────┐
│ ROW_ID ┆ ICD9_CODE ┆ SHORT_TITLE              ┆ LONG_TITLE                                          │
│ ---    ┆ ---       ┆ ---                      ┆ ---                                                 │
│ i64    ┆ str       ┆ str                      ┆ str                                                 │
╞════════╪═══════════╪══════════════════════════╪═════════════════════════════════════════════════════╡
│ 174    ┆ 01166     ┆ TB pneumonia-oth test    ┆ Tuberculous pneumonia [any form], tubercle bacilli… │
│ 175    ┆ 01170     ┆ TB pneumothorax-unspec   ┆ Tuberculous pneumothorax, unspecified               │
│ 176    ┆ 01171     ┆ TB pneumothorax-no exam  ┆ Tuberculous pneumothorax, bacteriological or histo… │
│ 177    ┆ 01172     ┆ TB pneumothorx-exam unkn ┆ Tuberculous pneumothorax, bacteriological or histo… │
│ 178    ┆ 01173     ┆ TB pneumothorax-micro dx ┆ Tuberculous pneumothorax, tubercle bacilli found (… │
└────────┴───────────┴──────────────────────────┴─────────────────────────────────────────────────────┘

```

## 🔑 关键字段分析

- **唯一ICD-9编码数**: 14,567

**最常见的 ICD9_CODE (样本中)**:

  - 85319: 1 次
  - 44281: 1 次
  - 0054: 1 次
  - 77984: 1 次
  - 20532: 1 次

## 📊 数值型字段统计摘要

```
shape: (9, 2)
┌────────────┬────────────────────┐
│ statistic  ┆ ROW_ID             │
│ ---        ┆ ---                │
│ str        ┆ f64                │
╞════════════╪════════════════════╡
│ count      ┆ 10000              │
│ null_count ┆ 0                  │
│ mean       ┆ 5200.8033          │
│ std        ┆ 3287.3750829351216 │
│ min        ┆ 1                  │
│ 25%        ┆ 2501               │
│ 50%        ┆ 5001               │
│ 75%        ┆ 7500               │
│ max        ┆ 14052              │
└────────────┴────────────────────┘

```

