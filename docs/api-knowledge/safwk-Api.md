# safwk API实体知识

按API组组织，每组一张五维表：**接口定义、语义与场景、规格与约束、知识关联、代码与符号**。路径相对仓根；涉及的运行机制细节见 [../knowledge/](../knowledge/)（术语表、业务实体与技术机制），本页聚焦"对外契约"。

> 源码基线：`d17befb874d08880dbce8dfdbf944d7338b2364c`，生成日期：2026-11-20。

## SystemAbility基类（SA开发框架）

### 接口定义

| 子维度 | 内容 |
|---|---|
| 头文件与目标库 | `interfaces/innerkits/safwk/system_ability.h`（目标 `system_ability_fwk`，产物安装到设备的 platformsdk 目录；innerapi标签 `platformsdk_indirect` 与 `sasdk`） |
| 关键方法 | `static bool MakeAndRegisterAbility(SystemAbility*)` — 把SA对象登记进本进程LSA表；`REGISTER_SYSTEM_ABILITY_BY_ID(abilityClassName, systemAbilityId, runOnCreate)` — 静态初始化阶段注册宏；`bool Publish(sptr<IRemoteObject>)` — 向samgr登记SA远端对象（AddSystemAbility）；`bool AddSystemAbilityListener(int32_t)`/`RemoveSystemAbilityListener(int32_t)` — 监听其他SA上下线；`sptr<IRemoteObject> GetSystemAbility(int32_t)` — 进程内经samgr取目标SA代理；`bool OnStartFail(int32_t errCode)` — 向samgr上报启动失败；`bool CancelIdle()` — IDLE态回ACTIVE；`static void StopAbility(int32_t)` — 从samgr移除SA；`SystemAbilityState GetAbilityState()` — 查询状态机 |
| 生命周期回调（子类覆写） | `OnStart()`/`OnStart(const SystemAbilityOnDemandReason&)`、`OnStop()`/`OnStop(reason)`、`OnIdle(reason)` 返回int32_t延时值、`OnActive(reason)`、`OnDump()`、`OnAddSystemAbility(said, deviceId)`/`OnRemoveSystemAbility`、`OnDeviceLevelChanged(type, level, action)`、`OnExtension(extension, data, reply)` 返回int32_t、`OnSvcCmd(fd, args)` 返回int32_t |
| 数据类型 | `SystemAbilityState` 枚举（NOT_LOADED=0、ACTIVE、IDLE）；构造 `SystemAbility(bool runOnCreate=false)` 与 `SystemAbility(int32_t systemAbilityId, bool runOnCreate=false)`；profile注入的私有属性经friend类 `LocalAbilityManager` 设置（libPath/dependSa/dependTimeout/distributed/dumpLevel/capability/permission） |
| 获取方式 | SA开发者继承并经注册宏在静态初始化时构造；实例由LSA持有并调度。登记入口 `SystemAbility::MakeAndRegisterAbility`，LSA单例 `LocalAbilityManager::GetInstance()`（见 `services/safwk/include/local_ability_manager.h`） |

### 语义与场景

| 子维度 | 内容 |
|---|---|
| 接口语义 | 进程内SA承载框架：注册进本地表（MakeAndRegisterAbility）≠ 对外可见（须Publish成功）；`Publish` 返回true表示samgr已受理并登记（同步返回登记结果）；`CancelIdle` 在非IDLE态直接返回true（幂等，"已在活跃态视为成功"）；`OnIdle` 的返回值是延时毫秒数，由samgr据此调度卸载 |
| 典型调用流程 | 注册宏静态构造 → sa_main加载profile → LAM按bootPhase并行调度 `OnStart` → 子类在 `OnStart` 内调用 `Publish(this)` → samgr登记、状态转ACTIVE → 依赖方经 `AddSystemAbilityListener` 收到 `OnAddSystemAbility` |
| 前置条件 | SA已配置profile（saId/libPath等由LSA从SaProfile注入）；`Publish`/`GetSystemAbility` 依赖samgr就绪（构造函数中禁止调用 `GetSystemAbility`，须在OnStart中调用） |
| 后置状态 | `Publish` 成功：abilityState_转ACTIVE、对外可见；失败：publishObj_已持有对象防自动析构（失败路径有状态残留，不等于"可安全重试无副作用"）；`OnStartFail` 仅上报samgr，不回滚本地表 |

### 规格与约束

| 子维度 | 内容 |
|---|---|
| 权限与授权 | 本组为进程内C++ API，无AccessToken校验；但Publish最终落到samgr的 `AddSystemAbility`（其IPC权限约束见samgr侧契约） |
| 错误码 | 本组方法多返回bool（true成功/false失败），无本仓专属错误码头文件；`OnStartFail` 的errCode由SA定义并透传samgr记录 |
| 线程与并发 | OnStart禁止阻塞（会卡住整个进程启动、依赖链级超时）；框架内部任务走FFRT（`services/safwk/include/ffrt_handler.h` 的 `FFRTHandler::PostTask`/`RemoveTask`），SA侧禁止用std::thread替代；实例内部以 `abilityLock`（recursive_mutex）保护状态 |
| 容量与配额 | SA ID合法范围：FIRST_SYS_ABILITY_ID(1) ~ LAST_SYS_ABILITY_ID(0x00ffffff)（校验见 `services/safwk/src/local_ability_manager_stub.cpp` 的 `CheckInputSysAbilityId`，枚举定义在samgr仓 `system_ability_definition.h`）；dependTimeout有效范围[200, 60000]毫秒、默认6000（`services/safwk/include/local_ability_manager.h`）；进程名最长15字节 |
| 稳定性等级 | 对外符号以 `interfaces/innerkits/safwk/libsystem_ability_fwk.versionscript` 为准（通配导出 `SystemAbility*`、`Publish*`、`MakeAndRegisterAbility*` 等）；公开签名变更需评估全量SA进程，详见 [api-conventions.md](api-conventions.md) |

