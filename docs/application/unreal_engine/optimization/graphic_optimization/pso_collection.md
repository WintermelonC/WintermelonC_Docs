# PSO 收集流程

!!! info "版本与阅读说明"

    本文基于 **UE 5.8** 源码整理，源码路径默认相对于 `Engine/Source/Runtime/`。重点涉及：

    - `Engine/Public/PSOPrecache.h`、`Engine/Private/PSOPrecache.cpp`
    - `Engine/Public/PSOPrecacheMaterial.h`、`Engine/Private/PSOPrecacheMaterial.cpp`
    - `Engine/Private/Materials/MaterialShader.cpp`、`MaterialShared.cpp`
    - `RHI/Public/PipelineStateCache.h`、`RHI/Private/PipelineStateCache.cpp`
    - `RHI/Public/PipelineFileCache.h`、`RHI/Private/PipelineFileCache.cpp`
    - `RenderCore/Public/ShaderPipelineCache.h`、`RenderCore/Private/ShaderPipelineCache.cpp`

    UE 5.3 / 5.4 的函数命名和拆分方式与 5.8 略有差异：早期版本中更容易看到 `FPSOPrecacheManager`，以及组件层直接与 `FPSOPrecacheData` 交互的写法；5.8 中物料请求管理主要由 `FMaterialPSORequestManager` 承担，组件层通常产出 `FMaterialInterfacePSOPrecacheParamsList`，再由 `PrecacheMaterialPSOs` 统一收集。**两条收集路径与核心数据结构是一致的**。代码块均为简化示意，省略了平台分支、线程检查、日志和错误处理。PSO 基础概念可先阅读 [PSO](./pso.md)。

PSO 收集流程要解决的是：**在真正绘制之前，引擎如何知道“可能会用到哪些 PSO”，以及如何把已创建的 PSO 保存下来供下次启动复用**。

UE 中主要有两种方式：

| 方式 | 触发时机 | 数据来源 | 目标 |
| --- | --- | --- | --- |
| **PSO Precaching** | 组件注册、资源加载、材质注册时 | 材质、顶点工厂、Mesh Pass 收集器推导出的 `FPSOPrecacheData` | 在当前进程中提前异步创建 PSO |
| **持久化 PSO 文件缓存** | 运行期实际创建 / 绑定 PSO 时记录，下次启动回放 | 实际 PSO 的 `FGraphicsPipelineStateInitializer` 序列化描述 | 写入 `.upipelinecache`，跨会话预编译 |

两条路径并非互斥：PSO Precaching 产生的创建结果也可以被持久化缓存记录；而持久化缓存的启动回放，在启用预缓存线程池时也会转交给预缓存系统执行。

```mermaid
flowchart TB
    subgraph Precache["PSO Precaching（主动收集）"]
        A["UPrimitiveComponent::PrecachePSOs"] --> B["SetupPrecachePSOParams<br/>+ CollectPSOPrecacheData"]
        B --> C["FMaterialInterfacePSOPrecacheParamsList"]
        C --> D["PrecacheMaterialPSOs"]
        D --> E["FMaterialPSORequestManager"]
        E --> F["FMaterialShaderMap::CollectPSOPrecacheData"]
        F --> G["IPSOCollector::CollectPSOInitializers"]
        G --> H["FPSOPrecacheDataArray"]
        H --> I["RequestPrecachePSOs"]
        I --> J["PipelineStateCache::Precache*PipelineState"]
        J --> K["FPrecache*PipelineCache<br/>TryAddNewState / 异步任务"]
        K --> L["PrecacheFinished"]
    end

    subgraph FileCache["PSO File Cache（运行时记录 + 启动回放）"]
        R["GetAndOrCreateGraphicsPipelineState"] --> S["FPipelineFileCacheManager::CacheGraphicsPSO"]
        S --> T["NewPSOs / RunTimeToPSOUsage / Stats"]
        T --> U["SavePipelineFileCache<br/>.rec.upipelinecache / .upipelinecache"]
        V["FShaderPipelineCache::Tick"] --> W["FShaderPipelineCacheTask<br/>GetOrderedPSOHashes / FetchPSODescriptors"]
        W --> X["Precompile：重建 Initializer"]
        X --> R
    end

    L -.->|"IncludeAllPrecachedPSOs<br/>CacheToFileCache(Active)"| S
    U -.->|"下次启动加载 .stable / .upipelinecache"| V
```

## 1 PSO Precaching 收集流程

### 1.1 启用条件与开关

PSO Precaching 不是所有构建、所有平台都会启用。核心判断在 `PSOPrecache.cpp` 与 `PipelineStateCache.cpp` 中：

```cpp linenums="1"
// Engine/Private/PSOPrecache.cpp（简化示意）
bool IsComponentPSOPrecachingEnabled()
{
    return FApp::CanEverRender()
        && (PipelineStateCache::IsPSOPrecachingEnabled() || IsPSOShaderPreloadingEnabled())
        && GPSOPrecacheComponents
        && !GIsEditor;
}

bool IsResourcePSOPrecachingEnabled()
{
    return FApp::CanEverRender()
        && (PipelineStateCache::IsPSOPrecachingEnabled() || IsPSOShaderPreloadingEnabled())
        && GPSOPrecacheResources
        && !GIsEditor;
}
```

```cpp linenums="1"
// RHI/Private/PipelineStateCache.cpp（简化示意）
bool PipelineStateCache::IsPSOPrecachingEnabled()
{
#if WITH_EDITOR
    return false;
#else
    return GPSOPrecaching != 0 && GRHISupportsPSOPrecaching;
#endif
}
```

相关控制台变量：

| CVar | 默认值 | 作用 |
| --- | --- | --- |
| `r.PSOPrecaching` | 1 | 全局 PSO 预缓存开关，仍受 `GRHISupportsPSOPrecaching` 限制 |
| `r.PSOPrecache.Components` | 1 | 是否对组件做 PSO 预缓存收集 |
| `r.PSOPrecache.Resources` | 0 | 是否对资源类对象做 PSO 预缓存收集，开启后收集范围更大 |
| `r.PSOPrecache.Mode` | 0 | `0` 为完整 PSO 预缓存；`1` 为仅预加载 Shader（`PreloadShader`） |
| `r.PSOPrecache.ProxyCreationStrategy` | - | 控制 Proxy 创建策略：立即创建、等待 PSO 完成，或先用默认材质兜底 |
| `r.PSOPrecache.UseBackgroundThreadForCollection` | 1 | 是否把收集工作放到后台任务，避免 Shader 解压阻塞游戏线程 |
| `r.PSOPrecache.KeepInMemoryForActiveMaterials` | 0 | 是否把活跃材质的预缓存 PSO 保留在内存中，材质释放时再统一释放 |

!!! info "为什么默认只预缓存组件，不预缓存资源"

    `r.PSOPrecache.Resources` 默认关闭，是因为资源级预缓存（例如贴图、后处理资源等）收集面更广，可能带来更多请求和内存压力。组件级预缓存通常对应静态网格、骨骼网格等最明确的绘制来源，因此默认开启。需要更完整覆盖时再按项目情况打开。

`IsPSOShaderPreloadingEnabled()` 对应 `r.PSOPrecache.Mode == 1`，它不创建 PSO，而是预加载 Shader 代码，为后续创建减少 IO 或反序列化开销。

### 1.2 组件侧：`UPrimitiveComponent::PrecachePSOs`

组件是最常见的 PSO 收集入口。UPrimitiveComponent 在注册、材质变更或相关资产加载时调用 `PrecachePSOs()`：

```cpp linenums="1"
// Engine/Private/Components/PrimitiveComponent.cpp（简化示意）
void UPrimitiveComponent::PrecachePSOs()
{
    if (!FApp::CanEverRender() || !IsComponentPSOPrecachingEnabled())
    {
        return;
    }

    check(IsInGameThread());

    PSOPrecacheComponentData = FPSOPrecacheComponentData();

    // 1. 收集组件级的渲染参数
    FPSOPrecacheParams PSOPrecacheParams;
    SetupPrecachePSOParams(PSOPrecacheParams);

    // 2. 由具体组件类型收集“材质 + 顶点工厂”组合
    FMaterialInterfacePSOPrecacheParamsList PSOPrecacheDataArray;
    CollectPSOPrecacheData(PSOPrecacheParams, PSOPrecacheDataArray);

    // 3. 统一提交给材质 PSO 请求管理器
    TArray<FMaterialPSOPrecacheRequestID> MaterialPSOPrecacheRequestIDs;
    FGraphEventArray PSOPrecacheCompileEvents;
    PrecacheMaterialPSOs(PSOPrecacheDataArray,
        MaterialPSOPrecacheRequestIDs, PSOPrecacheCompileEvents);

    // 4. 保存请求 ID，并注册编译完成回调
    SetMaterialPSOPrecacheData(PSOPrecacheCompileEvents, MaterialPSOPrecacheRequestIDs);
}
```

#### 1.2.1 `SetupPrecachePSOParams`

`FPSOPrecacheParams` 不保存完整 PSO，而是保存影响 PSO 选择的 **渲染上下文条件**。它们会被打包进位域 `Data`，作为后续收集和去重的一部分：

- 图元类型：`PrimitiveType`
- 材质类型标记：`bDefaultMaterial`、`bCanvasMaterial`
- 网格类型：`bSplineMesh`、`bSkinnedMesh`
- Pass 标记：`bRenderInMainPass`、`bRenderInDepthPass`
- 光照与阴影：`bStaticLighting`、`bCastShadow`、`bCastShadowAsTwoSided`
- 自定义深度与剔除：`bRenderCustomDepth`、`bReverseCulling`、`bDisableBackFaceCulling`
- 动态间接光：`bAffectDynamicIndirectLighting`
- 其他：`Mobility`、`bAnyMaterialHasWorldPositionOffset`、`StencilWriteMask`、`BasePassPixelFormat`、`bHasWPODistance`、`bHasPixelDistance`、`bIgnoreMaskMaterial`、`bRequireRTDynamicGeometryUpdate`

`UPrimitiveComponent::SetupPrecachePSOParams` 会从组件的渲染状态、碰撞 / 阴影配置以及材质是否使用 World Position Offset 等信息中填充这些字段。

#### 1.2.2 `CollectPSOPrecacheData`

`UPrimitiveComponent::CollectPSOPrecacheData` 是虚函数，具体组件负责填写自己可能用到的材质和顶点工厂组合：

```cpp linenums="1"
// 约定：派生组件实现（简化示意）
void UMyPrimitiveComponent::CollectPSOPrecacheData(
    const FPSOPrecacheParams& PrecacheParams,
    FMaterialInterfacePSOPrecacheParamsList& OutParamsList)
{
    for (int32 MaterialIndex = 0; MaterialIndex < GetNumMaterials(); ++MaterialIndex)
    {
        UMaterialInterface* Material = GetMaterial(MaterialIndex);
        if (!Material)
        {
            continue;
        }

        FMaterialInterfacePSOPrecacheParams Params;
        Params.MaterialInterface = Material;
        Params.PSOPrecacheParams = PrecacheParams;
        Params.Priority = EPSOPrecachePriority::Medium;

        // 该材质槽位可能使用的顶点工厂数据
        FPSOPrecacheVertexFactoryDataList VFDataList;
        VFDataList.Add(FPSOPrecacheVertexFactoryData(
            &FLocalVertexFactory::StaticType));

        // 例如实例化静态网格还需要 InstancedStaticMesh 顶点工厂
        if (bUseInstancedStaticMesh)
        {
            VFDataList.Add(FPSOPrecacheVertexFactoryData(
                &FInstancedStaticMeshVertexFactory::StaticType));
        }

        // 将顶点工厂列表与材质索引关联
        FPSOPrecacheVertexFactoryDataPerMaterialIndex PerMaterial;
        PerMaterial.MaterialIndex = MaterialIndex;
        PerMaterial.VertexFactoryDataList = VFDataList;
        Params.VertexFactoryDataList.Add(PerMaterial);

        AddMaterialInterfacePSOPrecacheParamsToList(Params, OutParamsList);
    }
}
```

核心数据结构如下：

| 类型 | 作用 |
| --- | --- |
| `FPSOPrecacheVertexFactoryData` | 一个顶点工厂类型，以及可选的 `CustomDefaultVertexDeclaration` |
| `FPSOPrecacheVertexFactoryDataList` | 顶点工厂数据列表 |
| `FPSOPrecacheVertexFactoryDataPerMaterialIndex` | `MaterialIndex` 与对应顶点工厂列表的组合 |
| `FMaterialInterfacePSOPrecacheParams` | 单个材质接口的预缓存参数：`MaterialInterface`、`PSOPrecacheParams`、`VertexFactoryDataList`、`Priority` |
| `FMaterialInterfacePSOPrecacheParamsList` | 一个组件收集出的全部材质 / 顶点工厂组合 |

!!! info "为什么组件层只收集“材质 + 顶点工厂”，而不直接生成 PSO"

    一个组件可能使用多个材质槽位，每个材质又可能被多种 Mesh Pass（Base Pass、Depth Pass、Shadow Pass、Translucency Pass 等）和多套顶点布局使用。组件本身只清楚 **自己用了哪些材质、可能走哪些顶点工厂**；具体每个 Pass 需要什么 PSO，需要由材质 ShaderMap 和 Pass 对应的收集器（`IPSOCollector`）决定。因此组件层收集“材质 + VF + 渲染参数”，再交给材质请求管理器做二次展开。

!!! info "`UStaticMeshComponent::CollectPSOPrecacheData`"

    `UStaticMeshComponent` 是组件侧收集的完整示例。它会根据 StaticMesh 是否使用 Nanite、是否实例化、是否使用 SplineMesh、是否有多个材质槽位等信息，构造不同顶点工厂组合并加入 `FMaterialInterfacePSOPrecacheParamsList`。阅读组件侧收集时，可以从这个函数入手。

### 1.3 材质与 Mesh Pass 收集

组件收集到的 `FMaterialInterfacePSOPrecacheParamsList` 会交给全局函数 `PrecacheMaterialPSOs`：

```cpp linenums="1"
// Engine/Private/PSOPrecacheMaterial.cpp（简化示意）
void PrecacheMaterialPSOs(
    const FMaterialInterfacePSOPrecacheParamsList& PSOPrecacheParamsList,
    TArray<FMaterialPSOPrecacheRequestID>& OutMaterialPSORequestIDs,
    FGraphEventArray& OutGraphEvents)
{
    for (const FMaterialInterfacePSOPrecacheParams& MaterialPSOPrecacheParams
        : PSOPrecacheParamsList)
    {
        if (MaterialPSOPrecacheParams.MaterialInterface)
        {
            OutGraphEvents.Append(
                MaterialPSOPrecacheParams.MaterialInterface->PrecachePSOs(
                    MaterialPSOPrecacheParams.VertexFactoryDataList,
                    MaterialPSOPrecacheParams.PSOPrecacheParams,
                    MaterialPSOPrecacheParams.Priority,
                    OutMaterialPSORequestIDs));
        }
    }
}
```

`UMaterialInterface::PrecachePSOs` 最终会进入 `FMaterial::CollectPSOs`，按顶点工厂拆成 `FMaterialPSOPrecacheParams`：

```cpp linenums="1"
// Engine/Private/Materials/MaterialShared.cpp（简化示意）
FGraphEventArray FMaterial::CollectPSOs(
    const FPSOPrecacheVertexFactoryDataList& VertexFactoryDataList,
    const FPSOPrecacheParams& PreCacheParams,
    EPSOPrecachePriority Priority,
    TArray<FMaterialPSOPrecacheRequestID>& OutMaterialPSORequestIDs)
{
    FGraphEventArray GraphEvents;
    if (GameThreadShaderMap == nullptr)
    {
        return GraphEvents;
    }

    for (const FPSOPrecacheVertexFactoryData& VFData : VertexFactoryDataList)
    {
        if (!VFData.VertexFactoryType->SupportsPSOPrecaching())
        {
            continue;
        }

        FMaterialPSOPrecacheParams Params;
        Params.FeatureLevel = FeatureLevel;
        Params.Material = this;
        Params.VertexFactoryData = VFData;
        Params.PrecachePSOParams = PreCacheParams;

        FMaterialPSOPrecacheRequestID RequestID =
            PrecacheMaterialPSOs(Params, Priority, GraphEvents);

        if (RequestID != INDEX_NONE)
        {
            OutMaterialPSORequestIDs.AddUnique(RequestID);
            PrecachedPSORequestIDs.AddUnique(RequestID);
        }
    }

    return GraphEvents;
}
```

这里有两个关键动作：

1. **顶点工厂过滤**：只有 `SupportsPSOPrecaching()` 为真的顶点工厂才参与收集。
2. **请求去重**：同一个 `FMaterialPSOPrecacheParams`（材质、FeatureLevel、顶点工厂、预缓存参数完全相同）在 `FMaterialPSORequestManager` 中只会收集一次。

#### 1.3.1 `FMaterialPSORequestManager`

请求管理器负责把同一材质 / 顶点工厂的请求合并、异步收集、跟踪状态。简化后的主流程：

```cpp linenums="1"
// Engine/Private/PSOPrecacheMaterial.cpp（简化示意）
FMaterialPSOPrecacheRequestID FMaterialPSORequestManager::PrecachePSOs(
    const FMaterialPSOPrecacheParams& Params,
    EPSOPrecachePriority Priority,
    FGraphEventArray& OutGraphEvents)
{
    // 已经请求过并且已经完成：直接返回，避免重复收集
    {
        FRWScopeLock ReadLock(RWLock, SLT_ReadOnly);
        if (FPrecacheData* Existing = MaterialPSORequestData.Find(Params))
        {
            if (Existing->State == EState::Completed)
            {
                return Existing->RequestID;
            }
        }
    }

    if (GetPSOPrecacheMode() == EPSOPrecacheMode::PreloadShader)
    {
        PreloadShaders(Params, OutGraphEvents);
        return INDEX_NONE;
    }

    // 收集阶段放到后台任务，避免 Shader 反序列化阻塞游戏线程
    bool bUseBackgroundTask =
        GPSOUseBackgroundThreadForCollection
        && FApp::ShouldUseThreadingForPerformance()
        && !GIsEditor;

    // 写入请求表：
    // FPrecacheData.State = Collecting
    // FPrecacheData.ActivePSOPrecacheRequests = ...
    // FPrecacheData.CollectionGraphEvent = ...
    // ...
}
```

在后台任务 `FMaterialPSOPrecacheCollectionTask` 中，核心收集与提交逻辑是：

```cpp linenums="1"
// Engine/Private/PSOPrecacheMaterial.cpp（简化示意）
FPSOPrecacheRequestResultArray
FMaterialPSOPrecacheCollectionTask::CollectPrecacheDataAndStartCompiles(
    const FMaterialPSOPrecacheParams& PrecacheParams,
    uint32 LifecycleID)
{
    FPSOPrecacheDataArray PSOPrecacheData;

    // 1. 让材质 ShaderMap 和所有 Mesh Pass 收集器展开所有可能的 PSO
    if (PrecacheParams.Material->GetGameThreadShaderMap())
    {
        PSOPrecacheData =
            PrecacheParams.Material->GetGameThreadShaderMap()
                ->CollectPSOPrecacheData(PrecacheParams);
    }

    // 2. 默认不把预缓存 PSO 长期留在内存中，除非显式打开保活
    for (FPSOPrecacheData& PrecacheData : PSOPrecacheData)
    {
        PrecacheData.InMemoryMode =
            GPSOPrecacheKeepInMemoryForActiveMaterials
                ? PrecacheData.InMemoryMode
                : EPSOPrecacheInMemoryMode::Uncached;
    }

    // 3. 提交到 RHI 预缓存系统，开始异步创建
    FPSOPrecacheRequestResultArray PrecacheResults =
        RequestPrecachePSOs(EPSOPrecacheType::MeshPass, PSOPrecacheData);

    // 4. 更新请求状态：记录正在编译的请求和已完成的结果
    GMaterialPSORequestManager.MarkCollectionComplete(
        PrecacheParams, PSOPrecacheData, PrecacheResults, LifecycleID);

    return PrecacheResults;
}
```

