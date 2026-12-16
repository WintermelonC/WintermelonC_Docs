# PSO

!!! info "版本说明"

    本文基于 **UE 5.3 / 5.4** 源码整理，源码路径默认相对于 `Engine/Source/Runtime/`。不同版本的函数签名与文件位置可能略有调整，阅读时请以对应版本的源码为准。文中代码块为 **简化示意**，省略了平台分支、线程检查、日志与错误处理。

`PSO`（Pipeline State Object，管线状态对象）是现代图形 API（D3D12、Vulkan、Metal 等）中描述 **一次绘制所需全部管线状态** 的对象。

它把着色器组合、光栅化、深度模板、混合、顶点声明、图元类型以及渲染目标格式等状态 **打包成一个不可变对象**。只要任意一项不同，就会生成一个新的 PSO。

在 UE 中，PSO 的管理横跨四个层次：

- **RHI 抽象层**：`FGraphicsPipelineStateInitializer` 与 `FPSOCache`
- **网格绘制命令层**：`FGraphicsMinimalPipelineStateInitializer` 与 `FGraphicsMinimalPipelineStateId`
- **PSO 预缓存系统**：`FPSOPrecacheManager` 与 `UPrimitiveComponent::CollectPSOPrecacheData`
- **持久化缓存**：`FShaderPipelineCache` 与 `.upipelinecache`

理解整条链路，是定位 **首次进入场景卡一下**、**新特效出现时掉帧** 等 PSO Hitch 问题的关键。

## 1 背景：为什么 PSO 会造成卡顿

### 1.1 PSO 包含哪些状态

| 类别 | 具体内容 |
| --- | --- |
| 着色器 | VS / PS / GS / HS / DS / MS / AS（网格着色器） |
| 顶点输入 | 顶点声明、输入布局 |
| 固定管线状态 | Blend（混合）、DepthStencil（深度/模板）、Rasterizer（光栅化） |
| 图元与采样 | `PrimitiveType`、`NumSamples`（MSAA） |
| 渲染目标 | RT 数量、像素格式、深度模板格式、是否带 UAV 等 |
| 扩展状态 | 深度边界测试、可变速率着色（VRS）等 |

这些状态在 UE 中由 `FGraphicsPipelineStateInitializer` 统一描述。

### 1.2 D3D11 与 D3D12 的核心差异

| 维度 | D3D11 | D3D12 / Vulkan / Metal |
| --- | --- | --- |
| 状态管理 | 状态对象分散设置（`OMSetBlendState` 等） | 显式 PSO（`ID3D12PipelineState`、`VkPipeline`） |
| PSO 合成 | 驱动在内部即时拼装 | 应用显式调用 `CreateGraphicsPipelineState` / `vkCreateGraphicsPipelines` |
| 创建成本 | 较低 | 较高，可能触发驱动编译着色器，耗时可达毫秒级 |
| 重复创建 | 驱动内部缓存 | 需要应用自行缓存 |

在 D3D12 / Vulkan 中，如果某个 PSO 在 **首次使用时才同步创建**，渲染线程会阻塞在驱动调用里，直接表现为一帧明显变长，也就是常说的 **PSO Hitch**。

典型触发场景：

- 新材质第一次进入视野
- 新的渲染目标格式或 MSAA 配置第一次被使用
- 运行期动态修改混合 / 深度 / 模板状态
- 新特效、新粒子、新后处理 Pass 首次启用

### 1.3 UE 的四层应对方案

| 层级 | 机制 | 作用 |
| --- | --- | --- |
| 运行时缓存 | `FPSOCache` / `GetAndOrCreateGraphicsPipelineState` | 相同 PSO 只创建一次，后续直接命中 |
| 预缓存 | `FPSOPrecacheManager` + `CollectPSOPrecacheData` | 组件注册时收集可能的 PSO，提前异步创建 |
| 持久化缓存 | `FShaderPipelineCache` + `.upipelinecache` | 跨会话记录并预编译 PSO，减少首次创建 |
| 驱动层缓存 | D3D12 Pipeline Library / `VkPipelineCache` | 降低驱动重新编译着色器的成本 |

```mermaid
flowchart TD
    subgraph "Game Thread / Engine"
        Comp[UPrimitiveComponent::OnRegister] --> Begin[BeginPSOPrecache]
        Begin --> Collect[CollectPSOPrecacheData]
    end
    subgraph "RenderCore / Material"
        Collect --> Mat[UMaterialInterface / FMaterial 收集 Pass 与 VF 组合]
        Mat --> Data[FPSOPrecacheData]
        Data --> Manager[FPSOPrecacheManager::PrecachePSOs]
    end
    subgraph "RHI"
        Manager --> Backend[D3D12 / Vulkan / Metal PSO 创建]
        Runtime[GetAndOrCreateGraphicsPipelineState] --> Cache[FPSOCache]
        Cache -- miss --> Backend
        Cache -- hit --> PSO[FGraphicsPipelineStateRHIRef]
        Backend --> PSO
    end
    Manager --> Ready[PSO 就绪] --> Finish[FinishPSOPrecache / 创建 RenderProxy]
    Backend -. 记录新 PSO .-> Disk[FShaderPipelineCache / .upipelinecache]
```

## 2 RHI 层的 PSO 抽象

### 2.1 核心类型

| 类型 | 所在文件 | 作用 |
| --- | --- | --- |
| `FGraphicsPipelineStateInitializer` | `RHI/Public/RHIResources.h` | 描述完整图形管线状态 |
| `FGraphicsPipelineStateRHIRef` | `RHI/Public/RHIResources.h` | 图形 PSO 的引用计数句柄 |
| `FComputePipelineStateInitializer` | `RHI/Public/RHIResources.h` | 描述计算管线状态 |
| `EApplyRendertargetOption` | `RHI/Public/PipelineStateCache.h` | 应用 PSO 时是否应用渲染目标 |
| `FPSOCache` | `RHI/Private/PipelineStateCache.cpp` | 运行时 PSO 缓存实现 |
| `FGraphicsMinimalPipelineStateInitializer` | `MeshDrawCommands.h` | 不含 RT 格式的最小管线状态 |
| `FGraphicsMinimalPipelineStateId` | `MeshDrawCommands.h` | 最小管线状态的持久化 ID |

### 2.2 `FGraphicsPipelineStateInitializer`

它是 UE 对平台 PSO 描述信息的 **统一中间表示**，典型成员如下（简化示意）：

```cpp linenums="1"
// RHI/Public/RHIResources.h（简化示意）
struct FGraphicsPipelineStateInitializer
{
    // 着色器组合与顶点声明
    FBoundShaderStateInput BoundShaderState;   // VS/PS/GS/HS/DS/MS/AS + VertexDeclaration

    // 固定管线状态
    FBlendStateRHIRef        BlendState;
    FRasterizerStateRHIRef   RasterizerState;
    FDepthStencilStateRHIRef DepthStencilState;

    // 图元与采样
    EPrimitiveType PrimitiveType = PT_TriangleList;
    uint32         NumSamples    = 1;

    // 渲染目标格式（决定 RT 兼容性）
    EPixelFormat RenderTargetFormats[MaxSimultaneousRenderTargets];

    // 行为提示标志：不影响 PSO 的编译结果，也不参与相等比较与哈希
    union
    {
        struct
        {
            uint16 Reserved            : 11;
            uint16 bPSOPrecache        : 1;
            uint16 bFromPSOFileCache   : 1;
            uint16 PrecacheCompileType : 3;
        };
        uint16 Flags;
    };
    // ... 深度模板格式、UAV、附加状态等
};
```