### 知识关联

| 子维度 | 内容 |
|---|---|
| 上游依赖 | samgr（`samgr_proxy`/`samgr_common`，注册与查询都经SystemAbilityManagerProxy）；init（sa_main由init拉起）；FFRT/hilog/hitrace |
| 下游影响 | Publish成功后SA对全系统可见（samgr登记+订阅通知）；`OnIdle`/`CancelIdle` 驱动按需卸载调度 |
| 平级关联 | samgr仓 `SystemAbilityManager` 是"管理端"（跨进程注册/查询/订阅），本类是"被承载端"（进程内生命周期），二者互补；生命周期机制详见 [业务实体知识](../knowledge/safwk-Entity.md) 与 [术语表](../knowledge/glossary.md) |

### 代码与符号

| 子维度 | 内容 |
|---|---|
| 接口定义 | `interfaces/innerkits/safwk/system_ability.h` |
| 实现入口 | `services/safwk/src/system_ability.cpp`（Publish/CancelIdle/OnStartFail等）；调度方 `services/safwk/src/local_ability_manager.cpp` |
| IPC接口码/协议 | 进程内API无专属IPC码；Publish等跨samgr调用使用samgr仓交易码 |
| 测试参考 | `test/services/safwk/unittest/system_ability_test.cpp`；完整SA范例 `test/services/safwk/unittest/listen_ability`（含注册宏、OnStart、Publish、AddSystemAbilityListener用法）；fuzz：`test/fuzztest/systemabilityfwk_fuzzer` |

## 按需原因与附加数据（SystemAbilityOnDemandReason）

### 接口定义

| 子维度 | 内容 |
|---|---|
| 头文件与目标库 | `interfaces/innerkits/safwk/system_ability_ondemand_reason.h`（目标 `system_ability_ondemand_reason` 静态库；同文件也随 `system_ability_fwk` 共享库发布） |
| 关键方法 | `SystemAbilityOnDemandReason`：`GetId`/`SetId(OnDemandReasonId)`、`GetName`/`SetName`、`GetValue`/`SetValue`、`GetExtraDataId`/`SetExtraDataId`、`HasExtraData`、`SetExtraData(OnDemandReasonExtraData&)`、`GetExtraData`；构造 `(reasonId, reasonName, reasonValue, extraDataId)` |
| 数据类型 | `OnDemandReasonId` 枚举：INTERFACE_CALL=0、DEVICE_ONLINE=1、SETTING_SWITCH=2、PARAM=3、COMMON_EVENT=4、TIMED_EVENT=5、UNREF_EVENT=6；`OnDemandReasonExtraData`（Parcelable，含code/data/want键值表，默认code=-1）；`extraDataId_` 默认-1（无附加数据） |
| 获取方式 | 作为生命周期回调入参由框架构造传入（`OnStart(reason)`/`OnIdle`/`OnActive`/`OnStop(reason)`）；SA侧不直接构造 |

### 语义与场景

| 子维度 | 内容 |
|---|---|
| 接口语义 | 承载"为什么启停我"的上下文：reasonId标识触发源类别，name/value为源侧字符串语义；`extraDataId` 是samgr侧附加数据的句柄——框架在启动SA时按需经samgr `GetOnDemandReasonExtraData` 拉取并填充（见 `services/safwk/src/system_ability.cpp` 的 `GetOnDemandReasonExtraData`） |
| 典型调用流程 | samgr决策加载（携带extraDataId）→ sa_main/LSA构造reason → SA覆写的 `OnStart(reason)` 收到完整结构 → `HasExtraData` 为真时读 `GetExtraData` 取code/data/want |
| 前置条件 | 附加数据依赖samgr可访问；普通启动（无附加数据）时 `HasExtraData` 为假 |
| 后置状态 | 只读结构，无副作用；want为 `std::map<std::string, std::string>` 键值表 |

### 规格与约束

| 子维度 | 内容 |
|---|---|
| 权限与授权 | 无（进程内数据结构） |
| 错误码 | 无专属错误码；拉取附加数据失败时框架仅记日志，回调仍以无附加数据语义执行 |
| 线程与并发 | Parcelable，跨进程传递须经Marshalling；进程内传递无并发约束 |
| 容量与配额 | 无 |
| 稳定性等级 | 序列化布局为跨进程契约（samgr与本仓共同编解码，samgr链接本仓 `system_ability_ondemand_reason` 静态库——设计内双向依赖，见 [架构设计及约束](../knowledge/architecture.md)）；`OnDemandReasonId` 枚举值冻结，新增只追加 |

### 知识关联

| 子维度 | 内容 |
|---|---|
| 上游依赖 | samgr按需事件（OnDemandEvent）经sa_main argv协议传入（见"SA进程接入配置"组） |
| 下游影响 | SA按reason分支初始化策略；`OnIdle` 场景中reason告知卸载缘由 |
| 平级关联 | 概念定义见 [术语表](../knowledge/glossary.md)（生命周期原因、附加数据两节）；与samgr仓 `sa_profiles.h` 的按需策略结构（startOnDemand/stopOnDemand）配合构成按需加载闭环 |

