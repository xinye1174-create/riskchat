---
name: buyer-due-diligence
description: 出口商询问海外买方是否可靠、能否赊销或要求审阅交易材料时使用。
version: "0.1"
---

# 买方尽调主流程

目标是评估买方身份、经营与付款能力，解释本次交易可能如何造成损失，并给出可核验的放行条件。

## 输入与执行顺序

1. 至少取得买方名称或可识别编号。提取国家、注册号、金额、币种、产品、付款与交货条件、批次、合作记录、保险、担保和附件。缺失项标为未知。
2. 确认评估日和范围。历史回测按指定日期筛选证据，现时调查注明检索日期。全过程应用[全局规则](../../rules/global-rules.md)。
3. [识别主体](../entity-identification/SKILL.md)。候选主体无法区分时暂停企业判断，先追问注册号或地址。
4. [调查企业](../company-investigation/SKILL.md)，再[核验证据](../evidence-verification/SKILL.md)。缺少原文时记录限制。
5. [分析交易](../transaction-analysis/SKILL.md)，将已知条款、计算和情景分开。信息不足可给条件性初评。
6. [评估风险](../risk-assessment/SKILL.md)，分别回答能否合作、当前条件能否出运。
7. [生成报告](../report-generation/SKILL.md)，逐条执行[输出校验](../../rules/validation-rules.md)。无法修正的结论降级为待核实，说明人工复核事项。