!!! info "`bPSOPrecache` 和 `bFromPSOFileCache`"

    `bPSOPrecache` 和 `bFromPSOFileCache` 是 `FGraphicsPipelineStateInitializer`（以及 `FComputePipelineStateInitializer`）中的两个 **行为提示标志位**。源码注释明确指出：它们 **不影响 PSO 的编译结果，也不参与相等比较与哈希**，只用于告诉 RHI 与缓存系统这条 PSO 创建请求来自哪里、应该如何处理。

    - **`bPSOPrecache`**：标记该 PSO 是一次 **PSO 预缓存（PSO Precaching）请求**，而不是实际绘制 / Dispatch 所需的 PSO。预缓存路径在创建前会把它置为 `true`，例如 `FPrecacheGraphicsPipelineCache::OnNewPipelineStateCreated` 中会复制 `Initializer` 并设置 `InitializerCopy.bPSOPrecache = true`。它的作用包括：
        - 让创建任务优先进入专门的 PSO 预缓存线程池（由 `r.pso.PrecompileThreadPoolSize` 等控制），而不是走普通 TaskGraph 任务
        - 创建完成后走 `PrecacheFinished`，更新预缓存请求状态 `EPSOPrecacheResult`，而不是走运行时 PSO 缓存的常规路径
        - 优先级、编译耗时与 hitch 统计按预缓存请求单独处理；预缓存允许失败，而真正用于绘制的 PSO 创建失败会触发 Fatal
        - 引擎退出时可以跳过尚未开始的预缓存任务
        - `GetAndOrCreateGraphicsPipelineState` 中有 `ensure(!Initializer.bPSOPrecache)`，说明预缓存 PSO 不应进入常规绘制获取路径
    - **`bFromPSOFileCache`**：标记该 PSO 初始状态来自 **持久化 PSO 文件缓存（`.upipelinecache`）的启动预编译流程**。`FShaderPipelineCacheTask::Precompile` 根据文件记录重建 `FGraphicsPipelineStateInitializer` 后会设置 `GraphicsInitializer.bFromPSOFileCache = true`，计算管线的 `FComputePipelineStateInitializer` 同理。它用于区分“启动预热”和“运行时真实需求”：
        - 不计入运行时 PSO 缓存 Miss / PSO Hitch 统计（`if (!Initializer.bFromPSOFileCache) ++GraphicsPipelineCacheMisses;`），避免把启动预热误判为运行期卡顿
        - 不把异步编译事件加入命令列表的 Dispatch 前置依赖，启动预热不会阻塞当前 `RHICmdList`
        - 编译失败时不触发 Fatal，而是调用 `FPipelineFileCacheManager::RegisterPSOCompileFailure` 丢弃这条坏记录
        - 传入 `IsAsyncCompilationAllowed(RHICmdList, Initializer.bFromPSOFileCache)` 作为“预编译请求”参数，决定是否允许异步创建
        - 当启用 PSO 预缓存线程池时，`FShaderPipelineCache` 会清除该标志并把请求转发给 `PrecacheGraphicsPipelineState` / `PrecacheComputePipelineState`，统一走 PSO 预缓存路径

构造并绑定一个 PSO 的典型写法：

```cpp linenums="1"
FGraphicsPipelineStateInitializer GraphicsPSOInit;

// 将当前 Pass 的渲染目标格式写入 PSO 描述
RHICmdList.ApplyCachedRenderTargets(GraphicsPSOInit);

GraphicsPSOInit.BlendState        = TStaticBlendState<>::GetRHI();
GraphicsPSOInit.RasterizerState   = TStaticRasterizerState<>::GetRHI();
GraphicsPSOInit.DepthStencilState = TStaticDepthStencilState<false, CF_Always>::GetRHI();

GraphicsPSOInit.BoundShaderState.VertexDeclarationRHI = VertexDeclaration;
GraphicsPSOInit.BoundShaderState.VertexShaderRHI      = VertexShader;
GraphicsPSOInit.BoundShaderState.PixelShaderRHI       = PixelShader;

GraphicsPSOInit.PrimitiveType = PT_TriangleList;

SetGraphicsPipelineState(RHICmdList, GraphicsPSOInit, 0);
```

对应到各后端：

- **D3D12**：`FD3D12GraphicsPipelineState` 包装 `ID3D12PipelineState`，由 `ID3D12Device::CreateGraphicsPipelineState` 创建
- **Vulkan**：`FVulkanGraphicsPipelineState` 包装 `VkPipeline`，由 `vkCreateGraphicsPipelines` 创建
- **Metal**：`FMetalGraphicsPipelineState` 包装 `MTLRenderPipelineState`

计算管线同理，使用 `FComputePipelineStateInitializer` 与 `FComputePipelineStateRHIRef`。

### 2.3 运行时 PSO 缓存：`FPSOCache`

RHI 层通过 `GetAndOrCreateGraphicsPipelineState` 统一获取 PSO。其核心逻辑位于 `RHI/Private/PipelineStateCache.cpp`：

```cpp linenums="1"
// RHI/Private/PipelineStateCache.cpp（简化示意）
FGraphicsPipelineStateRHIRef GetAndOrCreateGraphicsPipelineState(
    FRHICommandList& RHICmdList,
    const FGraphicsPipelineStateInitializer& Init,
    EApplyRendertargetOption ApplyRT,
    bool bApplyAdditionalState)
{
    FPSOCache& Cache = FPSOCache::Get();

    // 1. 以完整管线状态为 Key 查运行时缓存
    if (FGraphicsPipelineStateRHIRef Existing = Cache.Find(Init))
    {
        return Existing;
    }

    // 2. 未命中：调用当前 RHI 后端同步创建 PSO
    FGraphicsPipelineStateRHIRef NewPSO = RHICreateGraphicsPipelineState(Init);

    // 3. 写入缓存，供后续相同状态复用
    Cache.Add(Init, NewPSO);

    // 4. 新 PSO 会被 FShaderPipelineCache 的日志/批处理流程记录
    return NewPSO;
}
```

关键点：

- **Key 是完整状态**：着色器引用、Blend / DepthStencil / Rasterizer 状态对象、顶点声明、RT 格式、采样数等都会参与哈希
- **只在渲染线程访问**：缓存与 PSO 创建均在渲染线程完成
- **定期淘汰**：内部按帧号 / 使用情况淘汰长期未使用的条目，避免显存与内存无限增长
- **命中即复用**：因此同一材质、同一 Pass、同一 RT 配置只创建一次 PSO

### 2.4 `MeshDrawCommand` 与最小管线状态

!!! info "Draw Call"

    **Draw Call（绘制调用）** 是 CPU 向图形 API 提交的一条绘制命令，用来告诉 GPU：**使用当前绑定的着色器、PSO、资源和参数，绘制一批图元**。在平台 API 中对应 `DrawInstanced` / `DrawIndexedInstanced`（D3D12）、`vkCmdDraw` / `vkCmdDrawIndexed`（Vulkan）或 `glDrawElements`（OpenGL）等函数。

    一条 Draw Call 通常包含以下要素：

    - 要执行的管线状态，即 **PSO**（着色器 + 固定管线状态 + 渲染目标格式等）
    - 要绑定的资源，如顶点缓冲、索引缓冲、纹理、常量缓冲
    - 绘制参数（顶点数 / 索引数、起始位置、实例数等）

    在 UE 中，渲染器会先通过 **网格 Pass 处理（`FMeshPassProcessor`）** 把场景中的 `FMeshBatch` 转换为 `FMeshDrawCommand`，记录材质、顶点工厂、着色器绑定、PSO 最小状态等；随后在提交阶段，这些命令会转换为 RHI 的绘制调用（如 `FRHICommandList::DrawPrimitive` / `DrawIndexedPrimitive`），并在 RHI 线程提交给平台 API。

    Draw Call 的开销主要来自 CPU 端的状态校验、资源绑定与驱动提交。如果把每个图元都单独提交，Draw Call 数量会迅速膨胀并造成 CPU 瓶颈，因此 UE 会通过动态实例化、合并相同状态等方式尽量减少 Draw Call。**Draw Call 与 PSO 直接相关**：每条 Draw Call 都需要绑定一个 PSO，材质、Pass 或渲染目标配置变化通常意味着切换 PSO。