#### 1.3.2 `FMaterialShaderMap::CollectPSOPrecacheData` 与 Mesh Pass 收集器

真正的“展开 Pass”发生在 `FMaterialShaderMap::CollectPSOPrecacheData`：

```cpp linenums="1"
// Engine/Private/Materials/MaterialShader.cpp（简化示意）
FPSOPrecacheDataArray FMaterialShaderMap::CollectPSOPrecacheData(
    const FMaterialPSOPrecacheParams& PrecacheParams)
{
    FPSOPrecacheDataArray PSOInitializers;

    // 使用当前 FeatureLevel 初始化一个简化的 SceneTexturesConfig
    FSceneTexturesConfigInitSettings InitSettings;
    InitSettings.FeatureLevel = PrecacheParams.FeatureLevel;
    FSceneTexturesConfig SceneTexturesConfig;
    SceneTexturesConfig.Init(InitSettings);

    const EShadingPath ShadingPath =
        GetFeatureLevelShadingPath(PrecacheParams.FeatureLevel);

    // 遍历当前 ShadingPath 下静态注册的所有 Mesh Pass 收集器
    for (int32 Index = 0;
         Index < FPSOCollectorCreateManager::GetPSOCollectorCount(ShadingPath);
         ++Index)
    {
        PSOCollectorCreateFunction CreateFunction =
            FPSOCollectorCreateManager::GetCreateFunction(ShadingPath, Index);

        if (CreateFunction)
        {
            IPSOCollector* PSOCollector =
                CreateFunction(PrecacheParams.FeatureLevel);

            if (PSOCollector)
            {
                // 传入材质、顶点工厂、渲染参数，收集该 Pass 的 PSO
                PSOCollector->CollectPSOInitializers(
                    SceneTexturesConfig,
                    *PrecacheParams.Material,
                    PrecacheParams.VertexFactoryData,
                    PrecacheParams.PrecachePSOParams,
                    PSOInitializers);

                delete PSOCollector;
            }
        }
    }

    return PSOInitializers;
}
```

`IPSOCollector` 的接口是：

```cpp linenums="1"
// Engine/Public/PSOPrecacheMaterial.h（简化示意）
class IPSOCollector
{
public:
    virtual ~IPSOCollector() = default;

    // 给定材质、顶点工厂和预缓存参数，收集该 Pass 可能需要用到的 PSO
    virtual void CollectPSOInitializers(
        const FSceneTexturesConfig& SceneTexturesConfig,
        const FMaterial& Material,
        const FPSOPrecacheVertexFactoryData& VertexFactoryData,
        const FPSOPrecacheParams& PreCacheParams,
        TArray<FPSOPrecacheData>& PSOInitializers) = 0;

    int32 PSOCollectorIndex = INDEX_NONE;
};
```

两类收集器需要区分：

| 收集器框架 | 收集对象 | 注册方式 | 典型用途 |
| --- | --- | --- | --- |
| `IPSOCollector` / `FPSOCollectorCreateManager` | 与材质、顶点工厂、Mesh Pass 相关的 PSO | `FRegisterPSOCollectorCreateFunction` 静态注册 | Base Pass、Depth Pass、Shadow Pass、Translucency Pass 等 Mesh Pass |
| `FGlobalPSOCollectorManager` | 与具体材质 / 顶点工厂无关的全局 PSO | `FRegisterGlobalPSOCollectorFunction` 静态注册 | 后处理、全屏 Pass 等 Global PSO |

全局收集器的签名大致为：

```cpp linenums="1"
// Engine/Public/PSOPrecache.h（简化示意）
void GlobalPSOCollectorFunction(
    const FSceneTexturesConfig& SceneTexturesConfig,
    int32 GlobalPSOCollectorIndex,
    TArray<FPSOPrecacheData>& OutPSOPrecacheData);
```

全局收集器最终通过 `RequestPrecachePSOs(EPSOPrecacheType::Global, ...)` 提交，与组件触发的 `EPSOPrecacheType::MeshPass` 区分开，便于统计和验证。

#### 1.3.3 `FPSOPrecacheData`

收集器最终产出的每一条记录都是一个 `FPSOPrecacheData`：

| 字段 | 含义 |
| --- | --- |
| `Type` | `Graphics` 或 `Compute` |
| `bRequired` | 是否为必须请求；非必需项通常只用于验证 / 统计，不会进入组件等待列表 |
| `Priority` | `Low` / `Medium` / `High` / `Highest`，决定异步编译优先级 |
| `InMemoryMode` | `Cached` 或 `Uncached`，是否在创建后保留在预缓存表中 |
| `GraphicsPSOInitializer` | 图形 PSO 的完整初始化描述 |
| `ComputeInitializer` | 计算 PSO 的初始化描述 |
| `ShaderPreloadData` | `PreloadShader` 模式下需要预加载的 Shader 引用 |

`FPSOPrecacheData` 既可以来自 Mesh Pass 收集器，也可以来自全局收集器、资源收集器，甚至用户手动调用 `PrecachePSO` 提交。

### 1.4 请求提交：`RequestPrecachePSOs`

收集完成后，`RequestPrecachePSOs` 把 `FPSOPrecacheData` 转成 RHI 预缓存请求：

```cpp linenums="1"
// Engine/Private/PSOPrecache.cpp（简化示意）
FPSOPrecacheRequestResultArray RequestPrecachePSOs(
    EPSOPrecacheType PSOPrecacheType,
    const FPSOPrecacheDataArray& PSOPrecacheDataArray)
{
    FPSOPrecacheRequestResultArray Results;
    Results.Reserve(PSOPrecacheDataArray.Num());

    for (const FPSOPrecacheData& Data : PSOPrecacheDataArray)
    {
        FPSOPrecacheRequestParams RequestParams;
        RequestParams.PrecachePriority =
            Data.bRequired ? Data.Priority : EPSOPrecachePriority::Low;
        RequestParams.InMemoryMode = Data.InMemoryMode;

        FPSOPrecacheRequestResult Result;

        if (Data.Type == FPSOPrecacheData::EType::Graphics)
        {
            Result.RequestID = PipelineStateCache::PrecacheGraphicsPipelineState(
                Data.GraphicsPSOInitializer, RequestParams);
        }
        else
        {
            Result.RequestID = PipelineStateCache::PrecacheComputePipelineState(
                Data.ComputeInitializer, RequestParams);
        }

        // 只有有效且必需的请求才进入等待 / 结果列表
        if (Result.RequestID != INDEX_NONE && Data.bRequired)
        {
            Results.Add(Result);
        }
    }

    return Results;
}
```

### 1.5 RHI 预缓存缓存与异步创建

RHI 层的预缓存请求由 `PipelineStateCache.cpp` 中的 `FPrecacheGraphicsPipelineCache` 和 `FPrecacheComputePipelineCache` 管理，它们在 `PipelineStateCache::Init()` 中创建。

```cpp linenums="1"
// RHI/Private/PipelineStateCache.cpp（简化示意）
void FPrecacheGraphicsPipelineCache::PrecacheGraphicsPipelineState(
    const FGraphicsPipelineStateInitializer& Initializer,
    const FPSOPrecacheRequestParams& RequestParams)
{
    if (!PipelineStateCache::IsPSOPrecachingEnabled())
    {
        return;
    }

    bool bDoAsyncCompile = FApp::ShouldUseThreadingForPerformance();

    // 1. 用 PipelineState 状态哈希去重，相同 PSO 只创建一次
    // 2. 创建 FPrecacheTask 记录 RequestID / 优先级 / InMemoryMode / 状态
    // 3. 调用 OnNewPipelineStateCreated 进入实际创建
    TryAddNewState(Initializer, RequestParams, bDoAsyncCompile);
}
```

`TryAddNewState` 的关键行为：

- 使用 `RHIComputePrecachePSOHash(GraphicsInitializer)`（计算管线使用 Compute Shader 哈希）做去重。
- 用一个 `FPrecacheTask` 记录 `PipelineState`、请求 ID、`RefCount`、`InMemoryMode`、编译状态和优先级。
- 创建一个占位 PSO 对象 `new FGraphicsPipelineState(false, false)`。
- 如果允许在内存中保留，则按 `MaxInMemoryPSOs` 上限管理，否则编译完成后可释放。
- 通过 `OnNewPipelineStateCreated` 复制初始状态并设置 `bPSOPrecache = true`，再调用 `InternalCreateGraphicsPipelineState`。

```cpp linenums="1"
// RHI/Private/PipelineStateCache.cpp（简化示意）
void FPrecacheGraphicsPipelineCache::OnNewPipelineStateCreated(
    const FGraphicsPipelineStateInitializer& Initializer,
    const FPSOPrecacheRequestParams& RequestParams,
    bool bDoAsyncCompile,
    FGraphicsPipelineState* NewPipelineState)
{
    FGraphicsPipelineStateInitializer InitializerCopy = Initializer;

    // 标记这是预缓存请求：不影响 PSO 的编译结果和哈希，
    // 但会影响任务调度、统计、失败处理和完成回调
    InitializerCopy.bPSOPrecache = true;

    InternalCreateGraphicsPipelineState(
        InitializerCopy,
        EPSOPrecacheResult::Active,
        RequestParams.PrecachePriority,
        false,
        bDoAsyncCompile,
        NewPipelineState,
        nullptr);
}
```

异步编译调度：

```cpp linenums="1"
// RHI/Private/PipelineStateCache.cpp（简化示意）
void InternalAsyncCompilePipelineState(...)
{
    // 预缓存请求在满足条件时优先使用独立的 PSO 预缓存线程池，
    // 避免占用普通 TaskGraph 的渲染关键任务
    if (Initializer.bPSOPrecache && FPSOPrecacheThreadPool::UsePool())
    {
        FPSOPrecacheThreadPool::Enqueue(new FPSOPrecacheAsyncTask(...));
    }
    else
    {
        // 普通运行时 PSO 或未启用独立线程池时，走 TaskGraph
        FGraphEventRef CompileEvent =
            FFunctionGraphTask::CreateAndDispatchWhenReady(...);
    }
}
```

独立线程池相关 CVar：

| CVar | 默认值 | 作用 |
| --- | --- | --- |
| `r.pso.PrecompileThreadPoolSize` | 0 | 线程池线程数；0 时按硬件线程比例计算 |
| `r.pso.PrecompileThreadPoolPercentOfHardwareThreads` | 75 | 自动计算线程数的比例 |
| `r.PSOPrecaching.TaskPriorityThreshold` | - | 低于该优先级的任务是否进入预缓存线程池 |
| `r.PSOPrecaching.PermitPriorityEscalation` | - | 是否允许运行中提升任务优先级 |
| `r.PSOPrecaching.MinPriorityForActivePrecacheRequests` | - | 活跃预缓存请求的最低优先级 |
| `r.PSOPrecaching.BoostThreadPriorityForHighestPriorityRequests` | - | 最高优先级请求是否提升线程优先级 |

预缓存编译完成后的回调：

```cpp linenums="1"
// RHI/Private/PipelineStateCache.cpp（简化示意）
void FPrecacheGraphicsPipelineCache::PrecacheFinished(
    const FGraphicsPipelineStateInitializer& Initializer,
    bool bValid,
    double CompileTime)
{
    // 1. 记录编译耗时，更新 FPrecacheTask 状态为 Cached / Failed
    // 2. 如果不需要保留在内存中，则释放预缓存 PSO
    // 3. 可选：写入持久化文件缓存
    CacheToFileCache(Initializer);

    // 4. 清理跟踪数据、触发统计等
}
```

其中 `CacheToFileCache` 会把预缓存结果交给持久化缓存系统：

```cpp linenums="1"
// 简化示意
void CacheToFileCache(const FGraphicsPipelineStateInitializer& Initializer)
{
    // 以 EPSOPrecacheResult::Active 记录，表示这是一次预缓存路径产生的 PSO。
    // 是否真正写入文件缓存，由 r.ShaderPipelineCache.IncludeAllPrecachedPSOs 等开关决定。
    FPipelineFileCacheManager::CacheGraphicsPSO(
        GetTypeHash(Initializer),
        Initializer,
        EPSOPrecacheResult::Active,
        nullptr);
}
```

!!! info "预缓存 PSO 是否会进入持久化文件缓存"

    会，但有条件。预缓存路径在 `PrecacheFinished` 中调用 `CacheToFileCache`，以 `EPSOPrecacheResult::Active` 提交给 `FPipelineFileCacheManager`。持久化缓存侧会根据 `r.ShaderPipelineCache.IncludeAllPrecachedPSOs` 决定是否记录这类仅由预缓存路径产生、尚未经过实际绘制的 PSO；而 `r.ShaderPipelineCache.ExcludePrecachePSO` 会排除状态为 `Complete` 的预缓存 PSO。因此，预缓存与文件缓存不是完全独立的两套系统。

### 1.6 状态、等待与 Proxy 创建策略

#### 1.6.1 `EPSOPrecacheResult`

`EPSOPrecacheResult` 描述一个 PSO 请求在收集 / 编译 / 使用过程中的结果：

| 结果 | 含义 |
| --- | --- |
| `Unknown` | 尚未确定 |
| `Active` | 预缓存请求仍在进行中，或由预缓存路径产生 |
| `Complete` | 预缓存完成，PSO 已就绪 |
| `Missed` | 运行时需要该 PSO，但没有找到预缓存结果 |
| `TooLate` | 运行时请求到达时预缓存仍在编译，来不及等待 |
| `NotSupported` | 当前平台或当前 RHI 不支持预缓存 |
| `Untracked` | 未被预缓存跟踪 |

运行时 `GetAndOrCreateGraphicsPipelineState` 在缓存未命中时会查询预缓存状态：

- 如果预缓存已经 `Complete`，优先使用预缓存对象或内存中的结果，减少同步创建。
- 如果仍是 `Active`，在运行时真实绘制请求到达时会转为 `TooLate`，此时只能走正常创建路径，并计入 PSO Hitch / Miss 统计。

#### 1.6.2 材质请求状态机

`FMaterialPSORequestManager` 内部的 `FPrecacheData` 维护下面的状态：

```mermaid
stateDiagram-v2
    [*] --> Unknown
    Unknown --> Collecting: PrecachePSOs 创建请求
    Collecting --> Compiling: 收集完成，提交 RHI 预缓存
    Compiling --> Completed: 所有 Active 请求编译完成
    Completed --> [*]: 材质释放 / 清理
```

关键成员：

- `ActivePSOPrecacheRequests`：仍在编译的 `FPSOPrecacheRequestResult`。
- `CachedPSOPrecacheRequests`：已经完成并缓存下来的请求 ID。
- `CollectionGraphEvent`：收集任务与所有异步编译任务的组合事件；调用方只需等待这个事件，即可知道这一批 PSO 是否可用。
- `Priority`：请求优先级；同一请求后续被更高优先级请求命中时，可通过 `BoostPriority` 提升正在编译的 PSO 优先级。

当组件需要知道自己的 PSO 是否准备好时，会通过 `SetMaterialPSOPrecacheData` 保存请求 ID，并注册完成回调：

```cpp linenums="1"
// Engine/Private/Components/PrimitiveComponent.cpp（简化示意）
void UPrimitiveComponent::SetMaterialPSOPrecacheData(
    const FGraphEventArray& PSOPrecacheCompileEvents,
    const TArray<FMaterialPSOPrecacheRequestID>& MaterialPSOPrecacheRequestIDs)
{
    PSOPrecacheComponentData.MaterialPSOPrecacheRequestIDs = MaterialPSOPrecacheRequestIDs;
    PSOPrecacheComponentData.CompileEvents = PSOPrecacheCompileEvents;

    if (PSOPrecacheCompileEvents.Num() > 0)
    {
        // 在 GraphEvent 完成后通知 World，组件可以继续创建 RenderProxy
        FGraphEventArray Prereqs = PSOPrecacheCompileEvents;
        FFunctionGraphTask::CreateAndDispatchWhenReady(
            [this]()
            {
                if (GetWorld())
                {
                    GetWorld()->AddPrimitiveComponentPSOPrecacheCompleted(this);
                }
            },
            TStatId{}, &Prereqs);
    }
}
```

#### 1.6.3 Proxy 创建策略

`EPSOPrecacheProxyCreationStrategy` 决定组件在 PSO 尚未完全就绪时如何创建渲染代理：

| 策略 | 行为 |
| --- | --- |
| `AlwaysCreate` | 不等待 PSO，立即创建 RenderProxy，可能出现运行时同步创建 PSO |
| `DelayUntilPSOPrecached` | 延迟创建 RenderProxy，直到相关 PSO 预缓存完成 |
| `UseFallbackMaterialUntilPSOPrecached` | 先使用默认材质 / 兜底材质渲染，PSO 完成后再切换回真实材质 |

对应 CVar 为 `r.PSOPrecache.ProxyCreationStrategy`（旧版本可能看到 `r.PSOPrecache.ProxyCreationWhenPSOReady` 等已废弃变量）。组件侧会实现 `UsePSOPrecacheRenderProxyDelay()` 等判断，结合 PSO 请求状态决定是否延迟创建。

#### 1.6.4 绘制时提升优先级

如果组件已经被绘制，但相关 PSO 仍在编译，说明这个请求已经变成实际渲染需求，引擎会提升其优先级：

```cpp linenums="1"
// Engine/Private/PSOPrecacheMaterial.cpp（简化示意）
void BoostPSOPriorityOnDraw(
    const TArray<FMaterialPSOPrecacheRequestID>& MaterialPSORequestIDs)
{
    constexpr EPSOPrecachePriority NewPri = EPSOPrecachePriority::Highest;

    FGraphEventArray AllRequests =
        GetPrecacheRequestsCompletePrereqs(MaterialPSORequestIDs);

    if (!AllRequests.IsEmpty())
    {
        // 仍有未完成的 PSO，提升到最高优先级
        BoostPSOPriority(NewPri, MaterialPSORequestIDs);
    }
}
```

`BoostPSOPriority` 最终调用 `PipelineStateCache::BoostPrecachePriority`，让仍在编译的任务尽快完成。是否允许在绘制时提升由 `r.PSOPrecache.DrawnComponentBoostStrategy` 控制。

## 2 持久化 PSO 文件缓存收集流程

持久化 PSO 文件缓存（Persistent PSO File Cache）与 PSO Precaching 的“主动推导”不同：它 **不预测 PSO**，而是记录运行期实际创建、绑定和使用的 PSO，再在下一次启动时回放预编译。

### 2.1 初始化与开关

文件缓存由 `FShaderPipelineCache`（RenderCore）和 `FPipelineFileCacheManager`（RHI）共同管理：

```cpp linenums="1"
// RenderCore/Private/ShaderPipelineCache.cpp（简化示意）
void FShaderPipelineCache::Initialize(EShaderPlatform InShaderPlatform)
{
    // Shader Library 是文件缓存的前提：缓存文件只存 shader hash，
    // 运行时需要从 Shader Library 还原对应 Shader
    if (!FShaderCodeLibrary::IsEnabled())
    {
        return;
    }

    FPipelineFileCacheManager::Initialize(GetGameVersionForPSOFileCache());

    // 创建 FShaderPipelineCache 单例
}
```

文件缓存是否启用：

```cpp linenums="1"
// RHI/Private/PipelineFileCache.cpp（简化示意）
bool FPipelineFileCacheManager::IsPipelineFileCacheEnabled()
{
    return FileCacheEnabled
        && (bCmdLineForce || r.ShaderPipelineCache.Enabled);
}
```