### 代码与符号

| 子维度 | 内容 |
|---|---|
| 接口定义 | `interfaces/innerkits/safwk/system_ability_ondemand_reason.h` |
| 实现入口 | `services/safwk/src/system_ability_ondemand_reason.cpp` |
| IPC接口码/协议 | `OnDemandReasonExtraData::Marshalling`/`Unmarshalling`（Parcelable协议）；附加数据经samgr `GetOnDemandReasonExtraData(extraDataId, parcel)` 传递 |
| 测试参考 | `test/services/safwk/unittest/system_ability_ondemand_reason_test.cpp` |

## IPC响应缓存（ApiCacheManager）

### 接口定义

| 子维度 | 内容 |
|---|---|
| 头文件与目标库 | `interfaces/innerkits/safwk/api_cache_manager.h`（目标 `api_cache_manager` 共享库）；配套模板 `interfaces/innerkits/safwk/expire_lru_cache.h` |
| 关键方法 | `static ApiCacheManager& GetInstance()` 单例；`void AddCacheApi(descriptor, apiCode, expireTimeSec)` 登记可缓存接口；`void DelCacheApi(descriptor, apiCode)` 注销；`void ClearCache()` 三个重载（全清/按descriptor/按descriptor+apiCode）；`bool PreSendRequest(descriptor, apiCode, data, reply)` 命中查询并填reply；`bool PostSendRequest(descriptor, apiCode, data, reply)` 未命中后写缓存 |
| 数据类型 | 缓存键：`std::pair<std::u16string, uint32_t>`（Proxy的接口描述符+API码）；缓存条目：`ExpireLruCache<std::vector<uint8_t>, std::vector<uint8_t>>`（键=请求Parcel原始字节，值=响应字节） |
| 获取方式 | 单例 `ApiCacheManager::GetInstance()`，Proxy侧构造时调用 |

### 语义与场景

| 子维度 | 内容 |
|---|---|
| 接口语义 | Proxy侧透明短路高频只读IPC：`PreSendRequest` 返回true表示缓存命中且reply已写入缓存响应（**跳过真实IPC**）；返回false须走正常SendRequest，成功后 `PostSendRequest` 写缓存。注意：参数名 `expireTimeSec`，实际生效单位为**毫秒**（`ExpireLruCache` 内部 `expireTimeMilliSec_` 与毫秒时基 `GetTickCount` 比较；测试常量 `EXPIRE_TIME_3000MS=3000` 佐证3000毫秒语义） |
| 典型调用流程 | Proxy构造：AddCacheApi登记可缓存方法 → 每次调用：写完请求Parcel后 `PreSendRequest` → 命中则直接解析reply返回 → 未命中则 `Remote()->SendRequest` → 成功且响应合法后 `PostSendRequest` |
| 前置条件 | 请求Parcel已写完整（缓存键是Parcel原始字节，未写全会导致键不稳定）；仅适用于幂等只读接口 |
| 后置状态 | 命中不增加IPC计数；`AddCacheApi` 重复登记同一(descriptor, apiCode)为no-op（保留旧缓存与旧TTL）；响应变化类接口严禁接入，否则返回过期数据 |

### 规格与约束

| 子维度 | 内容 |
|---|---|
| 权限与授权 | 无（进程内缓存） |
| 错误码 | 无错误码，全部以bool表达命中/登记结果 |
| 线程与并发 | 线程安全：实例级 `cachesMutex_` + 每缓存内部锁；`ExpireLruCache` 全操作持锁 |
| 容量与配额 | 每接口LRU容量固定8条（`defaultCacheSize`，`services/safwk/src/api_cache_manager.cpp`）；TTL按AddCacheApi入参，负值被截为默认1000毫秒（`expire_lru_cache.h` 的 `DEFAULT_EXPIRE_TIME`） |
| 稳定性等级 | 对外符号冻结于 `interfaces/innerkits/safwk/libapi_cache_manager.versionscript`（按类方法逐一导出，非通配） |

### 知识关联

| 子维度 | 内容 |
|---|---|
| 上游依赖 | ipc_single（MessageParcel字节访问） |
| 下游影响 | 降低Proxy侧IPC频次（范例中用"send request计数"验证命中） |
| 平级关联 | 概念见 [术语表](../knowledge/glossary.md)（接口响应缓存节）；与samgr侧dynamic_cache（SA查询缓存）不是同一层——本组缓存的是"方法响应"，不是"SA代理对象" |

### 代码与符号

| 子维度 | 内容 |
|---|---|
| 接口定义 | `interfaces/innerkits/safwk/api_cache_manager.h` |
| 实现入口 | `services/safwk/src/api_cache_manager.cpp`；模板实现 `interfaces/innerkits/safwk/expire_lru_cache.h` |
| IPC接口码/协议 | 无（进程内）；缓存键依赖Parcel序列化字节布局 |
| 测试参考 | `test/services/safwk/unittest/api_cache_manager_test.cpp`、`test/services/safwk/unittest/expire_lru_cache_test.cpp`、`test/services/safwk/unittest/sa_proxy_cache_test.cpp`；标准用法范例 `test/services/safwk/unittest/test_sa_proxy_cache_ability/include/test_sa_proxy_cache_proxy.h`（登记）与 `test/services/safwk/unittest/test_sa_proxy_cache_ability/src/test_sa_proxy_cache_proxy.cpp`（Pre/Post骨架） |

