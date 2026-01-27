# ADMISSIONS 表分析报告

生成时间: 2026-01-15 01:12:01

---

## 📝 表说明

[核心表] 住院记录（入院出院时间、诊断、保险等）

## 📁 文件信息

- **文件路径**: `/mnt/storage_wzh2/mimic-iii_v1.4.0/ADMISSIONS.csv`
- **文件大小**: 0.01 GB

## 🔍 数据加载

## 📈 基本信息

- **总行数**: 58,976
- **总列数**: 19
- **样本行数**: 10000

- **总列数**: 19
- **样本行数**: 10000

## 📋 列信息

| 列名 | 数据类型 | 样本唯一值 | 缺失值 |
|------|----------|------------|--------|
| ROW_ID | Int64 | 10000 | 0/10000 |
| SUBJECT_ID | Int64 | 7736 | 0/10000 |
| HADM_ID | Int64 | 10000 | 0/10000 |
| ADMITTIME | String | 9995 | 0/10000 |
| DISCHTIME | String | 9990 | 0/10000 |
| DEATHTIME | String | 987 | 9011/10000 |
| ADMISSION_TYPE | String | 4 | 0/10000 |
| ADMISSION_LOCATION | String | 8 | 0/10000 |
| DISCHARGE_LOCATION | String | 14 | 0/10000 |
| INSURANCE | String | 5 | 0/10000 |
| LANGUAGE | String | 35 | 7288/10000 |
| RELIGION | String | 20 | 142/10000 |
| MARITAL_STATUS | String | 7 | 2477/10000 |
| ETHNICITY | String | 30 | 0/10000 |
| EDREGTIME | String | 4569 | 5431/10000 |
| EDOUTTIME | String | 4570 | 5431/10000 |
| DIAGNOSIS | String | 3486 | 7/10000 |
| HOSPITAL_EXPIRE_FLAG | Int64 | 2 | 0/10000 |
| HAS_CHARTEVENTS_DATA | Int64 | 2 | 0/10000 |

## 📊 列说明

- **ROW_ID**: 表中的行标识符，每行的唯一整数
- **SUBJECT_ID**: 患者的唯一标识符
- **HADM_ID**: 住院记录的唯一标识符（Hospital Admission ID）
- **ADMITTIME**: 入院时间
- **DISCHTIME**: 出院时间
- **DEATHTIME**: 死亡时间（如果患者在住院期间死亡）
- **ADMISSION_TYPE**: 入院类型（EMERGENCY = 急诊，ELECTIVE = 择期，NEWBORN = 新生儿，URGENT = 紧急）
- **ADMISSION_LOCATION**: 入院来源位置（如急诊室、门诊转入、其他医院转入等）
- **DISCHARGE_LOCATION**: 出院去向（如家、康复中心、死亡等）
- **INSURANCE**: 保险类型（Medicare、Medicaid、Private、Self Pay等）
- **LANGUAGE**: 患者的首选语言
- **RELIGION**: 患者的宗教信仰
- **MARITAL_STATUS**: 婚姻状况（SINGLE = 单身，MARRIED = 已婚，DIVORCED = 离异等）
- **ETHNICITY**: 患者的种族/民族
- **EDREGTIME**: 急诊科登记时间
- **EDOUTTIME**: 急诊科离开时间
- **DIAGNOSIS**: 入院诊断（自由文本）
- **HOSPITAL_EXPIRE_FLAG**: 住院期间死亡标志（0 = 存活，1 = 死亡）
- **HAS_CHARTEVENTS_DATA**: 是否有图表事件数据（0 = 无，1 = 有）

## 📄 数据样例（前 5 行）

