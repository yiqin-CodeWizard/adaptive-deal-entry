# Adaptive Computer Use for Deal Entry

## The research is done. How does the deal brief fit the system each financial institution uses?

A researcher can write “more than US$500 million” in a brief. What should a browser agent do when the form asks for the exact amount of new capital?

I built a workflow that takes a **prepared deal brief** into an institution’s designated system in Chrome. It checks existing records, fills an authorized draft and reopens it to verify what was saved. The agent adapts its next action to the state of the page and the evidence in the brief.

> I use this private Skill with enterprise clients and can’t release its implementation or client records. The work below covers one target system. I describe how I would adapt it to another institution separately.

## One brief, three decisions

In an [8 October 2026 report](https://www.investing.com/news/stock-market-news/manus-raises-more-than-500-million-after-meta-exit-4938004), Reuters said Butterfly Effect, the parent of Manus, had completed a round of **more than US$500 million** co-led by Boyu Capital and IDG Capital. I used that public information as a prepared brief. Finding transactions in the news happens before this workflow begins.

| What the system asks for | What the brief supports | What I would enter |
| --- | --- | --- |
| Exact proceeds from newly issued shares | A lower bound for the whole round. The split between primary capital and any secondary sales is unknown. | Keep the wording with its source. Leave the exact field for review. If the system requires it, pause the draft. |
| Closing date | 8 October is the disclosure date. | Use it only in a disclosure field. Leave the closing day open. |
| Lead investors and representatives | Both firms are named as co-leads. No individual representatives are identified. | Match both firms and preserve their roles. Leave people unlinked until verified. |

I also passed [Meta’s acquisition of Manus](https://manus.im/blog/a-note-to-our-users) through the local transaction-type check. It stopped before opening Chrome and routed the acquisition to supervised handling. [Meta’s subsequent divestiture](https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm) is a separate event. I made no entries in a client system for this case.

## How the agent works in Chrome

The workflow accepts prepared materials for public and private companies. It checks companies, investors and named people against existing records before opening the designated page. I use **Node.js and Playwright** to inspect and operate the browser.

| What the agent sees | How it responds |
| --- | --- |
| A matching round already exists | Compare the company, date, amount and linked parties. Skip matching values. Pause on a possible duplicate or a record under review. |
| A field or button changes while the page loads | Locate the control again and verify the target draft. Act only if the intended change still applies. |
| The page goes quiet after Add | Check the previous attempt and the deal history. If creation is uncertain, stop before a second click. |
| The page reports success | Reload and compare saved fields and linked records with the brief. Flag any mismatch for the analyst. |

A completed transaction can still be a draft in the institution’s system. I track the deal status separately from approval to edit or publish its record.

## How I would adapt it to a second institution

1. **Map the meaning of each field.** Walk through an existing deal with an analyst. Check currencies, units, date conventions and how the system represents estimates and lower bounds.
2. **Map the approval process.** Identify who can edit a draft, link a person or approve a record. Define exactly when automation must hand control back.
3. **Run read-only comparisons first.** Compare proposed entries with reviewed records. Have the analyst resolve differences before enabling any edits.
4. **Test recovery in a sandbox.** Reopen saved records, retry an unchanged brief and interrupt a save. Confirm that the system preserves the intended links and creates no duplicates.

## What I verified offline

**55 passed · 0 failed · 0 skipped** across four local test files on 26 December 2026, including subtests. The browser tests used local pages and intercepted requests.

- The page replaced Save while the pointer was moving. The new control received **one click**. When the underlying draft changed, it received **zero**.
- Three rounds ran in one browser session. Read-only verification and a repeat of the approved changes each produced **zero additional writes** across all three. One unresolved amount still needed review.
- After an uncertain creation attempt, the next run refused to create a second record.

These results cover browser behavior under the tested conditions. A second institution’s system still needs its own validation.

<details>
<summary>中文案例 · 交易录入与自适应浏览器操作</summary>

## 研究完成后，如何把交易材料录入不同金融机构正在用的系统？

研究员可以在材料里写「融资超过 5 亿美元」。如果系统只接受「新股发行实际募集金额」的精确值，智能体该怎么填？

我做了一套 **Adaptive Computer Use** 工作流。智能体接手研究员整理好的交易材料，在 Chrome 里打开机构指定的系统，核对已有记录，填写获准编辑的草稿，再重新打开逐项复核。页面状态和证据充分程度共同决定下一步该填写、跳过，还是停下来请人判断。

> 底层是正在为企业客户提供服务的私有 Skill，无法公开实现和客户记录。目前验证范围是一个指定系统。下文另列接入其他机构时的适配方案。

## 用 Manus 的一轮融资看三个录入判断

据[路透社 2026 年 10 月 8 日报道](https://www.investing.com/news/stock-market-news/manus-raises-more-than-500-million-after-meta-exit-4938004)，Manus 母公司蝴蝶效应完成**超过 5 亿美元**的融资，博裕资本与 IDG 资本联合领投。我把这条公开信息当作已备好的交易材料。新闻搜集与交易筛选在这套流程开始前就已完成。

| 系统要求 | 材料能证明什么 | 我的处理 |
| --- | --- | --- |
| 新股发行实际募集金额 | 仅知道整轮融资的下限。新增资金与可能涉及的老股转让金额未拆分。 | 保留原文和出处，精确值留待复核。如果该字段必填，就暂停提交。 |
| 交割日 | 10 月 8 日是披露日。 | 只在披露日期栏使用，交割日留空。 |
| 领投方及经办人 | 两家机构联合领投，没有具体经办人姓名。 | 先匹配两家机构，保留各自的领投角色。核实身份后再关联个人。 |

我还用 [Meta 收购 Manus](https://manus.im/blog/a-note-to-our-users) 的交易类型做了本地预检。程序在打开 Chrome 前停下，要求人工监督处理。[Meta 后来完成剥离](https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm)是另一个事件。这次案例没有向客户系统写入交易。

## 智能体怎样在 Chrome 里做判断？

这套流程接收上市与非上市公司的交易材料。智能体先通过数据连接器核对公司、投资机构和已知经办人，再进入指定页面。我用 **Node.js 和 Playwright** 读取页面状态，操作浏览器。

| 页面上发生了什么 | 智能体怎样应对 |
| --- | --- |
| 同一家公司已有相似轮次 | 比对主体、日期、金额与关联方。相同字段跳过，疑似重复或正在审核的记录暂停处理。 |
| 页面刷新，原来的按钮被替换 | 重新定位按钮，核对当前草稿。只有原先批准的变更仍然适用，才继续操作。 |
| 点击「新增」后没反应 | 查上一次操作和已有交易。不能确认是否创建成功时，先停下来，避免重复新增。 |
| 页面提示保存成功 | 刷新后逐项回读字段和关联对象。任何不一致都交给经办人核实。 |

一笔交易可以已经交割，系统里的记录却仍是草稿。我把交易状态和机构内部的编辑、发布权限分开核对。

## 换一家金融机构，我会怎样接入？

1. **核对字段含义。** 和分析师一起走查一笔已有交易，确认币种、单位、日期口径，以及系统如何处理估计值和金额下限。
2. **核对审批流程。** 分别确认谁能改草稿、关联个人和批准记录，约定哪些情况必须交还人工。
3. **先做只读比对。** 对照已审核的历史记录，检查智能体准备填写的值。请分析师判断差异，再决定是否启用编辑。
4. **在测试环境验证恢复能力。** 重开已保存的记录，重复运行相同材料，模拟保存中断，检查关联关系是否保留、有没有多建一笔。

## 离线实测结果

2026 年 12 月 26 日，本地运行四个测试文件。含子测试在内，**55 项通过，0 项失败，0 项跳过**。浏览器测试使用本地页面和拦截的请求。

- 光标移动时，页面替换了保存按钮。有效按钮收到 **1 次点击**。草稿内容改变时，点击次数为 **0**。
- 同一浏览器会话连续处理三个轮次。只读复核和相同变更重跑，两次都是 **0 次新增写入**。其中一笔金额仍需人工判断。
- 新增结果不明时，下次执行拒绝再建一笔。

以上结果只覆盖已测条件下的浏览器行为。接入其他金融机构的系统仍需单独验证。

</details>