| CVar / 命令行 | 默认值 | 作用 |
| --- | --- | --- |
| `r.ShaderPipelineCache.Enabled` | - | 是否启用文件缓存；`-psocache` 可强制启用 |
| `r.ShaderPipelineCache.LogPSO` | 非编辑器构建默认开启 | 是否把新 PSO 记录到缓存文件；命令行 `-logpso` 同样生效 |
| `r.ShaderPipelineCache.ReportPSO` | - | 是否把新 PSO 上报到 `PSOLoggedEvent`，供外部收集 / 报告；命令行 `-reportpso` 同样生效 |
| `r.ShaderPipelineCache.SaveAfterPSOsLogged` | 0 | 是否在记录新 PSO 后自动保存 |
| `r.ShaderPipelineCache.AutoSaveTime` | 30 | 自动保存间隔（秒） |
| `r.ShaderPipelineCache.SaveUserCache` | - | 是否保存用户缓存 |
| `r.ShaderPipelineCache.SaveBoundPSOLog` | - | 是否保存 BoundPSO 记录日志 |

!!! info "文件缓存与 Shader Library 的绑定关系"

    文件缓存文件中保存的不是完整 Shader 代码，而是 **Shader Hash**、管线固定状态和渲染目标格式。启动回放时，引擎通过 `FShaderCodeLibrary` 的 `ContainsShaderCode` 检查当前构建是否包含对应 Shader，再通过 `Create*Shader`、`PreloadShader` 还原 Shader。因此，Shader Library 未启用或 Shader 已变更时，对应的文件缓存条目会被跳过。

### 2.2 运行期记录：`CacheGraphicsPSO` / `CacheComputePSO`

运行期真正获取 PSO 的入口是 `GetAndOrCreateGraphicsPipelineState`。当 PSO 不在当前进程的 `FPSOCache` 中时，它会查询预缓存状态，并把这条 PSO 交给文件缓存记录：

```cpp linenums="1"
// RHI/Private/PipelineStateCache.cpp（简化示意）
FGraphicsPipelineStateRHIRef GetAndOrCreateGraphicsPipelineState(
    FRHICommandList& RHICmdList,
    const FGraphicsPipelineStateInitializer& Initializer,
    EApplyRendertargetOption ApplyRT,
    bool bApplyAdditionalState)
{
    ensure(!Initializer.bPSOPrecache);

    // 1. 运行时 FPSOCache 查找
    // ...

    // 2. 查询预缓存状态（是否 Active / Complete / Missed / TooLate）
    EPSOPrecacheResult PSOPrecacheResult = EPSOPrecacheResult::Unknown;
    FPipelineStateStats* Stats = nullptr;

    if (GPrecacheGraphicsPipelineCache)
    {
        PSOPrecacheResult =
            GPrecacheGraphicsPipelineCache->GetPrecachingStateAndMarkUsed(
                Initializer, Stats);
    }

    // 3. 交给持久化文件缓存记录
    FPipelineFileCacheManager::CacheGraphicsPSO(
        GetTypeHash(Initializer),
        Initializer,
        PSOPrecacheResult,
        &Stats);

    // 4. 真正创建 PSO，并写入运行时 FPSOCache
    // ...
}
```

`CacheGraphicsPSO` 的主流程如下：

```cpp linenums="1"
// RHI/Private/PipelineFileCache.cpp（简化示意）
void FPipelineFileCacheManager::CacheGraphicsPSO(
    uint32 RunTimeHash,
    const FGraphicsPipelineStateInitializer& Initializer,
    EPSOPrecacheResult PSOPrecacheResult,
    FPipelineStateStats** OutStats)
{
    if (!IsPipelineFileCacheEnabled()
        || !(LogPSOtoFileCache() || ReportNewPSOs()))
    {
        return;
    }

    // 1. 运行时哈希快速查表：
    //    当前进程中同一个 Initializer 只做一次完整文件缓存处理
    FPSOUsageData* ExistingUsage = RunTimeToPSOUsage.Find(RunTimeHash);

    // 2. 构造文件缓存描述（只保存可序列化字段）
    FPipelineCacheFileFormatPSO NewEntry;
    NewEntry.Init(Initializer);
    NewEntry.PSOPrecacheResult = PSOPrecacheResult;

    // 3. 跨文件稳定哈希：由描述内容计算，而不是指针或 Initializer 地址
    uint32 PSOHash = GetTypeHash(NewEntry);

    // 4. 在打包缓存 / 用户缓存中查找是否已经存在相同 PSO
    FPSOUsageData CurrentUsageData;
    if (!IsPSOEntryCached(NewEntry, &CurrentUsageData))
    {
        bool bActuallyNewPSO = !NewPSOs.Contains(PSOHash);

        // 对预缓存路径产生的 PSO 做过滤：
        // - Complete 且启用 ExcludePrecachePSO：不记录
        // - Active 且未启用 IncludeAllPrecachedPSOs：不记录
        if (PSOPrecacheResult == EPSOPrecacheResult::Complete
            && GPSOExcludePrecachePSOsInFileCache)
        {
            return;
        }

        if (PSOPrecacheResult == EPSOPrecacheResult::Active
            && !GPSOIncludeAllPrecachedPSOsInFileCache)
        {
            return;
        }

        if (bActuallyNewPSO)
        {
            LogNewGraphicsPSOToConsoleAndCSV(Initializer, PSOPrecacheResult, PSOHash);

            if (LogPSOtoFileCache())
            {
                NewPSOs.Add(PSOHash, NewEntry);
                // 更新统计计数
            }

            if (ReportNewPSOs())
            {
                NewPSOsToReport.Enqueue(NewEntry);
            }
        }
    }

    // 5. 更新使用数据、UsageMask、Stats，并登记下次保存
    RegisterPSOUsageDataUpdateForNextSave();
}
```

这里有两个容易混淆的哈希：

| 哈希 | 计算对象 | 生命周期 | 用途 |
| --- | --- | --- | --- |
| 运行时哈希 `GetTypeHash(Initializer)` | 当前进程中的 PSO 初始化描述 | 仅当前进程 | 作为 `RunTimeToPSOUsage` 的键，快速跳过已处理过的 PSO |
| 文件缓存哈希 `GetTypeHash(FPipelineCacheFileFormatPSO)` | 去掉运行时指针、保留 Shader Hash 与管线状态的描述 | 跨进程稳定 | 文件内条目的标识、跨缓存去重、排序与保存 |

!!! info "PSOPrecacheResult 对文件记录的影响"

    不是所有预缓存 PSO 都会进入文件缓存：

    - `Unknown` / `Missed` / `TooLate`：属于真实运行期需求或预缓存未命中，正常记录。
    - `Complete`：已经成功预缓存的 PSO，默认可能被 `r.ShaderPipelineCache.ExcludePrecachePSO` 排除，避免文件缓存把纯预缓存结果也当作“运行期新发现”记录。
    - `Active`：仅在预缓存路径中产生的条目，只有开启 `r.ShaderPipelineCache.IncludeAllPrecachedPSOs` 时才写入文件缓存。

    此外，如果从文件缓存恢复的 PSO 编译失败，`RegisterPSOCompileFailure` 会在其使用记录上标记 `FPipelineCacheFlagInvalidPSO`，之后的 `GetOrderedPSOHashes` 会跳过该条目。

### 2.3 使用统计与 Bound PSO 过滤

文件缓存不仅记录“遇到过哪些 PSO”，还记录它们的创建和绑定情况。核心结构是 `FPipelineStateStats`：

```cpp linenums="1"
// RHI/Public/PipelineFileCache.h（简化示意）
struct FPipelineStateStats
{
    uint32 FirstFrameUsed = 0;
    uint32 LastFrameUsed = 0;
    uint32 CreateCount = 0;
    uint32 TotalBindCount = 0;
    uint32 PSOHash = 0;

    void UpdateStats(uint32 CurrentFrame, bool bCreate);
};
```

这些统计信息用于：

- **按绑定次数过滤**：打包缓存时只保留真正绑定过的 PSO（`TotalBindCount > 0`），避免把只创建但从未使用的 PSO 带入随包缓存。
- **按使用时间 / 频率排序**：`GetOrderedPSOHashes` 支持 `PSOOrder`：
  - `Default`
  - `FirstToLatestUsed`
  - `MostToLeastUsed`
- **最小绑定次数过滤**：`r.ShaderPipelineCache.MinBindCount` 可过滤低于指定绑定次数的条目。

`UsageMask` 与 `GameUsageMask` 用来区分不同游戏内容 / 模式的使用范围：

```cpp linenums="1"
// RHI/Private/PipelineFileCache.cpp（简化示意）
bool FPipelineFileCacheManager::IsPSOEntryCached(
    const FPipelineCacheFileFormatPSO& NewEntry,
    FPSOUsageData* OutUsageData)
{
    // 遍历所有 FileCacheMap（随包缓存、用户缓存等）
    // 使用描述相等性进行比较（忽略 PSOPrecacheResult）
    // 同时比较 UsageMask 与 GameUsageMask
}
```

默认比较规则是 `MaskComparisonFn(ReferenceMask, PSOMask)`，即 `(ReferenceMask & PSOMask) == ReferenceMask`。这意味着当前需要的使用位必须被缓存条目覆盖。

### 2.4 文件格式：`FPipelineCacheFileFormatPSO`

文件缓存使用自己的序列化结构，不直接保存 `FGraphicsPipelineStateInitializer`，因为后者包含大量运行时 RHI 指针，无法跨进程复用。

`FPipelineCacheFileFormatPSO` 支持三种描述符类型：

| 描述符类型 | 保存内容 |
| --- | --- |
| `Compute` | `FShaderHash ComputeShader` |
| `Graphics` | VS / PS / GS / MS / AS 的 Shader Hash、排序后的顶点声明、`FBlendStateInitializerRHI`、`FPipelineFileCacheRasterizerState`、`FDepthStencilStateInitializerRHI`、RT 格式与标志、`MSAASamples`、深度模板格式与标志、Load / Store Action、`PrimitiveType`、`SubpassHint/Index`、`MultiViewCount`、Fragment Density Attachment、VRS、Depth Bounds 等 |
| `RayTracing` | Shader Hash / Frequency、`FRHIShaderBindingLayout` 等 |

图形描述符中的比较规则会忽略与渲染无关的位，例如：

- 渲染目标格式只比较 `SRGB | Shared` 相关位。
- 深度模板格式只比较 `SRGB | Shared | DepthStencilTargetable` 相关位。
- `PSOPrecacheResult` 不参与相等比较与哈希，因此同一个 PSO 无论标记为 `Active` 还是 `Unknown`，仍会被视为同一条目。

每个条目还带有 `FPipelineCacheFileFormatPSOMetaData`：

| 字段 | 作用 |
| --- | --- |
| `FileOffset` / `FileSize` | 条目在文件中的位置与大小 |
| `FileGuid` | 所属缓存文件 GUID |
| `FPipelineStateStats` | 创建 / 绑定统计 |
| `Shaders` | 该 PSO 引用的 Shader Hash 集合，用于过滤缺失 Shader |
| `UsageMask` | 使用范围掩码 |
| `LastUsedUnixTime` | 最近使用时间，用于用户缓存垃圾回收 |
| `EngineFlags` | 引擎版本 / 特性标记 |

文件结构：

```text
+---------------------------+
| Header（魔数 0x5049504543414348 "PIPECACH"） |
| 版本号、GameVersion、ShaderPlatform、GUID |
+---------------------------+
| PSO 条目 1                 |
| PSO 条目 2                 |
| ...                        |
+---------------------------+
| TOC（魔数 0x544F435354415232） |
| SortedOrder + Metadata     |
+---------------------------+
| EOF（魔数 0x454F462D4D41524B "EOF-MARK"） |
+---------------------------+
```

当前文件格式版本由 `EPipelineCacheFileFormatVersions` 管理（5.8 中为 `PSOPrecacheResult = 31`）。版本号、GameVersion、ShaderPlatform 不匹配时，缓存文件会被判定为不可用。

### 2.5 保存：用户缓存、记录缓存与随包缓存

`FPipelineFileCacheManager::SavePipelineFileCache` 支持不同保存模式：

```cpp linenums="1"
// RHI/Public/PipelineFileCache.h（简化示意）
enum class SaveMode
{
    // 增量把 NewPSOs 追加到用户缓存 .upipelinecache，并重写 TOC
    Incremental,

    // 只保留真正绑定过的 PSO，输出到 .rec.upipelinecache
    BoundPSOsOnly,
};
```

#### 2.5.1 三种缓存文件

| 文件 | 位置 | 产生方式 | 用途 |
| --- | --- | --- | --- |
| 记录缓存 `.rec.upipelinecache` | `Saved/CollectedPSOs/<Branch>-CL-<CL>-<Name>_<Platform>_<Guid>.rec.upipelinecache` | `SaveMode::BoundPSOsOnly`，通常配合 `-logpso` 收集 | 在真机运行、自动化测试或打包流程中收集实际绑定过的 PSO，供整合生成随包缓存 |
| 用户缓存 `.upipelinecache` | `Saved/<Name>_<Platform>.upipelinecache` | `SaveMode::Incremental` / 自动保存 | 本地运行期间增量记录，后续启动可复用 |
| 随包缓存 `.stable.upipelinecache` | `Content/PipelineCaches/<IniPlatformName>/<Name>_<Platform>.stable.upipelinecache` | 离线整合后随包发布 | 玩家首次启动即可预编译常用 PSO |

#### 2.5.2 `BoundPSOsOnly` 的合并与过滤

```cpp linenums="1"
// RHI/Private/PipelineFileCache.cpp（简化示意）
void FPipelineFileCacheManager::SavePipelineFileCache(SaveMode Mode)
{
    if (Mode == SaveMode::Incremental)
    {
        // 把 NewPSOs 追加到用户缓存
        // 更新 TOC，保留已有条目
    }
    else if (Mode == SaveMode::BoundPSOsOnly)
    {
        // 1. 汇总所有已加载缓存中的条目
        // 2. 只保留 Stats.TotalBindCount > 0 的 PSO
        // 3. 合并内容相同但来自不同缓存的条目
        // 4. 清理未知 GUID 条目
        // 5. 按 PSOOrder 排序元数据
        // 6. 写出 Header、PSO 数据、TOC、EOF
    }
}
```

保存入口：

- `FShaderPipelineCache::SavePipelineFileCache(FPipelineFileCacheManager::SaveMode)`
- 控制台命令：`r.ShaderPipelineCache.Save`、`r.ShaderPipelineCache.Close`、`r.ShaderPipelineCache.Open`
- 自动保存：由 `r.ShaderPipelineCache.SaveAfterPSOsLogged` 与 `AutoSaveTime` 控制

#### 2.5.3 `GetOrderedPSOHashes` 与 `FetchPSODescriptors`

启动预编译前，并不会把所有条目都直接读入内存，而是先取哈希列表，再按批读取描述符：

```cpp linenums="1"
// RHI/Public/PipelineFileCache.h（简化示意）
struct FPipelineCachePSOHeader
{
    TSet<FShaderHash> Shaders;
    uint32 Hash = 0;
};

void GetOrderedPSOHashes(
    uint32 PSOCacheKey,
    TArray<FPipelineCachePSOHeader>& OutHashes,
    PSOOrder Order,
    uint32 MinBindCount,
    const TSet<uint32>& AlreadyCompiledHashes);

void FetchPSODescriptors(
    uint32 PSOCacheKey,
    TDoubleLinkedList<FPipelineCacheFileFormatPSORead*>& Batch);
```

`GetOrderedPSOHashes` 会过滤：

- 被 `FPipelineCacheFlagInvalidPSO` 标记的损坏 / 编译失败条目；
- `UsageMask` 与当前 `GameUsageMask` 不匹配的条目；
- `TotalBindCount < MinBindCount` 的条目；
- 当前进程中已经编译过的 `AlreadyCompiledHashes`。

`FetchPSODescriptors` 则根据元数据中的 `FileOffset` / `FileSize` 异步读取 PSO 数据，并在读取完成后触发外部回调继续预处理。

### 2.6 启动回放：`FShaderPipelineCacheTask`

`FShaderPipelineCache` 会为每个加载的缓存文件创建 `FShaderPipelineCacheTask`。其生命周期如下：

```mermaid
sequenceDiagram
    participant Lib as ShaderCodeLibrary
    participant SPC as FShaderPipelineCache
    participant Task as FShaderPipelineCacheTask
    participant PF as FPipelineFileCacheManager
    participant PSC as PipelineStateCache

    Lib->>SPC: Shader Library 状态变化 / 初始化完成
    SPC->>Task: Open / BeginPrecompilingPipelineCache
    Task->>PF: GetOrderedPSOHashes(Order, MinBindCount, AlreadyCompiled)
    PF-->>Task: 待编译 PSO 哈希列表
    Task->>Task: ContainsShaderCode 过滤缺失 Shader
    loop Tick 批处理
        Task->>PF: FetchPSODescriptors(Batch)
        PF-->>Task: 异步读取 PSO 描述符
        Task->>Task: PreparePipelineBatch（反序列化 + PreloadShader）
        Task->>Task: Precompile（重建 Initializer）
        Task->>PSC: SetGraphicsPipelineState 或 PrecacheGraphicsPipelineState
    end
    SPC->>SPC: 检查活动任务 → OnPrecompilationComplete
```

#### 2.6.1 打开缓存与筛选 Shader

```cpp linenums="1"
// RenderCore/Private/ShaderPipelineCache.cpp（简化示意）
void FShaderPipelineCacheTask::BeginPrecompilingPipelineCache()
{
    // 1. 从文件缓存读出待编译条目
    FPipelineFileCacheManager::GetOrderedPSOHashes(
        PSOCacheKey,
        OrderedHashes,
        PSOOrder::MostToLeastUsed,
        MinBindCount,
        AlreadyCompiledHashes);

    // 2. 用 Shader Library 过滤掉当前构建中不存在的 Shader
    for (const FPipelineCachePSOHeader& Header : OrderedHashes)
    {
        bool bAllShadersAvailable = true;
        for (const FShaderHash& ShaderHash : Header.Shaders)
        {
            if (!FShaderCodeLibrary::ContainsShaderCode(ShaderHash))
            {
                bAllShadersAvailable = false;
                break;
            }
        }

        if (bAllShadersAvailable)
        {
            OrderedCompileTasks.Add(Header);
        }
    }
}
```

如果开启了 PSO 预缓存并且 `r.ShaderPipelineCache.GlobalShadersOnlyWhenPSOPrecaching > 0`，筛选时只会考虑 `"Global"` 对应的 Shader Library，避免在全局阶段加载大量 Mesh Shader。

#### 2.6.2 Tick 批处理与 Shader 预加载

`FShaderPipelineCacheTask::Tick` 负责在预算内推进预编译：

```cpp linenums="1"
// RenderCore/Private/ShaderPipelineCache.cpp（简化示意）
void FShaderPipelineCacheTask::Tick(FRHICommandListImmediate& RHICmdList)
{
    // 1. 拉取一批 PSO 描述符（异步读取）
    FPipelineFileCacheManager::FetchPSODescriptors(PSOCacheKey, Batch);

    // 2. 预处理：反序列化 FPipelineCacheFileFormatPSO
    //    并调用 CompileJob::PreloadShaders -> FShaderCodeLibrary::PreloadShader
    PreparePipelineBatch();

    // 3. 等待读取 / Shader 预加载完成
    if (ReadyForPrecompile())
    {
        // 4. 在 BatchSize / BatchTime 预算内执行 Precompile
        PrecompileBatch(RHICmdList);
    }
}
```

批处理参数：