```
shape: (5, 19)
┌────────┬──────────┬─────────┬──────────┬──────────┬──────────┬──────────┬──────────┬──────────┬──────────┬──────────┬──────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┐
│ ROW_ID ┆ SUBJECT_ ┆ HADM_ID ┆ ADMITTIM ┆ DISCHTIM ┆ DEATHTIM ┆ ADMISSIO ┆ ADMISSIO ┆ DISCHARG ┆ INSURANC ┆ LANGUAGE ┆ RELIGION ┆ MARITAL ┆ ETHNICI ┆ EDREGTI ┆ EDOUTTI ┆ DIAGNOS ┆ HOSPITA ┆ HAS_CHA │
│ ---    ┆ ID       ┆ ---     ┆ E        ┆ E        ┆ E        ┆ N_TYPE   ┆ N_LOCATI ┆ E_LOCATI ┆ E        ┆ ---      ┆ ---      ┆ _STATUS ┆ TY      ┆ ME      ┆ ME      ┆ IS      ┆ L_EXPIR ┆ RTEVENT │
│ i64    ┆ ---      ┆ i64     ┆ ---      ┆ ---      ┆ ---      ┆ ---      ┆ ON       ┆ ON       ┆ ---      ┆ str      ┆ str      ┆ ---     ┆ ---     ┆ ---     ┆ ---     ┆ ---     ┆ E_FLAG  ┆ S_DATA  │
│        ┆ i64      ┆         ┆ str      ┆ str      ┆ str      ┆ str      ┆ ---      ┆ ---      ┆ str      ┆          ┆          ┆ str     ┆ str     ┆ str     ┆ str     ┆ str     ┆ ---     ┆ ---     │
│        ┆          ┆         ┆          ┆          ┆          ┆          ┆ str      ┆ str      ┆          ┆          ┆          ┆         ┆         ┆         ┆         ┆         ┆ i64     ┆ i64     │
╞════════╪══════════╪═════════╪══════════╪══════════╪══════════╪══════════╪══════════╪══════════╪══════════╪══════════╪══════════╪═════════╪═════════╪═════════╪═════════╪═════════╪═════════╪═════════╡
│ 21     ┆ 22       ┆ 165315  ┆ 2196-04- ┆ 2196-04- ┆ null     ┆ EMERGENC ┆ EMERGENC ┆ DISC-TRA ┆ Private  ┆ null     ┆ UNOBTAIN ┆ MARRIED ┆ WHITE   ┆ 2196-04 ┆ 2196-04 ┆ BENZODI ┆ 0       ┆ 1       │
│        ┆          ┆         ┆ 09       ┆ 10       ┆          ┆ Y        ┆ Y ROOM   ┆ N CANCER ┆          ┆          ┆ ABLE     ┆         ┆         ┆ -09 10: ┆ -09 13: ┆ AZEPINE ┆         ┆         │
│        ┆          ┆         ┆ 12:26:00 ┆ 15:54:00 ┆          ┆          ┆ ADMIT    ┆ /CHLDRN  ┆          ┆          ┆          ┆         ┆         ┆ 06:00   ┆ 24:00   ┆ OVERDOS ┆         ┆         │
│        ┆          ┆         ┆          ┆          ┆          ┆          ┆          ┆ H        ┆          ┆          ┆          ┆         ┆         ┆         ┆         ┆ E       ┆         ┆         │
│ 22     ┆ 23       ┆ 152223  ┆ 2153-09- ┆ 2153-09- ┆ null     ┆ ELECTIVE ┆ PHYS REF ┆ HOME     ┆ Medicare ┆ null     ┆ CATHOLIC ┆ MARRIED ┆ WHITE   ┆ null    ┆ null    ┆ CORONAR ┆ 0       ┆ 1       │
│        ┆          ┆         ┆ 03       ┆ 08       ┆          ┆          ┆ ERRAL/NO ┆ HEALTH   ┆          ┆          ┆          ┆         ┆         ┆         ┆         ┆ Y       ┆         ┆         │
│        ┆          ┆         ┆ 07:15:00 ┆ 19:10:00 ┆          ┆          ┆ RMAL     ┆ CARE     ┆          ┆          ┆          ┆         ┆         ┆         ┆         ┆ ARTERY  ┆         ┆         │
│        ┆          ┆         ┆          ┆          ┆          ┆          ┆ DELI     ┆          ┆          ┆          ┆          ┆         ┆         ┆         ┆         ┆ DISEASE ┆         ┆         │
│        ┆          ┆         ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆         ┆         ┆         ┆         ┆ \CORONA ┆         ┆         │
│        ┆          ┆         ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆         ┆         ┆         ┆         ┆ RY      ┆         ┆         │
│        ┆          ┆         ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆         ┆         ┆         ┆         ┆ ARTERY  ┆         ┆         │
│        ┆          ┆         ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆         ┆         ┆         ┆         ┆ BYPASS  ┆         ┆         │
│        ┆          ┆         ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆         ┆         ┆         ┆         ┆ GRA…    ┆         ┆         │
│ 23     ┆ 23       ┆ 124321  ┆ 2157-10- ┆ 2157-10- ┆ null     ┆ EMERGENC ┆ TRANSFER ┆ HOME     ┆ Medicare ┆ ENGL     ┆ CATHOLIC ┆ MARRIED ┆ WHITE   ┆ null    ┆ null    ┆ BRAIN   ┆ 0       ┆ 1       │
│        ┆          ┆         ┆ 18       ┆ 25       ┆          ┆ Y        ┆ FROM HOS ┆ HEALTH   ┆          ┆          ┆          ┆         ┆         ┆         ┆         ┆ MASS    ┆         ┆         │
│        ┆          ┆         ┆ 19:34:00 ┆ 14:00:00 ┆          ┆          ┆ P/EXTRAM ┆ CARE     ┆          ┆          ┆          ┆         ┆         ┆         ┆         ┆         ┆         ┆         │
│ 24     ┆ 24       ┆ 161859  ┆ 2139-06- ┆ 2139-06- ┆ null     ┆ EMERGENC ┆ TRANSFER ┆ HOME     ┆ Private  ┆ null     ┆ PROTESTA ┆ SINGLE  ┆ WHITE   ┆ null    ┆ null    ┆ INTERIO ┆ 0       ┆ 1       │
│        ┆          ┆         ┆ 06       ┆ 09       ┆          ┆ Y        ┆ FROM HOS ┆          ┆          ┆          ┆ NT       ┆         ┆         ┆         ┆         ┆ R MYOCA ┆         ┆         │
│        ┆          ┆         ┆ 16:14:00 ┆ 12:48:00 ┆          ┆          ┆ P/EXTRAM ┆          ┆          ┆          ┆ QUAKER   ┆         ┆         ┆         ┆         ┆ RDIAL   ┆         ┆         │
│        ┆          ┆         ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆         ┆         ┆         ┆         ┆ INFARCT ┆         ┆         │
│        ┆          ┆         ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆         ┆         ┆         ┆         ┆ ION     ┆         ┆         │
│ 25     ┆ 25       ┆ 129635  ┆ 2160-11- ┆ 2160-11- ┆ null     ┆ EMERGENC ┆ EMERGENC ┆ HOME     ┆ Private  ┆ null     ┆ UNOBTAIN ┆ MARRIED ┆ WHITE   ┆ 2160-11 ┆ 2160-11 ┆ ACUTE   ┆ 0       ┆ 1       │
│        ┆          ┆         ┆ 02       ┆ 05       ┆          ┆ Y        ┆ Y ROOM   ┆          ┆          ┆          ┆ ABLE     ┆         ┆         ┆ -02 01: ┆ -02 04: ┆ CORONAR ┆         ┆         │
│        ┆          ┆         ┆ 02:06:00 ┆ 14:55:00 ┆          ┆          ┆ ADMIT    ┆          ┆          ┆          ┆          ┆         ┆         ┆ 01:00   ┆ 27:00   ┆ Y SYNDR ┆         ┆         │
│        ┆          ┆         ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆          ┆         ┆         ┆         ┆         ┆ OME     ┆         ┆         │
└────────┴──────────┴─────────┴──────────┴──────────┴──────────┴──────────┴──────────┴──────────┴──────────┴──────────┴──────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┘

```

