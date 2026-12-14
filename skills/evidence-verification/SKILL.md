---
name: evidence-verification
description: 检查事实所属主体、首次披露日期、字段语义和来源冲突。
version: "0.1"
---

# 证据核验

依据[证据规则](../../rules/evidence-rules.md)逐条比对名称、注册号和司法辖区。区分原始披露和转述。冲突时先对齐期间、单位、审计范围和主体，再比较原文。保留无法解决的冲突并降低置信度。

历史回测只纳入主体匹配、原文支持且基准日当日或之前可得的证据。记录实际检索日。下例因公开日未知而排除。

```json
{"evidence_id":"E001","entity_name":"示例企业","claim":"登记成立","source_type":"registry","source_url":null,"event_date":"2022-11-30","reporting_period":null,"publication_date":null,"retrieval_date":null,"assessment_date":"2025-04-30","entity_matched":true,"temporal_status":"unverified","verification_status":"partial","eligible_for_assessment":false}
```