| CVar | 默认值 | 作用 |
| --- | --- | --- |
| `r.ShaderPipelineCache.StartupMode` | 1 | `0` 暂停，`1` Fast（默认），`2` Background，`3` Precompile |
| `r.ShaderPipelineCache.PreCompileMask` | - | `Precompile` 模式下用于快速编译的预编译使用掩码 |
| `r.ShaderPipelineCache.BatchSize` | 50 | 每帧 / 每批编译的 PSO 数 |
| `r.ShaderPipelineCache.BatchTime` | 16 ms | 每批时间预算 |
| `r.ShaderPipelineCache.BackgroundBatchSize` | 1 | Background 模式每批数量 |
| `r.ShaderPipelineCache.BackgroundBatchTime` | 0 | Background 模式时间预算 |
| `r.ShaderPipelineCache.PrecompileBatchSize` | 50 | 预编译模式下 batching 数量 |
| `r.ShaderPipelineCache.PrecompileBatchTime` | 0 | 预编译模式时间预算 |
| `r.ShaderPipelineCache.PSOPrecacheThreadPoolBatchSize` | 500 | 交给预缓存线程池时的提交批大小 |
| `r.ShaderPipelineCache.PSOPrecacheThreadPoolBatchTime` | 16 ms | 交给预缓存线程池时的时间预算 |

可通过 `r.ShaderPipelineCache.SetBatchMode Pause|Background|Fast|Precompile` 切换模式。

#### 2.6.3 `FShaderPipelineCacheTask::Precompile`

这是文件缓存回放的核心：根据文件里的描述符重新构造 `FGraphicsPipelineStateInitializer`（或 Compute / RayTracing 初始化描述），然后交给 RHI 创建。

```cpp linenums="1"
// RenderCore/Private/ShaderPipelineCache.cpp（简化示意）
void FShaderPipelineCacheTask::Precompile(
    FRHICommandList& RHICmdList,
    EShaderPlatform Platform,
    const FPipelineCacheFileFormatPSO& PSO)
{
    PSO.Verify();

    // 是否需要编译，受 r.ShaderPipelineCache.PSOPrecacheIncludeMode 控制
    if (!ShouldCompilePSO(bOnlyGlobalShaders))
    {
        return;
    }

    if (PSO.DescriptorType == FPipelineCacheFileFormatPSO::DescriptorType::Graphics)
    {
        const FPipelineCacheFileFormatPSO::GraphicsDescriptor& Desc =
            PSO.GraphicsDescriptor;

        FGraphicsPipelineStateInitializer GraphicsInitializer;

        // 1. 从 Shader Library 还原 Shader
        if (Desc.bUsesMeshShader)
        {
            GraphicsInitializer.BoundShaderState.SetMeshShader(
                FShaderCodeLibrary::CreateMeshShader(Desc.MeshShader));
            GraphicsInitializer.BoundShaderState.SetAmplificationShader(
                FShaderCodeLibrary::CreateAmplificationShader(Desc.AmplificationShader));
        }
        else
        {
            GraphicsInitializer.BoundShaderState.VertexDeclarationRHI =
                PipelineStateCache::GetOrCreateVertexDeclaration(Desc.VertexDescriptor);
            GraphicsInitializer.BoundShaderState.VertexShaderRHI =
                FShaderCodeLibrary::CreateVertexShader(Desc.VertexShader);
            if (Desc.GeometryShader.IsValid())
            {
                GraphicsInitializer.BoundShaderState.GeometryShaderRHI =
                    FShaderCodeLibrary::CreateGeometryShader(Desc.GeometryShader);
            }
        }

        GraphicsInitializer.BoundShaderState.PixelShaderRHI =
            FShaderCodeLibrary::CreatePixelShader(Desc.PixelShader);

        // 2. 还原固定管线状态
        GraphicsInitializer.BlendState =
            FPipelineStateCache::GetOrCreateBlendState(Desc.BlendState);
        GraphicsInitializer.RasterizerState =
            FPipelineStateCache::GetOrCreateRasterizerState(Desc.RasterizerState);
        GraphicsInitializer.DepthStencilState =
            FPipelineStateCache::GetOrCreateDepthStencilState(Desc.DepthStencilState);

        // 3. 还原渲染目标格式、MSAA、图元类型等
        // ...

        // 4. 标记该 PSO 来自文件缓存，影响统计、失败处理和异步依赖
        GraphicsInitializer.bFromPSOFileCache = true;
        GraphicsInitializer.SetPSOPrecacheCompileType(
            EPSOPrecacheCompileType::NormalPri);

        // 5. 提交创建
        if (UsePSOPrecachingThreadPool())
        {
            // 转交给预缓存系统时，清除 bFromPSOFileCache：
            // 预缓存系统会以 bPSOPrecache 请求的方式处理它
            GraphicsInitializer.bFromPSOFileCache = false;
            GraphicsInitializer.StatePrecachePSOHash =
                RHIComputeStatePrecachePSOHash(GraphicsInitializer);

            FPSOPrecacheRequestParams RequestParams;
            RequestParams.PrecachePriority = bOnlyGlobalShaders
                ? EPSOPrecachePriority::High
                : EPSOPrecachePriority::Medium;
            RequestParams.InMemoryMode = bOnlyGlobalShaders
                ? EPSOPrecacheInMemoryMode::Cached
                : EPSOPrecacheInMemoryMode::Uncached;
            RequestParams.CollectorName = bOnlyGlobalShaders
                ? TEXT("BundledGlobalGraphicsPSO")
                : TEXT("BundledMeshPassGraphicsPSO");

            PipelineStateCache::PrecacheGraphicsPipelineState(
                GraphicsInitializer, RequestParams);
        }
        else
        {
            // 不转交线程池时，直接通过常规绘制管线获取 / 创建 PSO
            SetGraphicsPipelineState(
                RHICmdList,
                GraphicsInitializer,
                0,
                EApplyRendertargetOption::DoNothing,
                false);
        }
    }
    else if (PSO.DescriptorType == FPipelineCacheFileFormatPSO::DescriptorType::Compute)
    {
        // 还原 Compute Shader 与初始状态
        // 支持走 PrecacheComputePipelineState 或 GetAndOrCreateComputePipelineState
        // ...
    }
    else if (PSO.DescriptorType == FPipelineCacheFileFormatPSO::DescriptorType::RayTracing)
    {
        // 构造 FRayTracingPipelineStateInitializer 与 Shader Table
        // 调用 GetAndOrCreateRayTracingPipelineState
        // ...
    }
}
```

#### 2.6.4 `ShouldCompilePSO` 与 `PSOPrecacheIncludeMode`

```cpp linenums="1"
// RenderCore/Private/ShaderPipelineCache.cpp（简化示意）
bool FShaderPipelineCacheTask::ShouldCompilePSO(bool bOnlyGlobalShaders) const
{
    // r.ShaderPipelineCache.PSOPrecacheIncludeMode 默认值为 2：
    // 0：全部编译
    // 1：跳过 PSOPrecacheResult == Complete 的条目
    // 2：跳过 Complete，但如果该 PSO 只涉及 Global Shader，则仍然编译
    switch (r.ShaderPipelineCache.PSOPrecacheIncludeMode)
    {
    case 0:
        return true;
    case 1:
        return PSO.PSOPrecacheResult != EPSOPrecacheResult::Complete;
    case 2:
    default:
        return PSO.PSOPrecacheResult != EPSOPrecacheResult::Complete
            || bOnlyGlobalShaders;
    }
}
```

默认模式 `2` 的含义是：如果一条 PSO 在打包缓存中标记为 `Complete`，并且只有 Global Shader，启动时也值得预编译；如果是普通 Mesh Pass PSO，则可以由 PSO Precaching 系统在组件加载时再处理，避免启动阶段一次性编译过多内容。

另外两个限制开关：

| CVar | 默认值 | 作用 |
| --- | --- | --- |
| `r.ShaderPipelineCache.DoNotPrecompileComputePSO` | Android 上为 true | 跳过 Compute PSO 的启动预编译 |
| `r.ShaderPipelineCache.DoNotPrecompileRayTracingPSO` | false | 跳过 RayTracing PSO 的启动预编译 |
| `r.ShaderPipelineCache.UsePrecachingThreadPool` | 1 | 启用 PSO 预缓存时，把文件缓存回放转交给预缓存线程池 |
| `r.ShaderPipelineCache.GlobalShadersOnlyWhenPSOPrecaching` | 0 | 启用 PSO 预缓存时，文件缓存只处理 Global Shader 对应的 PSO |

### 2.7 启动预编译完成与剩余数量

`FShaderPipelineCache::Tick` 负责推进所有 `FShaderPipelineCacheTask`，并统计剩余工作量：

```cpp linenums="1"
// RenderCore/Private/ShaderPipelineCache.cpp（简化示意）
void FShaderPipelineCache::Tick(FRHICommandListImmediate& RHICmdList, float DeltaTime)
{
    // 1. 推进所有缓存文件的预编译任务
    for (FShaderPipelineCacheTask* Task : Tasks)
    {
        Task->Tick(RHICmdList);
    }

    // 2. 检查是否全部完成
    uint32 ActiveTasks =
        PipelineStateCache::GetNumActivePipelinePrecompileTasks();

    if (ActiveTasks == 0 && AllTasksFinished())
    {
        OnPrecompilationComplete.Broadcast();
        FPipelineFileCacheManager::PreCompileComplete();
        PipelineStateCache::PreCompileComplete();
    }
}

uint32 FShaderPipelineCache::NumPrecompilesRemaining()
{
    // 文件缓存任务 + 仍在编译的 PSO 预缓存请求
    return PendingFileCachePSOs
        + PipelineStateCache::NumActivePrecacheRequests();
}
```

`FShaderPipelineCache::OpenPipelineFileCache` / `OpenUserPipelineFileCache` 会打开对应的缓存文件；`CloseUserPipelineFileCache` 用于关闭并保存用户缓存。Shader Library 加载状态变化时，`OnShaderLibraryStateChanged` / `ShaderLibraryStateChanged` 会触发新的缓存文件打开与预编译任务创建。

## 3 两种收集方式的对比与交互

### 3.1 核心差异

| 维度 | PSO Precaching | 持久化 PSO 文件缓存 |
| --- | --- | --- |
| 收集方向 | **主动推导**：从组件、材质、VF、Pass 推导可能用到的 PSO | **被动记录**：记录运行期实际创建 / 绑定的 PSO，下次启动回放 |
| 触发点 | `UPrimitiveComponent::PrecachePSOs`、资源加载、全局收集器 | `GetAndOrCreateGraphicsPipelineState` / Compute 获取路径 |
| 数据 | `FPSOPrecacheData`（含完整 Initializer） | `FPipelineCacheFileFormatPSO`（Shader Hash + 可序列化状态） |
| 管理模块 | `FMaterialPSORequestManager`、`FPrecache*PipelineCache` | `FPipelineFileCacheManager`、`FShaderPipelineCache` |
| 生命周期 | 当前进程内存 | 跨进程文件（`.upipelinecache` / `.rec.upipelinecache`） |
| 标记 | `bPSOPrecache` | `bFromPSOFileCache` |
| 输出 | 异步创建的 PSO、`EPSOPrecacheResult` 状态 | 文件缓存条目、启动预编译任务 |
| 失败策略 | 允许失败，记录预缓存状态，后续运行时兜底 | 标记 `FPipelineCacheFlagInvalidPSO`，下次启动跳过 |

### 3.2 两条路径如何衔接

#### 3.2.1 预缓存写入文件缓存

如 1.5 节所述，预缓存完成时 `PrecacheFinished` -> `CacheToFileCache` -> `FPipelineFileCacheManager::CacheGraphicsPSO(..., EPSOPrecacheResult::Active, ...)`。是否记录取决于：

- `r.ShaderPipelineCache.IncludeAllPrecachedPSOs`：是允许把预缓存产生的 `Active` 条目写入文件缓存。
- `r.ShaderPipelineCache.ExcludePrecachePSO`：让文件缓存只记录 PSO Precaching 系统遗漏的 PSO；需要同时开启 `r.PSOPrecache.Validation`。

#### 3.2.2 文件缓存回放转交预缓存

当 `r.ShaderPipelineCache.UsePrecachingThreadPool` 开启且 PSO 预缓存可用时，`FShaderPipelineCacheTask::Precompile` 会：

1. 清除 `GraphicsInitializer.bFromPSOFileCache`；
2. 设置 `StatePrecachePSOHash = RHIComputeStatePrecachePSOHash(GraphicsInitializer)`；
3. 构造带 collector 名称（`BundledGlobalGraphicsPSO` / `BundledMeshPassGraphicsPSO`）的 `FPSOPrecacheRequestParams`；
4. 调用 `PipelineStateCache::PrecacheGraphicsPipelineState`。

此后这条请求在 RHI 层看起来就是一次 `bPSOPrecache = true` 的预缓存请求，但验证统计和日志仍能通过 collector 名称识别其来自打包文件缓存。

#### 3.2.3 运行时查询预缓存状态

在 `GetAndOrCreateGraphicsPipelineState` 中：

- `GPrecacheGraphicsPipelineCache->GetPrecachingStateAndMarkUsed` 会查询预缓存结果；
- `Active` 在运行时真实需求到达后变成 `TooLate`；
- `Complete` 可以复用已创建的 PSO；
- 最终把 `PSOPrecacheResult` 传给 `FPipelineFileCacheManager::CacheGraphicsPSO`，影响是否写入文件缓存以及日志中的状态。

!!! info "`bPSOPrecache` 与 `bFromPSOFileCache` 的区别"

    两个标志都存在于 `FGraphicsPipelineStateInitializer` / `FComputePipelineStateInitializer` 中，且都 **不影响 PSO 的编译结果、相等比较与哈希**：

    - `bPSOPrecache`：这条请求是 PSO 预缓存路径创建的，走预缓存线程池、预缓存完成回调和允许失败的策略。
    - `bFromPSOFileCache`：这条请求来自 `.upipelinecache` 的启动回放，不计入运行时 PSO Miss / Hitch 统计，失败时标记坏条目而不是 Fatal；如果转交给预缓存线程池，会被清除并改以 `bPSOPrecache` 处理。

## 4 调试、控制台变量与源码阅读路线

### 4.1 常用调试变量与命令

| 变量 / 命令 | 用途 |
| --- | --- |
| `r.PSOPrecaching` | 全局 PSO 预缓存开关 |
| `r.PSOPrecache.Components` | 组件预缓存开关 |
| `r.PSOPrecache.Resources` | 资源预缓存开关 |
| `r.PSOPrecache.Mode` | `0` 完整 PSO 预缓存，`1` 仅预加载 Shader |
| `r.PSOPrecache.ProxyCreationStrategy` | Proxy 创建策略 |
| `r.PSOPrecache.UseBackgroundThreadForCollection` | 是否后台收集 |
| `r.PSOPrecache.KeepInMemoryForActiveMaterials` | 活跃材质预缓存 PSO 保活 |
| `r.pso.PrecompileThreadPoolSize` | 预缓存线程池线程数 |
| `r.pso.PrecompileThreadPoolPercentOfHardwareThreads` | 自动计算线程数的硬件线程比例 |
| `r.ShaderPipelineCache.Enabled` | 文件缓存总开关 |
| `r.ShaderPipelineCache.LogPSO` / `-logpso` | 记录新 PSO 到缓存文件 |
| `r.ShaderPipelineCache.ReportPSO` / `-reportpso` | 上报新 PSO 事件 |
| `r.ShaderPipelineCache.ExcludePrecachePSO` | 让文件缓存只收集 PSO Precaching 系统遗漏的 PSO；需要 `r.PSOPrecache.Validation` |
| `r.PSOPrecache.Validation` | 开启 PSO 预缓存验证 / 统计，配合 `ExcludePrecachePSO` 使用 |
| `r.ShaderPipelineCache.IncludeAllPrecachedPSOs` | 文件缓存包含预缓存 `Active` PSO |
| `r.ShaderPipelineCache.OnlyOpenUserCache` | 不加载随包缓存，只打开用户缓存 |
| `r.ShaderPipelineCache.SaveAfterPSOsLogged` | 记录后是否自动保存 |
| `r.ShaderPipelineCache.AutoSaveTime` | 自动保存间隔 |
| `r.ShaderPipelineCache.StartupMode` | 启动预编译模式：`0` 暂停、`1` Fast、`2` Background |
| `r.ShaderPipelineCache.BatchSize` / `BatchTime` | 每批编译数量与时间预算 |
| `r.ShaderPipelineCache.PrecompileBatchSize` | 预编译模式批大小 |
| `r.ShaderPipelineCache.PSOPrecacheThreadPoolBatchSize` | 交给预缓存线程池的批大小 |
| `r.ShaderPipelineCache.MinBindCount` | 按绑定次数过滤文件缓存条目 |
| `r.ShaderPipelineCache.PSOPrecacheIncludeMode` | 启动回放时哪些 `PSOPrecacheResult` 条目需要编译 |
| `r.ShaderPipelineCache.UsePrecachingThreadPool` | 回放是否转交预缓存线程池 |
| `r.ShaderPipelineCache.GlobalShadersOnlyWhenPSOPrecaching` | 预缓存启用时文件缓存是否只处理 Global Shader |
| `r.ShaderPipelineCache.DoNotPrecompileComputePSO` | 跳过 Compute PSO 启动预编译 |
| `r.ShaderPipelineCache.DoNotPrecompileRayTracingPSO` | 跳过 RayTracing PSO 启动预编译 |
| `r.ShaderPipelineCache.Open` / `Save` / `Close` | 手动打开、保存、关闭缓存文件 |
| `r.ShaderPipelineCache.SetBatchMode` | 切换 `Pause` / `Background` / `Fast` / `Precompile` 模式 |
| `r.PSOPrecache.DumpMaterialStats` | 在启用 `PSO_PRECACHING_TRACKING` 时导出材质预缓存统计 |

### 4.2 源码阅读路线

建议按“收集 -> 请求 -> RHI 创建 -> 文件缓存记录 -> 启动回放”的顺序阅读：

1. **组件与材质收集**
   - `Engine/Private/Components/PrimitiveComponent.cpp`：`PrecachePSOs`、`SetupPrecachePSOParams`、`CollectPSOPrecacheData`、`SetMaterialPSOPrecacheData`
   - `Engine/Public/PSOPrecacheMaterial.h`：`FMaterialInterfacePSOPrecacheParams`、`IPSOCollector`、`FPSOCollectorCreateManager`
   - `Engine/Private/PSOPrecacheMaterial.cpp`：`PrecacheMaterialPSOs`、`FMaterialPSORequestManager::PrecachePSOs`、`FMaterialPSOPrecacheCollectionTask`
   - `Engine/Private/Materials/MaterialShared.cpp`：`FMaterial::CollectPSOs`
   - `Engine/Private/Materials/MaterialShader.cpp`：`FMaterialShaderMap::CollectPSOPrecacheData`

2. **预缓存请求与 RHI 创建**
   - `Engine/Public/PSOPrecache.h`、`Engine/Private/PSOPrecache.cpp`：`FPSOPrecacheData`、`RequestPrecachePSOs`、全局收集器
   - `RHI/Public/PipelineStateCache.h`、`RHI/Private/PipelineStateCache.cpp`：`FPrecacheGraphicsPipelineCache`、`TryAddNewState`、`InternalCreateGraphicsPipelineState`、`PrecacheFinished`、`GetAndOrCreateGraphicsPipelineState`、`FPSOPrecacheThreadPool`

3. **持久化文件缓存**
   - `RHI/Public/PipelineFileCache.h`、`RHI/Private/PipelineFileCache.cpp`：`FPipelineCacheFileFormatPSO`、`FPipelineStateStats`、`CacheGraphicsPSO`、`CacheComputePSO`、`SavePipelineFileCache`、`GetOrderedPSOHashes`、`FetchPSODescriptors`
   - `RenderCore/Public/ShaderPipelineCache.h`、`RenderCore/Private/ShaderPipelineCache.cpp`：`FShaderPipelineCache`、`FShaderPipelineCacheTask::Tick`、`BeginPrecompilingPipelineCache`、`Precompile`

