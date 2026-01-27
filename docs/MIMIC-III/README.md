# MIMIC-III 数据表详细分析报告

本目录包含了 MIMIC-III 数据集中各个表的详细分析报告。

## 📊 报告内容

每个 Markdown 文件包含以下分析内容：

### 基本信息
- 表的分类和说明
- 文件路径和大小
- 总行数、列数和样本信息

### 列信息
- 每列的数据类型
- 唯一值数量
- 缺失值统计

### 数据样例
- 前几行数据的展示
- 便于快速了解数据格式

### 关键字段分析
- 患者ID、住院ID、ICU ID 等关键字段的唯一值统计
- 最常见的编码或项目类型（Top 5）
- 性别分布等人口统计学信息

### 数值型字段统计
- 均值、标准差、最小值、最大值
- 四分位数分布

### 时间字段分析
- 时间字段的缺失值情况
- 样例时间值
- 时间格式展示

## 🗂️ 表分类

### 核心表
- `PATIENTS.md` - 患者基本信息
- `ADMISSIONS.md` - 住院记录
- `ICUSTAYS.md` - ICU 入住记录
- `TRANSFERS.md` - 患者转移记录

### 临床事件表
- `CHARTEVENTS.md` - 图表事件（生命体征等）
- `LABEVENTS.md` - 实验室检验结果
- `INPUTEVENTS_CV.md` / `INPUTEVENTS_MV.md` - 输入事件
- `OUTPUTEVENTS.md` - 输出事件
- `PROCEDUREEVENTS_MV.md` - 手术事件
- `MICROBIOLOGYEVENTS.md` - 微生物检验
- `NOTEEVENTS.md` - 临床笔记
- `DATETIMEEVENTS.md` - 日期时间事件

### 诊断与编码表
- `DIAGNOSES_ICD.md` - ICD-9 诊断编码
- `PROCEDURES_ICD.md` - ICD-9 手术编码
- `DRGCODES.md` - DRG 诊断相关组编码
- `CPTEVENTS.md` - CPT 计费编码

### 药物表
- `PRESCRIPTIONS.md` - 处方用药

### 字典表
- `D_ITEMS.md` - 项目字典
- `D_LABITEMS.md` - 检验项字典
- `D_ICD_DIAGNOSES.md` - ICD-9 诊断字典
- `D_ICD_PROCEDURES.md` - ICD-9 手术字典
- `D_CPT.md` - CPT 编码字典

### 其他表
- `SERVICES.md` - 服务记录
- `CALLOUT.md` - 出院请求
- `CAREGIVERS.md` - 护理人员信息

## 📝 生成说明

这些报告由 `check_data_detail.py` 脚本自动生成，分析了每个表的结构、内容和统计特征。

报告生成时间和数据样本大小可能因运行参数而异。

## ⚠️ 注意事项

- 某些大型表（如 CHARTEVENTS）可能因数据量巨大而导致分析时间较长或遇到 I/O 错误
- 报告中的统计信息基于样本数据，可能与全表统计略有差异
- 时间字段显示的样例值可能包含 MIMIC-III 特有的日期偏移处理