## Rust SA绑定（system_ability_fwk）

### 接口定义

| 子维度 | 内容 |
|---|---|
| 头文件与目标库 | Rust crate `system_ability_fwk`（目标 `system_ability_fwk_rust`，入口 `interfaces/innerkits/safwk/rust/src/lib.rs`；C++桥接头 `interfaces/innerkits/safwk/rust/include/system_ability_wrapper.h`，桥代码经rust_cxx从 `wrapper.rs` 生成） |
| 关键方法 | `trait Ability`：`on_start(Handler)`、`on_stop()`、`on_dump()`、`on_idle(reason)->i32`、`on_active(reason)`、`on_start_with_reason(reason, handler)`、`on_stop_with_reason(reason)`、`on_system_ability_load_event(said, device_id)`、`on_system_ability_remove_event(said, device_id)`、`on_device_level_changed(change_type, level, action)`、`on_extension(extension, data, reply)->i32`、`build_system_ability(said, run_on_create)->Option<SystemAbility>`；`struct SystemAbility::register(self)`（消费所有权并注册）；`struct Handler`：`publish<A: RemoteStub>(ability)->bool`、`cancel_idle()->bool`、`add_system_ability_listen(said)->bool`、`remove_system_ability_listen(said)->bool` |
| 数据类型 | 与C++侧共享 `SystemAbilityOnDemandReason`（cxx桥），Rust侧回调与C++回调一一对应；`on_idle` 返回正数=延时毫秒数后进入idle、-1=中止idle、0=默认 |
| 获取方式 | 实现trait后在 `.init_array` 静态段调用 `build_system_ability(said, run_on_create)` 并 `register()`（文档示例见 `interfaces/innerkits/safwk/rust/src/exts.rs` 与 `interfaces/innerkits/safwk/rust/src/ability.rs`） |

### 语义与场景

| 子维度 | 内容 |
|---|---|
| 接口语义 | C++ `SystemAbility` 基类的Rust投影：cxx桥把Rust trait对象包成 `SystemAbilityWrapper`（C++侧持有），回调从C++分发回Rust；`publish` 对应C++ `Publish`，`cancel_idle` 对应 `CancelIdle` |
| 典型调用流程 | `.init_array` 静态构造 → trait实现者 `build_system_ability`（内部 `BuildSystemAbility` FFI）→ `register()` → on_start回调中 `handler.publish(RemoteStub实现)` |
| 前置条件 | 同C++侧（profile配置、samgr就绪）；crate名与so命名须符合sa_main加载匹配 |
| 后置状态 | register消费 `SystemAbility` 所有权（self语义）；能力表与C++ SA同一张LSA表 |

### 规格与约束

| 子维度 | 内容 |
|---|---|
| 权限与授权 | 无（进程内绑定） |
| 错误码 | `build_system_ability` 桥失败返回None；回调沿C++侧语义返回i32 |
| 线程与并发 | 回调线程沿C++侧调度；Rust实现侧自行保证内部可重入安全 |
| 容量与配额 | 同C++侧（SA ID范围、dependTimeout等）；编译期rustflags含 `-Zstack-protector=all` |
| 稳定性等级 | 导出符号按Rust mangled名精确冻结于 `interfaces/innerkits/safwk/rust/libsystem_ability_fwk_rust.versionscript`——**公开API增删必须同步该文件**，否则符号不导出 |

### 知识关联

| 子维度 | 内容 |
|---|---|
| 上游依赖 | `system_ability_fwk` C++库、rust_cxx、ipc_rust、hilog_rust |
| 下游影响 | Rust SA与C++ SA在同一进程内统一被LSA调度 |
| 平级关联 | Rust与派生桥约束见 [编码铁律](../knowledge/coding-standards.md)；与C++组"SystemAbility基类"语义逐条对应 |

### 代码与符号

| 子维度 | 内容 |
|---|---|
| 接口定义 | `interfaces/innerkits/safwk/rust/src/ability.rs`、`interfaces/innerkits/safwk/rust/src/exts.rs`、`interfaces/innerkits/safwk/rust/src/lib.rs` |
| 实现入口 | `interfaces/innerkits/safwk/rust/src/wrapper.rs`（cxx桥定义）、`interfaces/innerkits/safwk/rust/src/cxx/system_ability_wrapper.cpp` |
| IPC接口码/协议 | 无新增IPC面；`RemoteServiceStub`（桥接头内）把Rust RemoteStub接入IPC |
| 测试参考 | `interfaces/innerkits/safwk/rust/tests/basic.rs`、`interfaces/innerkits/safwk/rust/tests/entry.rs`；完整范例 `interfaces/innerkits/safwk/rust/examples/listen_rust_sa/src/lib.rs`（SA 1494，on_start内publish）、`interfaces/innerkits/safwk/rust/examples/audio_rust_sa`（Proxy/Stub对） |

## LSA进程内IPC契约（ILocalAbilityManager）

### 接口定义