!!! info "与 D3D12 驱动级 PSO 缓存的关系"

    UE 的 `.upipelinecache` 属于 **引擎层持久化缓存**，记录的是可跨机器、跨驱动复用的 PSO 描述。D3D12 的 Pipeline Library / 驱动磁盘缓存属于 **驱动层缓存**，通常与具体驱动版本绑定。在 UE 的 D3D12RHI 源码中，`D3D12.PSO.DiskCache` 与 `D3D12.PSO.DriverOptimizedDiskCache` 默认关闭，并且注释提示 D3D12RHI 的 PSO 文件缓存已不再作为主要方案，应使用 `FPipelineFileCacheManager`。因此，分析 PSO 收集流程时，应把重点放在本文的两条路径上，而不是驱动缓存上。

## 5 出包 → 采集 PSO → 再次出包完整流程

!!! info "这一流程对应哪套机制"

    这里描述的是 **手动创建随包 PSO 缓存（Bundled PSO Cache）** 的完整生产流程，对应前文的 **持久化 PSO 文件缓存**。运行时 PSO Precaching 无法覆盖所有首次运行路径，因此发布前常通过“先出包运行采集、再重新出包携带缓存”的方式，把常用 PSO 的预编译结果随包发布。

    需要明确两个前提：

    - 手动采集主要针对 **Graphics PSO**；Compute PSO 会在 Cook 阶段按 `r.ShaderPipelineCacheTools.IncludeComputePSODuringCook` 的规则自动写入缓存；RayTracing PSO 不支持通过该流程捆绑缓存。
    - 缓存与 **平台 / RHI / Shader Format / Feature Level** 强绑定：D3D12 采集的缓存不能给 Vulkan 使用，不同平台和不同图形 API 需要分别采集、分别生成 `.spc`。

### 5.1 整体流程

```mermaid
flowchart TD
    A["1. 配置 ini<br/>NeedsShaderStableKeys / ShaderLibrary / ShaderPipelineCache"] --> B["2. 第一次出包：Cook + Build"]
    B --> C["生成收集用包体<br/>Cook 输出 Metadata/PipelineCaches/*.shk"]
    C --> D["3. 运行包体：-logPSO<br/>遍历所有关卡 / 玩法 / 画质"]
    D --> E["Saved/CollectedPSOs/<br/>*.rec.upipelinecache"]
    C --> F["复制 *.shk"]
    E --> G["4. ShaderPipelineCacheTools expand"]
    F --> G
    G --> H["*.spc（稳定 PSO 缓存）"]
    H --> I["5. 复制到 Build/Platform/PipelineCaches"]
    I --> J["6. 第二次出包：Cook + Build"]
    J --> K["Cooker 自动执行<br/>ShaderPipelineCacheTools build"]
    K --> L["*.spc + *.shk →<br/>Content/PipelineCaches/Platform/*.stable.upipelinecache"]
    L --> M["7. 验证：-logPSO 查看打开条目数<br/>与 Encountered a new graphics PSO"]
```

可以把整个过程理解为：**第一次出包是为了得到“可运行的采集环境和稳定 Shader Key”，运行包体是为了得到“实际用到的 PSO 录制缓存”，expand 是为了把录制缓存转换成可跨构建保存的稳定缓存，第二次出包则是让 Cooker 用当前 Shader Library 把稳定缓存重新展开成运行时 `.stable.upipelinecache` 并打进最终包体**。

### 5.2 步骤 0：项目配置

在 `Config/DefaultEngine.ini` 或对应平台的 `Config/<Platform>/<Platform>Engine.ini` 中配置：

```ini linenums="1"
; Config/DefaultEngine.ini（或平台 Engine.ini）
[DevOptions.Shaders]
NeedsShaderStableKeys=true

; 确保运行时文件缓存开启；不同项目也可能把 CVar 放在 [ConsoleVariables] 段
[SystemSettings]
r.ShaderPipelineCache.Enabled=1
```

在 `Config/DefaultGame.ini` 中配置：

```ini linenums="1"
; Config/DefaultGame.ini
[/Script/UnrealEd.ProjectPackagingSettings]
bShareMaterialShaderCode=True
bSharedMaterialNativeLibraries=True
```

各项配置的作用：

| 配置 | 作用 |
| --- | --- |
| `NeedsShaderStableKeys=true` | 让 Cook 生成 `.shk` 稳定 Shader 密钥文件，供 `ShaderPipelineCacheTools expand` 使用 |
| `bShareMaterialShaderCode=True` | 启用共享材质 Shader 代码 / Shader Library，Cook 输出才能被文件缓存引用 |
| `bSharedMaterialNativeLibraries=True` | 启用共享材质原生库打包（按平台需要） |
| `r.ShaderPipelineCache.Enabled=1` | 开启运行时 PSO 文件缓存，确保能写出录制缓存并在启动时加载随包缓存 |

如果只是首次从头采集，建议保证 `(Project)/Build/<Platform>/PipelineCaches` 中没有旧 `.spc` 文件，避免 Cooker 把历史缓存混入当前采集结果。

!!! warning "平台、RHI 与 Shader Format 必须匹配"

    - `.rec.upipelinecache`、`.shk` 与 `.spc` 都与目标平台和 **Shader Format / RHI** 绑定，不能跨平台或跨图形 API 混用。
    - 例如 Windows D3D12 通常对应 `PCD3D_SM6`，Android Vulkan 通常对应 `SF_VULKAN_ES31_ANDROID`；具体名称以目标平台配置和 Cook 日志为准。
    - D3D11 不支持这套手动 PSO 缓存流程；固定硬件平台通常也不需要，需参考对应平台文档。
    - 采集包应尽量运行在目标设备或至少相同平台、相同 RHI、相同 Feature Level 的环境中。

### 5.3 步骤 1：第一次出包（采集用包）

使用 `BuildCookRun`、Project Launcher 或项目的 CI 打包脚本正常出包。第一次出包有两个产物需要保留：

| 产物 | 位置 | 作用 |
| --- | --- | --- |
| 可运行的采集包体 | 打包输出目录 / Staged Build | 用于运行游戏并录制 `.rec.upipelinecache` |
| 稳定 Shader Key `.shk` | `(Project)/Saved/Cooked/<Platform>/<Project>/Metadata/PipelineCaches/*.shk` | 用于把录制缓存转换为 `.spc` |

`.shk` 通常包括 Global 与项目两个文件，例如：

```text
Saved/Cooked/<Platform>/<Project>/Metadata/PipelineCaches/
    ShaderStableInfo-Global-<ShaderFormat>.shk
    ShaderStableInfo-<Project>-<ShaderFormat>.shk
```

!!! info "为什么第一次出包也要保留 Cook 输出"

    `.rec.upipelinecache` 中记录的是 **Shader 字节码的 SHA Hash**，而 `ShaderPipelineCacheTools expand` 需要借助同一版本 Cook 生成的 `.shk`，把这些 SHA Hash 映射为跨构建稳定的 Shader Key。因此，采集用包体与 `.shk` 应来自同一份内容 / CL 的 Cook；如果在采集之后又大幅修改了代码、材质或 Shader，录制缓存里的 Shader Hash 可能与新的 Cook 不匹配，需要重新采集或重新生成。

### 5.4 步骤 2：运行包体采集 `.rec.upipelinecache`

给打包后的可执行文件加上 `-logPSO` 参数启动：

```bat
MyGame.exe -logPSO
```

如果项目尚未在 ini 中开启 `r.ShaderPipelineCache.Enabled`，可以额外加上 `-psocache` 强制启用文件缓存；正式流程仍建议在配置中固定开启。

运行过程中需要尽可能完整地覆盖游戏内容：

- 遍历所有关卡、章节和游戏模式，包括隐藏区域、过场动画和动态生成的内容。
- 触发各种材质、粒子、后处理、UI、骨骼网格、植被、水体等视觉效果。
- 切换所有可能影响 Shader 或渲染目标格式的设置：画质档位、阴影、抗锯齿、后处理、分辨率 / 全屏模式等。
- 如果项目有需要时间解锁或特殊方式生成的内容，可以制作专门的 PSO 采集关卡，批量生成相关资产。

每次运行会在包体的 `Saved/CollectedPSOs/` 下生成录制缓存文件，命名类似：

```text
<PackagedGame>/Saved/CollectedPSOs/
    <Branch>-CL-<CL>-<ProjectName>_<Platform>_<GUID>.rec.upipelinecache
```

把所有运行产生的 `.rec.upipelinecache` 收集到一个单独目录中，例如 `C:\PSOCache`。

!!! info "采集可以多次累积，但要注意清理过期数据"

    不需要在一次运行中采集完所有 PSO。可以在开发过程中多次运行、由多名测试人员或构建机分别采集，然后把所有 `.rec.upipelinecache` 一起交给 `ShaderPipelineCacheTools`。引擎不会自动删除这些录制文件，除非手动删除。

    但如果内容、材质或 Shader 已经发生大幅变更，旧缓存中的 PSO 可能永远不会再被使用，反而会增加启动编译和缓存体积；这时建议从干净目录重新采集。

### 5.5 步骤 3：准备 `.shk` 并执行 `expand` 生成 `.spc`

将第一次出包 Cook 输出中的 `*.shk` 复制到与 `.rec.upipelinecache` 相同的目录，例如 `C:\PSOCache`，然后执行 `ShaderPipelineCacheTools` 命令：

```bat
Engine\Binaries\Win64\UnrealEditor-Cmd.exe <ProjectNameOrUProject> ^
  -run=ShaderPipelineCacheTools expand ^
  C:\PSOCache\*.rec.upipelinecache ^
  C:\PSOCache\*.shk ^
  C:\PSOCache\<Prefix>_<ProjectName>_<ShaderFormatName>.spc
```

参数说明：

| 参数 | 说明 |
| --- | --- |
| `expand` | 将录制缓存展开 / 转换为稳定 PSO 缓存 |
| `*.rec.upipelinecache` | 输入的录制缓存，可以包含多次运行的多个文件 |
| `*.shk` | 同一版本 Cook 生成的稳定 Shader Key，通常包含 Global 和项目两个文件 |
| 输出 `.spc` | 生成的稳定 PSO 缓存，供下一次 Cook 使用 |

输出文件名需要包含项目名和 Shader Format 名，前缀可自定义。例如：

```text
CL12345_MyProject_PCD3D_SM6.spc
CL12345_MyProject_SF_VULKAN_ES31_ANDROID.spc
```

其中 `ShaderFormatName` 必须与目标平台真实 Shader Format 匹配，否则第二次 Cook 无法识别。生成后检查命令是否报错、输出 `.spc` 是否为非空文件；如果日志中出现大量被拒绝的 PSO，重点检查：

- `.shk` 是否来自与采集包匹配的 Cook 输出；
- 平台和 Shader Format 是否正确；
- 采集包是否启用了 Shader Library 与 `NeedsShaderStableKeys`；
- `.rec.upipelinecache` 是否来自同一平台、同一 RHI。

### 5.6 步骤 4：把 `.spc` 放入 `Build/<Platform>/PipelineCaches`

把上一步得到的 `.spc` 复制到项目目录下的：

```text
(Project)/Build/<PlatformName>/PipelineCaches/
```

例如：

```text
Build/Windows/PipelineCaches/CL12345_MyProject_PCD3D_SM6.spc
Build/Android/PipelineCaches/CL12345_MyProject_SF_VULKAN_ES31_ANDROID.spc
```

!!! info "`Build/.../PipelineCaches` 与 `Content/.../PipelineCaches` 的区别"

    - `Build/<Platform>/PipelineCaches` 是 **Cooker 的输入目录**，用来放置手动生成的 `.spc` 稳定缓存。
    - `Content/PipelineCaches/<Platform>` 是 **Cook 的输出目录**，Cooker 会把 `.spc` 与当前 `.shk` 合并，生成最终运行时的 `.stable.upipelinecache`。

    不要把 `.spc` 手动复制到 `Content/PipelineCaches`；也不要把 `.rec.upipelinecache` 直接放进最终包体，因为它使用的是记录时的 Shader SHA Hash，必须经过 `expand` 和 Cook 合并才能成为可随包发布的稳定缓存。

### 5.7 步骤 5：第二次出包（最终包）

重新执行 Cook 与打包流程。Cooker 会在 Cook 阶段扫描 `Build/<Platform>/PipelineCaches/*.spc`，并自动运行 `UShaderPipelineCacheToolsCommandlet build`：

1. 读取 `Build/<Platform>/PipelineCaches` 中的 `.spc` 稳定 PSO 缓存；
2. 读取当前 Cook 生成的 `ShaderStableInfo-Global-<ShaderFormat>.shk` 和 `ShaderStableInfo-<Project>-<ShaderFormat>.shk`；
3. 合并、去重并进行一致性检查；
4. 写出最终运行时缓存 `.stable.upipelinecache` 到：

```text
Saved/Cooked/<Platform>/<Project>/Content/PipelineCaches/<Platform>/<Project>_<ShaderFormat>.stable.upipelinecache
```

最终包体中对应的运行时路径位于：

```text
<PackagedGame>/Content/PipelineCaches/<Platform>/<Project>_<ShaderFormat>.stable.upipelinecache
```

Cook 日志中应出现类似内容：

```text
LogCook: Display: ---- Running UShaderPipelineCacheToolsCommandlet for platform WindowsClient  shader format PCD3D_SM6
LogCook: Display:   With Args: build "../../../MyProject/Build/Windows/PipelineCaches/*MyProject_PCD3D_SM6.spc" ".../ShaderStableInfo-Global-PCD3D_SM6.shk" ".../ShaderStableInfo-MyProject-PCD3D_SM6.shk" ".../Content/PipelineCaches/Windows/MyProject_PCD3D_SM6.stable.upipelinecache"
LogShaderPipelineCacheTools: Display: Wrote 35381 binary PSOs (graphics: 34834 compute: 547 RT: 0), (18453KB) to ...
LogCook: Display: ---- Done running UShaderPipelineCacheToolsCommandlet for platform WindowsClient
```

关键检查点：

- 日志中确实出现 `Running UShaderPipelineCacheToolsCommandlet` 以及 `With Args: build ...`。
- 末尾的 `Wrote N binary PSOs` 中 `graphics` 数量必须大于 0。
- 如果日志没有出现该 Commandlet，说明 `.spc` 没被 Cooker 选中，检查 `.spc` 是否在 `Build/<Platform>/PipelineCaches`、文件名是否包含正确的项目名与 Shader Format、以及是否确实重新执行了 Cook。

!!! info "为什么必须重新出包，不能直接拷贝缓存文件"

    `.spc` 使用的是稳定 Shader Key，不能直接作为运行时缓存加载。第二次 Cook 的作用是用 **当前 Cook 生成的 Shader Library 与 `.shk`** 把 `.spc` 重新解析成当前版本的 Shader Hash，再合并成运行时所需的 `.stable.upipelinecache`，并把它打进 Cooked 内容 / Pak 中。这样即使开发期间材质或部分 Shader 发生小幅变化，稳定缓存仍有机会匹配到新 Shader；如果变化过大导致无法匹配，则需要重新采集并重新 `expand`。

### 5.8 步骤 6：验证最终包

使用 `-logPSO` 启动最终包体，并检查包体日志中的 `LogRHI` 输出：

```text
LogRHI: Opened FPipelineCacheFile: ../../../MyProject/Content/PipelineCaches/Windows/MyProject_PCD3D_SM6.stable.upipelinecache (GUID: ...) with 35381 entries.
LogRHI: Display: Opened pipeline cache after state change and enqueued 35381 of 35381 tasks for precompile.
```

验证要点：

| 检查项 | 期望结果 |
| --- | --- |
| 缓存文件被打开 | 日志中出现 `Opened FPipelineCacheFile`，且路径指向最终包体的 `Content/PipelineCaches/.../*.stable.upipelinecache` |
| 条目数正确 | `with N entries` 与 Cook 日志中的 `Wrote N binary PSOs` 基本一致，且不应为 0 |
| 预编译任务入队 | 出现 `enqueued N of N tasks for precompile`，数量不应为 0 |
| 新 PSO 数量 | 在与采集相同的关卡 / 内容 / 画质条件下，日志中不应大量出现 `Encountered a new graphics PSO` |
| 卡顿是否对应 | 如果仍有卡顿且同时出现大量 `Encountered a new graphics PSO`，说明缓存覆盖不足或已过期 |

如果日志中 `with 0 entries` 或没有打开缓存文件，依次检查：

- 最终包体中是否真的存在 `Content/PipelineCaches/<Platform>/*.stable.upipelinecache`；
- 是否为正确的平台 / RHI / Shader Format；
- `r.ShaderPipelineCache.Enabled` 是否为 1；
- 是否被 `r.ShaderPipelineCache.OnlyOpenUserCache` 阻止加载随包缓存。

### 5.9 运行期控制与用户缓存

最终包体启动后，默认会自动打开随包缓存并开始后台预编译。可以通过以下方式控制：

| CVar / API | 作用 |
| --- | --- |
| `r.ShaderPipelineCache.StartupMode` | `0` 暂停，`1` Fast，`2` Background，`3` Precompile |
| `r.ShaderPipelineCache.PreCompileMask` | Precompile 模式下用于快速编译的预编译使用掩码 |
| `r.ShaderPipelineCache.UserCacheUnusedElementRetainDays` | 用户缓存未使用条目的保留天数，默认 30 天 |
| `r.ShaderPipelineCache.OnlyOpenUserCache` | 不加载随包缓存，只打开用户缓存 |
| `FShaderPipelineCache::SetGameUsageMaskWithComparison` | 按关卡 / 画质等信息设置 Game Usage Mask，只编译当前匹配的 PSO |
| `FShaderPipelineCache::ResumeBatching` | 从暂停状态恢复预编译 |
| `FShaderPipelineCache::NumPrecompilesRemaining` | 查询剩余未编译 PSO 数，可用于延长 Loading 界面 |

如果需要自定义 Game Usage Mask，建议把 `r.ShaderPipelineCache.StartupMode` 设为 `0`，在加载用户设置后尽早调用 `SetGameUsageMaskWithComparison`，再调用 `ResumeBatching`。

即使用户运行了采集时未覆盖的内容，游戏也会把漏掉的 PSO 记录到用户缓存：

```text
<PackagedGame>/Saved/<Project>_<Platform>.upipelinecache
```

用户缓存使用录制缓存格式，基于 Shader Hash，因此不能跨大幅内容更新。可在 `Config/DefaultGame.ini` 中配置并维护 Game Version：

```ini
[ShaderPipelineCache.CacheFile]
GameVersion=1234
```

每次发布包含内容或渲染代码不兼容变更的更新时，都应提升 `GameVersion`，避免旧用户缓存被错误复用。

### 5.10 与运行时 PSO Precaching 配合

如果项目同时开启了运行时 PSO Precaching，手动随包缓存和 PSO Precaching 可以配合使用，也可以根据项目情况只保留其中一种：

| 选项 | 作用 |
| --- | --- |
| `r.ShaderPipelineCache.ExcludePrecachePSO` | 让文件缓存只收集 PSO Precaching 系统遗漏的 PSO，使随包缓存更精简；需要同时开启 `r.PSOPrecache.Validation` |
| `r.ShaderPipelineCache.IncludeAllPrecachedPSOs` | 允许把预缓存路径产生的 `Active` PSO 也写入文件缓存 |
| `r.ShaderPipelineCache.PSOPrecacheIncludeMode` | 控制启动回放时是否跳过 `Complete` 的预缓存条目 |
| `r.ShaderPipelineCache.UsePrecachingThreadPool` | 启动回放时把 PSO 转交给预缓存线程池执行 |
| `r.ShaderPipelineCache.OnlyOpenUserCache` | 不发布随包缓存，只保留用户缓存采集能力 |

