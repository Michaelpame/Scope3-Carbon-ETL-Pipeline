# Scope 3 Carbon ETL Pipeline | 基于 Python 的供应链碳排放自动化核算流水线

### 1. 业务痛点 (Business Pain Point)
在 ESG 合规审计（如 ISSB, SGX 披露要求）中，企业面临最严峻的挑战是 Scope 3（上下游价值链）数据的高度非标准化。传统咨询服务高度依赖人工 Excel 处理数以十万计的供应商发票与物流单据，存在**单位混乱、关键数据缺失、极易出错且无法提供不可篡改审计追踪（Audit Trail）**的致命缺陷。

### 2. 解决方案与核心杠杆 (Core Solution & Leverage)
本项目基于 GHG Protocol (温室气体核算体系) 标准，利用 Python (Pandas/NumPy) 构建全自动化的 ETL（提取、转换、加载）流水线，专为解决海量、异构的供应链运输数据而设计。
* **时间杠杆：** 将传统需要 3-5 个工作日的杂乱数据清洗与核对工作，压缩至毫秒级的自动化脚本运行。
* **审计杠杆：** 彻底抛弃 Excel 黑盒计算，所有数据清洗（如单位归一化、中位数插补缺失值）与转换逻辑均通过代码锁定，自动生成合规日志，确保 100% 的可追溯性与第三方审计合规。

### 3. 核心计算逻辑 (Methodology)
采用基于距离的碳排放计算法 (Distance-based Method)：
$E_{CO_2} = \sum (W_i \times D_i \times F_m)$
*(注：W_i 为归一化后的货物重量，D_i 为运输距离，F_m 为匹配不同运输载具的特定碳排放因子)*

### 4. 自动化处理流 (Data Pipeline Flow)
* **Phase 1 (Ingestion):** 批量读取异构原始数据集（兼容含错别字、单位不统一的混乱物流底稿）。
* **Phase 2 (Normalization):** 自动化单位转换（如 Lbs, pound 无缝转换为吨 Tonne），非结构化文本的正则清洗。
* **Phase 3 (Imputation):** 针对缺失运输距离的订单，执行符合审计要求的基线估算（统计学中位数插补）。
* **Phase 4 (Calculation & Export):** 自动匹配 GHG 排放因子，输出结构化的碳排放清单表（CSV）与完整清洗日志（TXT）。