逐 Draw Call 构建完整 PSO 开销太大，UE 在网格绘制命令层引入了 **最小管线状态**：

- `FGraphicsMinimalPipelineStateInitializer`：只包含与渲染目标无关的状态（着色器、Blend、DepthStencil、Rasterizer、顶点声明、图元类型等）
- `FGraphicsMinimalPipelineStateId`：最小状态在全局表里的持久化 ID

!!! info "网格 Pass 处理"

    **网格 Pass 处理（Mesh Pass Processing）** 是 UE 渲染器把场景中的可见图元转换为实际绘制命令的中间阶段。

    渲染器不会把所有物体放在一次绘制中完成，而是按用途把一帧拆成多个 **Mesh Pass**，例如 Base Pass、Depth Pass、Shadow Depth Pass、Translucency Pass、Velocity Pass 等。每个 Pass 有各自的可见性规则、着色器、渲染目标与绘制顺序，并对应一个 `FMeshPassProcessor` 派生类（如 `FBasePassMeshProcessor`）。

    在网格 Pass 处理中，处理器会：

    - 接收场景收集到的 `FMeshBatch` / Primitive 信息
    - 根据材质与 Pass 类型选取对应的着色器（来自 `FMaterialShaderMap`）
    - 组装 Blend、DepthStencil、Rasterizer、顶点声明、着色器等状态，构造 `FGraphicsMinimalPipelineStateInitializer`
    - 通过 `FGraphicsMinimalPipelineStateId::GetPersistentId()` 将最小管线状态去重缓存
    - 生成 `FMeshDrawCommand`，记录 `CachedPipelineId`、Shader Bindings、索引范围等信息

    这些绘制命令随后由 `FParallelMeshDrawCommandPass` 等统一提交执行。**网格 Pass 处理与 PSO 直接相关**：Pass 决定使用哪套着色器与渲染目标格式，同一材质在不同 Pass 中往往对应不同的 PSO。

网格 Pass 处理（`FMeshPassProcessor`）时，会调用 `FGraphicsMinimalPipelineStateId::GetPersistentId()` 去重，并将结果保存在 `FMeshDrawCommand::CachedPipelineId` 中。

提交绘制时，再把 **最小状态** 与当前 Pass 的 **渲染目标格式 / 采样数** 合并，得到完整的 `FGraphicsPipelineStateInitializer`，再走 `GetAndOrCreateGraphicsPipelineState`：

```text
BuildMeshDrawCommands()
└── 构造 FGraphicsMinimalPipelineStateInitializer
    └── FGraphicsMinimalPipelineStateId::GetPersistentId()
        └── 存入 FMeshDrawCommand::CachedPipelineId

SubmitDraw()
├── 由 CachedPipelineId 取回最小状态
├── 合并当前 RenderTargets / NumSamples 等信息
└── GetAndOrCreateGraphicsPipelineState()
    ├── 命中 FPSOCache：直接绑定
    └── 未命中：RHICreateGraphicsPipelineState() 同步创建
```

这种拆分让同一套着色器与固定状态可以在不同网格、不同 Pass 之间共享最小状态 ID，只在真正绑定渲染目标时才确定完整 PSO。

## 3 PSO Precaching：提前创建 PSO

### 3.1 目标与启用条件

PSO Precaching 的目标是：**在 Draw Call 真正提交之前，把可能用到的 PSO 提前创建好**，从而消除同步创建导致的卡顿。

启用条件大致为：

- 当前 RHI 支持 PSO 预缓存（引擎中有 `GRHISupportsPSOPrecaching` 之类的全局能力标记）
- 控制台变量 `r.PSOPrecaching` 打开（组件级开关为 `r.PSOPrecache.Components`）

!!! warning "注意"

    PSO Precaching **不会减少 PSO 总数**，它只是把创建时机提前。真正减少 PSO 数量，需要控制材质变体、Shader Permutation 与运行时状态组合。

### 3.2 核心数据结构

| 类型 | 作用 |
| --- | --- |
| `FPSOPrecacheParams` | 描述组件渲染属性（是否进主 Pass、深度 Pass、是否接收 Decal 等） |
| `FPSOPrecacheData` | 一个待创建 PSO 的描述 + 请求 ID + 结果 |
| `FPSOPrecacheVertexFactoryData` | 顶点工厂类型与顶点声明 |
| `FPSOPrecacheVertexFactoryDataPerMaterialIndex` | 按材质索引组织的顶点工厂数据 |
| `FPSOPrecacheRequestID` | 预缓存请求 ID |
| `EPSOPrecacheResult` | 预缓存状态：`Unknown` / `Checking` / `Supported` / `NotSupported` |
| `FPSOPrecacheManager` | 全局管理器，负责排队、创建与轮询 |

简化示意：

```cpp linenums="1"
// RenderCore/Public/PSOPrecache.h（简化示意）
enum class EPSOPrecacheResult : uint8
{
    Unknown,
    Checking,
    Supported,
    NotSupported,
};

struct FPSOPrecacheData
{
    FGraphicsPipelineStateInitializer GraphicsPSOInitializer;
    FPSOPrecacheRequestID RequestID = PSOPrecacheRequestID::Invalid;
    EPSOPrecacheResult    Result    = EPSOPrecacheResult::Unknown;
    int32                 MaterialIndex = INDEX_NONE;
};
```

```cpp linenums="1"
// Engine/Public/PSOPrecache.h（简化示意）
struct FPSOPrecacheParams
{
    uint8 bRenderInMainPass  : 1;
    uint8 bRenderInDepthPass : 1;
    uint8 bReceivesDecals    : 1;
    // 优先级、Stencil 等参数
};
```

### 3.3 收集链路：从组件到 PSO 请求

```mermaid
sequenceDiagram
    participant Comp as UPrimitiveComponent
    participant Mat as UMaterialInterface / FMaterial
    participant Mgr as FPSOPrecacheManager
    participant RHI as RHI / 平台后端
    Comp->>Comp: OnRegister -> BeginPSOPrecache
    Comp->>Comp: CollectPSOPrecacheData 收集网格 Section / VF / 材质
    Comp->>Mat: 传入 FPSOPrecacheParams 与 VF 数据
    Mat-->>Comp: 返回 TArray<FPSOPrecacheData>
    Comp->>Mgr: PrecachePSOs(Data) -> RequestIDs
    Mgr->>RHI: 按优先级批量提交 PSO 创建
    RHI-->>Mgr: 完成 / 失败（EPSOPrecacheResult）
    Comp->>Comp: 轮询 RequestID 状态
    Comp->>Comp: FinishPSOPrecache / 创建 RenderProxy
```

具体到源码：

1. 组件注册时，`UPrimitiveComponent::OnRegister()` 在开启 PSO 预缓存的情况下进入预缓存流程（典型函数为 `BeginPSOPrecache()`）
2. `UPrimitiveComponent::CollectPSOPrecacheData(...)` 是虚函数，`UStaticMeshComponent`、`USkeletalMeshComponent` 等会重写它，用于收集网格 LOD / Section 用到的 **材质索引、顶点工厂、顶点声明** 等信息
3. 材质侧（`UMaterialInterface` / `FMaterial`）根据编译好的 `FMaterialShaderMap`，遍历该材质参与的各个 Mesh Pass，结合传入的顶点工厂数据构造 `FPSOPrecacheData`
4. 组件把收集到的数据交给 `FPSOPrecacheManager::Get().PrecachePSOs(...)`，得到一组 `FPSOPrecacheRequestID`
5. 管理器按优先级排队并提交到 RHI 创建 PSO；创建完成后更新每个请求的 `EPSOPrecacheResult`
6. 组件在后续帧检查请求状态，全部就绪后执行 `FinishPSOPrecache()`（或以其他方式完成渲染代理创建）