!!! info "手动缓存与 PSO Precaching 的选择"

    PSO Precaching 主要在 **组件加载时** 主动推导并提前异步编译，适合覆盖已知内容；手动随包缓存则在 **首次启动时** 直接按已录制列表预编译，适合覆盖反复确认的常用 PSO。两者同时启用时，可以用 `r.ShaderPipelineCache.ExcludePrecachePSO` 让随包缓存只处理 PSO Precaching 漏掉的 PSO，避免缓存文件过大；也可以不发布随包缓存，仅依赖 PSO Precaching 和用户缓存。

### 5.11 常见问题与排查

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| `Saved/CollectedPSOs` 中没有 `.rec.upipelinecache` | 启动参数未带 `-logPSO`；文件缓存未开启；没有实际运行到带 PSO 的渲染路径 | 检查启动参数、`r.ShaderPipelineCache.Enabled=1` 和日志；先运行到实际渲染场景 |
| `expand` 失败或大量 PSO 被拒绝 | `.shk` 与采集包不是同一 Cook / 平台；Shader Format 不匹配；`.rec` 混用了不同平台 | 使用同一份 Cook 输出的 `.shk`；按平台 / RHI 分开采集与转换 |
| 第二次 Cook 没有运行 `UShaderPipelineCacheToolsCommandlet` | `.spc` 路径或文件名错误；没有重新 Cook；平台目录不对 | 放到 `Build/<Platform>/PipelineCaches`；确认文件名包含项目名与 Shader Format |
| Cook 日志中 `graphics: 0` 或没有写出 `.stable.upipelinecache` | `.spc` 为空；Shaders 无法匹配；输入缓存不兼容 | 检查 `expand` 输出与拒绝原因；确认 `.shk` 与当前 Cook 匹配 |
| 最终包体日志显示 `with 0 entries` 或未打开缓存 | `.stable.upipelinecache` 未打进包；RHI 不支持；平台不匹配；`OnlyOpenUserCache` 生效 | 检查包体 `Content/PipelineCaches` 目录、启动日志和配置 |
| 最终包体仍频繁出现 `Encountered a new graphics PSO` | 采集覆盖不足；画质 / 关卡 / 玩法组合未采集；内容更新导致缓存过期 | 扩展采集范围，重新 `expand` 并第二次出包 |
| 使用 `ExcludePrecachePSO` 但缓存仍然包含预缓存 PSO | `r.PSOPrecache.Validation` 未开启，或预缓存状态不符合过滤条件 | 开启 Validation 后重新采集，并确认 `PSOPrecacheResult` |

### 5.12 建议的 CI / 发布检查清单

- [ ] `NeedsShaderStableKeys=true`、`bShareMaterialShaderCode=True`、`bSharedMaterialNativeLibraries=True`、`r.ShaderPipelineCache.Enabled=1` 已配置。
- [ ] 第一次出包使用与最终包一致的内容、平台、Shader Format 与 RHI。
- [ ] 采集包以 `-logPSO` 运行，覆盖所有关卡、玩法、特效和画质设置。
- [ ] `Saved/CollectedPSOs` 下的 `.rec.upipelinecache` 已全部收集，且按平台 / RHI 分类。
- [ ] `Saved/Cooked/.../Metadata/PipelineCaches` 下的 `.shk` 已复制到收集目录。
- [ ] `ShaderPipelineCacheTools expand` 生成的 `.spc` 文件非空、命名包含项目名与 Shader Format。
- [ ] `.spc` 已放入 `Build/<Platform>/PipelineCaches`。
- [ ] 第二次 Cook 日志中出现 `Running UShaderPipelineCacheToolsCommandlet`，且 `Wrote ... binary PSOs` 的 `graphics` 数量大于 0。
- [ ] 最终包体以 `-logPSO` 启动，日志显示缓存已打开且条目数匹配，匹配条件下没有大量新 PSO。

## 6 公开项目实践：流水线搭建与 QA 采集

!!! info "本节资料范围"

    本节整理自 Epic 官方文档、Epic 开发者社区文章与论坛公开讨论，以及公开项目 / 工具（Tom Looman 的 Action Roguelike、《咒》与《伊藤润二狂热：无尽的囹圄》团队的采集分享、PSO Autopilot、PSOCacheBuster 等）。不同工作室的内部工具和命名并不公开，因此这里给出的是 **公开资料中的共性做法** 与 **可以照搬的流水线骨架**，落地时应按项目规模、平台和团队结构裁剪。

### 6.1 公开实践的共性流水线

从公开资料看，持久化 PSO 收集基本都围绕同一条闭环展开：**构建采集包并保留 `.shk` → QA / 自动化运行包体录制 → 汇总 `.rec.upipelinecache` 并 `expand` → 放入 `Build/<Platform>/PipelineCaches` → 再次 Cook / 打包 → 用最终包做冷缓存回归验证**。

```mermaid
flowchart LR
    subgraph Build["构建 / CI"]
        A["固定 CL 构建采集包<br/>Cook 生成 .shk"] --> B["归档：包体 + .shk + 构建信息<br/>CL / 平台 / ShaderFormat"]
    end

    subgraph Capture["QA / 自动化采集"]
        B --> C["分发采集包到测试机 / 目标设备"]
        C --> D["以 -logPSO 启动<br/>可叠加 -clearPSODriverCache / -sm6"]
        D --> E["按覆盖矩阵游玩 / 自动跑图<br/>关卡 × 玩法 × 画质 × 特效"]
        E --> F["正常退出游戏<br/>生成 Saved/CollectedPSOs/*.rec.upipelinecache"]
        F --> G["自动或手动上传<br/>NAS / 对象存储 / 制品库"]
    end

    subgraph Merge["汇总 / 集成"]
        G --> H["按平台 + ShaderFormat 汇总<br/>.rec.upipelinecache + .shk"]
        H --> I["ShaderPipelineCacheTools expand<br/>生成 .spc"]
        I --> J["提交 / 归档 .spc<br/>Build/Platform/PipelineCaches"]
    end

    subgraph Release["打包 / 验证"]
        J --> K["第二次 Cook / 打包<br/>Cooker 自动生成 .stable.upipelinecache"]
        K --> L["最终包验证<br/>Opened ... entries / 新 PSO 日志"]
        L --> M["QA 复测卡顿点与画质档位"]
    end

    M -.->|"仍有新 PSO：补充采集"| D
```

| 环节 | 负责角色 | 主要工作 | 关键产物 |
| --- | --- | --- | --- |
| 构建采集包 | 构建 / CI | 用固定 CL 出包，Cook 生成 `.shk`，归档包体与稳定 Shader Key | 采集包体、`ShaderStableInfo-*.shk`、构建元数据 |
| 采集 PSO | QA / 自动化测试 | 在目标设备上以 `-logPSO` 运行包体，覆盖关卡、玩法和画质 | `Saved/CollectedPSOs/*.rec.upipelinecache` |
| 汇总转换 | 构建 / 工具链 | 汇总录制缓存与 `.shk`，运行 `ShaderPipelineCacheTools expand` | `*.spc` |
| 打包发布 | 构建 / CI | 把 `.spc` 放到 `Build/<Platform>/PipelineCaches`，再次 Cook / 打包 | `Content/PipelineCaches/.../*.stable.upipelinecache` |
| 回归验证 | QA / 性能 | 冷缓存启动最终包，复测卡顿点并检查日志 | 验证记录、遗留 Miss 列表 |

### 6.2 流水线搭建

#### 6.2.1 版本绑定与目录组织

公开项目反复强调的一点是：**采集包、`.shk`、`.rec.upipelinecache`、`.spc`、`.stable.upipelinecache` 必须来自同一套内容、平台、RHI 和 Shader Format**。一旦中间有较大的内容或 Shader 变更，旧录制缓存就可能被 `expand` 大量拒绝或永远不再使用。

建议按“平台 + Shader Format”拆分目录，并在目录中保存构建与采集元数据（示意）：

```text
PSOCollections/
├── Windows_PCD3D_SM6/
│   ├── BuildInfo.txt                    # CL / EngineVersion / GameVersion / ShaderFormat
│   ├── ShaderStableInfo-Global-PCD3D_SM6.shk
│   ├── ShaderStableInfo-MyProject-PCD3D_SM6.shk
│   ├── recordings/                      # QA 上传的录制缓存
│   │   ├── CL12345_QA01_Level01_Epic.rec.upipelinecache
│   │   ├── CL12345_QA02_Combat_Medium.rec.upipelinecache
│   │   └── ...
│   └── output/
│       └── CL12345_MyProject_PCD3D_SM6.spc
├── Android_SF_VULKAN_ES31_ANDROID/
│   └── ...
└── Windows_PCD3D_SM5/
    └── ...
```

常见做法：

- **`.rec.upipelinecache` 作为中间产物**：由 QA 上传到共享目录或制品库，不直接进最终包体，也不长期提交源码库。
- **`.spc` 作为可复用制品**：小团队可以直接提交到项目的 `Build/<Platform>/PipelineCaches`；大团队通常按 CL / 平台 / Shader Format 归档到 CI 制品库，打包前由流水线拉取到 `Build/<Platform>/PipelineCaches`，避免手工复制漏文件。
- **每个平台、RHI、Shader Format 单独采集**：D3D12 / Vulkan / Metal、不同 Shader Model、不同图形 API 的缓存不能互用；D3D11 也不支持这套流程。
- **Game Version 管理**：用户缓存依赖 `[ShaderPipelineCache.CacheFile]` 的 `GameVersion`；不兼容更新时需要递增，避免旧用户缓存被错误复用。

#### 6.2.2 采集配置与发布配置分离

公开项目通常会把“采集 / 开发期开关”和“发布包开关”分开。下面是公开配置中较常见的组合（示意，具体以项目版本与平台为准）：

| 用途 | 常见配置 |
| --- | --- |
| 开发 / 采集期 | `r.ShaderPipelineCache.Enabled=1`、`r.ShaderPipelineCache.LogPSO=1`、`r.ShaderPipelineCache.SaveBoundPSOLog=1`；如与 PSO Precaching 混用：`r.PSOPrecache.Validation=2`、`r.ShaderPipelineCache.ExcludePrecachePSO=1` |
| 发布包 | `r.ShaderPipelineCache.Enabled=1`；关闭 `LogPSO` 与 `Validation`，但保留命令行 `-logPSO` 的能力，方便直接用同一发布包做采集 |
| 命令行覆盖 | `-logPSO` 开启录制；`-psocache` 在 ini 未开启时强制启用文件缓存；`-sm6` / `-sm5` 限定 Shader Model；`-clearPSODriverCache` 用于冷缓存验证 |

!!! info "为什么有些项目用 Shipping 包采集"

    公开案例《咒》与《伊藤润二狂热：无尽的囹圄》选择在 ini 中不固定打开 `LogPSO`，而是在启动时传 `-logPSO`。这样同一个 Shipping 包既能用于 Steam 发布，也能用于内部测试和采集，避免为了采集再额外维护一套配置或重新出包。代价是需要一个稳定的启动入口来自动加参数，例如他们的做法是用包装脚本替换打包后的 bootstrap 可执行文件。

    如果项目选择用 Development 或 Debug 构建采集，也可以成立：公开经验指出构建配置本身不影响生成的 PSO 描述，但采集包的 Shader 代码、平台、RHI 和 Shader Format 必须与最终目标一致。

#### 6.2.3 自动汇总与二次打包

在 CI 中，`expand` 通常是独立的一步：拿到本次版本的 `.shk` 和收集到的全部 `.rec.upipelinecache`，按平台 + Shader Format 执行一次 `ShaderPipelineCacheTools expand`，检查日志中的接受 / 拒绝数量与输出 `.spc` 是否非空，再把 `.spc` 交给正式打包流水线。示意命令：

```powershell
# 示意：由汇总流水线执行，输入目录中已包含 .rec.upipelinecache 与 .shk
$root = "\\nas\PSOCollections\Windows_PCD3D_SM6"

Engine\Binaries\Win64\UnrealEditor-Cmd.exe "D:\Project\MyProject.uproject" `
  -run=ShaderPipelineCacheTools expand `
  "$root\recordings\*.rec.upipelinecache" `
  "$root\*.shk" `
  "$root\output\CL12345_MyProject_PCD3D_SM6.spc"
```

之后流水线把 `.spc` 放入 `Build/Windows/PipelineCaches`，执行第二次 Cook / 打包，并收集 Cook 日志中的 `Wrote ... binary PSOs (graphics: ...)` 作为产物校验的一部分。**公开经验普遍建议：不要手工长期维护 `Content/PipelineCaches`，而是让 Cooker 每次都从 `Build/<Platform>/PipelineCaches` 自动生成 `.stable.upipelinecache`。**

### 6.3 QA 如何在打包构建上采集 PSO

#### 6.3.1 领取与启动采集包

QA 的典型采集流程如下：

1. 从构建平台 / NAS 获取采集专用包，核对 `BuildInfo`：CL、平台、RHI / Shader Format、构建配置、是否与 `.shk` 同源。
2. 清理本机旧的 `Saved/CollectedPSOs`（或至少确认不会把旧文件当成新采集文件上传），确认目标磁盘空间充足。
3. 以 `-logPSO` 启动采集包，并确认文件缓存已开启：
    - 快捷方式 / 批处理：`MyGame.exe -logPSO`；需要指定 Shader Model 时追加 `-sm6`。
    - 需要观察冷启动卡顿时，追加 `-clearPSODriverCache`；真实完成一次全新首次运行体验。
    - 若项目使用了 `PSOCacheBuster` 这类插件，非 Editor、非 Shipping 构建会自动清理驱动 PSO 缓存，避免 QA 忘记加参数；它同时修复了旧版本引擎在 NVIDIA 驱动更改缓存命名后 `-clearPSODriverCache` 失效的问题。
4. 如果是 Shipping 包，录制文件通常位于 `%LOCALAPPDATA%\<Project>\Saved\CollectedPSOs`；Development 包通常位于 `<PackagedGame>\<Project>\Saved\CollectedPSOs`。QA 与打包人员需要提前统一路径说明。

公开案例中常见的启动方式有三种：

| 方式 | 做法 | 优缺点 |
| --- | --- | --- |
| 快捷方式 / 批处理 | 给包体建快捷方式，在参数里追加 `-logPSO` | 简单，但依赖人记住；容易漏参数或漏上传 |
| 包装启动脚本 | 用 Python / bat 启动主程序并自动传参，结束后自动上传、清理本地 | QA 无感，适合多测试机；需要脚本维护权限与上传凭据 |
| 替换 bootstrap 可执行文件 | 例如把 Python 脚本用 PyInstaller 打包成同名、同图标的 exe 替换默认启动器 | 保持“双击游戏图标”的熟悉流程，团队接受度高；属于非正规手法，需评估启动器行为与杀软误报 |

#### 6.3.2 覆盖矩阵

Persistent PSO 收集的核心难点是 **覆盖度**，而不是操作本身。公开资料中的共识是：**只要某个材质 / 效果 / 画质组合实际渲染过，就会记录对应 PSO；没渲染过，就可能漏。** QA 应按矩阵而不是“随便玩一遍”来执行：

| 维度 | 需要覆盖的内容 | 为什么会影响 PSO |
| --- | --- | --- |
| 关卡与区域 | 主线 / 支线关卡、隐藏区域、DLC、过渡关、不同地图光照条件 | 不同材质、光照方案、顶点工厂、渲染目标格式 |
| 玩法与状态 | 战斗、技能、处决、载具、菜单 / UI、过场动画、结算界面 | 特效、后处理、Slate、不同 Mesh Pass |
| 画质与显示设置 | 低 / 中 / 高 / 极高、阴影、抗锯齿、后处理、分辨率、全屏 / 窗口、Lumen / Nanite 开关 | 实际渲染目标格式、MSAA、Shader Permutation 不同 |
| 动态生成内容 | 随机怪物、随机掉落、随机天气、程序化生成 | 固定流程无法稳定触发，需要循环刷或专用采集关卡 |
| 资产类别 | Niagara 特效、贴花、Landscape Layer、植被、水体、HLOD、半透明 | 各自有独立的 PSO 收集 / 渲染路径 |
| 平台与硬件 | Windows D3D12 SM6、Vulkan / Android、不同 GPU 厂商与驱动 | 缓存与平台、RHI、Shader Format 强绑定 |

!!! tip "光照与材质里的隐藏变量"

    Epic 支持人员在公开回答中提到：在延迟渲染下，场景中 **光源数量** 通常不会直接增加 PSO 数量；但 **静态光照 / 是否使用光照贴图**、不同顶点工厂、材质中的静态开关（Static Switch）会改变 Shader 组合和顶点声明，从而产生不同的 PSO。QA 在采集时应特别留意这些内容变体，而不只是“开了几盏灯”。

公开资料中还有两个实用细节：

- **不需要一次采集完成**：`.rec.upipelinecache` 可以多次运行累积，多个 QA、多台设备、多名开发者分别采集后一起交给 `ShaderPipelineCacheTools` 合并；引擎不会自动删除它们。
- **但过期缓存要清理**：如果内容 / Shader 大幅变更，旧文件中的 PSO 可能永远不会再使用，只会拖慢启动；此时应从干净目录重新采集。

#### 6.3.3 采集手段：手动跑图、自动跑图与专用采集关卡

| 手段 | 公开做法 | 适用场景与注意点 |
| --- | --- | --- |
| 手动完整通关 | QA 按覆盖矩阵实际游玩，反复触发战斗、特效、菜单与过场 | 最贴近真实渲染路径；耗时、容易漏长尾内容；建议多人分工并记录覆盖说明 |
| 自动跑图 | 在关卡中加入 Spline 相机 / Actor 沿路径飞越所有区域，必要时触发过场和生成器；或用自动化测试框架 / 脚本驱动 | 适合关卡多、跑图量大的项目；需要处理随机生成、交互触发和过场；Epic 也建议尽量通过自动化测试框架做采集 |
| 专用 PSO 采集关卡 | 把游戏中的可生成对象、武器、道具、VFX、后处理等集中到专用地图，批量生成并触发渲染 | 适合随机生成、解锁内容、长尾特效；**可能无法还原真实游戏中的光照、实例材质覆盖和 RT 配置**，通常作为补充而非唯一手段 |
| 素材批量投放 | 用 Editor Utility Widget / 工具脚本把项目中的 Static Mesh、Skeletal Mesh、Niagara 系统批量生成到采集场景中 | 公开的开放世界项目案例用这种方式覆盖大量内容；Landscape 多 Layer 组合仍是难点 |
| 资产分批预热 | 使用 PSO Autopilot 等工具按目录扫描资产，分批流式加载并触发 Shader / PSO 预热，批次之间释放引用与 GC | 避免一次性加载数万资产导致 OOM；可用于自动扫描素材覆盖，具体是否写入录制缓存仍取决于项目的文件缓存配置 |

公开案例补充：

- Tom Looman 给 QA / 测试者的建议是：用 `-logPSO` 运行游戏，最好自动上传生成的 `.rec.upipelinecache` 文件；覆盖低 / 中 / 高 / 极高画质档位；在每张地图放一个简单的 Spline 飞越 Actor；另建一个包含武器、道具等可生成对象的 PSO 采集地图。
- 开放世界项目（Project Titan 风格）的做法是：把后处理、VFX、灯光复制到 Demo 关卡，用 Editor Utility Widget 批量生成所有 Static Mesh / Skeletal Mesh / Niagara，进入该关卡触发编译，公开分享称消除了约 90% 的开放世界 PSO 卡顿；剩余难点是约 20 层 Landscape Material Layer 带来的近百万级组合。
- Epic 官方 FAQ 也提到：对于需要时间解锁或动态生成的内容，制作专门的 PSO 采集关卡会有帮助；自动化的完整通关对覆盖度帮助很大。

