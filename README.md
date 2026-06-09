# Sales Performance and Discount Strategy Analysis for Consumer Goods

## Executive Summary

This project analyzes 2014 sales data for a consumer goods company that sells multiple products across countries, customer segments, and discount bands. The goal is to understand which products and customer groups drive sales and profit, and how discount levels affect profitability.

The Tableau dashboard solution turns the cleaned 2014 financial sample data into three business views: sales and profitability overview, profitability analysis, and discount strategy analysis.

Key 2014 results:

| Metric | Value |
| --- | ---: |
| Total Sales | $92.31M |
| Total Profit | $13.02M |
| Units Sold | 861,132 |
| Overall Profit Margin | 14.10% |
| Total Discounts | $7.06M |
| Discount Rate | 7.10% |

Main findings:

- **Paseo** was the top sales product, contributing **$27.10M** in sales, or **29.35%** of total sales.
- **Government** was the largest profit segment, generating **$8.50M** in profit.
- **Enterprise** was the only loss-making segment, with **-$0.42M** profit.
- **High Discount** orders had a much lower profit margin at **9.56%**, compared with **17.37%** for Low Discount orders.
- **Low Discount** had the best discount efficiency, with about **$6.59 profit per $1 discount**.
- **Carretera** was the most discount-sensitive product, with profit margin dropping from **28.78%** with no discount to **5.03%** under High Discount.

Based on these findings, the business should keep investing in strong products such as Paseo, protect profitable segments such as Government, review the Enterprise segment, and avoid using high discounts too broadly.

## Business Problem

The company needs to understand whether sales growth is also creating profit. High sales volume does not always mean strong business performance, especially when discounts are high or certain customer segments are unprofitable.

This project focuses on several practical business questions:

- Which products contribute the most sales?
- Which customer segments contribute the most profit?
- Which segments or products need attention because of weak profitability?
- How do different discount levels affect profit margin?
- Which products are most sensitive to high discounts?

These questions matter because sales teams and managers need to make decisions about product focus, discount control, and customer segment strategy.

## Methodology

- Reviewed the raw dataset: **700 rows**, covering **2013-09 to 2014-12**.
- Used the cleaned analysis dataset: **525 rows**, focused on **2014**.
- Checked key fields: Segment, Country, Product, Discount Band, Units Sold, Gross Sales, Discounts, Sales, COGS, Profit, Date, Month, and Year.
- Built Tableau dashboards to analyze:
  - sales and profit KPIs
  - product contribution
  - country performance
  - customer segment performance
  - monthly sales and profit margin
  - discount impact and product margin sensitivity
- Created calculated metrics:
  - Profit Margin = Profit / Sales
  - Discount Rate = Discounts / Gross Sales
  - Profit per Discount Dollar = Profit / Discounts
  - Sales Contribution %
  - Cumulative Sales Contribution %
  - Profit Margin Drop between no discount and high discount

## Skills

- Excel data review and cleaning validation
- Tableau dashboard design
- KPI design
- Sales and profitability analysis
- Discount strategy analysis
- Product and customer segment analysis
- Business insight writing

## Results & Business Recommendations

### 1. Paseo is the main sales driver

Paseo generated **$27.10M** in sales, accounting for **29.35%** of total 2014 sales. It was the largest product by revenue and contributed **$3.70M** in profit.

**Business recommendation:** Keep Paseo as a key product for sales planning. Since it contributes a large share of revenue, the company should make sure inventory and sales support are stable for this product.

### 2. Government is the strongest profit segment

Government generated **$39.42M** in sales and **$8.50M** in profit, with a **21.57%** profit margin. It was the most important segment for profitability.

**Business recommendation:** Continue prioritizing Government customers because they bring both high sales and strong profit. The company can use this segment as a benchmark for profitable customer management.

### 3. Enterprise needs profitability review

Enterprise generated **$15.56M** in sales but had **-$0.42M** profit, with a **-2.7%** profit margin. It was the only segment with negative profit.

**Business recommendation:** Review Enterprise pricing, discount usage, and cost structure. The first goal should be to bring this segment back to breakeven before trying to grow its sales further.

### 4. High discounts reduce profit margin

High Discount orders generated **$27.82M** in sales but only **9.56%** profit margin. Low Discount orders had a stronger **17.37%** profit margin.

**Business recommendation:** Use High Discount more carefully. High discounts may help sales, but they can reduce profitability. Low Discount should be considered first when a promotion is needed.

### 5. Low Discount is the most efficient discount level

Low Discount generated about **$6.59 profit per $1 discount**, which was much higher than Medium or High Discount.

**Business recommendation:** Use Low Discount as the main discount strategy where possible. It appears to support sales while keeping profit margin healthier.

### 6. Carretera is highly sensitive to discounts

Carretera's profit margin dropped from **28.78%** with no discount to **5.03%** under High Discount. This was the largest margin drop among products.

**Business recommendation:** Avoid frequent High Discount promotions for Carretera. If discounts are needed, use lower discount levels or review the product's pricing and cost before promotion.

## Next Steps

- Review Enterprise transactions to understand why the segment is unprofitable.
- Set simple discount rules by product, especially for discount-sensitive products such as Carretera.
- Use Low Discount as the first option for future promotions.
- Monitor Paseo sales closely because it is the largest revenue product.
- Compare 2014 results with other years when more clean historical data is available.
- Add customer-level data in the future to identify which customers are driving profit or loss.

---

# 消费品销售表现与折扣策略分析

## 执行摘要

