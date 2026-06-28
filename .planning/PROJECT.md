# 博物馆游客到访计数系统 (Museum Visitor Counter)

## What This Is

一套给博物馆使用的**视觉游客计数软件**。它在每个入口用摄像头 + 计算机视觉检测有人越过一条虚拟线，按越线方向判定"进"或"出"，并把每一次进出都当作独立事件计数。系统通过**预先录入的员工人脸**识别并排除本地员工，只统计游客的进出。面向博物馆的管理与安保人员，提供实时馆内人数、每日/时段进场量和历史趋势报表。

## Core Value

在多个入口上**准确统计游客的进场与离场事件**（员工被自动排除），并由此得到可信的实时馆内人数与历史客流数据。

## Requirements

### Validated

<!-- Shipped and confirmed valuable. -->

(None yet — ship to validate)

### Active

<!-- Current scope. Building toward these. 全部为待验证的假设。 -->

- [ ] 在每个入口摄像头上检测人体/人脸越过一条**可配置的虚拟线**，并判定方向（进 / 出）
- [ ] 通过**预先录入的员工人脸**识别员工，并将其排除在游客计数之外
- [ ] 每一次进场和离场都作为**独立事件计数**，不做去重（进→出→进 = 2 次进入 + 1 次离开）
- [ ] **聚合多个入口**的进出数据（初期按 3 个入口）
- [ ] 展示**实时馆内人数**（累计净值 = 总进场 − 总离场）
- [ ] 展示**每日 / 时段总进场量**（含时段高峰分布）
- [ ] 提供**历史趋势报表**（跨天/周/月，可导出）
- [ ] 员工人脸录入与管理（用于识别排除）
- [ ] 游客人脸**仅在内存中用于检测/计数，处理完即丢弃，永不留存**
- [ ] 每日闭馆后对馆内人数做**归零 / 对账校准**

### Out of Scope

<!-- Explicit boundaries. Includes reasoning to prevent re-adding. -->

- 对游客做**跨时间身份追踪 / 再识别**（出场匹配进场的同一个人）— 隐私成本 + 算力成本高，且事件计数方案根本不需要
- **长期存储游客人脸/生物特征数据** — 隐私合规，业务上也不需要
- **超员/拥挤报警** — 初期未确认需求，待后续milestone再评估
- **各入口独立分布看板** — 初期只需聚合总量，单入口明细暂不优先

## Context

- 这是一个**基于人脸识别的视觉计数系统**：核心识别只用于**区分员工与游客**，而非追踪个体游客。
- 员工人脸是系统中**唯一需要持久存储**的生物特征数据；需要一个员工录入/管理流程。
- 方向判断采用业界标准的"**虚拟线 + 跨越方向**"做法：每个入口一个摄像头即可同时覆盖进与出，成本低，且天然契合"进出分别计数、不去重"的需求。
- "馆内人数"为**无身份的累计净值**。漏检、贴身尾随(tailgating)、方向误判等误差会随时间累积成漂移；标准缓解手段是**每日闭馆归零校准**。这是无身份计数方案的固有取舍，换来简单、便宜、隐私友好。
- 游客可在馆内停留任意时长（如 2 小时以上）——因为离场不需要匹配进场身份，停留时长对计数没有影响。

## Constraints

- **Privacy**: 游客人脸/生物特征**绝不持久化** — 仅在内存中处理后立即丢弃，只保留计数数字。
- **Tech**: 摄像头 + 计算机视觉；每个入口一个摄像头 + 一条可配置虚拟线。
- **Scale**: 初期按 **3 个入口** 设计，但架构需允许后续扩展更多入口。
- **Accuracy**: 实时馆内人数为累计净值，接受一定漂移，依赖每日闭馆归零校准。

## Key Decisions

<!-- Decisions that constrain future work. -->

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| 探测方式用**摄像头 + 计算机视觉** | 用户选定 | — Pending |
| 进/出方向用**虚拟线 + 跨越方向**，每入口单摄像头 | 业界标准、成本低、契合不去重的事件计数 | — Pending |
| 员工用**预录入人脸识别**排除；游客**不留存** | 只有员工需要持久身份，游客零留存最隐私友好 | — Pending |
| 每次越线**独立计数、不去重** | 满足"进→出→进 = 2 进 1 出"的需求 | — Pending |
| **馆内人数 = 累计净值（进−出），每日闭馆归零校准** | 无身份计数方案的固有取舍；用每日归零对账控制漂移 | — Pending |
| 入口数量**初期按 3 个**，架构可扩展 | 用户设定的初始范围 | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd:complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-06-28 after initialization*