#### 6.3.4 运行过程中的操作细节

- **必须用打包后的构建采集**：PSO Precaching 在编辑器中关闭，手动文件缓存也需要打包构建才能准确反映运行期行为；不要用 PIE / Editor 代替采集包。
- **让内容真正被渲染**：传送到场景后停留几秒，观察画面，触发 AI、特效、技能、UI 和过场；不要只加载不显示，也不要瞬间跳过。
- **等待加载与预编译稳定**：进入关卡后给引擎时间完成资源加载和 PSO 创建；使用延迟代理创建策略的项目，物体在 PSO 就绪前可能短暂不可见，这是正常现象。
- **正常退出**：不要用任务管理器强杀；让游戏正常退出并等待录制文件写出、自动保存或上传完成。
- **每次采集记录环境**：构建 CL、平台 / RHI / Shader Format、构建配置、GPU 与驱动版本、画质设置、覆盖的关卡 / 玩法、操作人、日期、已知未覆盖项。
- **多平台分开采集**：同一台机器上混用不同 RHI / Shader Model 的录制文件会导致 `expand` 拒绝或匹配失败。

#### 6.3.5 上传、命名与元数据

录制文件本身由引擎按 GUID 命名，不建议随意改名；建议保留原文件名，并附带一份侧车元数据（JSON / CSV / 文本均可）便于汇总排查：

```json
{
  "file": "++Main-CL-12345-MyProject_Windows_ABCDEF012345.rec.upipelinecache",
  "changelist": 12345,
  "platform": "Windows",
  "rhi": "D3D12",
  "shaderFormat": "PCD3D_SM6",
  "buildConfig": "Shipping",
  "gpu": "NVIDIA RTX 4070",
  "driver": "5xx.xx",
  "quality": "Epic",
  "coverage": ["Level_01", "Boss_A", "MainMenu", "CombatSkills"],
  "tester": "QA01",
  "date": "2026-12-16",
  "notes": "未覆盖 DLC2"
}
```

上传后的常见自动化动作：

1. 检查 `.rec.upipelinecache` 是否为本次运行新生成、文件大小是否合理。
2. 复制到 NAS / 对象存储的对应平台 + Shader Format 目录。
3. 上传成功后删除本地 `Saved/CollectedPSOs` 中的该文件，避免下次重复上传。
4. 汇总流水线定时或手动触发 `expand`，生成新的 `.spc` 并进入打包验证。

#### 6.3.6 最终包验证与 QA 回归

最终包验证与采集同样重要，推荐 QA 按以下步骤复测：

1. 用 `-clearPSODriverCache`（或 `PSOCacheBuster`）清掉驱动缓存，模拟首次运行。
2. 用最终包加 `-logPSO` 启动，检查日志中缓存文件被打开、条目数正确、预编译任务已入队。
3. 在与采集相同的关卡、玩法和画质条件下复现操作，确认不再大量出现 `Encountered a new graphics PSO`。
4. 记录仍出现的新 PSO 步骤与日志，补充采集后重新 `expand`、重新出包，形成闭环。
5. 若项目同时使用 PSO Precaching，使用 `r.PSOPrecache.Validation=2` 与 `stat psoprecache` 检查遗漏；确认 `ExcludePrecachePSO` 与 `Validation` 的配合符合预期。
6. 关注首启动加载时间与内存变化：过期的 Bundled PSO Cache 会增加加载时间；内容大改后应重新采集。

!!! warning "验证时不要使用“热”驱动缓存"

    Epic 与公开项目都强调：QA 验证 PSO 相关卡顿时应始终在冷驱动缓存条件下测试。否则第一次卡顿被驱动缓存吸收，测试者会误以为问题已修复，而玩家首次运行时仍然会遇到卡顿。PSO Cache Buster 插件就是为了让非 Editor、非 Shipping 构建自动带上清缓存行为，降低 QA 忘记加参数的概率。

### 6.4 公开项目与工具的做法对照

| 项目 / 来源 | 流水线搭建做法 | QA 采集 / 操作做法 | 可借鉴点 |
| --- | --- | --- | --- |
| **Epic 官方文档《Creating a Bundled PSO Cache》** | 配置 `NeedsShaderStableKeys` / `bShareMaterialShaderCode` / `r.ShaderPipelineCache.Enabled`；首次 Cook 得到 `.shk`；运行 `-logPSO` 得到 `.rec.upipelinecache`；`ShaderPipelineCacheTools expand` 得到 `.spc`；放入 `Build/<Platform>/PipelineCaches`；再次 Cook 生成 `.stable.upipelinecache` | 运行打包游戏并带 `-logPSO`；尽可能遍历所有关卡并切换画质；多次 / 多人采集后合并；可用专门采集关卡覆盖解锁内容和动态生成内容；用 `-logPSO` 与 `LogRHI` 验证条目数和新 PSO 日志 | 最基础的官方闭环；强调覆盖所有材质 / 视觉效果和画质组合，以及“缓存过期就不要用于性能对比” |
| **Tom Looman / Action Roguelike** | 同时启用 PSO Precaching 与 Bundled PSO Cache；`ExcludePrecachePSO=1` + `r.PSOPrecache.Validation=2` 只收集预缓存遗漏项；用 `Cmd_ConvertPSOs.bat` 执行 `expand`；把 `.spc` 放到 `Build/Windows/PipelineCaches` 后再打包 | 建议 QA / 测试者用 `-logPSO` 运行并自动上传生成文件；在不同画质档位（低 / 中 / 高 / 极高）采集；关卡内放 Spline 飞越 Actor；制作包含武器 / 道具等可生成对象的 PSO 采集地图；测试时始终带 `-clearPSODriverCache` | 把 QA 采集、自动上传与画质矩阵结合；混合模式与专用采集关卡可以直接复用 |
| **《咒》与《伊藤润二狂热：无尽的囹圄》团队（Yung-Chuan Chen 公开分享）** | 不把 `LogPSO` 写死在 ini，而是在启动时传参；用 Python 脚本包装成与游戏同名的 bootstrap exe，自动以 `-logpso` 启动主程序、退出后检查 `CollectedPSOs`、上传到 NAS、清理本地；打包流水线从 NAS 统一收集 PSO 缓存 | 团队成员保持原有“双击启动”习惯，不需要打开终端或配置快捷方式；脚本自动完成参数、上传与清理；注意 Shipping 的 `Saved/CollectedPSOs` 位于 `%LOCALAPPDATA%`，Development 位于项目 `Saved` 目录 | 把采集入口做成“无感”的；同一 Shipping 包兼顾发布与内部采集；适合 QA 容易遗漏步骤的团队 |
| **Epic 论坛 UE 5.6.1 团队配置** | 多次 QA 通关采集 `.rec.upipelinecache`，与最新 Cook 的 `.shk` 合并为 SM6 `.spc`；加载界面用剩余 Shader 数驱动进度，预编译结束后调用 `SavePipelineFileCache(Incremental)`，退出时调用 `BoundPSOsOnly`；开发与 Shipping 使用不同的 CVar 组合 | 开发 / 采集配置启用 `LogPSO`、`ReportPSO`、`Validation=2`、`ExcludePrecachePSO`、`SaveBoundPSOLog`；Shipping 关闭这些开销项；由 QA 多轮通关积累录制文件 | 采集配置与发布配置分离；运行时保存用户缓存 / Bound PSO 的策略；Epic 工程师同时建议优先使用 PSO Precaching，再用 Bundled PSO 补漏 |
| **Epic 论坛中文项目讨论（多关卡、随机怪物、大量特效）** | 计划制作专用 PSO 采集关卡，把特效逐个放置；Epic 支持建议可多关卡、多设备、多人同时采集后合并 `.upipelinecache`，更好的方式是通过自动化测试框架 | 多人 / 多设备分工采集，再合并录制文件；注意静态光照 / 光照贴图、不同顶点工厂、材质静态开关会改变 Shader 组合与顶点声明；延迟渲染下光源数量通常不直接增加 PSO | 内容量大、随机性强的项目必须把“人工覆盖 + 自动化 + 合并”结合起来；专用采集关卡不是万灵药 |
| **Project Titan 风格开放世界项目（Epic 论坛分享）** | 把后处理、VFX、灯光复制到 Demo 关卡；用 Editor Utility Widget 批量生成所有 Static Mesh、Skeletal Mesh 和 Niagara 系统；在进入 Demo 地图时触发预缓存 / 编译 | 将 Demo 关卡作为采集 / 预热关卡；公开分享称消除约 90% 的开放世界 PSO 卡顿；Landscape 约 20 个 Material Layer 的组合接近百万级，仍是难点 | 用“素材集中关卡 + 脚本批量生成”覆盖流式内容；对 Landscape / Layer 组合要单独控量 |
| **PSO Autopilot（开源工具）** | 面向大型项目的 Shader / PSO 预热系统：按目录扫描资产，使用 `FStreamableManager` 分批流式加载（默认约 100 个一批），提交编译后释放引用并执行非阻塞 GC，避免一次性加载导致 OOM；提供蓝图进度与状态 API | 可在加载界面或采集流程中调用预热，配合 `-logPSO` 可用于自动化扫描素材 / 触发 PSO 创建；Pro 版提供 Demo 内容生成、World Partition 扫描等 | 解决“批量加载全部资产导致 OOM”的工程问题；可作为自动化素材扫描与预热的参考实现 |
| **PSOCacheBuster（Flassari / Epic 的 Ari）** | 小型插件，在非 Shipping、非 Editor 构建中自动清理 PSO 驱动缓存；自行实现 `ClearPSODriverCache()` 以适配驱动目录变化 | 让 QA 默认就在冷驱动缓存条件下测试；修复 NVIDIA 缓存命名变化导致旧版 UE 的 `-clearPSODriverCache` 失效的问题 | 统一 QA 测试环境，避免“热缓存掩盖问题” |

!!! info "不是所有项目都需要手工采集"

    Tom Looman 的文章提到，Epic 已不再对 Fortnite 执行手动 PSO 录制，而是主要依赖 PSO Precaching（Fortnite 有大量用户生成内容，本来也无法靠手工覆盖）。因此实际工程中有三种选择：**只用 PSO Precaching**、**Precaching + Bundled PSO Cache 混合**、**关闭 Precaching 只用 Bundled PSO Cache**。选择取决于项目的线性程度、内容可预测性、是否流式加载以及对 CPU / 加载时间的取舍；公开项目普遍建议默认先保证 Precaching 正确，再用 Bundled Cache 补漏。

### 6.5 可落地的自动化骨架（示意）

```python
# 示意：QA 启动器的核心逻辑（与《咒》团队公开思路类似，已泛化）
import os, shutil, subprocess

GAME_ROOT = r"D:\Build\MyProject"
MAIN_EXE = os.path.join(GAME_ROOT, r"MyProject\Binaries\Win64\MyProject.exe")
UPLOAD_ROOT = r"\\nas\PSOCollections\Windows_PCD3D_SM6\recordings"

# 1. 以 -logPSO 启动主程序；需要时追加 -sm6 / -clearPSODriverCache
subprocess.run([MAIN_EXE, "-logPSO", "-sm6"], check=False)

# 2. 查找本次运行的录制缓存（Shipping 构建可能在 %LOCALAPPDATA% 下）
collected_dir = os.path.join(GAME_ROOT, "Saved", "CollectedPSOs")
if not os.path.isdir(collected_dir):
    collected_dir = os.path.join(
        os.environ.get("LOCALAPPDATA", ""), "MyProject", "Saved", "CollectedPSOs")

# 3. 上传到按平台 / ShaderFormat 分类的共享目录
os.makedirs(UPLOAD_ROOT, exist_ok=True)
uploaded = []
for name in os.listdir(collected_dir):
    if name.endswith(".rec.upipelinecache"):
        shutil.copy2(os.path.join(collected_dir, name), os.path.join(UPLOAD_ROOT, name))
        uploaded.append(name)

# 4. 上传成功后清理本地，避免重复上传；失败时保留文件便于排查
if uploaded:
    for name in uploaded:
        os.remove(os.path.join(collected_dir, name))
```

流水线侧可把以下步骤串成一个 CI Job 或手动触发的汇总任务：

1. 拉取最新采集包里 Cook 生成的 `.shk`。
2. 收集 NAS / 制品库中对应平台 + Shader Format 的 `.rec.upipelinecache`。
3. 执行 `ShaderPipelineCacheTools expand`，检查日志中接受 / 拒绝数量与输出 `.spc` 大小。
4. 将 `.spc` 归档并放入打包任务的 `Build/<Platform>/PipelineCaches`。
5. 触发第二次 Cook / 打包，检查 `Wrote ... binary PSOs (graphics: ...)`。
6. 把最终包交给 QA 做冷缓存回归，并把新的 `.rec.upipelinecache` 回流到下一轮。

### 6.6 QA 采集检查清单

- [ ] 采集包、`.shk`、`.spc` 来自同一 CL / 平台 / RHI / Shader Format，且与最终发布包一致。
- [ ] 确认 `r.ShaderPipelineCache.Enabled=1`（或启动参数带 `-psocache`），并以 `-logPSO` 启动。
- [ ] 使用 Shipping 包采集时，已告知 QA 录制文件路径在 `%LOCALAPPDATA%\<Project>\Saved\CollectedPSOs`。
- [ ] 启动前清理本机旧录制缓存，或确认不会重复上传旧文件。
- [ ] 按覆盖矩阵执行：关卡、玩法、画质档位、分辨率、阴影 / AA / 后处理、UI / 过场、随机生成与特效。
- [ ] 每个新场景与特效实际渲染并停留，避免只加载不显示；不要强杀进程。
- [ ] 正常退出后确认生成了新的 `.rec.upipelinecache`，再上传并清理本地。
- [ ] 每次采集附带构建信息、平台 / RHI、GPU / 驱动、画质、覆盖内容与操作人。
- [ ] 多个 QA / 设备 / 构建配置的录制文件可合并；内容大改后从干净目录重新采集。
- [ ] 汇总阶段检查 `expand` 日志与 `.spc` 非空；第二次 Cook 日志中 `graphics` 数量大于 0。
- [ ] 最终包用 `-clearPSODriverCache`（或 `PSOCacheBuster`）做冷缓存回归，同条件下不大量出现 `Encountered a new graphics PSO`。
- [ ] 若与 PSO Precaching 混用，确认 `ExcludePrecachePSO` 与 `r.PSOPrecache.Validation` 配置正确，并对比缓存大小、加载时间与内存。

### 6.7 参考资料

