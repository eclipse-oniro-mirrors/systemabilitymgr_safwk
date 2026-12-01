# safwk API清单

本模块全部对外API面的盘点。safwk（本地系统能力运行框架）共有4类API面——Inner API（C++ innerkits）、SA IPC接口、CLI工具、配置声明格式，合计9个API组；无HDI、NDK/NAPI、DDK面（豁免理由见下）。

> 源码基线：`d17befb874d08880dbce8dfdbf944d7338b2364c`，生成日期：2026-11-20。

## API分类总览

| API类别 | 覆盖内容（目录/头文件） | 主要消费者 | 稳定性 | 详细条目 |
|---|---|---|---|---|
| Inner API（C++ innerkits） | `interfaces/innerkits/safwk` | SA开发者（C++/Rust） | 需跨仓同步（符号表冻结） | [SystemAbility基类（SA开发框架）](safwk-Api.md#systemability基类sa开发框架)、[按需原因与附加数据（SystemAbilityOnDemandReason）](safwk-Api.md#按需原因与附加数据systemabilityondemandreason)、[IPC响应缓存（ApiCacheManager）](safwk-Api.md#ipc响应缓存apicachemanager)、[Rust SA绑定（system_ability_fwk）](safwk-Api.md#rust-sa绑定system_ability_fwk) |
| SA IPC接口码 | 契约在samgr仓，Stub在本仓 `services/safwk` | samgr、svc工具（跨进程控制LSA进程） | IPC码冻结 | [LSA进程内IPC契约（ILocalAbilityManager）](safwk-Api.md#lsa进程内ipc契约ilocalabilitymanager) |
| CLI / 工具 | `svc` | 系统/测试人员（调试SA） | 视工具定 | [svc命令行工具](safwk-Api.md#svc命令行工具) |
| 配置声明格式 | `etc/profile` | 子系统SA接入方、安全评审 | 视格式定 | [SA进程接入配置（cfg与Profile JSON）](safwk-Api.md#sa进程接入配置cfg与profile-json)、[受信SA列表（trust JSON）](safwk-Api.md#受信sa列表trust-json)、[SA权限描述（permission_desc JSON）](safwk-Api.md#sa权限描述permission_desc-json) |

**未出现的类别**：HDI接口（A3）、NDK/CAPI（A4）、NAPI/ArkTS d.ts（A5）、DDK（A6）——经目录扫描，本仓无kits/c/napi/ddk/hdi类对外目录及对 `drivers/interface` 的IDL引用，无此4类API面。

## 各API面明细

### 1. Inner API（C++ innerkits）

| 头文件 | 库（BUILD.gn目标） | 接口组/类 | 用途一句话 | 条目 |
|---|---|---|---|---|
| `interfaces/innerkits/safwk/system_ability.h` | `system_ability_fwk`（共享库） | `SystemAbility` | SA基类：本地注册、Publish、生命周期回调、跨SA监听 | [SystemAbility基类（SA开发框架）](safwk-Api.md#systemability基类sa开发框架) |
| `interfaces/innerkits/safwk/system_ability_ondemand_reason.h` | `system_ability_ondemand_reason`（静态库）、随 `system_ability_fwk` 一起发布 | `SystemAbilityOnDemandReason`、`OnDemandReasonExtraData`、`OnDemandReasonId` | 按需启停原因结构与枚举 | [按需原因与附加数据（SystemAbilityOnDemandReason）](safwk-Api.md#按需原因与附加数据systemabilityondemandreason) |
| `interfaces/innerkits/safwk/api_cache_manager.h`、`interfaces/innerkits/safwk/expire_lru_cache.h` | `api_cache_manager`（共享库） | `ApiCacheManager`、`ExpireLruCache` | IPC响应缓存（Proxy侧透明短路） | [IPC响应缓存（ApiCacheManager）](safwk-Api.md#ipc响应缓存apicachemanager) |
| `interfaces/innerkits/safwk/rust/src/lib.rs` | `system_ability_fwk_rust`（Rust共享库） | `Ability`、`Handler`、`SystemAbility` | Rust侧SA开发绑定（cxx桥接C++基类） | [Rust SA绑定（system_ability_fwk）](safwk-Api.md#rust-sa绑定system_ability_fwk) |

### 2. SA IPC接口码

| 接口码枚举 | 交易（Stub分发） | 说明 | 条目 |
|---|---|---|---|
| `foundation/systemabilitymgr/samgr/interfaces/innerkits/samgr_proxy/include/safwk_ipc_interface_code.h` | `SafwkInterfaceCode` 枚举共10个交易码（1~10） | samgr→LSA进程的控制通道；本仓实现Stub，枚举定义在samgr仓 | [LSA进程内IPC契约（ILocalAbilityManager）](safwk-Api.md#lsa进程内ipc契约ilocalabilitymanager) |

### 3. CLI / 工具

| 工具 | 入口 | 子命令/用法 | 说明 | 条目 |
|---|---|---|---|---|
| `svc`（安装到设备的 system/bin 目录） | `svc/src/main.cpp` | `svc wifi/bluetooth/nearlink enable/disable/help` | 向目标SA转发svc控制命令（SA侧以 `OnSvcCmd` 接收） | [svc命令行工具](safwk-Api.md#svc命令行工具) |

### 4. 配置声明格式

| 格式 | 典型文件位置 | 声明对象 | 解析方 | 条目 |
|---|---|---|---|---|
| init cfg | `etc/profile/foundation.cfg`、`etc/profile/subfoundation/subfoundation.cfg` | SA承载进程的init服务定义（以 `sa_main` 为入口） | init（本仓只提供foundation/subfoundation两实例） | [SA进程接入配置（cfg与Profile JSON）](safwk-Api.md#sa进程接入配置cfg与profile-json) |
| SA Profile JSON | 各子系统仓的 `sa_profile` 源目录（构建后安装到设备的 system/profile 目录），schema见 `foundation/systemabilitymgr/samgr/interfaces/innerkits/common/include/sa_profiles.h` | 单个SA的进程/库/依赖/按需策略声明 | `sa_main`（经samgr `ParseUtil` 解析，进程内 `LocalAbilityManager` 消费） | [SA进程接入配置（cfg与Profile JSON）](safwk-Api.md#sa进程接入配置cfg与profile-json) |
| trust JSON | `etc/profile/foundation_trust.json`、`etc/profile/subfoundation/subfoundation_trust.json`（安装到设备的 system/profile 目录） | 进程→允许加载的SA ID集合 | 本仓 `LocalAbilityManager`（`CheckTrustSa` 过滤） | [受信SA列表（trust JSON）](safwk-Api.md#受信sa列表trust-json) |
| permission_desc JSON | `etc/profile/foundation_permission_desc.json`、`etc/profile/subfoundation/subfoundation_permission_desc.json` | 进程内SA→权限的归属描述 | 待核实（未被 `etc/profile/BUILD.gn` 安装，仓内未找到运行时读取方） | [SA权限描述（permission_desc JSON）](safwk-Api.md#sa权限描述permission_desc-json) |

## 消费者视图

| API面 | 已知主要消费方 | 跨仓同步点（如有） |
|---|---|---|
| `SystemAbility` 基类 | 所有标准系统SA进程（各子系统以 `REGISTER_SYSTEM_ABILITY_BY_ID` 接入），测试参考 `test/services/safwk/unittest/listen_ability` | `interfaces/innerkits/safwk/libsystem_ability_fwk.versionscript` 导出符号表——新增公开方法需同步导出 |
| `SystemAbilityOnDemandReason` | SA开发者；samgr仓反向依赖（链接 `system_ability_ondemand_reason` 静态库，见本仓 `bundle.json` 与AGENTS.md声明的设计内循环） | 序列化字段 `Marshalling` 布局为跨进程契约，变更需与samgr同步 |
| `ApiCacheManager` | 高频只读接口的Proxy侧SA（如测试范例 `test/services/safwk/unittest/test_sa_proxy_cache_ability`） | `interfaces/innerkits/safwk/libapi_cache_manager.versionscript` 导出符号表 |
| Rust绑定 `system_ability_fwk` crate | Rust SA（示例 `interfaces/innerkits/safwk/rust/examples/listen_rust_sa`） | `interfaces/innerkits/safwk/rust/libsystem_ability_fwk_rust.versionscript` 按符号导出，Rust API增删需同步该文件 |
| `ILocalAbilityManager` IPC契约 | samgr（远端Proxy调用）、`svc` 工具 | 交易码枚举与接口token定义在samgr仓：新增交易码须在 `foundation/systemabilitymgr/samgr/interfaces/innerkits/samgr_proxy/include/safwk_ipc_interface_code.h` 追加并在本仓Stub注册 |
| `svc` 工具 | 系统调试/测试人员 | 命令ID枚举（`svc/include/svc_control.h` 的 `SvcCmd`）与目标SA的 `OnSvcCmd` 实现约定 |
| Profile JSON / cfg / trust | 子系统SA接入方、进程Owner | SA ID注册表在 `foundation/systemabilitymgr/samgr/interfaces/innerkits/samgr_proxy/include/system_ability_definition.h`；trust条目与本仓配置强相关 |

## 稳定性与变更边界

- **自由演进**：`svc` 工具的子命令集与输出文案；etc/profile 目录内cfg文件的进程权限清单（随产品裁剪）；Rust crate的公开接口（按仓内演进，但受versionscript约束）。
- **需跨仓同步**：
  1. `SafwkInterfaceCode` 交易码（定义在samgr仓）——禁删改重排，新码只追加（本仓Stub的 `memberFuncMap_` 注册同步）；
  2. `SystemAbility` 基类公开签名——被全部SA进程依赖，修改需评估 `libsystem_ability_fwk.versionscript` 与下游编译；innerapi标签为 `platformsdk_indirect` 与 `sasdk`（见 `interfaces/innerkits/safwk/BUILD.gn`）；
  3. `OnDemandReasonExtraData` 序列化布局——samgr与本仓两侧共同编解码；
  4. SA ID值——统一登记在samgr仓 `system_ability_definition.h`，本仓 `svc` 的 `SvcCmd`（1120/1130/1190）与trust JSON中的said直接引用这些值。
- **评审冻结/IPC码冻结**：`ILocalAbilityManager` 十个交易码按IPC码冻结等级管理；`etc/profile/foundation_trust.json` 属安全门控配置，条目变更需安全评审（见 `AGENTS.md` 专家约束第12、15条）。