| 子维度 | 内容 |
|---|---|
| 头文件与目标库 | 契约定义在**samgr仓**（跨仓登记）：接口 `foundation/systemabilitymgr/samgr/interfaces/innerkits/samgr_proxy/include/if_local_ability_manager.h`、交易码 `foundation/systemabilitymgr/samgr/interfaces/innerkits/samgr_proxy/include/safwk_ipc_interface_code.h`；本仓实现Stub（编译在 `system_ability_fwk` 库内），Proxy在samgr仓 `foundation/systemabilitymgr/samgr/interfaces/innerkits/samgr_proxy/include/local_ability_manager_proxy.h` |
| 关键方法（远端视角） | `StartAbility(said, eventStr)`、`StopAbility(said, eventStr)`、`ActiveAbility(said, activeReason json)`、`IdleAbility(said, idleReason json, delayTime&)`、`SendStrategyToSA(type, said, level, action&)`、`IpcStatCmdProc(fd, cmd)`、`FfrtStatCmdProc(fd, cmd)`、`FfrtDumperProc(result&)`、`SystemAbilityExtProc(extension, said, callback, isAsync)`、`ServiceControlCmd(fd, said, args)` |
| 数据类型 | 交易码枚举 `SafwkInterfaceCode`（1~10）：START_ABILITY=1、STOP_ABILITY=2、ACTIVE_ABILITY=3、IDLE_ABILITY=4、SEND_STRATEGY_TO_SA=5、IPC_STAT_CMD=6、FFRT_DUMPER=7、SYSTEM_ABILITY_EXT=8、SERVICE_CONTROL_CMD=9、FFRT_STAT_CMD=10；统计命令枚举 IPC_STAT_CMD_START/STOP/GET=0/1/2；`SystemAbilityExtensionPara` 扩展回调基类（data_/reply_指针+InputParaSet/OutputParaGet） |
| 获取方式 | 远端经samgr取LSA代理（svc工具经 `GetLocalAbilityManagerProxy(saId)`）；接口描述符 `OHOS.ILocalAbilityManager`，接口token `ohos.localabilitymanager.accessToken` |

### 语义与场景

| 子维度 | 内容 |
|---|---|
| 接口语义 | samgr/工具向LSA进程下发的**控制通道**：启停指定SA（Start/Stop Ability）、按需状态机驱动（Active/Idle——IdleAbility经引用带出delayTime）、策略下发（SendStrategyToSA）、诊断统计（IPC/FFRT统计与dump）、扩展事务（SystemAbilityExtProc）、svc命令转发（ServiceControlCmd）。Start/Stop类交易返回ERR_NONE只表示"Stub分发执行完成"，SA业务成败以LSA内部日志为准 |
| 典型调用流程 | samgr决策加载 → Proxy封包（接口token+权限）→ 本仓 `OnRemoteRequest`：先校验接口token（`EnforceInterceToken`，不匹配直接ERR_PERMISSION_DENIED）→ 按交易码查AccessToken权限（`CheckPermission`）→ `memberFuncMap_` 分发到 `StartAbilityInner` 等 → LAM执行 `OnStartAbility`/`OnStopAbility` |
| 前置条件 | 调用方需持有对应权限（见下）；LSA进程已由sa_main拉起并把自身代理登记到samgr |
| 后置状态 | Start/Stop成功后SA状态机迁移并触发本地监听通知；IdleAbility把SA转IDLE并回传延时值；权限拒绝路径无副作用 |

### 规格与约束

| 子维度 | 内容 |
|---|---|
| 权限与授权 | 默认交易需 `ohos.permission.MANAGE_SYSTEM_ABILITY`；SYSTEM_ABILITY_EXT_TRANSACTION 需 `ohos.permission.ACCESS_EXT_SYSTEM_ABILITY`；SERVICE_CONTROL_CMD_TRANSACTION 需 `ohos.permission.CONTROL_SVC_CMD`（映射见 `services/safwk/src/local_ability_manager_stub.cpp` 的 `CheckPermission`）；校验经AccessTokenKit，`safwk_support_access_token`（`var.gni`）控制是否启用调用方校验 |
| 错误码 | token/权限失败返回ERR_PERMISSION_DENIED；SA ID非法或读取失败返回ERR_NULL_OBJECT/INVALID_DATA（ipc与c_utils公共错误码，本仓无专属错误码头文件） |
| 线程与并发 | Stub在IPC线程池回调；fd类交易以FDSAN标签管理属主（FDSAN_TAG_IPC_STAT/FFRT_STAT/SVC_CTRL，用后 `fdsan_close_with_tag` 关闭） |
| 容量与配额 | SA ID校验范围1~0x00ffffff；事件串/扩展名非空校验 |
| 稳定性等级 | **IPC码冻结**：`SafwkInterfaceCode` 禁删改重排，新码只追加且须同步samgr仓枚举与本仓 `memberFuncMap_` 注册（双仓评审） |

### 知识关联

| 子维度 | 内容 |
|---|---|
| 上游依赖 | samgr（Proxy侧与本进程内samgr代理）；AccessTokenKit |
| 下游影响 | LSA状态机与本地能力表（`localAbilityMap_`）；`ServiceControlCmd` 最终分发到SA的 `OnSvcCmd` |
| 平级关联 | 与samgr仓 `SystemAbilityManager` 的管理通道（对外登记/查询）互补；本通道是"进程内控制面"。IPC机制详见 [技术机制知识](../knowledge/safwk-Technology.md) |

### 代码与符号

| 子维度 | 内容 |
|---|---|
| 接口定义 | samgr仓 `foundation/systemabilitymgr/samgr/interfaces/innerkits/samgr_proxy/include/if_local_ability_manager.h`（跨仓，kit归属samgr组件） |
| 实现入口 | Stub：`services/safwk/include/local_ability_manager_stub.h` + `services/safwk/src/local_ability_manager_stub.cpp`；业务实现：`services/safwk/src/local_ability_manager.cpp`（`LocalAbilityManager`） |
| IPC接口码/协议 | `foundation/systemabilitymgr/samgr/interfaces/innerkits/samgr_proxy/include/safwk_ipc_interface_code.h`（enum SafwkInterfaceCode，跨仓） |
| 测试参考 | `test/services/safwk/unittest/local_ability_manager_stub_test.cpp`（Stub分发与权限路径）；`test/services/safwk/unittest/sa_mock_permission.cpp`（测试权限Mock） |

