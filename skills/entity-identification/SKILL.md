---
name: entity-identification
description: 核实法律主体、关联关系和同名企业，识别合同主体错配。
version: "0.1"
---

# 主体识别

## 核查

- 保留原始名称，生成当地语言、曾用名、品牌名及法律后缀变体。先查注册地官方登记，再查企业官网与公告。
- 组合企业名与 registration number、shareholders、subsidiaries、former name、address 检索。比对新旧注册号、成立日、存续状态、注册地址、经营地址和域名。
- 按主体列出直接股东、最终控制人、母子公司及持股时点。核对采购授权、合同方、收货方和付款方，列出冲突。

## 输出

每个候选单列上述字段、证据编号与匹配依据。权威登记与关键标识一致为 Confirmed，多项一致但缺权威确认用 Probable，多主体难区分用 Ambiguous，线索不足用 Unverified。后两种状态请求补充标识，禁止合并资料。
