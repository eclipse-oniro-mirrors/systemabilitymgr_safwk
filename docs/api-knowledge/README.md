# safwk API知识库

面向SDD需求开发的API知识导航，回答四类问题：本模块**提供哪些API**、每个API的**契约与约束**、典型需求场景**如何组合API**、新增/修改API要遵守**什么规范**。模块内部实现机制见兄弟目录 [knowledge/](../knowledge/)——两者互补：knowledge解释"内部怎么实现"，本目录解释"API怎么用、怎么改"。

> 源码基线：`d17befb874d08880dbce8dfdbf944d7338b2364c`，生成日期：2026-11-20。
> 代码路径均相对仓根解析；文档与源码冲突时以源码为准，并应同步更新本目录文档。

## 按问题路由

| 问题 | 先读 |
|---|---|
| safwk对外有哪些API面？各面的消费者与稳定性？ | [API清单](api-inventory.md) |
| SystemAbility怎么继承注册？Publish/OnIdle/CancelIdle的语义与坑？ | [API实体知识 · SystemAbility基类](safwk-Api.md#systemability基类sa开发框架) |
| 按需启停时reason结构与extraDataId怎么取数？ | [API实体知识 · 按需原因与附加数据](safwk-Api.md#按需原因与附加数据systemabilityondemandreason) |
| Proxy侧响应缓存怎么接入？TTL单位是什么？ | [API实体知识 · IPC响应缓存](safwk-Api.md#ipc响应缓存apicachemanager) |
| Rust怎么开发SA？符号导出要注意什么？ | [API实体知识 · Rust SA绑定](safwk-Api.md#rust-sa绑定system_ability_fwk) |
| samgr/工具怎么控制我进程里的SA？交易码与权限？ | [API实体知识 · LSA进程内IPC契约](safwk-Api.md#lsa进程内ipc契约ilocalabilitymanager) |
| svc工具能控制什么？参数边界？ | [API实体知识 · svc命令行工具](safwk-Api.md#svc命令行工具) |
| 新SA怎么接入进程？profile JSON/cfg/trust怎么配？ | [API实体知识 · SA进程接入配置](safwk-Api.md#sa进程接入配置cfg与profile-json)、[受信SA列表](safwk-Api.md#受信sa列表trust-json) |
| 新开发一个随进程启动的SA，从哪起步？ | [API场景用法 · 新SA接入safwk进程承载](safwk-Api-Usage.md) |
| 按需SA怎么做空闲卸载与回活？ | [API场景用法 · 按需SA实现空闲卸载与回活](safwk-Api-Usage.md) |
| 跨SA依赖等待怎么写？ | [API场景用法 · 跨SA依赖并在就绪后联动](safwk-Api-Usage.md) |
| 高频只读接口想省IPC？ | [API场景用法 · 高频Proxy给只读IPC接口加响应缓存](safwk-Api-Usage.md) |
| 用Rust写SA？ | [API场景用法 · Rust开发SA并发布IPC服务](safwk-Api-Usage.md) |
| 新增/修改API的命名、权限、交易码与评审要求？ | [API设计与变更约束](api-conventions.md) |

## 按需求阶段的阅读顺序

1. **proposal/spec**：读 [API清单](api-inventory.md) 确认涉及的API组与消费者；进 [API实体知识](safwk-Api.md) 核对每组"语义与场景""规格与约束"两节（受理语义、错误码、权限、容量）。
2. **design**：核对"知识关联"节确认上下游（samgr契约、trust门控、init装载）；接口语义敏感点（CancelIdle幂等、OnIdle延时毫秒、缓存TTL毫秒）在设计中显式声明。
3. **plan/implement**：从 [API场景用法](safwk-Api-Usage.md) 取用法骨架与约束检查点；改动前过一遍 [API设计与变更约束](api-conventions.md) 的变更检查清单。

## 与其他知识的关系

| 依赖 | 说明 |
|---|---|
| [docs/knowledge/](../knowledge/) | 术语表、业务背景、架构、业务实体与技术机制；本目录涉及其术语时直接链接，不重复定义 |
| [AGENTS.md](../../AGENTS.md) | 代码修改的路由入口与专家约束；本目录可作为其中"知识路由"的API侧补充 |
| bundle.json | API面事实来源之一（inner_kits声明）；清单以interfaces实际目录为准，声明与目录不一致时已在清单中注明差异（如permission_desc未安装） |
| samgr仓 | LSA IPC契约（接口、交易码、token）、SA ID注册表、SaProfile schema、hisysevent适配器的定义地；本目录仅登记跨仓路径不展开 |

## 维护规则

- **变更同步**：新增/修改/删除API（头文件、交易码、versionscript、Rust符号、配置格式）的代码合入时，同步更新对应条目；[API清单](api-inventory.md)每个大版本后复查一次。
- **基线更新**：整目录重新生成时刷新基线commit与生成日期；单条目维护不动基线，在条目内注明核实日期。
- **禁止编造**：所有条目必须落到真实代码路径；无法定位来源的写"待核实"并说明原因，不得臆测。