## svc命令行工具

### 接口定义

| 子维度 | 内容 |
|---|---|
| 头文件与目标库 | `svc/include/svc_control.h`（目标 `svc`，可执行文件安装到设备的 system/bin 目录，入口 `svc/src/main.cpp`） |
| 关键方法 | `SvcControl::Main(argc, argv, outFd)` 单一入口；`Parse`/`ParseCmd` 解析；`HelpInfo(fd)` 打印用法 |
| 数据类型 | `SvcCmd` 枚举：WIFI_CMD=1120、BLUETOOTH_CMD=1130、NEARLINK_CMD=1190（三域目标SA ID，直接对应samgr `system_ability_definition.h` 的WIFI_DEVICE_SA_ID等）、HELP_CMD=-1、错误码 ARGS_CNT_NOT_ENOUGH=-4/ARGS_CNT_EXCEED=-3/ARGS_INVALID=-2 |
| 获取方式 | 设备shell直接执行：`svc wifi enable`、`svc bluetooth disable`、`svc nearlink help`（用法行原文见 `svc/src/svc_control.cpp` 的 `HelpInfo`） |

### 语义与场景

| 子维度 | 内容 |
|---|---|
| 接口语义 | 面向wifi/bluetooth/nearlink三域SA的svc控制命令转发器（**非通用SA控制工具**，AGENTS.md明确）；`enable`/`disable`/`help` 的业务语义由目标SA的 `OnSvcCmd` 实现解释，svc只负责路由与透传 |
| 典型调用流程 | 解析命令得目标SA ID → `GetLocalAbilityManagerProxy(saId)`（取不到先 `LoadSystemAbility(saId, 4s)` 再取）→ `iface_cast<ILocalAbilityManager>` → `ServiceControlCmd(outFd, saId, args)` → Stub鉴权后LAM分发到SA `OnSvcCmd(fd, args)` |
| 前置条件 | samgr可用；调用方进程持有 `ohos.permission.CONTROL_SVC_CMD`（Stub侧校验）；目标SA需实现 `OnSvcCmd` |
| 后置状态 | 执行结果直接dprintf到stdout fd（该fd经IPC传入SA侧，SA把命令输出写回该fd）；工具退出码0成功/-1失败 |

### 规格与约束

| 子维度 | 内容 |
|---|---|
| 权限与授权 | 需 `ohos.permission.CONTROL_SVC_CMD`（映射在Stub `CheckPermission`） |
| 错误码 | 解析失败打印 "argument invalid"/"argument's cnt exceed"/"argument's cnt not enough" 并回显用法（`CmdErrorToString`）；目标SA取不到时打印获取失败原因 |
| 线程与并发 | 单进程单次调用；`TIME_OUT=4`（LoadSystemAbility等待4秒） |
| 容量与配额 | 参数个数[2, 64]（ARG_MIN_COUNT/ARG_MAX_COUNT）；单参数长度≤256字符（SINGLE_ARG_MAXLEN）；argv[0]与命令名两段不透传，其余参数转u16string透传 |
| 稳定性等级 | 子命令集与输出文案自由演进；新增目标域需改 `SvcCmd` 枚举、`ParseCmd` 选项表与HelpInfo文案（三处同改） |

### 知识关联

| 子维度 | 内容 |
|---|---|
| 上游依赖 | samgr_proxy（LSA代理获取、按需LoadSystemAbility） |
| 下游影响 | 目标SA的 `OnSvcCmd` 实现（各目标SA仓内定义其子命令语义） |
| 平级关联 | 与hidumper的SA dump通道（`hidumper -s <said>`）互补：svc承载业务开关，hidumper承载诊断；工具背景见 [架构设计及约束](../knowledge/architecture.md) |

### 代码与符号

| 子维度 | 内容 |
|---|---|
| 接口定义 | `svc/include/svc_control.h` |
| 实现入口 | `svc/src/svc_control.cpp`（命令表在 `ParseCmd`）、`svc/src/main.cpp` |
| IPC接口码/协议 | 走ILocalAbilityManager的SERVICE_CONTROL_CMD_TRANSACTION（码9）；fd经Parcel FileDescriptor传递 |
| 测试参考 | `test/svc/unittest/src/svc_control_test.cpp`、`test/svc/unittest/src/svc_test.cpp` |

## SA进程接入配置（cfg与Profile JSON）

### 接口定义

