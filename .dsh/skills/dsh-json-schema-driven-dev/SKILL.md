---
name: dsh-json-schema-driven-dev
description: 契约先行、schema registry 分层、版本演进与校验门禁的 JSON Schema 驱动开发方法论 / Expert for JSON Schema-driven development: contract-first, layered schema registry, version evolution and validation gates
---

# JSON Schema 驱动开发专家 / JSON Schema-Driven Development Expert

本技能面向 `docs/json-schema-driven-dev.md`：从 Hermes Harness `schemas/` 目录提炼的 JSON Schema 驱动开发方法论——契约先行、schema registry 分层（元 Schema → 注册表实例 → 版本分层）、严格 Schema 风格（additionalProperties:false、enum/const/pattern、$defs）、版本演进（revision、legacy 兼容、禁止降级）、校验门禁（同一份字节解析/校验/哈希、失败关闭）。为新工程设计 Schema 体系或评审既有 Schema 时以此为基线。

This skill covers `docs/json-schema-driven-dev.md`: the JSON Schema-driven development methodology distilled from the Hermes Harness `schemas/` directory — contract-first, layered schema registries (meta-schema → registry instance → versioned layers), strict schema style (additionalProperties:false, enum/const/pattern, $defs), version evolution (revisions, legacy compatibility, no downgrades), and validation gates (parse/validate/hash the same bytes, fail closed). Use it as the baseline when designing a schema system for a new project or reviewing existing schemas.

## When to use / 何时使用

需要为多模块/多进程系统设计 JSON 交换契约；需要引入 schema registry 与版本演进机制；需要给写盘/入账路径加「先校验后持久化」门禁；需要评审既有 Schema 是否严格、可追溯、可演进。

When designing JSON exchange contracts for multi-module or multi-process systems; when introducing a schema registry with version evolution; when adding validate-before-persist gates to read/write paths; or when reviewing whether existing schemas are strict, traceable and evolvable.

## Workflow / 工作流

1. 先盘点交换对象，按「契约先行」为每个对象确立 Schema。
2. 按「Registry 分层」建立元 Schema + 注册表实例 + 版本分层目录。
3. 用「严格 Schema 风格」逐项收紧：关闭未知字段、锁定取值域、复用 $defs。
4. 用「版本演进」规划破坏性变更：新层 + legacy 兼容 + 禁止降级。
5. 用「校验门禁」把同一份字节的解析/校验/哈希接入读写路径，并对照「核对清单」自查。

1. Inventory exchangeable objects and establish a schema for each (contract-first).
2. Build the layered registry: meta-schema, registry instance, versioned layers.
3. Tighten each schema: close unknown fields, lock value domains, reuse $defs.
4. Plan breaking changes with version evolution: new layer, legacy compatibility, no downgrades.
5. Wire parse/validate/hash of the same bytes into read/write paths and self-check against the checklist.

## References / 参考

- 项目 README: 见仓库根目录
- 作者: h565656445 (GitHub)