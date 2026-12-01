# safwk API场景用法

面向SDD需求开发的场景知识：**需求场景 → API组合 → 用法骨架 → 约束检查点**。每节回答"要做X需求，用哪些API、怎么组合、坑在哪"。场景选取标准：SDD需求开发中反复出现的调用模式（SA接入、按需卸载、依赖等待、响应缓存、Rust接入）。

> 源码基线：`d17befb874d08880dbce8dfdbf944d7338b2364c`，生成日期：2026-11-20。

## 场景：作为新SA接入safwk进程承载（随进程启动）

| 子维度 | 内容 |
|---|---|
| 需求描述 | 把一个系统能力做成SA、随指定进程（自建进程或foundation进程）启动。SDD设计先定三件事：目标进程（自建还是入驻foundation——入驻需过trust门控）、SA ID是否已在samgr `system_ability_definition.h` 登记、启动时机（runOnCreate随进程启动还是按需加载） |
| 涉及API | [SystemAbility基类](safwk-Api.md#systemability基类sa开发框架)：`REGISTER_SYSTEM_ABILITY_BY_ID`、`OnStart`、`Publish`；[SA进程接入配置](safwk-Api.md#sa进程接入配置cfg与profile-json)：profile JSON四件套；[受信SA列表](safwk-Api.md#受信sa列表trust-json)（入驻既有进程时） |
| 用法骨架 | 见下方代码块；完整可运行范例：`test/services/safwk/unittest/listen_ability/src/listen_ability.cpp`（注册宏+OnStart+Publish+监听四要素齐备） |
| 约束检查点 | ①注册必须用宏（静态初始化阶段执行），禁止手动new；②`OnStart` 内必须 `Publish(this)`，否则对其余进程不可见；③`OnStart` 禁止阻塞（卡进程启动、依赖链级超时）；④profile JSON一文件一个systemability节点；⑤进程名三处一致（cfg服务名=profile的process=文件名推导）；⑥动态库命名 `libXXX.z.so`；⑦入驻foundation进程须确认said已列入 `etc/profile/foundation_trust.json`；⑧构造函数内禁止调用 `GetSystemAbility`（samgr可能未就绪），改放OnStart |
| 常见错误 | ①SA对其余进程不可见 → OnStart忘记Publish → 在OnStart中调用Publish并检查返回值；②按需加载静默失败 → 进程名跨文件不一致或trust缺项 → 核对三处一致性与trust条目；③注册时序错乱（手动new后运行期注册） → 绕过宏的静态初始化时机，LSA装载窗口已过 → 一律使用REGISTER宏；④profile改了不生效 → 改的是out目录生成物 → 编辑子系统sa_profile源目录 |

```cpp
// 头文件：SA类声明（范例：test/services/safwk/unittest/listen_ability/include/listen_ability.h）
#include "system_ability.h"

class MyAbility : public SystemAbility, public MyAbilityStub {
    DECLARE_SYSTEM_ABILITY(MyAbility);   // 提供GetClassName()
public:
    MyAbility(int32_t saId, bool runOnCreate) : SystemAbility(saId, runOnCreate) {}
protected:
    void OnStart() override;             // 生命周期入口
};

// 实现文件：注册 + 启动发布（范例：test/services/safwk/unittest/listen_ability/src/listen_ability.cpp）
REGISTER_SYSTEM_ABILITY_BY_ID(MyAbility, MY_SA_ID, true);  // runOnCreate=true随进程启动

void MyAbility::OnStart()
{
    if (!Publish(this)) {                // 向samgr登记，成功后状态转ACTIVE
        return;                          // 失败：对象仍被publishObj_持有，记日志排查samgr就绪
    }
    // 此处可做初始化（不得阻塞），需要依赖SA时用AddSystemAbilityListener
}
```

配套声明（四件套其二）：子系统sa_profile源目录放profile JSON（process/saId/libPath/dependSa/bootPhase等，schema见samgr仓 `foundation/systemabilitymgr/samgr/interfaces/innerkits/common/include/sa_profiles.h`）；进程cfg以 `sa_main` + profile路径为服务入口（实例参照 `etc/profile/foundation.cfg` 的services段）。

## 场景：作为按需SA实现空闲卸载与回活

| 子维度 | 内容 |
|---|---|
| 需求描述 | SA不随进程启动（runOnCreate=false），由samgr按需拉起；空闲时允许卸载释放资源、被再次唤醒时恢复。SDD设计先定三件事：按需触发源（对应 `OnDemandReasonId` 七类）、Idle返回的延时策略、卸载前资源清理边界 |
| 涉及API | [SystemAbility基类](safwk-Api.md#systemability基类sa开发框架)：`OnIdle`、`OnActive`、`CancelIdle`、`OnStart(reason)`/`OnStop(reason)`；[按需原因与附加数据](safwk-Api.md#按需原因与附加数据systemabilityondemandreason)：`SystemAbilityOnDemandReason`、`OnDemandReasonExtraData`；[SA进程接入配置](safwk-Api.md#sa进程接入配置cfg与profile-json)：profile的startOnDemand/stopOnDemand声明 |
| 用法骨架 | 见下方代码块；reason结构语义范例：`test/services/safwk/unittest/system_ability_ondemand_reason_test.cpp` |
| 约束检查点 | ①`OnIdle` 必须返回有意义的delayTime（毫秒）——samgr据此调度卸载，返回值语义"正数=延时N毫秒后卸载"；②`CancelIdle` 只在IDLE态真正生效，非IDLE态调用返回true（幂等，勿当失败重试）；③`OnActive` 收到即转ACTIVE，先恢复资源再对外服务；④reason经 `HasExtraData`/`GetExtraData` 取附加数据（extraDataId由框架自动拉取填充）；⑤独立卸载场景（profile的independentUnload）资源清理在OnIdle/OnStop完成 |
| 常见错误 | ①SA反复被提前卸载 → OnIdle返回了过小的延时 → 按业务最小保活窗口返回；②Idle期间收到请求却没回活 → 依赖方调用前未触发ActiveAbility → samgr侧按需策略（INTERFACE_CALL）须在profile声明；③把 `OnIdle` 返回0当"拒绝卸载" → 0是默认值不是拒绝语义，拒绝须返回-1（Rust侧同：正数延时、-1中止） |

```cpp
class OndemandAbility : public SystemAbility {
protected:
    void OnStart(const SystemAbilityOnDemandReason& startReason) override
    {
        Publish(this);                       // 按需拉起同样必须发布
        if (startReason.GetId() == OnDemandReasonId::INTERFACE_CALL) {
            // 首次业务触发型初始化；reason.GetValue()/GetName()区分来源
        }
    }
    int32_t OnIdle(const SystemAbilityOnDemandReason& idleReason) override
    {
        return 30 * 1000;                    // 30秒后可卸载（毫秒）
    }
    void OnActive(const SystemAbilityOnDemandReason& activeReason) override
    {
        // IDLE→ACTIVE：恢复资源
    }
    void OnStop(const SystemAbilityOnDemandReason& stopReason) override
    {
        // 终止前清理
    }
};
// 业务侧防止卸载（SA进程内自取消）：
//   CancelIdle() 在收到新请求时调用；非IDLE态返回true为幂等语义
```

## 场景：作为SA声明跨SA依赖并在就绪后联动

| 子维度 | 内容 |
|---|---|
| 需求描述 | 本SA依赖其他SA（如softbus、分布式调度），需要在依赖就绪后再初始化，依赖消失时降级。SDD设计先定三件事：依赖清单（dependSa的SA ID集）、等待上限（dependTimeout）、依赖不可得时的降级策略 |
| 涉及API | [SystemAbility基类](safwk-Api.md#systemability基类sa开发框架)：`AddSystemAbilityListener`、`RemoveSystemAbilityListener`、`OnAddSystemAbility`、`OnRemoveSystemAbility`；[SA进程接入配置](safwk-Api.md#sa进程接入配置cfg与profile-json)：profile的dependSa/dependTimeout声明（框架侧等待） |
| 用法骨架 | 见下方代码块；真实范例：`test/services/safwk/unittest/listen_ability/src/listen_ability.cpp` 的OnStart内连续订阅四个SA |
| 约束检查点 | ①监听是**本地通知**（LSA内经samgr订阅状态变化，deviceId参数为空），不是分布式事件；②dependTimeout[200,60000]毫秒默认6000，超范围截断；③`OnAddSystemAbility` 回调中才可安全获取依赖代理（GetSystemAbility）；④监听关系无持久化，随进程生命周期；⑤重复Add同一said为幂等更新（LSA以listener表管理，INIT/NOTIFIED去重状态见 [术语表](../knowledge/glossary.md)） |
| 常见错误 | ①OnAddSystemAbility里拿不到代理 → 依赖SA尚未Publish完成 → 回调即"已发布"信号，直接GetSystemAbility即可，勿再加延时轮询；②启动期卡死 → 在OnStart里同步轮询依赖 → 改用dependSa声明让框架等待，或监听回调异步初始化；③依赖卸载后仍调用其代理 → 未处理 `OnRemoveSystemAbility` → 在回调中清空代理并降级 |

```cpp
void MyAbility::OnStart()
{
    if (!Publish(this)) { return; }
    // 声明式等待：profile中 dependSa = [依赖SA ID...]，dependTimeout = 6000（默认）
    // 事件式联动：
    AddSystemAbilityListener(SOFTBUS_SERVER_SA_ID);
    AddSystemAbilityListener(RES_SCHED_SYS_ABILITY_ID);
}

void MyAbility::OnAddSystemAbility(int32_t said, const std::string& deviceId)
{
    // 依赖SA就绪：此时可安全 GetSystemAbility(said) 取代理并初始化联动逻辑
}

void MyAbility::OnRemoveSystemAbility(int32_t said, const std::string& deviceId)
{
    // 依赖SA下线：清空对应代理、进入降级
}
```

## 场景：作为高频Proxy给只读IPC接口加响应缓存

| 子维度 | 内容 |
|---|---|
| 需求描述 | SA的某只读查询接口被高频调用，希望在Proxy侧短路重复IPC。SDD设计先定三件事：哪些接口幂等只读（可缓存）、TTL与容量（默认LRU容量8条/接口）、缓存失效时机（数据变更侧主动Clear） |
| 涉及API | [IPC响应缓存](safwk-Api.md#ipc响应缓存apicachemanager)：`AddCacheApi`、`PreSendRequest`、`PostSendRequest`、`DelCacheApi`、`ClearCache` |
| 用法骨架 | 见下方代码块；完整范例：`test/services/safwk/unittest/test_sa_proxy_cache_ability/include/test_sa_proxy_cache_proxy.h` 与 `test/services/safwk/unittest/test_sa_proxy_cache_ability/src/test_sa_proxy_cache_proxy.cpp`（三接口分别3000/4000/5000毫秒TTL，sendRequest计数验证命中） |
| 约束检查点 | ①**expireTimeSec参数实际按毫秒生效**（内部毫秒时基，测试常量EXPIRE_TIME_3000MS=3000即3000毫秒）——传"秒"值会导致缓存近乎不过期；②缓存键=请求Parcel完整字节，写Parcel须完整后再Pre；③仅幂等只读接口可登记，写操作/带随机性接口严禁；④每接口固定8条LRU，键空间大时命中率会衰减；⑤数据变更侧（同进程或经通知）须调 `ClearCache(descriptor, apiCode)` 或注销重登记；⑥重复 `AddCacheApi` 是no-op，改TTL须先Del |
| 常见错误 | ①读到陈旧数据 → 缓存了非幂等接口或TTL传错单位 → 只缓存只读接口、TTL按毫秒计；②命中率恒为0 → PreSendRequest在写Parcel前调用，键不稳定 → 先写完整请求Parcel再Pre；③内存缓涨 → ClearCache按需调用、DelCacheApi下线不再需要的缓存接口 |

```cpp
// Proxy构造（登记）：descriptor为本Proxy接口描述符，apiCode为方法交易码
ApiCacheManager::GetInstance().AddCacheApi(
    GetDescriptor(), COMMAND_GET_STRING_FUNC, 3000);   // 3000毫秒TTL

// Proxy方法（短路骨架）：
bool hit = ApiCacheManager::GetInstance().PreSendRequest(
    GetDescriptor(), COMMAND_GET_STRING_FUNC, data, reply);
if (hit) {
    // reply已含缓存响应，直接按原格式解析返回（跳过SendRequest）
    ErrCode errCode = reply.ReadInt32();
    ...
    return ERR_OK;
}
sptr<IRemoteObject> remote = Remote();
int32_t result = remote->SendRequest(COMMAND_GET_STRING_FUNC, data, reply, option);
if (FAILED(result)) { return result; }
ApiCacheManager::GetInstance().PostSendRequest(
    GetDescriptor(), COMMAND_GET_STRING_FUNC, data, reply);  // 成功后写缓存
// 解析reply返回...

// 数据变更侧失效：
ApiCacheManager::GetInstance().ClearCache(GetDescriptor(), COMMAND_GET_STRING_FUNC);
```

## 场景：用Rust开发SA并发布IPC服务

| 子维度 | 内容 |
|---|---|
| 需求描述 | 以Rust实现SA逻辑并发布IPC Stub（与C++ SA同进程承载、同套生命周期）。SDD设计先定三件事：SA ID与runOnCreate（同C++规则）、IPC Stub形态（实现ipc crate的RemoteStub）、C++互操作边界（cxx桥仅覆盖框架回调） |
| 涉及API | [Rust SA绑定](safwk-Api.md#rust-sa绑定system_ability_fwk)：`Ability` trait、`build_system_ability`、`SystemAbility::register`、`Handler::publish`/`cancel_idle`/`add_system_ability_listen` |
| 用法骨架 | 见下方代码块；完整范例：`interfaces/innerkits/safwk/rust/examples/listen_rust_sa/src/lib.rs`（on_start发布、on_stop_with_reason联动其他SA）；Proxy/Stub配对范例：`interfaces/innerkits/safwk/rust/examples/audio_rust_sa` |
| 约束检查点 | ①注册须放 `.init_array` 静态段（`#[used]` + `#[link_section = ".init_array"]`），等价C++注册宏的静态初始化时机；②`build_system_ability` 返回Option，桥失败为None须处理；③`handler.publish` 只能在on_start（含with_reason）回调内调用，语义同C++ Publish；④on_idle返回值语义与C++一致（正数=延时毫秒、-1=中止）；⑤新增公开Rust API须同步 `interfaces/innerkits/safwk/rust/libsystem_ability_fwk_rust.versionscript`，否则符号不导出 |
| 常见错误 | ①SA注册不生效 → register在普通main/懒初始化中调用，错过装载时机 → 移入 `.init_array` 静态段；②编译/装载失败 → crate或so命名不符合sa_main匹配规则 → 按框架约定命名；③链接符号丢失 → versionscript未同步新符号 → 按符号清单追加导出 |

```rust
use system_ability_fwk::ability::{Ability, Handler};

pub struct MyRustSa;

impl Ability for MyRustSa {
    fn on_start(&self, handler: Handler) {
        handler.publish(MyRemoteStub::new());   // 发布IPC服务（同C++ Publish）
    }
    fn on_idle(&self, _reason: SystemAbilityOnDemandReason) -> i32 {
        30_000                                   // 30秒后可卸载（毫秒）
    }
    fn on_stop_with_reason(&self, reason: SystemAbilityOnDemandReason) {
        // 卸载前清理
    }
}

#[used]
#[link_section = ".init_array"]
static A: extern "C" fn() = {
    extern "C" fn init() {
        let sa = MyRustSa.build_system_ability(MY_SA_ID, true).unwrap();
        sa.register();                           // 静态初始化段注册（同C++注册宏时机）
    }
    init
};
```