| 子维度 | 内容 |
|---|---|
| 头文件与目标库 | 实例文件：`etc/profile/foundation.cfg`、`etc/profile/subfoundation/subfoundation.cfg`（目标 `foundation_cfg`/`subfoundation_cfg`，安装到设备的 init 配置目录）；SA Profile JSON schema定义在samgr仓 `foundation/systemabilitymgr/samgr/interfaces/innerkits/common/include/sa_profiles.h`（跨仓，解析器为samgr `ParseUtil`，本仓消费） |
| 关键声明项 | cfg服务项：name、path（形如 sa_main + profile JSON绝对路径）、uid/gid、critical、permission、caps、jobs、bootevents；Profile JSON：process、saId、libPath、dependSa、dependTimeout、runOnCreate、distributed、dumpLevel、bootPhase、startOnDemand/stopOnDemand、recycleStrategy、extension、cacheCommonEvent、independentUnload（`SaProfile` 全字段） |
| 数据类型 | init cfg为JSON（services/jobs结构）；Profile JSON为单systemability节点；sa_main入口参数：`sa_main <profile路径>` + 可选按需事件串 `saId#eventId#name#value#extraDataId`（5段，`#`分隔，整串≤2000字符）+ 可选 `-m key:value` mallopt串 |
| 获取方式 | init按cfg拉起sa_main进程；profile路径默认为设备上的 /system/usr/default.json（`services/safwk/src/main.cpp` 的 `DEFAULT_JSON`），foundation/subfoundation实例经cfg传设备上的 /system/profile/foundation.json 等 |

### 语义与场景

| 子维度 | 内容 |
|---|---|
| 接口语义 | SA接入声明闭环："SA开发四件套"中的三件（profile JSON、cfg、编译期 `ohos_sa_profile` 规则）+ sa_main装载协议。sa_main按profile路径解析进程名（文件名去扩展名，≤15字节）并装载该进程的全部SA；按需事件串仅在按需拉起（argc>2）时携带 |
| 典型调用流程 | init按cfg启动 `sa_main <profile>` → 解析profile得进程SA清单 → trust过滤 → runOnCreate的SA按bootPhase并行启动；按需场景samgr经init带事件串重启sa_main → `SetStartReason` → 只初始化目标SA |
| 前置条件 | **进程名三处一致**：cfg服务名 = profile JSON的process字段 = sa_main由文件名推导的进程名（不一致导致按需加载静默失败）；SA动态库命名 `libXXX.z.so`（sa_main的dlopen匹配模式）；profile路径必须含 `.json` |
| 后置状态 | sa_main错误路径（profile路径非法、saId非法、事件串格式错）调用 `ReportSaMainExit` 上报后退出；foundation进程critical=[1,4,240]（4次/240秒内重启），subfoundation critical=[0,...]为非关键进程 |

### 规格与约束

| 子维度 | 内容 |
|---|---|
| 权限与授权 | cfg内permission/permission_acls/kernel_permission声明进程级权限（foundation.cfg约百项）；foundation进程secon `u:r:foundation:s0`；cfg文件本身由产品/进程Owner维护 |
| 错误码 | sa_main不返回业务错误码，异常路径直接日志+退出；profile解析失败时LSA记 `ParseSaProfiles failed` |
| 线程与并发 | 首启SA按bootPhase经线程池并行启动（单进程任务池上限20，`services/safwk/include/local_ability_manager.h`） |
| 容量与配额 | Profile JSON**每个文件只能一个systemability节点**（多节点编译失败）；dependTimeout [200, 60000]毫秒，默认6000，超范围截断；sa_main argc范围[2, 64]；事件串5段格式缺一即拒绝 |
| 稳定性等级 | cfg为进程Owner产物（随产品演进）；Profile JSON schema由samgr仓冻结（跨仓同步点）；**源真值在各子系统sa_profile源目录，禁止改out目录生成物** |

### 知识关联

| 子维度 | 内容 |
|---|---|
| 上游依赖 | init（服务生命周期）、samgr（ParseUtil解析、SaProfile schema、`ohos_sa_profile` 构建规则） |
| 下游影响 | sa_main进程内LSA初始化策略（bootPhase、依赖等待、按需注册）；进程重启行为（critical/restart job） |
| 平级关联 | 受信过滤见"受信SA列表"组；装载与阶段机制详见 [技术机制知识](../knowledge/safwk-Technology.md)（启动参数、Profile与Trust过滤及加载策略两节）；saspawn优化（目标 `sa_start`，特性 `safwk_feature_support_saspawn` 默认关闭，实现 `services/safwk/src/system_ability_start.cpp`） |

### 代码与符号

| 子维度 | 内容 |
|---|---|
| 接口定义 | `etc/profile/foundation.cfg`、`etc/profile/subfoundation/subfoundation.cfg`；schema：samgr仓 `foundation/systemabilitymgr/samgr/interfaces/innerkits/common/include/sa_profiles.h`（跨仓） |
| 实现入口 | `services/safwk/src/main.cpp`（argv解析/进程名）、`services/safwk/src/local_ability_manager.cpp`（`DoStartSAProcess`/`InitSystemAbilityProfiles`） |
| IPC接口码/协议 | 无（启动装载协议，非IPC面） |
| 测试参考 | `test/services/safwk/unittest/local_ability_manager_test.cpp`（初始化与启动流程）；saspawn：`test/services/safwk/unittest/system_ability_start_test.cpp` |

## 受信SA列表（trust JSON）

### 接口定义

| 子维度 | 内容 |
|---|---|
| 头文件与目标库 | `etc/profile/foundation_trust.json`、`etc/profile/subfoundation/subfoundation_trust.json`（目标 `foundation_trust`/`subfoundation_trust`，ohos_prebuilt_etc安装到设备的 system/profile 目录） |
| 关键声明项 | 顶层两字段：`process`（进程名）与 `said`（允许在该进程加载的SA ID数组）；foundation当前17项（180/182/183/185/401/501/1404/3203/3204/3299/3501/3704/4606/4607/6105/6200/66568），subfoundation 5项（185/403/3203/3204/66568） |
| 数据类型 | 纯JSON数组；SA ID取值须在samgr `system_ability_definition.h` 登记范围内 |
| 获取方式 | 运行时按进程名拼接设备路径 `<前缀><process>_trust.json`（`services/safwk/src/local_ability_manager.cpp` 的 `PREFIX`+`SUFFIX`，前缀为设备 system/profile 目录）后解析 |

