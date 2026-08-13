# JSON Schema 驱动开发方法论 / JSON Schema-Driven Development Methodology

> 本文从 Hermes Harness 源架构的 `schemas/` 目录提炼通用方法论（纯文档，不含具体 Schema 内容）。适用任何以 JSON 交换数据的工程。
> This methodology is distilled from the `schemas/` directory of the Hermes Harness source architecture (pure documentation, without concrete schema content). It applies to any project exchanging JSON.

## 1. 契约先行 / Contract-First

「契约先行」意味着 Schema 不是实现的副产品，而是生产者与消费者之间**先于代码存在**的契约：

- 每个可交换对象先有 Schema，再有读写它的代码；
- 生产者承诺输出符合 Schema，消费者只依赖 Schema 声明的能力；
- 契约同时约束双方：生产者的输出与消费者的假设都以 Schema 为准；
- 机器契约（Schema）与人类契约（规格文档）并存，Schema 是机器侧的事实源。

Contract-first means a schema is not a by-product of implementation but a contract that exists before the code: every exchangeable object gets a schema first; producers promise schema-conformant output and consumers rely only on declared capabilities; the schema constrains both sides and acts as the machine-side source of truth beside human specs.

## 2. Schema Registry 分层 / Layered Schema Registry

注册表本身也是一份被 Schema 约束的数据，形成「元 Schema → 注册表实例 → 具体契约」的分层：

1. **元 Schema**（registry.schema.json）：约束注册表文件的形状——`schema_identity`、`registry_revision`、`schemas` 数组及其 `path/status/compatible_with`；
2. **注册表实例**（registry.json）：登记每个契约的身份（schema_id、version、sha256）、相对路径、状态（active/deprecated）与兼容声明；
3. **版本分层目录**：具体契约按版本分层（如 `v0.2/`），新版本进新层，不覆盖旧层。

好处：注册表可以自校验（元 Schema 校验实例），契约身份字节级可追溯，版本分层让演进与回滚都清晰。

The registry itself is data governed by a schema, giving a layering of meta-schema → registry instance → concrete contracts. The meta-schema constrains the registry shape (schema_identity, registry_revision, the schemas array with path/status/compatible_with); the registry instance registers every contract identity, relative path, status and compatibility; concrete contracts live in versioned layers (e.g. v0.2/) so new versions never overwrite old layers. This makes the registry self-validating and every identity byte-level traceable.

## 3. 严格 Schema 风格 / Strict Schema Style

- **关闭未知字段**：`additionalProperties: false`，未知字段直接校验失败，防止拼写漂移与悄悄扩展；
- **枚举与常量**：用 `enum` / `const` 锁定取值域（如状态集合、布尔开关）；
- **形状约束**：用 `pattern`（如 SHA-256、task-id、日期编号）、`minItems/maxItems/uniqueItems` 约束数量；
- **复用**：共享结构进 `$defs`，通过 `$ref` 引用，避免重复定义漂移；
- **必须字段**：`required` 显式列出，缺失即失败。

Strict style: close unknown fields with additionalProperties:false; lock value domains with enum/const; constrain shapes with pattern and array bounds; reuse shared structures through $defs/$ref; declare required fields explicitly so absence fails validation.

## 4. 版本演进 / Version Evolution

- **注册表修订号**：`registry_revision` 用「日期.序号」（如 `2026-08-14.1`）表达演进次序；
- **身份即版本**：schema_id 语义稳定，version 显式演进，sha256 绑定具体字节；同一 id 不同版本是不同的契约；
- **兼容声明**：`compatible_with` 记录兼容的旧身份，消费方可据此做渐进升级；
- **legacy 兼容 Schema**：历史格式用独立的 legacy Schema（如 `*_legacy_0.1`）保留只读兼容，新链不接受兼容 Schema；
- **禁止降级**：只允许全旧链或「旧 → 新」升级，拒绝「新 → 旧」降级；
- **状态标记**：`active` / `deprecated` 标记当前可用与退役契约。

Version evolution: registry_revision numbers evolution as date.revision; identity is version (stable schema_id, explicit version, byte-bound sha256); compatible_with declares older identities for gradual upgrades; historical formats stay readable through separate legacy schemas; downgrades are rejected; status marks contracts active or deprecated.

## 5. 校验门禁 / Validation Gates

- **先校验后持久化**：任何对象在写盘/入账前必须通过其 Schema；
- **同一份字节**：解析、Schema 校验与哈希必须来自同一次受限读取的字节；不能「先解析、后重开文件校验」，否则留下校验/记录窗口；
- **身份复验**：请求的身份（sha256）与实际注册表字节复算一致才放行；
- **失败关闭（fail closed）**：Schema 缺失、未知字段、身份漂移、版本不匹配一律阻断，不降级为警告；
- **证据化**：校验通过的证据（路径 + 哈希）随对象一起记录，供事后复算。

Validation gates: validate before persisting anything; parse, validate and hash the same bytes from one restricted read (no re-open window); re-verify the requested identity against recomputed registry bytes; fail closed on any drift instead of downgrading to warnings; record evidence (path + hash) with every object for later recomputation.

## 6. 命名与组织 / Naming and Layout

- 文件名 snake_case 并带 `.schema.json` 后缀：`task_contract.schema.json`；
- 按领域分组：通用契约（task_contract）与平台契约（agent_os_*、schema_registry/*）分开组织；
- 版本分层目录：`schema_registry/v0.2/` 承载当前层，旧格式以 `*_legacy_0.1` 并列保留；
- 注册表路径约定为项目相对，禁止绝对路径与 reparse point。

Naming and layout: snake_case file names with a .schema.json suffix; domain grouping (generic contracts like task_contract vs platform contracts like agent_os_*); versioned layer directories with legacy files side by side; registry paths project-relative, never absolute or through reparse points.

## 7. 落地步骤 / Adoption Steps

1. **盘点交换对象**：列出所有跨模块/跨进程的 JSON 对象；
2. **编写严格 Schema**：additionalProperties:false、required、enum/const/pattern，共享结构进 $defs；
3. **建立注册表**：元 Schema + 注册表实例 + 版本分层目录，身份绑定 sha256；
4. **接入校验门禁**：读写路径统一走「同一份字节解析/校验/哈希」，失败关闭；
5. **版本纪律**：破坏性变更进新版本层并登记 legacy 兼容，拒绝降级；
6. **证据与审计**：校验证据随对象记录，注册表修订留审计痕迹。

Adoption steps: inventory exchangeable objects; author strict schemas; build the layered registry with sha256-bound identities; wire validation gates into every read/write path; follow version discipline (breaking changes enter a new layer with legacy compatibility, no downgrades); record evidence and keep registry revisions auditable.

## 8. 核对清单 / Checklist

- 每个交换对象都有严格 Schema（additionalProperties:false + required）
- 注册表有元 Schema 约束，实例可自校验
- 身份 = schema_id + version + sha256，字节级可追溯
- 写盘前同一份字节完成解析/校验/哈希
- 破坏性变更走新版本层，legacy 只读兼容，禁止降级
- 校验失败一律阻断，不降级为警告

Checklist: every exchangeable object has a strict schema; the registry is governed by a meta-schema and self-validates; identity is schema_id + version + sha256 at byte level; parse/validate/hash happen on the same bytes before persisting; breaking changes enter new version layers with legacy read-compatibility and no downgrades; validation failures always block rather than warn.