## 🔑 关键字段分析

- **唯一患者数 (SUBJECT_ID)**: 46,520
- **唯一住院次数 (HADM_ID)**: 58,976

## 📊 数值型字段统计摘要

```
shape: (9, 6)
┌────────────┬──────────────┬──────────────┬──────────────┬──────────────┬──────────────┐
│ statistic  ┆ ROW_ID       ┆ SUBJECT_ID   ┆ HADM_ID      ┆ HOSPITAL_EXP ┆ HAS_CHARTEVE │
│ ---        ┆ ---          ┆ ---          ┆ ---          ┆ IRE_FLAG     ┆ NTS_DATA     │
│ str        ┆ f64          ┆ f64          ┆ f64          ┆ ---          ┆ ---          │
│            ┆              ┆              ┆              ┆ f64          ┆ f64          │
╞════════════╪══════════════╪══════════════╪══════════════╪══════════════╪══════════════╡
│ count      ┆ 10000        ┆ 10000        ┆ 10000        ┆ 10000        ┆ 10000        │
│ null_count ┆ 0            ┆ 0            ┆ 0            ┆ 0            ┆ 0            │
│ mean       ┆ 5204.5897    ┆ 4274.7309    ┆ 149793.2717  ┆ 0.0989       ┆ 0.97         │
│ std        ┆ 3225.2560248 ┆ 2637.9756912 ┆ 28815.101140 ┆ 0.2985426314 ┆ 0.1705957510 │
│            ┆ 75623        ┆ 185408       ┆ 0316         ┆ 117919       ┆ 931298       │
│ min        ┆ 1            ┆ 2            ┆ 100006       ┆ 0            ┆ 0            │
│ 25%        ┆ 2501         ┆ 2069         ┆ 124680       ┆ 0            ┆ 1            │
│ 50%        ┆ 5001         ┆ 4115         ┆ 149733       ┆ 0            ┆ 1            │
│ 75%        ┆ 7500         ┆ 6143         ┆ 174661       ┆ 0            ┆ 1            │
│ max        ┆ 12749        ┆ 10427        ┆ 199986       ┆ 1            ┆ 1            │
└────────────┴──────────────┴──────────────┴──────────────┴──────────────┴──────────────┘

```

## ⏰ 时间字段分析

### ADMITTIME

- **缺失值**: 0/10000
- **样例值**: 2196-04-09 12:26:00, 2153-09-03 07:15:00, 2157-10-18 19:34:00

### DISCHTIME

- **缺失值**: 0/10000
- **样例值**: 2196-04-10 15:54:00, 2153-09-08 19:10:00, 2157-10-25 14:00:00

### DEATHTIME

- **缺失值**: 9011/10000
- **样例值**: 2108-08-30 15:00:00, 2104-01-08 10:30:00, 2119-02-03 01:35:00

### EDREGTIME

- **缺失值**: 5431/10000
- **样例值**: 2196-04-09 10:06:00, 2160-11-02 01:01:00, 2116-12-23 14:42:00

### EDOUTTIME

- **缺失值**: 5431/10000
- **样例值**: 2196-04-09 13:24:00, 2160-11-02 04:27:00, 2116-12-23 23:41:00