进入实际创建前，预缓存路径会把 PSO 初始状态中的 `bPSOPrecache` 置为 `true`（见 `FPrecacheGraphicsPipelineCache::OnNewPipelineStateCreated`），让 RHI 与统计逻辑识别这是一次预缓存请求而非实际绘制。

简化示意：

```cpp linenums="1"
void UPrimitiveComponent::BeginPSOPrecache()
{
    FPSOPrecacheParams Params;
    // 根据组件属性填充：是否主 Pass、深度 Pass、是否接收 Decal、优先级等

    TArray<FPSOPrecacheData> PSOPrecacheData;
    CollectPSOPrecacheData(Params, PSOPrecacheData);

    if (PSOPrecacheData.Num() > 0)
    {
        FPSOPrecacheManager::Get().PrecachePSOs(PSOPrecacheData, PSOPrecacheRequestIDs);
    }
}

void UPrimitiveComponent::FinishPSOPrecache()
{
    // PSO 就绪后再创建渲染代理，避免首次绘制时同步创建 PSO
    CreateRenderState_Concurrent();
}
```

!!! tip "关于函数名"

    组件与材质侧的预缓存接口在不同 UE 版本中做过调整（例如早期版本使用 `PrecachePSOs` 相关接口，较新版本统一到 `CollectPSOPrecacheData` 系列）。阅读源码时可以在 `PrimitiveComponent.cpp`、`MaterialInterface.cpp` 中搜索 `PSOPrecache` 找到对应实现。

### 3.4 代理创建时机策略

`EPSOPrecacheProxyCreationStrategy`（受 `r.PSOPrecache.ProxyCreationWhenPSOReady` 控制）决定组件在 PSO 尚未就绪时如何处理 RenderProxy 创建：

| 策略 | 含义 | 取舍 |
| --- | --- | --- |
| `AlwaysInstantiate` | 无论 PSO 是否就绪都立即创建代理 | 与旧行为一致，但首次绘制仍可能触发同步创建 PSO |
| `InstantiateOnDemand` | 延迟到 PSO 就绪后再创建代理 | 避免卡顿，但组件可能短暂不可见 |
| `DoNotInstantiate` | 不立即创建代理 | 用于特定场景，由调用方自行控制时机 |

### 3.5 预缓存未命中的常见原因

即使开启了预缓存，渲染时仍可能出现同步创建 PSO 的情况：

- 运行期动态切换材质、材质参数或着色器 Usage，产生未收集到的组合
- 实际渲染目标格式、MSAA 采样数与预缓存时的 `FPSOPrecacheParams` 不一致
- 自定义 `UPrimitiveComponent` 或自定义 Mesh Pass Processor 没有实现 / 调用 `CollectPSOPrecacheData`
- 材质在预缓存时尚未编译完成
- 自定义顶点工厂、顶点声明没有正确上报
- PSO 预缓存关闭或当前平台 RHI 不支持

一旦未命中，绘制路径会回退到 `GetAndOrCreateGraphicsPipelineState` 同步创建，同时该 PSO 会被持久化缓存记录，供下次启动时提前编译。

## 4 持久化缓存：`FShaderPipelineCache` 与 `.upipelinecache`

!!! info "Bundled PSO Cache（随包 PSO 缓存）"

    **Bundled PSO Cache** 是随游戏包一起发布、在打包阶段预先构建好的 PSO 缓存，常见叫法还有 **Bundled PSOs**、**Recorded PSOs**、**Bundled Cache**。它不是独立于持久化缓存的另一套机制，而是 `FShaderPipelineCache` / `FPipelineFileCacheManager` 持久化缓存在 **发布形态** 下的产物：游戏启动时直接打开、按列表提前创建 PSO，以减少玩家首次遇到材质 / 特效时的同步编译卡顿。

    它与运行期 PSO Precaching 的区别是：

    - PSO Precaching 在运行时根据组件、材质、顶点工厂、Mesh Pass **预测并收集**可能用到的 PSO，属于“运行时主动预测”。
    - Bundled PSO Cache 是开发 / 发布流程中通过实际运行包体 **录制并离线整理**出的 PSO 列表，属于“提前录制、随包回放”。由于它只记录实际出现过的 PSO，通常比 Precaching 的保守预测更“瘦”，但需要人工或自动化采集，且采集不到未覆盖内容。

    典型生成与使用流程：

    1. 项目开启 `NeedsShaderStableKeys`、共享材质 Shader 代码以及 `r.ShaderPipelineCache.Enabled=1`。
    2. 第一次 Cook / 出包生成 `.shk` 稳定 Shader Key；运行该包体并加上 `-logPSO` 遍历关卡、玩法和画质，在 `Saved/CollectedPSOs` 写出 `.rec.upipelinecache` 录制缓存。
    3. 使用 `ShaderPipelineCacheTools expand` 将 `.rec.upipelinecache` 与 `.shk` 转换为 `.spc` 稳定缓存，放入 `Build/<Platform>/PipelineCaches`。
    4. 再次 Cook / 出包，Cooker 自动把 `.spc` 与当前 `.shk` 合并为运行时使用的 `.stable.upipelinecache`，并打进 `Content/PipelineCaches/<Platform>/`。

    | 文件 | 作用 |
    | --- | --- |
    | `.rec.upipelinecache` | 运行包体时录制的原始 PSO 记录，Shader 以字节码 Hash 标识 |
    | `.spc` | 与 `.shk` 合并后的稳定缓存，使用稳定 Shader Key，可跨小幅构建复用 |
    | `.stable.upipelinecache` | 第二次 Cook 生成的最终运行时随包缓存，位于游戏 Content 中 |

    运行时，`FShaderPipelineCache` 在启动或 Shader Library 就绪时打开 `.stable.upipelinecache`，通过 `GetOrderedPSOHashes`、`FetchPSODescriptors`、`FShaderPipelineCacheTask::Precompile` 重建 PSO 初始化描述，并设置 `bFromPSOFileCache = true`；`r.ShaderPipelineCache.StartupMode` 控制批处理模式，`FShaderPipelineCache::NumPrecompilesRemaining()` 可用于 Loading 界面等待预编译完成。

    注意事项：

    - 手动采集主要覆盖 **Graphics PSO**；Compute PSO 在 Cook 阶段自动生成（受 `r.ShaderPipelineCacheTools.IncludeComputePSODuringCook` 等 CVar 过滤），RayTracing PSO 不支持通过该流程捆绑缓存。
    - 缓存与平台、RHI、Shader Format 强绑定；大幅修改内容或渲染代码后需要重新采集，否则旧条目可能只会增加加载时间而不会被使用。
    - 它可以与 PSO Precaching 同时使用：用 `r.ShaderPipelineCache.ExcludePrecachePSO`（需配合 `r.PSOPrecache.Validation`）只收集预缓存遗漏的 PSO，形成更精简的随包缓存；也可以只依赖用户本地缓存或 PSO Precaching。

### 4.1 作用与工作流程

`FShaderPipelineCache`（`Engine/Public/ShaderPipelineCache.h`、`Engine/Private/ShaderPipelineCache.cpp`）负责把运行期使用到的 PSO 记录到磁盘文件 `.upipelinecache`，并在下次启动或加载阶段预编译。

典型开发与发布流程：

1. 开发构建中开启 PSO 记录（例如 `r.ShaderPipelineCache.LogPSO=1`），完整跑一遍游戏内容
2. 把记录到的 PSO 保存为 `.upipelinecache` 文件
3. 游戏启动时加载该文件，按 `r.ShaderPipelineCache.StartupMode` 在后台或加载界面批量预编译
4. 加载界面可通过 `FShaderPipelineCache::NumPrecompilesRemaining()` 展示进度
5. 运行中可随时 `PauseBatching()` / `ResumeBatching()` 控制批处理，避免抢占帧预算

文件缓存预编译时，`FShaderPipelineCacheTask::Precompile` 会把重建出的 `FGraphicsPipelineStateInitializer::bFromPSOFileCache` 置为 `true`，让 `PipelineStateCache` 能够区分 **启动预热** 与 **运行期首次需要** 的 PSO，从而避免把预热计入运行期 Miss / Hitch，并允许坏的缓存记录以非致命方式失败。