本项目基于 2014 年销售数据，分析一家消费品公司的产品销售表现、客户群体盈利能力、国家市场表现以及折扣对利润率的影响。项目目标是找出主要销售来源、主要利润来源，以及折扣策略中需要优化的地方。

Tableau 仪表盘将清洗后的 2014 年财务样本数据转化为三个业务视角：销售与盈利总览、盈利能力分析、折扣策略分析。

2014 年核心结果：

| 指标 | 数值 |
| --- | ---: |
| 净销售额 | $92.31M |
| 利润 | $13.02M |
| 销售数量 | 861,132 |
| 整体利润率 | 14.10% |
| 折扣金额 | $7.06M |
| 折扣率 | 7.10% |

主要发现：

- **Paseo** 是销售额最高的产品，贡献 **$27.10M**，占总销售额 **29.35%**。
- **Government** 是利润最高的客户群体，贡献 **$8.50M** 利润。
- **Enterprise** 是唯一亏损客户群体，利润为 **-$0.42M**。
- **High Discount** 订单利润率较低，只有 **9.56%**；Low Discount 订单利润率为 **17.37%**。
- **Low Discount** 折扣效率最高，每 $1 折扣约带来 **$6.59** 利润。
- **Carretera** 对折扣最敏感，无折扣利润率为 **28.78%**，高折扣下跌至 **5.03%**。

基于这些发现，公司应继续关注 Paseo 等核心产品，保护 Government 等高利润客户群体，复盘 Enterprise 亏损原因，并减少对高折扣的依赖。

## 业务问题

公司需要判断销售增长是否真正带来了利润。销售额高并不一定代表业务表现好，尤其是在折扣较高或部分客户群体亏损的情况下。

本项目主要回答以下业务问题：

- 哪些产品贡献了最多销售额？
- 哪些客户群体贡献了最多利润？
- 哪些客户群体或产品盈利能力较弱？
- 不同折扣等级对利润率有什么影响？
- 哪些产品对高折扣最敏感？

这些问题可以帮助销售和管理团队优化产品重点、折扣策略和客户群体管理。

## 方法论

- 检查原始数据：**700 行**，覆盖 **2013-09 至 2014-12**。
- 使用清洗后的分析数据：**525 行**，聚焦 **2014 年**。
- 核查关键字段：Segment、Country、Product、Discount Band、Units Sold、Gross Sales、Discounts、Sales、COGS、Profit、Date、Month、Year。
- 在 Tableau 中建立以下分析视图：
  - 销售与利润 KPI
  - 产品贡献
  - 国家表现
  - 客户群体表现
  - 月度销售与利润率
  - 折扣影响与产品利润率敏感度
- 创建计算指标：
  - Profit Margin = Profit / Sales
  - Discount Rate = Discounts / Gross Sales
  - Profit per Discount Dollar = Profit / Discounts
  - Sales Contribution %
  - Cumulative Sales Contribution %
  - 无折扣与高折扣之间的利润率下降

## 技能

- Excel 数据检查与清洗验证
- Tableau 仪表盘设计
- KPI 指标设计
- 销售与盈利能力分析
- 折扣策略分析
- 产品与客户群体分析
- 业务洞察撰写

## 结果与业务建议

### 1. Paseo 是主要销售驱动产品

Paseo 贡献 **$27.10M** 销售额，占 2014 年总销售额 **29.35%**，同时贡献 **$3.70M** 利润。

**业务建议：** 将 Paseo 作为重点产品继续支持，确保库存、销售资源和促销计划能够稳定配合。

### 2. Government 是最强利润客户群体

Government 贡献 **$39.42M** 销售额和 **$8.50M** 利润，利润率为 **21.57%**，是最重要的利润来源。

**业务建议：** 继续优先维护 Government 客户，因为该客户群体同时具备销售规模和盈利能力。

### 3. Enterprise 需要复盘盈利能力

Enterprise 贡献 **$15.56M** 销售额，但利润为 **-$0.42M**，利润率为 **-2.7%**，是唯一亏损客户群体。

**业务建议：** 检查 Enterprise 的定价、折扣使用和成本结构。短期目标应先让该客户群体回到盈亏平衡。

### 4. 高折扣会压缩利润率

High Discount 订单贡献 **$27.82M** 销售额，但利润率只有 **9.56%**。Low Discount 订单利润率更高，为 **17.37%**。

**业务建议：** 更谨慎地使用 High Discount。高折扣可能带来销售额，但也会降低盈利质量。

### 5. Low Discount 是更有效的折扣策略

Low Discount 每 $1 折扣约带来 **$6.59** 利润，明显高于 Medium 和 High Discount。

**业务建议：** 未来促销优先考虑 Low Discount，在促进销售的同时尽量保持利润率。

### 6. Carretera 对折扣最敏感

Carretera 无折扣利润率为 **28.78%**，高折扣下跌至 **5.03%**，是利润率下降最明显的产品。

**业务建议：** 避免频繁对 Carretera 使用 High Discount。如果需要促销，应优先使用低折扣，或先复盘该产品的定价和成本。

## 下一步

- 复盘 Enterprise 交易，找出该客户群体亏损的原因。
- 为不同产品设置简单的折扣规则，尤其关注 Carretera 等折扣敏感产品。
- 未来促销优先使用 Low Discount。
- 持续关注 Paseo 销售表现，因为它是最大收入来源。
- 如果后续有更多清洗后的历史数据，可以与 2014 年结果做同比分析。
- 后续可加入客户级别数据，识别具体盈利客户和亏损客户。