### 语义与场景

| 子维度 | 内容 |
|---|---|
| 接口语义 | 进程级安全门控：trust文件存在时，profile清单中不在"进程对应said集合"内的SA被剔除，**不加载且只记HILOGW日志（静默过滤，不报错）**；解析失败或映射为空时不做过滤（宽松失败语义，以装载为先） |
| 典型调用流程 | sa_main解析profile得候选SA清单 → 拼trust路径并 `CheckPathExist` → 存在则 `ParseTrustConfig` → 逐SA比对said集合 → 未命中项 `RemoveSaProfile` 剔除 → 继续bootPhase初始化 |
| 前置条件 | 进程名与JSON内process字段一致（与三处一致约束同源） |
| 后置状态 | 被剔除SA在本进程本次生命周期内不装载；trust条目不删除，仅影响装载集合 |

### 规格与约束

| 子维度 | 内容 |
|---|---|
| 权限与授权 | 文件本身无运行时权限约束；**条目变更属安全评审面**（AGENTS.md专家约束第12、15条列为破坏性变更，需人工确认） |
| 错误码 | 无（静默过滤语义） |
| 线程与并发 | 进程初始化单线程阶段解析一次 |
| 容量与配额 | 无条目数上限；仅约束SA ID合法范围 |
| 稳定性等级 | 安全门控配置：条目增删随SA入驻/退役评审，格式冻结（process+said两字段） |

### 知识关联

| 子维度 | 内容 |
|---|---|
| 上游依赖 | samgr `ParseUtil::ParseTrustConfig`（解析器）、SA ID注册表 |
| 下游影响 | 决定foundation/subfoundation进程的实际可装载SA集合（安全边界） |
| 平级关联 | 概念见 [术语表](../knowledge/glossary.md)（受信集合节）与 [业务实体知识](../knowledge/safwk-Entity.md)（运行配置与受信集合实体）；与"SA进程接入配置"组共同构成装载过滤链 |

### 代码与符号

| 子维度 | 内容 |
|---|---|
| 接口定义 | `etc/profile/foundation_trust.json`、`etc/profile/subfoundation/subfoundation_trust.json` |
| 实现入口 | `services/safwk/src/local_ability_manager.cpp`（`CheckTrustSa`、`InitSystemAbilityProfiles`） |
| IPC接口码/协议 | 无（配置面） |
| 测试参考 | `test/services/safwk/unittest/local_ability_manager_test.cpp`（CheckTrustSa001等用例覆盖"not all allow"过滤路径） |

## SA权限描述（permission_desc JSON）

### 接口定义

| 子维度 | 内容 |
|---|---|
| 头文件与目标库 | `etc/profile/foundation_permission_desc.json`、`etc/profile/subfoundation/subfoundation_permission_desc.json`（**当前未被 `etc/profile/BUILD.gn` 声明为构建目标，不随镜像安装**） |
| 关键声明项 | 四节：`permissions`（name/said/description——权限归属哪个SA的描述）、`restart`（进程重启联动动作）、`mkdir`（启动期目录创建）、`bootevents`（SA自定义就绪事件） |
| 数据类型 | 纯JSON；said可为字符串或字符串数组（如"183"、["180"]） |
| 获取方式 | 待核实（仓内与foundation/base/startup/base/security/base/hiviewdfx等目录均未发现运行时读取方；两文件也未在bundle.json的base_group或inner_kits中出现） |

### 语义与场景

| 子维度 | 内容 |
|---|---|
| 接口语义 | 面向人工/工具链的"进程内SA↔权限归属"描述文档：foundation.cfg把整进程权限一次性授予，本文件补充说明每项权限服务于哪个SA（description字段自述用途）；restart/mkdir/bootevents节描述各SA对foundation.cfg内同名动作/事件的所有权 |
| 典型调用流程 | 无运行时流程（依据上一行"待核实"结论：无代码消费证据） |
| 前置条件 | 无 |
| 后置状态 | 无运行时影响；作为foundation.cfg权限清单的语义注释与评审依据 |

### 规格与约束

| 子维度 | 内容 |
|---|---|
| 权限与授权 | 文件内容与foundation.cfg的permission清单强关联（cfg是生效侧，本文件是描述侧） |
| 错误码 | 无 |
| 线程与并发 | 无 |
| 容量与配额 | 无 |
| 稳定性等级 | 待核实（若确认为纯文档性文件则自由演进；若存在外部工具链消费则需同步——当前无消费证据） |

### 知识关联

| 子维度 | 内容 |
|---|---|
| 上游依赖 | 无代码依赖 |
| 下游影响 | 无（运行时未消费） |
| 平级关联 | foundation.cfg的permission/permission_acls是生效配置；本组文件仅作归属描述，勿把权限描述错当授权来源 |

### 代码与符号

| 子维度 | 内容 |
|---|---|
| 接口定义 | `etc/profile/foundation_permission_desc.json` |
| 同族实例 | `etc/profile/subfoundation/subfoundation_permission_desc.json` |
| 实现入口 | 无（未发现实现消费点） |
| IPC接口码/协议 | 无 |
| 测试参考 | 无 |