简化接口示意：

```cpp linenums="1"
// Engine/Public/ShaderPipelineCache.h（简化示意）
class FShaderPipelineCache
{
public:
    static void Initialize(EShaderPlatform InShaderPlatform, const FString& InGameVersionString);
    static void Open(const FString& Name, EShaderPlatform Platform, const FString& CacheDir = TEXT(""));
    static void Tick();

    static void ResumeBatching();
    static void PauseBatching();

    static void SavePipelineFileCache(EFileCacheSaveType SaveType);
    static uint32 NumPrecompilesRemaining();
};
```

### 4.2 `FPipelineCacheFile` 与文件格式

`PipelineCacheFileFormat.h/.cpp` 中的 `FPipelineCacheFile` 负责读写 `.upipelinecache`：

- 文件头保存版本、平台等信息，版本不匹配时会拒绝加载
- 每条记录以 PSO 初始状态的哈希作为索引，包含平台相关的 PSO 数据
- 支持合并多次运行收集到的记录
- 启动预编译时按文件中的哈希匹配当前需要的 PSO

### 4.3 与驱动层缓存的关系

| 缓存 | 层次 | 存储内容 |
| --- | --- | --- |
| `FPSOCache` | UE 运行时内存 | `FGraphicsPipelineStateInitializer` → `FGraphicsPipelineStateRHIRef` |
| `.upipelinecache` / `FShaderPipelineCache` | UE 应用层磁盘 | 运行期记录并需预编译的 PSO 列表 |
| D3D12 Pipeline Library / `VkPipelineCache` | 驱动层磁盘 / 内存 | 驱动内部编译后的管线二进制数据 |

两者是互补关系：`.upipelinecache` 告诉引擎 **需要提前创建哪些 PSO**，驱动层缓存则让这些 PSO 的创建本身更快。

## 5 绘制时 PSO 的解析与绑定

从场景渲染到最终绑定，完整调用链大致如下：

```text
SceneRenderer
└── FMeshDrawCommand 列表（FMeshDrawCommand::CachedPipelineId）
    └── SubmitDraw / FParallelMeshDrawCommandPass
        ├── 根据 FGraphicsMinimalPipelineStateId 取回最小管线状态
        ├── 合并当前 Pass 的 RenderTarget 格式、NumSamples 等
        └── GetAndOrCreateGraphicsPipelineState()
            ├── hit  : FPSOCache 直接返回已有 PSO
            └── miss : RHICreateGraphicsPipelineState() 后端创建
                         └── FShaderPipelineCache 记录本次新 PSO
```

最终绑定到平台命令列表：

| 平台 | 绑定 API |
| --- | --- |
| D3D12 | `ID3D12GraphicsCommandList::SetPipelineState` |
| Vulkan | `vkCmdBindPipeline` |
| Metal | `setRenderPipelineState:` |

由于完整的 PSO 包含渲染目标格式，**同一个网格绘制命令在不同 RT 配置的 Pass 中会对应不同的完整 PSO**，但可以共享同一个最小管线状态 ID。

## 6 PSO 优化实践

### 6.1 控制 PSO 数量

PSO 数量爆炸的常见来源：

- 材质 Shader Permutation 过多（质量等级、Usage Flag、光照特性等）
- 同一材质被大量不同 Vertex Factory / Mesh Pass 组合使用
- 多种渲染目标格式、MSAA 采样数
- 大量不同的 Blend / DepthStencil / Rasterizer 状态
- 运行期频繁切换材质或动态创建组件

控制手段：

- 减少不必要的材质变体与 Shader Permutation
- 尽量复用相同状态组合的材质与 Pass
- 避免在玩法过程中动态生成全新的材质与状态组合

### 6.2 做好预缓存与持久化

- 保持 `r.PSOPrecaching` 开启，并确保组件 / 材质侧正确收集 PSO
- 使用 `r.ShaderPipelineCache.Enabled=1` 与 `.upipelinecache` 做启动预编译
- 在加载阶段通过预热（提前注册组件、显示后隐藏等方式）触发预缓存
- 合理选择 `r.PSOPrecache.ProxyCreationWhenPSOReady` 策略，在 **避免卡顿** 与 **避免短暂不可见** 之间权衡
- 自定义 `UPrimitiveComponent` 或自定义渲染器代码时，实现 `CollectPSOPrecacheData` 上报所需的 PSO

### 6.3 PSO Precaching 工程级优化与公开项目实践

!!! info "先明确一个行业共识"

    PSO Precaching 不是“开了就不卡”的银弹，而是一种 **用启动 / 加载阶段的 CPU 和内存换运行时平滑** 的保守预测机制。Epic 的《The Great Hitch Hunt》文章在访谈 18 家工作室后指出：PSO Precaching 为了覆盖所有可能用法，通常会编译实际使用量的 **约 4–5 倍** PSO 排列；如果同时使用 Bundled PSO Cache，可以把这个比例降到约 **2–4 倍**（具体比例因项目而异）。

    因此实际项目通常不会只问“怎么开预缓存”，而是从三个层面做组合优化：

    1. **减少需要预测的 PSO 数量**：控制材质变体、Shader Permutation 与运行时状态组合。
    2. **把可预知的编译搬到加载阶段**：全局 Shader、菜单、关卡加载、预热关卡。
    3. **为不可预知的部分兜底**：Bundled PSO Cache、缓存打包、流式加载阶段的线程预算与代理策略。

#### 6.3.1 把全局 / 关卡 PSO 放进加载阶段

- 全局 Shader（Slate、Deferred Lights、Cascade、Volumetric Fog 等）的 PSO 通常在启动后的前几帧创建；`r.PSOPrecache.GlobalShaders` 默认开启时引擎会预先收集、异步编译一部分全局计算 / 图形 PSO，但全局图形 PSO 需要专门的 Global PSO Collector 才能收集到完整渲染状态，必要时可再配合一个很小的 Bundled PSO Cache 补齐。

官方实践建议在初始 Loading 界面等待 PSO 编译完成，再进入游戏：

```cpp linenums="1"
// 示意：在 Loading 流程中根据剩余数量更新进度，直到为 0 再进入游戏
const uint32 Remaining = FShaderPipelineCache::NumPrecompilesRemaining();
// 更新 Loading 进度条；Remaining == 0 时可以结束 Loading
```

`NumPrecompilesRemaining()` 同时包含 Bundled Cache 和 PSO Precaching 的未完成数量；如果只关心预缓存请求，可用 `PipelineStateCache::NumActivePrecacheRequests()`。

- Fortnite（Epic 工程师在论坛的公开说明）的做法是：启动时编译全局 Compute PSO、特定的全局 Graphics PSO 和菜单所需 PSO；进入关卡加载时再编译其余关卡 PSO；组件创建 / `OnPostLoad` 时按材质实例与顶点工厂组合发起请求。第二次运行相同内容时，这些请求仍会发起，但会命中驱动缓存，速度快很多。
- 如果不想等待所有低优先级 PSO，可考虑 `r.PSOPrecaching.WaitForHighPriorityRequestsOnly`：加载阶段只等高优先级 / 当前真正需要的高优先级请求，其余继续在游戏内编译。是否适合取决于项目能否接受视觉弹出，以及是否存在必须等待 PSO 的延迟代理组件。

!!! warning "不要在全局 Shader 未完成时直接进入玩法"

    Epic 明确指出，如果全局 Shader 还没编译完就开始游戏，画面可能“看起来不太对”，或者出现视觉弹出。类似 Landscape、Terrain 这类不支持延迟代理创建、也不适合替换默认材质或跳过绘制的组件，必须等 PSO 就绪，否则会出现渲染错误。

#### 6.3.2 开放世界与流式加载：预热关卡 + 提前收集

