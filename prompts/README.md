# 投研分析流程提示词

本目录保存单股深度投研报告的阶段化提示词。默认流程是：

0. `00_source_plan.md`：制定来源计划，列出财报、公告、IR、行情、同业和行业来源。
1. `01_fact_pack.md`：建立事实包，只收集事实和来源，不写投资结论。
2. `02_driver_chain.md`：生成利润、估值、资产负债表和业务变化的驱动链。
3. `03_investment_hypothesis.md`：形成投资假设、关键分歧、路径推演和跟踪变量。
4. `03_5_gap_fill.md`：根据缺口补 IR、同业估值、历史分位、融资细节和外部行业数据。
5. `04_report_writer.md`：按报告模板成稿。
6. `05_fact_check_review.md`：以审稿人身份复核数字、证据和逻辑。

使用方式：

```text
请读取 AGENTS.md，并先使用 prompts/00_source_plan.md，为 {{股票代码}} {{公司名}} 制定来源计划。
```

完成每一步后，把输出保存到 `data/processed/` 或 `reports/`，再进入下一步。
