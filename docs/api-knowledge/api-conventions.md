# safwk API设计与变更约束

新增或修改本模块API前必读。本页是**API层面的模块铁律**；通用编码约束见 [编码铁律](../knowledge/coding-standards.md)（已存在的knowledge文档），不重复。

> 源码基线：`d17befb874d08880dbce8dfdbf944d7338b2364c`，生成日期：2026-11-20。

## 命名与风格

- 对外C++类与头文件放 `interfaces/innerkits/safwk`，实现可放 `services/safwk/src` 但必须编进inner_kits声明的库目标（`bundle.json` 的inner_kits与BUILD.gn头文件清单需同步）；SA动态库命名 `libXXX.z.so`（sa_main按此模式dlopen）。
- 注册宏前缀固定：`REGISTER_SYSTEM_ABILITY_BY_ID` / `DECLARE_SYSTEM_ABILITY` / `DECLARE_BASE_SYSTEM_ABILITY`；历史遗留拼写 `DECLEAR_SYSTEM_ABILITY` / `DECLEAR_BASE_SYSTEM_ABILITY` 仍在头文件中保留，新代码禁用错误拼写版本。
- IPC交易码枚举 `SafwkInterfaceCode` 定义在samgr仓，新增交易**只允许追加**（当前1~10），本仓Stub `memberFuncMap_` 注册必须同步新增项。
- Rust公开API（trait `Ability`、`Handler`、`SystemAbility`）增删必须同步 `interfaces/innerkits/safwk/rust/libsystem_ability_fwk_rust.versionscript`（按mangled符号逐条导出，漏写即不导出）。

## 错误码

- 本仓**无专属错误码头文件**：A1组方法以bool表达成败；Stub侧复用ipc与c_utils公共错误码（ERR_PERMISSION_DENIED、ERR_NULL_OBJECT、INVALID_DATA、ERR_NONE）。新增API不得私造错误码值，需要细分失败原因时优先带出语义字段（如 `OnIdle` 的delayTime、`OnStartFail` 的errCode透传）。
- `Publish` 失败除返回false外对象被 `publishObj_` 持有（防析构）——调用方不得以"失败即可重new重试"理解失败路径。

## 权限与安全

- IPC入口三段校验：接口token（`ohos.localabilitymanager.accessToken`）→ 按交易码映射权限（默认 `ohos.permission.MANAGE_SYSTEM_ABILITY`；SYSTEM_ABILITY_EXT_TRANSACTION→`ohos.permission.ACCESS_EXT_SYSTEM_ABILITY`；SERVICE_CONTROL_CMD_TRANSACTION→`ohos.permission.CONTROL_SVC_CMD`）→ AccessTokenKit校验。映射改动点集中在 `services/safwk/src/local_ability_manager_stub.cpp` 的 `CheckPermission`，新增交易必须在此处确定权限档位。
- `safwk_support_access_token`（`var.gni`）控制调用方校验开关，access_token部件缺失时自动降级——新增校验逻辑须尊重该开关。
- fd类交易（IpcStat/FfrtStat/ServiceControlCmd）必须使用FDSAN标签接管并 `fdsan_close_with_tag` 关闭，禁止裸close透传fd。
- 敏感信息：日志与dump不得输出调用方token内容、系统参数明文；svc透传参数记日志时仅记参数串与uid/pid（见 `svc/src/svc_control.cpp` 现行做法）。
- trust JSON（`etc/profile/foundation_trust.json`）为安全门控：条目增删属破坏性变更，需安全评审（AGENTS.md专家约束第12、15条）。

## 兼容性与版本