PSO Precaching 主要在组件 `PostLoad` / `OnPostLoad` 时触发。对于 Open World / World Partition / Level Streaming，如果瓦片在玩家靠近时才流式加载，PSO 请求可能 **来得太晚**，在游戏内形成同步编译尖刺。公开项目中有两种常见做法：

1. **建立专门的 PSO 预热 / 演示关卡**
    - 把项目中的 Static Mesh、Skeletal Mesh、Niagara 系统、后处理、VFX、灯光等集中到一张 Demo 关卡，在玩家进入正式内容前加载，让引擎按组件 `PostLoad` 自动触发预缓存。
    - 一位开放世界项目开发者（项目规模与 Project Titan 类似）在 Epic 论坛分享：把项目的后处理与 VFX / 灯光复制到 Demo 场景，再用 Editor Utility Widget 脚本把所有 Static Mesh、Niagara Effect、Skeletal Mesh 以网格形式批量生成到场景中，让玩家进入该地图触发编译，**消除了约 90% 的开放世界 PSO 卡顿**。
    - 该项目的剩余问题是 Landscape：约 20 个 Material Layer，每个 Layer 组合都会生成 PSO，估算接近百万级，无法全部预编译；这类超大规模组合仍需通过减少 Layer 组合 / 拆分材质 / 接受部分运行时编译来解决。
    - 工程中可以把这个 Demo 关卡做成启动预热关卡，或在加载界面显示“正在编译着色器 / PSO”的进度。NVIDIA 驱动缓存在首次编译后也会加速后续运行，但不能依赖它替代项目侧覆盖。
2. **提前异步加载下一阶段资产 / 把工作藏在菜单后面**
    - Epic 工程师在“Frontloading PSO Precacheing Requests”讨论中提到：非编辑器构建中 CDO 的 `PostLoad` 可以比较早触发，可以尝试在菜单阶段异步加载下一关卡的部分资产，把组件 `PostLoad` 触发的预缓存隐藏在菜单动画或用户交互后面。
    - 难点在于组件实例在关卡中的材质覆盖可能不同于 CDO / 默认资产，简单预加载资产可能覆盖不到实例材质的组合；有团队通过遍历 Asset Registry 收集关卡对象及其材质覆盖来扩展收集范围。如果采用此方案，最好把“组件实例 + 材质覆盖 + 顶点工厂”作为收集单元。
    - `r.ShaderPipelineCache.PreOptimizeEnabled` 等开关在不同版本和项目中的效果不一致，社区反馈有项目开启后没有明显变化，建议实测。

#### 6.3.3 控制收集范围、代理策略与优先级

| 方向 | 常用做法 | 注意事项 |
| --- | --- | --- |
| 组件级 vs 资源级 | `r.PSOPrecache.Components` 保持开启；`r.PSOPrecache.Resources` 默认关闭，仅在需要更广泛覆盖时打开 | 资源级预缓存缺少只有组件才能提供的渲染状态，可能保证 Shader 正确，但无法保证完整 PSO 状态与组件实际使用完全一致 |
| 平台模式 | 主机和移动平台可评估 `r.PSOPrecache.Mode=1`（`PreloadShader`） | 该模式只预加载 Shader，不编译完整 PSO 状态；主要用于减少反序列化 / 微卡顿，PC 的完整 PSO 问题仍需完整模式 |
| 代理创建策略 | `r.PSOPrecache.ProxyCreationWhenPSOReady=1`（新版本对应 `r.PSOPrecache.ProxyCreationStrategy` / `EPSOPrecacheProxyCreationStrategy`），在“等待 PSO 后创建代理”和“先用默认材质兜底”之间选择 | 默认材质会造成视觉弹出；Landscape、Terrain 等不适合替换材质或跳过绘制的组件应优先等 PSO 就绪 |
| 跳过绘制 | `r.SkipDrawOnPSOPrecaching=1` | Epic 目前已不再推荐，且只有 `PSOPrecacheResult == Active` 时才可能生效；如果实际是 `Missed`，该开关不会解决问题，还可能造成部分 Pass 渲染、部分缺失的视觉残留 |
| 绘制时提优先级 | 开启 `r.PSOPrecache.DrawnComponentBoostStrategy`（具体名称按版本），组件被绘制但 PSO 未完成时提升到高优先级 | 适用于“组件已经出现在画面里，但仍在编译”的情况；不能替代正确的收集与加载阶段等待 |
| 验证 / 调试 | 开发期用 `r.PSOPrecache.Validation=2` + `TrackMinimalPSOs=1`，发布版本可设 `1` 只做轻量统计 | `Validation=2` 会输出详细 Miss 信息，但开销更大；`stat psoprecache` 只在非 `WITH_EDITOR` 的打包构建中可用 |
| 收集线程 | `r.PSOPrecache.UseBackgroundThreadForCollection=1` 默认开启 | 仅在调试收集逻辑时临时关闭，避免游戏线程被 Shader 反序列化阻塞 |

!!! tip "优先处理真正会渲染的 Pass"

    `FPSOPrecacheParams` 中的 `bRenderInMainPass`、`bRenderInDepthPass`、`bRenderInCustomDepth`、是否进阴影 / 深度 Pass 等会影响收集器的展开范围。确认组件实际渲染属性，比盲目打开资源级预缓存更有效；例如仅用于 UI 或永远不会进入主 Pass 的组件，不应生成大量主 Pass PSO。

#### 6.3.4 线程池、运行时 CPU 与移动平台

PSO Precaching 的编译线程池会与游戏线程 / 渲染线程争抢 CPU。Epic 的《The Great Hitch Hunt》指出：只在 Loading 界面使用预缓存时，CPU 饱和不是大问题；如果在游戏内持续流式加载，预缓存线程可能占满核心，与其他游戏系统竞争。

- **加载阶段**：可以适当提高线程数，尽快完成编译。
- **游戏内 / 流式加载阶段**：适当降低 `r.pso.PrecompileThreadPoolPercentOfHardwareThreads`（默认 75%）或直接设置 `r.pso.PrecompileThreadPoolSize`，避免与主线程 / RHI 线程争抢。
- **内存限制**：官方文档提示每个编译线程可能占用较多内存（最高可到约 2GB 量级），在内存紧张的设备上不要盲目放大线程池；需要限制 `r.pso.PrecompileThreadPoolSizeMax` 或直接指定线程数。
- **移动平台**：Epic 工程师在 UE 5.5.3 的移动端 PSO 讨论中提到，部分平台默认关闭 RHI Thread 时 `IsAsyncCompilationAllowed` 可能返回 `false`，导致 PSO 编译同步落到 RenderThread；Fortnite 会在核心数较多的 iOS 设备上开启 RHI Thread。该案例在 UE 5.5.3 上需要额外设置 `r.Metal.IOSRHIThread=1` 才生效，开启后编译转到异步，但仍要注意 Draw 触发的编译任务会阻塞 RHIThread。
- **异步编译开关**：`r.SkipDrawOnPSOPrecaching` 无法解决 `Missed`；如果 Miss 的根源是收集器漏掉某个 Shader / RT 状态，应优先修收集逻辑，而不是依赖跳过绘制。

#### 6.3.5 内存与驱动缓存权衡

默认情况下，预缓存编译完成后引擎会释放内存中的 PSO 对象，依赖显卡驱动缓存保存编译结果；需要时再从驱动缓存加载。但在某些硬件上，从驱动缓存回读 PSO 也可能有成本。可以采用：

- `r.PSOPrecache.KeepInMemoryUntilUsed`：把最近预缓存的 PSO 保留在内存中，直到被实际使用，避免回读驱动缓存。
- `r.PSOPrecache.KeepInMemoryGraphicsMaxNum` / `r.PSOPrecache.KeepInMemoryComputeMaxNum`：限制图形 / 计算 PSO 在内存中保留的数量。
- `D3D12.PSOPrecache.KeepLowLevel=1`：D3D12 下保留低层 PSO 对象，减少 PSO Precaching 与 Bundled PSO Cache 之间的重复请求 / 重新加载，代价是更高的内存占用。
- 较新版本还提供 `r.PSOPrecache.KeepInMemoryForActiveMaterials` 等选项：活跃材质的预缓存 PSO 在材质释放前保活；使用前需要实测目标平台的内存峰值。