- Epic 官方文档：*Creating a Bundled PSO Cache*（[英文](https://dev.epicgames.com/documentation/en-us/unreal-engine/manually-creating-bundled-pso-caches-in-unreal-engine)）
- Epic 官方文档：*PSO Precaching for Unreal Engine*（[英文](https://dev.epicgames.com/documentation/en-us/unreal-engine/psoprecaching-for-unreal-engine)）
- Epic 官方文章：*The Great Hitch Hunt: Tracking Down Every Frame Drop*（[链接](https://dev.epicgames.com/community/learning/tutorials/6XW8/unreal-engine-the-great-hitch-hunt-tracking-down-every-frame-drop)）
- Tom Looman：*Setting up PSO Precaching & Bundled PSOs for Unreal Engine*（[文章](https://tomlooman.com/unreal-engine-psocaching/) / [Action Roguelike](https://github.com/tomlooman/ActionRoguelike)）
- Yung-Chuan Chen：*不著痕跡收集UE專案的PSO快取*（[文章](http://wingedrobin.github.io/posts/2026/03/ue-pso-collection-workflow-hack/)）
- Epic 开发者论坛：*PSO（UE 5.6.1 团队采集与运行时保存配置讨论）*（[链接](https://forums.unrealengine.com/t/psos/2672218)）
- Epic 开发者论坛：*项目现在准备做PSO的采集，有一些经验上的问题想请教一下*（[链接](https://forums.unrealengine.com/t/psos/2685988)）
- Epic 开发者论坛：*PSO Precaching for Open Worlds*（[链接](https://forums.unrealengine.com/t/psoprecaching-for-open-worlds/2349922)）
- PSO Autopilot（MIT 开源工具的 README 与发布说明，[GitHub](https://github.com/gregorik/PSO-Autopilot)）
- PSOCacheBuster（[GitHub](https://github.com/Flassari/PSOCacheBuster)）

## 7 通过 Trace 与日志排查未收集到的 PSO

!!! info "排查目标与总体思路"

    持久化 PSO 收集漏项通常有三种表现：**缓存文件根本没生效**、**缓存已加载但运行期仍出现新 PSO**、**PSO Precaching 与 Bundled Cache 之间的覆盖边界不清**。排查时建议把日志与 Unreal Insights Trace 配合使用：

    - **日志** 先回答“有没有漏”：缓存是否打开、条目数、预编译任务数，以及运行期是否出现 `Encountered a new graphics PSO`。
    - **Trace** 再回答“漏在哪里”：新 PSO 在哪个时间点、哪条线程、哪个调用栈创建，是否真的阻塞了帧。
    - 最后回到 **采集与打包链路** 修补：补采集覆盖、修材质 / 顶点工厂 / RT 状态收集，或修正 `.shk` / `.spc` 的匹配关系。

    ```mermaid
    flowchart TD
        A["冷缓存启动：-clearPSODriverCache<br/>-logPSO -trace=default,task,contextswitch"] --> B["检查日志：Opened pipeline cache<br/>entries 大于 0、enqueued 大于 0"]
        B -->|否| C["检查打包链路：.stable 是否进包<br/>Platform / RHI / ShaderFormat<br/>OnlyOpenUserCache / UsageMask"]
        B -->|是| D["复现卡顿并记录步骤 / Trace.Bookmark"]
        D --> E{"同时间点是否有<br/>Encountered a new graphics PSO"}
        E -->|否| F["可能不是 PSO：看 Trace 中<br/>加载 / GC / 物理 / 其他同步任务"]
        E -->|是| G{"PSO Precaching 是否开启<br/>并启用 Validation"}
        G -->|是| H["stat psoprecache + Validation=2<br/>区分 Missed / Untracked / TooLate"]
        G -->|否| I["Trace 查看线程与调用栈<br/>确认 PSO 初始化描述与 Pass"]
        H --> J["修复：补采集 / 补收集器 / 调 RT 参数 / 调整时机"]
        I --> J
        J --> K["重新 expand → 打包 → 冷缓存回归"]
    ```

### 7.1 启动参数与日志基线

推荐直接用 **最终包 + 冷缓存 + 日志 + Trace** 启动一次基线测试：

```bat
MyGame.exe -logPSO -clearPSODriverCache -trace=default,task,contextswitch
```

- `-logPSO`：记录运行期新创建的 PSO，并输出 `Encountered a new graphics PSO` 等日志；也可在 ini 中设置 `r.ShaderPipelineCache.LogPSO=1`。
- `-clearPSODriverCache`：清理显卡驱动 PSO 缓存，避免“热缓存”掩盖漏采问题；旧版本引擎在 NVIDIA 驱动更改缓存命名后该参数可能失效，可参考 `PSOCacheBuster` 的修复或升级到已修复版本。
- `-trace=default,task,contextswitch`：抓取 CPU 时序、任务与线程上下文切换；使用 `contextswitch` 时通常需要以管理员权限运行。
- 若项目同时开启 PSO Precaching，再追加 `r.PSOPrecache.Validation=2`、`r.PSOPrecache.Validation.TrackMinimalPSOs=1`，便于在日志和 `stat psoprecache` 中看到 Miss 细节。

先检查日志中的几类关键输出（不同 UE 版本措辞可能略有差异）：

| 日志关键词 | 含义 | 排查方向 |
| --- | --- | --- |
| `Opened FPipelineCacheFile: ... with N entries` | 最终包成功打开随包缓存，共 N 条 | 若没有该行或 `N == 0`：检查 `.stable.upipelinecache` 是否进包、平台 / RHI / Shader Format 是否匹配、是否被 `r.ShaderPipelineCache.OnlyOpenUserCache` 阻止加载 |
| `enqueued N of N tasks for precompile` | 启动回放把 N 条 PSO 加入预编译队列 | 若数量为 0：检查 Usage Mask、`r.ShaderPipelineCache.PSOPrecacheIncludeMode`、是否被 `StartupMode=0` 暂停、Shader 是否在 Shader Library 中缺失 |
| `cache contains X, Y eligible, Z had missing shaders, W already compiled` | 缓存条目总数 / 可编译数 / 缺失 Shader 数 / 已编译数 | `Z > 0` 通常表示 `.shk`、Shader Library 或 Cook 内容与录制缓存不一致，需要重新 `expand` 或重新采集；`W` 很大时可能已经命中过驱动缓存或同进程中已编译 |
| `Encountered a new graphics PSO: <hash>` | 运行期遇到一条当前进程/缓存中尚未出现过的新图形 PSO | 这是 **持久化缓存漏采的最直接信号**；若它与帧时间尖刺同时出现，基本可以确认是漏掉的 PSO |
| `PSOPrecache: ... Missed / Untracked / TooLate / Complete` | 开启 `r.PSOPrecache.Validation=2` 后输出的预缓存状态与 Miss 详情 | 用于区分是 Precaching 没收集到、没跟踪到，还是请求来得太晚 |
| `Encountered a new compute PSO` / Compute 相关日志 | 运行期新计算 PSO | Compute PSO 可由 Cook 自动写入缓存；若运行期仍出现，检查 `IncludeComputePSODuringCook`、排序 / 运行路径是否被过滤 |

!!! tip "日志路径"

    Development / 打包构建的日志通常位于 `<PackagedGame>/Saved/Logs/`；Shipping 构建的 `Saved` 目录可能位于 `%LOCALAPPDATA%\<Project>\Saved\Logs`。排查前先确认日志文件确实是本次冷缓存运行生成的，避免读到旧日志。

### 7.2 用日志定位漏采的 PSO

#### 7.2.1 从 `Encountered a new graphics PSO` 开始

1. 在最终包中用 `-logPSO` 复现已知卡顿场景，记录操作步骤与大致时间。
2. 在日志中搜索 `Encountered a new graphics PSO`（或 `LogRHI` 中出现的新 PSO 记录），确认卡顿帧附近是否有新 PSO；如果同一场景反复测试仍然每次出现，说明该 PSO 既不在随包缓存中，也没有被驱动缓存 / 进程缓存命中。
3. 观察该行是否伴随其他信息（如 PSO 哈希、Shader Hash、创建类型）。不同版本日志详细程度不同，必要时结合 `r.ShaderPipelineCache.ReportPSO=1` / `-reportpso` 或引擎源码中的 `LogNewGraphicsPSOToConsoleAndCSV` 查看更完整的初始化信息。
4. 如果日志中完全没有新 PSO 记录，但仍有卡顿，不要继续只盯 PSO：转向 7.3 的 Trace，检查同步加载、GC、物理、Slate 等其他同步任务。

`Encountered a new graphics PSO` 通常只给出哈希，**不一定直接给出材质名或 Pass 名**。实践中可以用以下方式补充定位信息：

- 结合 **Trace 调用栈**，看该 PSO 是在哪个 `FMeshPassProcessor`、哪个渲染 Pass、哪个 `GetAndOrCreateGraphicsPipelineState` 调用路径中创建的；
- 在自定义引擎构建里，对 `FPipelineFileCacheManager::CacheGraphicsPSO` / `LogNewGraphicsPSOToConsoleAndCSV` 或 `PipelineStateCache::GetAndOrCreateGraphicsPipelineState` 下条件断点，条件使用日志中的 PSOHash，查看 `FGraphicsPipelineStateInitializer` 的 Shader、Blend / DepthStencil / Rasterizer、RT 格式与调用栈；
- 若同时开启 PSO Precaching，直接使用 `r.PSOPrecache.Validation=2` 输出的材质名、VertexFactory、MeshPass、Shader Hash、`RenderTargetsEnabled` / `RenderTargetFormat` / `RenderTargetFlags` 进行对照。

#### 7.2.2 用 `Validation=2` 与 `stat psoprecache` 区分漏采类型

在打包构建（没有 `WITH_EDITOR` 的构建）中开启：

```text
r.PSOPrecache.Validation=2
r.PSOPrecache.Validation.TrackMinimalPSOs=1
```

然后执行：

```text
stat psoprecache
```

重点关注以下统计项：

| 统计项 | 含义 | 对应处理 |
| --- | --- | --- |
| `Shader-only PSOs` | 只看 Shader 是否覆盖 | 若这里大量 Miss，说明连 Shader 组合都没有收集到，检查材质 / 顶点工厂 / Pass 收集逻辑 |
| `Minimal PSOs` | 包含 Shader 与大部分固定状态 / 顶点声明，但不含 RT 信息 | 用于判断问题是否停留在最小状态层 |
| `Full PSOs` | 包含 RT 格式、MSAA 等完整状态的运行时 PSO | 很多 Miss 只在 Full 层出现，通常是 RT 格式 / 数量 / Flags 与预缓存时不一致 |
| `Missed` | 未被预缓存但运行期实际使用 | 典型的收集覆盖缺口 |
| `Untracked` | 未纳入预缓存跟踪（常见于全局 Shader、不支持的 VF / Pass） | `PSOPrecache: Untracked` 在 Insights / stats 中常见于 Global Shader，不一定代表材质收集器漏了；可考虑用 Bundled PSO Cache 补 |
| `TooLate` | 请求排队了，但运行时需求到达时仍在编译，来不及等待 | 属于“收集到了但时机太晚”：提前加载 / 预热、调整线程池或优先级、把编译放到 Loading |
| `Precached` / `Hit` / `Used` | 已预缓存 / 命中 / 实际使用 | 关注 `Precached` 很大但 `Used` 很小的过度收集，可能需要控制收集范围 |

`r.PSOPrecache.Validation=2` 会把 Miss 细节打印到日志，通常会包含材质名、VertexFactory、MeshPass、Shader Hash，以及 `RenderTargetsEnabled`、`RenderTargetFormat`、`RenderTargetFlags` 等差异。排查时优先看：

- **Shader / VF / Pass** 是否与预期一致；
- **RT 数量、格式、Flags** 是否与预缓存收集时不一致（例如 SceneCapture、不同画质设置、MSAA、特殊 Pass）。

如果确认是某一类材质 / Pass 漏了，可继续使用调试断点 CVar 在 IDE 中自动断到对应 Miss：

| CVar | 作用 |
| --- | --- |
| `r.PSOPrecache.BreakOnMaterialName` | 按材质名断点 |
| `r.PSOPrecache.BreakOnPassName` | 按 Pass 名断点 |
| `r.PSOPrecache.BreakOnShaderHash` | 按 Shader Hash 断点 |
| `r.PSO.RuntimeCreationHitchThreshold` | 设置运行时 PSO 创建超过多少毫秒时标记 / 输出，便于暴露隐藏的同步创建 |

#### 7.2.3 排查 `.spc` / `.stable.upipelinecache` 打包链路

如果日志显示缓存条目数不对，或 `expand` 阶段就产生大量拒绝，应回到构建链路逐段检查：

| 日志来源 | 关键词 | 可能问题 |
| --- | --- | --- |
| `ShaderPipelineCacheTools expand` | `Loaded ... stable PSOs ... PSOs rejected` | `.shk` 与 `.rec.upipelinecache` 不是同一 Cook / 平台；Shader Format 不匹配；录制缓存过期或混入其他 RHI |
| `ShaderPipelineCacheTools expand` | `Re-deduplicated into ... binary PSOs` | 合并去重后的数量是否符合预期；数量极小或为 0 往往意味着输入数据有误 |
| Cook 日志 | `Running UShaderPipelineCacheToolsCommandlet` / `With Args: build ...` | 没有出现该行说明 Cooker 没有选中 `Build/<Platform>/PipelineCaches` 下的 `.spc`，检查路径、文件名中的项目名与 Shader Format |
| Cook 日志 | `Wrote ... binary PSOs (graphics: ... compute: ... RT: ...)` | `graphics` 为 0 表示没有可用图形 PSO；检查 `.spc` 是否为空、Shader 是否匹配、是否放在正确平台目录 |
| 最终包日志 | `Opened FPipelineCacheFile ... with N entries` | 与 Cook 日志 `Wrote N binary PSOs` 对照，确认最终包内的 `.stable.upipelinecache` 是同一份；数量为 0 或路径不对说明未正确打进包体 |
| 最终包日志 | `enqueued N of N tasks for precompile` | 入队数为 0 时检查 `StartupMode=0`（暂停）、Usage Mask 过滤、`PSOPrecacheIncludeMode` 与 Shader 缺失 |

#### 7.2.4 区分 `ExcludePrecachePSO` 与 Bundled Cache 的漏项

当项目同时使用 PSO Precaching 与 Bundled PSO Cache 时，建议用开关组合来定位漏项来源：

- 开启 `r.ShaderPipelineCache.ExcludePrecachePSO=1`（必须配合 `r.PSOPrecache.Validation`）：文件缓存只记录 Precaching 遗漏的 PSO。此时再运行 `-logPSO`，如果仍出现 `Encountered a new graphics PSO`，说明 **连“预缓存 + 随包补漏”都没有覆盖到**，需要检查采集覆盖、`Validation` 状态或该 PSO 是否走的特殊路径。
- 若关闭 `ExcludePrecachePSO` 后随包缓存变大、但 `Encountered a new graphics PSO` 减少，说明之前随包缓存没有包含某些 Precaching 已覆盖的 PSO；这属于策略选择问题，不一定是采集失败。
- 使用 `r.ShaderPipelineCache.PSOPrecacheIncludeMode` 检查启动回放时是否故意跳过了 `Complete` 条目的 PSO；跳过属于预期行为，不应误判为漏采。
- 如果是 `PSOPrecache: Untracked` 而不是 `Missed`，常见于全局 Shader / 后处理 / 不支持的 Pass；这类 PSO 往往更适合用一个小的 Bundled PSO Cache 单独覆盖。

### 7.3 用 Unreal Insights Trace 定位漏采 PSO

#### 7.3.1 抓取 Trace

推荐抓取命令：

```bat
MyGame.exe -clearPSODriverCache -logPSO -trace=default,task,contextswitch
```

说明：

- `-trace=default` 提供 CPU 时序、帧、日志、书签等基础轨道；`task` 与 `contextswitch` 更适合分析任务调度与线程阻塞（`contextswitch` 通常需要管理员权限）。
- 需要定位“时间点”时，可以在触发关键操作前后用控制台命令打书签：

```text
Trace.Bookmark OpenChest
Trace.Bookmark BossSpawn
Trace.Bookmark QualityEpic
```

也可以在蓝图里用 `Execute Console Command` 节点调用，例如打开宝箱、切换画质或触发过场时打点。

#### 7.3.2 在 Insights 中看什么

1. **Timing / CPU 轨道**：查看 `RenderThread`、`RHIThread` 与任务线程在卡顿帧的占用。
2. **搜索 PSO / PipelineState 相关事件**：关注名称包含 `PipelineState`、`PSO`、`CreateGraphicsPipelineState`、`InternalCreateGraphicsPipelineState`、`PSOPrecache`、`FShaderPipelineCacheTask`、`Precompile` 的耗时事件。
3. **Bookmarks / Log 轨道**：对照日志中的 `Encountered a new graphics PSO` 时间戳与 Trace 书签，找到具体发生在哪个玩法操作、哪个关卡加载或哪个画质切换之后。
4. **Callstack（若采集包含调用栈）**：选中长耗时 PSO 创建事件，确认调用链是 `GetAndOrCreateGraphicsPipelineState`（运行时同步创建，说明漏采）还是预缓存 / 文件缓存回放任务（说明正在提前编译）。
5. **线程归属**：如果长耗时事件落在 `RenderThread` / `RHIThread` 上并直接拉长帧，通常就是同步 PSO 创建导致的卡顿；如果只是 Worker Thread 上很忙、帧时间正常，更可能是预缓存编译负载，属于 CPU 预算问题而不是漏采。

常见判断：

| Trace 现象 | 解释 | 下一步 |
| --- | --- | --- |
| 卡顿帧内 RenderThread / RHIThread 出现长耗时 `PipelineState` 创建，同时日志有 `Encountered a new graphics PSO` | 运行期遇到未收集 PSO，发生同步编译 | 定位调用栈、材质 / Pass / RT 状态，补采集或修收集器 |
| 卡顿帧内没有 PSO 创建事件，或没有新 PSO 日志 | 卡顿可能来自同步加载、GC、物理、Slate 等 | 用 Trace 继续看该帧的常规瓶颈，不要只盯 PSO |
| Worker Thread 上大量 `Precompile` / 预缓存任务，帧时间基本稳定 | 预缓存或文件缓存回放正在后台编译 | 调整线程池、`StartupMode`、Loading 等待策略；不是漏采 |
| 出现 `PSOPrecache: Untracked` | 未被预缓存跟踪的 PSO（常见于全局 Shader） | 检查是否可用 Bundled PSO Cache 或全局收集器覆盖 |
| `PSOPrecache` 相关任务在运行时持续占用 CPU 并伴随掉帧 | 预缓存线程池与游戏 / 渲染线程竞争 | 调整 `r.pso.PrecompileThreadPoolSize` / `r.pso.PrecompileThreadPoolPercentOfHardwareThreads`，或把编译前移到加载阶段 |

#### 7.3.3 冷缓存对比法

排查漏采最有效的方式是做 **冷缓存 A/B 对比**：

1. **基线**：`-clearPSODriverCache` 启动，不加载随包缓存（或临时移走 / 使用 `r.ShaderPipelineCache.OnlyOpenUserCache=1`），复现卡顿并记录 Trace 与 `-logPSO`。
2. **验证**：同条件启动，加载最新随包缓存，再次执行相同操作；对比：
   - Trace 中该时间点是否仍有长耗时 PSO 创建；
   - 日志中是否仍有 `Encountered a new graphics PSO`；
   - 帧时间尖刺是否消失。
3. 如果基线有、验证无，说明该 PSO 已被缓存覆盖；如果两边都有，说明仍未收集到，需要把这次操作对应的 `.rec.upipelinecache` 纳入下一轮采集。
4. 如果两边都没有明显尖刺，但玩家仍反馈卡顿，检查是否是驱动缓存 / 硬件差异，或问题并非 PSO 引起。

### 7.4 常见漏采模式与处理表

| 现象 | 日志 / Trace 特征 | 可能原因 | 处理 |
| --- | --- | --- | --- |
| 随包缓存看起来打开了，但 PSO 仍同步创建 | `Opened ... with N entries` 正常，但 `Encountered a new graphics PSO` 频繁出现 | 采集未覆盖该关卡 / 画质 / 玩法；缓存过期 | 按 6.3.2 覆盖矩阵补充采集，重新 `expand` 并出包 |
| `with 0 entries` 或未打开缓存 | 无 `Opened FPipelineCacheFile` 或条目为 0 | `.stable.upipelinecache` 未打入包；平台 / RHI / Shader Format 不匹配；被 `OnlyOpenUserCache` 禁用 | 检查包体 `Content/PipelineCaches`、Cook 日志、配置与启动日志 |
| 缓存打开但启动回放任务为 0 | `enqueued 0 of N`；或无 `starting pipeline cache` | `StartupMode=0` 暂停；Usage Mask 过滤；`PSOPrecacheIncludeMode` 跳过；Shader 缺失 | 检查 `r.ShaderPipelineCache.StartupMode`、`SetGameUsageMaskWithComparison`、`r.ShaderPipelineCache.PSOPrecacheIncludeMode` |
| `expand` 阶段大量 PSO 被拒绝 | `PSOs rejected` 数量大 | `.shk` 与录制缓存不匹配；平台 / Shader Format 不一致；旧录制缓存混入 | 使用同一 Cook 输出的 `.shk`；按平台重新采集；清理过期录制文件 |
| 启动日志显示缺失 Shader | `Z had missing shaders > 0` | Shader 在采集后被修改；Shader Library 未启用或未打包完整 | 重新 Cook、重新 `expand`、重新采集；检查 `bShareMaterialShaderCode` 等配置 |
| Precaching 与 Bundled 混用后仍漏 | `Validation=2` 有 Miss，`Encountered a new graphics PSO` 同时出现 | 预缓存未收集到，Bundled 也未补到；或 `ExcludePrecachePSO` / Validation 配置不正确 | 用 `ExcludePrecachePSO` + Validation 单独采集遗漏项；检查过滤条件 |
| `stat psoprecache` 显示大量 `Untracked` | 日志 / Insights 出现 `PSOPrecache: Untracked` | 全局 Shader、不支持的 VF / Pass，或资源级收集未开启 | 对全局 Shader 用小 Bundled Cache 补；必要时评估 `r.PSOPrecache.Resources` 或自定义收集器 |
| `stat psoprecache` 显示大量 `TooLate` | PSO 正在编译，运行时需求已经到达 | 编译开始太晚 / 线程池太小 / 加载阶段没有等待 | 提前加载或预热、调整线程池与优先级、在 Loading 界面等待 `NumPrecompilesRemaining()` |
| 有卡顿但没有新 PSO 日志 | Trace 中没有 `PipelineState` 长事件 | 可能不是 PSO，而是同步加载、GC、物理、UI 等其他 hitch | 用 Trace 查看其他瓶颈，按对应 hitch 处理 |

### 7.5 排查检查清单

- [ ] 用最终包 + `-clearPSODriverCache` + `-logPSO` 复现问题，确认日志是本次运行生成的。
- [ ] 确认日志出现 `Opened FPipelineCacheFile`，条目数 > 0，且与 Cook 日志 `Wrote ... binary PSOs` 对应。
- [ ] 确认 `enqueued ... tasks for precompile` 不为 0；检查 `StartupMode`、Usage Mask、`OnlyOpenUserCache`、`PSOPrecacheIncludeMode`。
- [ ] 记录卡顿操作与时间点，用 `Trace.Bookmark` 标记玩法事件，抓取 `-trace=default,task,contextswitch`。
- [ ] 在日志中搜索 `Encountered a new graphics PSO`，确认卡顿同时间点是否有新 PSO；无则转向其他 hitch。
- [ ] 在 Insights 中定位长耗时 `PipelineState` 事件，确认发生在 RenderThread / RHIThread 还是后台预编译线程，并查看调用栈。
- [ ] 若开启 PSO Precaching，使用 `r.PSOPrecache.Validation=2` + `r.PSOPrecache.Validation.TrackMinimalPSOs=1` + `stat psoprecache`，区分 `Missed` / `Untracked` / `TooLate`。
- [ ] 根据 `Validation=2` 输出的材质名、VF、MeshPass、Shader Hash、RT 格式 / Flags 定位具体变体；必要时用 `BreakOnMaterialName` / `BreakOnPassName` / `BreakOnShaderHash` 断点。
- [ ] 检查 `expand` 日志中的 rejected 数量与 Cook 日志中的 `graphics` 数量，排除 `.shk` / `.spc` / Shader Library 不匹配。
- [ ] 修复后用冷缓存重新回归；保留 Trace、日志与本次补充采集的 `.rec.upipelinecache`，形成可追溯记录。