- **IPC与序列化**：`SafwkInterfaceCode` 交易码冻结（禁删改重排、只追加，且samgr仓枚举与本仓注册表双仓同步评审）；`OnDemandReasonExtraData` 的Marshalling布局是跨进程契约，samgr与本仓两侧同改同测。
- **符号边界**：三个versionscript是发布物的对外符号真值——`interfaces/innerkits/safwk/libsystem_ability_fwk.versionscript`（通配导出）、`interfaces/innerkits/safwk/libapi_cache_manager.versionscript`、`interfaces/innerkits/safwk/rust/libsystem_ability_fwk_rust.versionscript`。公开签名变更先改符号表再改实现，确保不出现"声明了但未导出"。
- **枚举与ID**：SA ID唯一登记处在samgr仓 `foundation/systemabilitymgr/samgr/interfaces/innerkits/samgr_proxy/include/system_ability_definition.h`（1~0x00ffffff），本仓引用点（svc的 `SvcCmd`、trust JSON的said、profile的saId）不得出现未登记值；`OnDemandReasonId` 七值冻结，新增只追加。
- **编译依赖方向**：safwk→samgr为链接依赖（samgr_proxy/samgr_common）；samgr→safwk仅链接 `system_ability_ondemand_reason` 静态库——该循环为设计预期，不得扩大反向面（AGENTS.md专家约束第10条）。
- **innerapi标签**：`system_ability_fwk` 与 `api_cache_manager` 均为 `platformsdk_indirect` + `sasdk`，变更需按innerapi流程评审。
- HDI/NDK/公共API面：本仓无，不适用。

## syscap与产品适配

- `bundle.json` 声明 `adapted_system_type` 仅standard；innerkits接口不走syscap声明（内部API不syscap门控）。
- 特性开关与API行为的关系（`config.gni`）：`safwk_enable_run_on_demand_qos`（默认false，按需拉起SA时提升线程优先级）、`safwk_feature_support_saspawn`（默认false，启用后构建 `sa_start` 目标走fork优化路径，实现 `services/safwk/src/system_ability_start.cpp`）。新增特性必须走declare_args并在 `bundle.json` 的features登记。
- 测试插桩：`safwk_feature_coverage` 与 `test/resource/BUILD.gn` 的coverage_flags配置关联，业务代码不得内嵌插桩逻辑。

## DFX要求

- SA生命周期转换（OnStart/OnStop）耗时必须经HiSysEvent适配器上报（调用点在 `services/safwk/src/system_ability.cpp`；适配器定义在samgr仓 `foundation/systemabilitymgr/samgr/services/dfx/include/hisysevent_adapter.h`）。
- sa_main退出路径必须调用 `ReportSaMainExit` 并传入原因字符串（范例见 `services/safwk/src/main.cpp`）。
- HiLog：标签 `SAFWK`、domain 0xD001810（`services/safwk/include/safwk_log.h`）；Rust侧标签 `SAFWKRUST` 同domain。新增模块日志必须用该domain。
- 新增耗时操作应可通过hitrace追踪（LSA已用 `GetTraceTag` 打点，参照现有调用方式）。
- 构建硬性安全件：sa_main/system_ability_fwk/svc/api_cache_manager的 `sanitize` 块强制CFI+CFI_CROSS_DSO+PAC（`branch_protector_ret`），豁免仅限充分理由并登记 `cfi_blocklist.txt`。

## 变更检查清单

### 新增API

- [ ] 声明位置符合"命名与风格"规则；对应BUILD.gn与 `bundle.json` inner_kits已同步
- [ ] 权限/syscap/适配范围已评估（新增IPC交易在 `CheckPermission` 有权限档位；新增特性走declare_args+features登记）
- [ ] versionscript符号表已追加；Rust新符号已同步rust侧versionscript
- [ ] 单测/接口测试已新增（测试目标：`test/services/safwk/unittest`、`test/svc/unittest`、`test/fuzztest/systemabilityfwk_fuzzer`）
- [ ] [api-inventory.md](api-inventory.md) 与 [safwk-Api.md](safwk-Api.md) 已同步新条目

### 修改API

- [ ] 签名/语义/返回值变化的影响域已核对（消费者视图中的已知消费方：全量SA进程、samgr、svc）
- [ ] 兼容性评估完成：交易码未重排、序列化布局两侧同步、versionscript未缩
- [ ] Proxy/Stub（本仓Stub与samgr仓Proxy）两侧已同步改动
- [ ] 相关知识条目已更新到新语义；`OnIdle`/`CancelIdle` 等语义敏感点已复核幂等与延时单位

### 删除/废弃API

- [ ] 消费方已确认（无消费或已迁移）；deprecated标注与替代说明已给出
- [ ] 交易码/枚举只标废弃不删值（IPC码冻结）；versionscript在废弃期满后再移除导出
- [ ] [api-inventory.md](api-inventory.md) 稳定性边界声明未违反（IPC码冻结、trust评审面）
