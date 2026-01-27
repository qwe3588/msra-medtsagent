# D_CPT 表分析报告

生成时间: 2026-01-15 01:12:51

---

## 📝 表说明

[字典表] CPT 编码字典（CPT 码含义）

## 📁 文件信息

- **文件路径**: `/mnt/storage_wzh2/mimic-iii_v1.4.0/D_CPT.csv`
- **文件大小**: 0.00 GB

## 🔍 数据加载

## 📈 基本信息

- **总行数**: 134
- **总列数**: 9
- **样本行数**: 134

- **总列数**: 9
- **样本行数**: 134

## 📋 列信息

| 列名 | 数据类型 | 样本唯一值 | 缺失值 |
|------|----------|------------|--------|
| ROW_ID | Int64 | 134 | 0/134 |
| CATEGORY | Int64 | 3 | 0/134 |
| SECTIONRANGE | String | 9 | 0/134 |
| SECTIONHEADER | String | 8 | 0/134 |
| SUBSECTIONRANGE | String | 134 | 0/134 |
| SUBSECTIONHEADER | String | 132 | 0/134 |
| CODESUFFIX | String | 3 | 123/134 |
| MINCODEINSUBSECTION | Int64 | 133 | 0/134 |
| MAXCODEINSUBSECTION | Int64 | 134 | 0/134 |

## � 列说明

- **ROW_ID**: 表中的行标识符，每行的唯一整数
- **CATEGORY**: CPT类别（1 = Evaluation and Management评估与管理，2 = Anesthesia麻醉，3 = Surgery外科等）
- **SECTIONRANGE**: 节代码范围
- **SECTIONHEADER**: 节标题
- **SUBSECTIONRANGE**: 子节代码范围
- **SUBSECTIONHEADER**: 子节标题
- **CODESUFFIX**: 代码后缀
- **MINCODEINSUBSECTION**: 子节中的最小代码
- **MAXCODEINSUBSECTION**: 子节中的最大代码

## �📄 数据样例（前 5 行）

```
shape: (5, 9)
┌────────┬──────────┬──────────────┬───────────────────────────┬─────────────────┬───────────────────────────────────────────────────┬────────────┬─────────────────────┬─────────────────────┐
│ ROW_ID ┆ CATEGORY ┆ SECTIONRANGE ┆ SECTIONHEADER             ┆ SUBSECTIONRANGE ┆ SUBSECTIONHEADER                                  ┆ CODESUFFIX ┆ MINCODEINSUBSECTION ┆ MAXCODEINSUBSECTION │
│ ---    ┆ ---      ┆ ---          ┆ ---                       ┆ ---             ┆ ---                                               ┆ ---        ┆ ---                 ┆ ---                 │
│ i64    ┆ i64      ┆ str          ┆ str                       ┆ str             ┆ str                                               ┆ str        ┆ i64                 ┆ i64                 │
╞════════╪══════════╪══════════════╪═══════════════════════════╪═════════════════╪═══════════════════════════════════════════════════╪════════════╪═════════════════════╪═════════════════════╡
│ 1      ┆ 1        ┆ 99201-99499  ┆ Evaluation and management ┆ 99201-99216     ┆ Office/other outpatient services                  ┆ null       ┆ 99201               ┆ 99216               │
│ 2      ┆ 1        ┆ 99201-99499  ┆ Evaluation and management ┆ 99217-99220     ┆ Hospital observation services                     ┆ null       ┆ 99217               ┆ 99220               │
│ 3      ┆ 1        ┆ 99201-99499  ┆ Evaluation and management ┆ 99221-99239     ┆ Hospital inpatient services                       ┆ null       ┆ 99221               ┆ 99239               │
│ 4      ┆ 1        ┆ 99201-99499  ┆ Evaluation and management ┆ 99241-99255     ┆ Consultations                                     ┆ null       ┆ 99241               ┆ 99255               │
│ 5      ┆ 1        ┆ 99201-99499  ┆ Evaluation and management ┆ 99261-99263     ┆ Follow-up inpatient consultations (deleted codes) ┆ null       ┆ 99261               ┆ 99263               │
└────────┴──────────┴──────────────┴───────────────────────────┴─────────────────┴───────────────────────────────────────────────────┴────────────┴─────────────────────┴─────────────────────┘

```

## 🔑 关键字段分析

## 📊 数值型字段统计摘要

```
shape: (9, 5)
┌────────────┬──────────────────┬──────────────────┬──────────────────┬─────────────────┐
│ statistic  ┆ ROW_ID           ┆ CATEGORY         ┆ MINCODEINSUBSECT ┆ MAXCODEINSUBSEC │
│ ---        ┆ ---              ┆ ---              ┆ ION              ┆ TION            │
│ str        ┆ f64              ┆ f64              ┆ ---              ┆ ---             │
│            ┆                  ┆                  ┆ f64              ┆ f64             │
╞════════════╪══════════════════╪══════════════════╪══════════════════╪═════════════════╡
│ count      ┆ 134              ┆ 134              ┆ 134              ┆ 134             │
│ null_count ┆ 0                ┆ 0                ┆ 0                ┆ 0               │
│ mean       ┆ 67.5             ┆ 1.09701492537313 ┆ 65792.4029850746 ┆ 66403.567164179 │
│            ┆                  ┆ 43               ┆ 3                ┆ 1               │
│ std        ┆ 38.8265373166343 ┆ 0.34400128923247 ┆ 39157.1877535748 ┆ 38905.125915526 │
│            ┆ 5                ┆ 28               ┆ 6                ┆ 53              │
│ min        ┆ 1                ┆ 1                ┆ 1                ┆ 15              │
│ 25%        ┆ 34               ┆ 1                ┆ 30000            ┆ 32999           │
│ 50%        ┆ 68               ┆ 1                ┆ 88000            ┆ 88099           │
│ 75%        ┆ 101              ┆ 1                ┆ 98960            ┆ 98962           │
│ max        ┆ 134              ┆ 3                ┆ 99605            ┆ 99607           │
└────────────┴──────────────────┴──────────────────┴──────────────────┴─────────────────┘

```