建议在目标机、冷驱动缓存条件下对“内存占用 / 首次命中耗时 / 加载时间”做对比，而不是只看某一项指标。

#### 6.3.6 公开项目与资料中的做法汇总

| 项目 / 来源 | 公开做法 | 可借鉴点 |
| --- | --- | --- |
| **Fortnite（Epic 官方工程师论坛回复）** | 启动阶段编译全局 Compute PSO、特定全局 Graphics PSO 和菜单 PSO；关卡加载阶段编译该关卡其余 PSO；组件创建 / `OnPostLoad` 时按材质实例 + 顶点工厂发起预缓存请求；后续运行依赖驱动缓存加速；高核心数 iOS 设备启用 RHI Thread 以支持异步编译 | 按“全局 → 菜单 → 关卡 → 组件”分阶段管理；使用加载界面吸收编译；移动端注意 RHI Thread 与异步编译前提 |
| **Project Titan 风格开放世界项目（Epic 论坛分享）** | 把后处理、VFX、灯光复制到 Demo 关卡，用 Editor Utility Widget 脚本批量生成所有 Static Mesh / Skeletal Mesh / Niagara，玩家进入 Demo 关卡触发编译；公开分享称消除了约 90% 开放世界 PSO 卡顿；Landscape 约 20 层 Material Layer 组合接近百万级，仍是难点 | 用预热关卡覆盖流式内容；自动化资产生成；Landscape / Layer 组合需要单独优化或裁剪 |
| **Action Roguelike（Tom Looman 公开示例项目）** | 同时启用 PSO Precaching 与 Bundled PSO Cache；使用 `r.ShaderPipelineCache.ExcludePrecachePSO=1` + `r.PSOPrecache.Validation=2` 只收集预缓存遗漏的 PSO；`r.ShaderPipelineCache.StartupMode=2`；建议 QA / 测试者在所有画质档位运行 `-logPSO` 并自动收集 `.rec.upipelinecache` | 混合模式可作为过渡方案；UE 5.3 时期还存在 Decal 等组件覆盖缺口，5.6 已补齐部分；自动化收集和特殊采集关卡很有必要 |
| **UE 5.5.3 移动端项目（Epic 论坛案例）** | iPhone 真机进入战斗场景出现秒级卡顿，Insights 显示 RenderThread 被 PipelineState 阻塞；配置 `ProxyCreationWhenPSOReady=1`、`ProxyCreationDelayStrategy=1`、`DrawnComponentBoostStrategy=1` 后测试关卡正常，但正式战斗场景仍然 Miss；排查发现部分 Shader / RT 状态未被 `PrecachePSOs()` 收集，且 iOS RHI Thread 未开启时异步编译受限 | 移动端不仅要开预缓存，还要检查 RHI Thread、`IsAsyncCompilationAllowed`、RT 差异和自定义收集器；用 `Validation=2` 找 Miss 的 Pass / Shader |
| **Epic《The Great Hitch Hunt》（访谈 18 家工作室）** | Precache 覆盖保守，可能编译实际使用量的约 4–5 倍；结合 Bundled Cache 可降至约 2–4 倍；只在加载界面编译的游戏可以只用 Precache；一些线性、PSO 组合高度可预测的项目会选择关闭 Precache、只用 Bundled Cache 以获得可预测的 CPU 行为；建议始终用 `-clearPSODriverCache` 测试 | 没有单一最佳策略：按项目结构选择“纯 Precache / 混合 / 纯 Bundled”；评估 CPU 与加载时间成本；测试必须模拟冷驱动缓存 |

#### 6.3.7 工程调试与验证流程

建议按以下闭环处理 PSO 问题：

```mermaid
flowchart LR
    A["冷缓存基线：-trace=default -clearPSODriverCache"] --> B["Insights / stat psoprecache / 日志"]
    B --> C{"PSO 问题类型"}
    C -->|Missed / Untracked| D["修收集器 / 修正 FPSOPrecacheParams / 补材质与 VF / 降排列"]
    C -->|Too late| E["提前加载或预热关卡 / 降低线程争用 / 调整优先级"]
    C -->|Hit 但加载慢 / 内存高| F["调整加载等待、线程池、KeepInMemory、Bundled Cache"]
    D --> A
    E --> A
    F --> A
```

关键调试手段：

- **基线对比**：使用 `-trace=default -clearPSODriverCache` 启动打包构建并在 Unreal Insights 中捕获；`-clearPSODriverCache` 可以排除历史驱动缓存干扰。Epic 在文章中还推荐 [PSO Cache Buster](https://github.com/Flassari/PSOCacheBuster) 插件，让非编辑器 / 非 Shipping 构建自动带上清缓存参数，避免 QA 错过首次卡顿。
- **统计命令**：`r.PSOPrecache.Validation=2`、`r.PSOPrecache.Validation.TrackMinimalPSOs=1` 后在打包构建中执行 `stat psoprecache`，关注三组统计：
    - `Shader-only PSOs`：只看着色器是否覆盖，帮助判断是否连 Shader 都没收集到
    - `Minimal PSOs`：包含 Shader 与大部分固定状态 / 顶点元素，但不含 RT 信息
    - `Full PSOs`：完整运行时 PSO（含 RenderTargets 等）
    - 重点指标：`Missed`（未预缓存但实际使用）、`Untracked`（未纳入预缓存跟踪，常见于全局 Shader / 不支持的 VF 或 Pass）、`Too late`（排队但来不及）、`Precached`（已预缓存但未必使用）、`Hit` / `Used`
- **日志定位**：`Validation=2` 输出会给出材质名、VertexFactory、MeshPass 名、Shader Hash，以及 `RenderTargetsEnabled`、`RenderTargetFormat`、`RenderTargetFlags` 等差异；很多 Miss 不是 Shader 错，而是实际 RT 配置 / 数量 / Flags 与预缓存收集时不一致。
- **断点**：`r.PSOPrecache.BreakOnMaterialName`、`r.PSOPrecache.BreakOnPassName`、`r.PSOPrecache.BreakOnShaderHash` 可在 IDE 中自动断到对应 Miss；调试收集逻辑时可临时关闭 `r.PSOPrecache.UseBackgroundThreadForCollection`。
- **Hitch 阈值**：`r.PSO.RuntimeCreationHitchThreshold` 默认约 20ms，用于标记超过阈值的运行时 PSO 编译；如果项目目标帧预算更严格，可以调低，便于暴露问题。
- **版本注意**：截至 UE 5.5，Epic 表示已在其示例项目和 Fortnite 中覆盖已知代码路径；UE 5.6 继续改进 World Partition HLOD 的 PSO 支持。若项目版本较早，需要针对自定义组件、Decal、Landscape、Niagara、HLOD、RayTracing 动态几何体等路径额外验证是否实现了 PSO 收集。

#### 6.3.8 工程落地检查清单

| 阶段 | 建议检查项 |
| --- | --- |
| 内容 / 材质 | 减少材质变体与动态 Shader Switch；优先复用一个核心材质 + 材质实例；梳理 Landscape Layer、Decal、Niagara、HLOD 等高风险内容 |
| 启动 / 加载 | 启动阶段等待全局 Shader 与菜单 PSO；在 Loading 界面用 `NumPrecompilesRemaining()` 显示进度；Loading 阶段可提高线程池，游戏内降低线程池 |
| 开放世界 / 流式 | 建立 PSO 预热门户 / 采集关卡；用脚本批量生成资产；提前异步加载下一阶段内容；必要时结合 Bundled Cache |
| 运行时策略 | 明确 `ProxyCreationWhenPSOReady` / `ProxyCreationDelayStrategy` 的视觉取舍；Landscape / Terrain 不依赖默认材质或跳过绘制；确定是否开启 `DrawnComponentBoostStrategy` |
| 内存 | 评估 `KeepInMemoryUntilUsed` / `KeepInMemoryGraphicsMaxNum` / `D3D12.PSOPrecache.KeepLowLevel` 的内存与命中率权衡 |
| 测试 | 每次测试使用 `-clearPSODriverCache`；覆盖所有画质档位、关卡、玩法、平台与 RHI；使用 `Validation=2` + `stat psoprecache` 检查 Miss / TooLate |
| 混合缓存 | 若使用 Bundled Cache，确认 `ExcludePrecachePSO` 与 `Validation` 配合正确，并对比开启前后的缓存大小、加载时间与内存 |

#### 6.3.9 参考资料

- Epic 官方文档：*PSO Precaching for Unreal Engine*（[英文](https://dev.epicgames.com/documentation/en-us/unreal-engine/psoprecaching-for-unreal-engine)）
- Epic 官方文章：*The Great Hitch Hunt: Tracking Down Every Frame Drop*（[链接](https://dev.epicgames.com/community/learning/tutorials/6XW8/unreal-engine-the-great-hitch-hunt-tracking-down-every-frame-drop)）
- Epic 官方技术博客：*Game Engines & Shader Stuttering: Unreal Engine's Solution to the Problem*（[链接](https://www.unrealengine.com/en-US/tech-blog/game-engines-and-shader-stuttering-unreal-engines-solution-to-the-problem)）
- Tom Looman：*Setting up PSO Precaching & Bundled PSOs for Unreal Engine* 及 Action Roguelike 示例（[文章](https://tomlooman.com/unreal-engine-psocaching/) / [GitHub](https://github.com/tomlooman/ActionRoguelike)）
- Epic 开发者论坛：*Frontloading PSO Precacheing Requests && More info on Dynamic Shader Loading*（[链接](https://forums.unrealengine.com/t/frontloading-pso-precacheing-requests-more-info-on-dynamic-shader-loading/2522602)）
- Epic 开发者论坛：*PSO Precaching for Open Worlds*（[链接](https://forums.unrealengine.com/t/psoprecaching-for-open-worlds/2349922)）
- Epic 开发者论坛：*UE5.5.3 版本，PSOPrecaching 打开后，很多绘制并未执行异步 PSO 编译造成卡顿*（[链接](https://forums.unrealengine.com/t/ue5-5-3-psoprecaching-pso/2551049)）
- LioMiss：*UE5 PSO PreCache*（对官方文档的中文整理，[链接](https://liomiss.github.io/2025/04/24/ue-pso/)）

### 6.4 排查方法

| 现象 | 可能原因 | 处理方向 |
| --- | --- | --- |
| 首次见到某物体 / 特效时卡一下 | PSO 未预缓存、未命中运行时缓存 | 开启预缓存与 `.upipelinecache`，进行关卡预热 |
| 预缓存已开启仍卡顿 | 实际 RT 格式 / MSAA / 动态状态与预缓存参数不一致 | 检查 `FPSOPrecacheParams` 与实际渲染配置 |
| 构建体积 / 显存上涨 | PSO 数量过多 | 精简材质变体与状态组合，检查缓存淘汰 |
| 物体加载后短暂不可见 | 延迟代理创建等待 PSO 就绪 | 调整代理创建策略，或在加载阶段预热 |

调试时常用的手段：

- 开启 `r.ShaderPipelineCache.LogPSO=1` 记录运行期新创建的 PSO
- 使用 Unreal Insights / 引擎 PSO 预缓存统计观察预缓存数量与耗时
- 在 `PipelineStateCache.cpp`、`PSOPrecache.cpp` 中加日志或断点，确认是否走到同步创建路径

## 7 常用 CVar 速查

| CVar | 说明 |
| --- | --- |
| `r.PSOPrecaching` | 开启 / 关闭 PSO 预缓存系统 |
| `r.PSOPrecache.Components` / `r.PSOPrecache.Resources` | 组件级 / 资源级 PSO 预缓存开关 |
| `r.PSOPrecache.Mode` | `0` 完整 PSO，`1` 仅预加载 Shader（`PreloadShader`） |
| `r.PSOPrecache.ProxyCreationWhenPSOReady` | 控制 PSO 未就绪时 RenderProxy 的创建策略 |
| `r.PSOPrecache.ProxyCreationDelayStrategy` | 延迟创建代理时的退让策略（跳过绘制或默认材质） |
| `r.PSOPrecache.Validation` | `0` 关闭，`1` 轻量统计，`2` 详细统计并输出 Miss 日志 |
| `r.PSOPrecache.Validation.TrackMinimalPSOs` | 在 `stat psoprecache` 中显示 Shader-only / Minimal PSO 统计 |
| `r.pso.PrecompileThreadPoolSize` / `r.pso.PrecompileThreadPoolPercentOfHardwareThreads` | 预缓存线程池线程数与硬件线程比例 |
| `r.PSOPrecache.KeepInMemoryUntilUsed` | 保留一定数量的预缓存 PSO 在内存中，减少从驱动缓存回读 |
| `r.PSOPrecache.KeepInMemoryGraphicsMaxNum` / `KeepInMemoryComputeMaxNum` | 内存中保留的图形 / 计算 PSO 上限 |
| `r.ShaderPipelineCache.ExcludePrecachePSO` | 只记录 PSO Precaching 未覆盖的 PSO（需要 `r.PSOPrecache.Validation`） |
| `r.ShaderPipelineCache.Enabled` | 开启持久化 PSO 缓存（`.upipelinecache`） |
| `r.ShaderPipelineCache.StartupMode` | 启动时的预编译模式（关闭 / 启动预编译 / 后台预编译等） |
| `r.ShaderPipelineCache.LogPSO` | 记录运行期首次创建的 PSO，用于生成缓存文件 |
| `r.ShaderPipelineCache.SaveAfterPSOsLogged` | 记录后自动保存缓存文件 |
| `r.ShaderPipelineCache.BatchTime` | 控制每帧预编译 PSO 的时间预算 |

!!! info "提示"

    以上控制台变量的默认值随版本与平台变化，实际以引擎源码中的 `TAutoConsoleVariable` 定义为准。

## 8 源码阅读路线

建议按以下顺序阅读源码：

1. `RHI/Public/PipelineStateCache.h`：`FGraphicsPipelineStateInitializer`、`GetAndOrCreateGraphicsPipelineState`
2. `RHI/Private/PipelineStateCache.cpp`：`FPSOCache` 的查找、创建与淘汰
3. `MeshDrawCommands.h`：`FGraphicsMinimalPipelineStateInitializer`、`FGraphicsMinimalPipelineStateId`、`FMeshDrawCommand`
4. `RenderCore/Public/PSOPrecache.h` 与 `RenderCore/Private/PSOPrecache.cpp`：`FPSOPrecacheManager` 与预缓存数据结构
5. `Engine/Public/PSOPrecache.h`：`FPSOPrecacheParams`、代理创建策略
6. `Engine/Private/Components/PrimitiveComponent.cpp`：`BeginPSOPrecache` / `CollectPSOPrecacheData` / `FinishPSOPrecache`
7. `Engine/Private/Materials/MaterialInterface.cpp`、`Material.cpp`：材质侧 PSO 收集
8. `Engine/Public/ShaderPipelineCache.h` 与 `Engine/Private/ShaderPipelineCache.cpp`：持久化 PSO 缓存
9. `PipelineCacheFileFormat.h/.cpp`：`.upipelinecache` 文件格式
10. 平台后端：`D3D12RHI/Private/D3D12PipelineStateCache.cpp`、`VulkanRHI/Private/VulkanPipelineStateCache.cpp`、MetalRHI 对应的 PipelineState 缓存实现

