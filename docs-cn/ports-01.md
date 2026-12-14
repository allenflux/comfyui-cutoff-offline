# ComfyUI\_Cutoff · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Cutoff Base Prompt](#node-1) | `BNK_CutoffBasePrompt` | 2 / 0 | `CLIPREGION` |
| [Cutoff Regions To Conditioning](#node-2) | `BNK_CutoffRegionsToConditioning` | 4 / 0 | `CONDITIONING` |
| [Cutoff Regions To Conditioning (ADV)](#node-3) | `BNK_CutoffRegionsToConditioning_ADV` | 6 / 0 | `CONDITIONING` |
| [Cutoff Set Regions](#node-4) | `BNK_CutoffSetRegions` | 4 / 0 | `CLIPREGION` |

<a name="node-1"></a>

### Cutoff Base Prompt

工作流标识 `BNK_CutoffBasePrompt`　·　菜单 `conditioning/cutoff`

```mermaid
flowchart LR
    N["Cutoff Base Prompt"]
    A["text · STRING<br/>clip · CLIP"] -->|必填| N
    N -->|输出| Z["CLIPREGION"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 输出 1 | `CLIPREGION` | `CLIPREGION` | — |

<a name="node-2"></a>

### Cutoff Regions To Conditioning

工作流标识 `BNK_CutoffRegionsToConditioning`　·　菜单 `conditioning/cutoff`

```mermaid
flowchart LR
    N["Cutoff Regions To Conditioning"]
    A["clip_regions · CLIPREGION<br/>mask_token · STRING<br/>strict_mask · FLOAT<br/>start_from_masked · FLOAT"] -->|必填| N
    N -->|输出| Z["CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip_regions` | `CLIPREGION` | — |
| 必填 | `mask_token` | `STRING` | 文本 |
| 必填 | `strict_mask` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `start_from_masked` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-3"></a>

### Cutoff Regions To Conditioning (ADV)

工作流标识 `BNK_CutoffRegionsToConditioning_ADV`　·　菜单 `conditioning/cutoff`

```mermaid
flowchart LR
    N["Cutoff Regions To Conditioning (ADV)"]
    A["clip_regions · CLIPREGION<br/>mask_token · STRING<br/>strict_mask · FLOAT<br/>start_from_masked · FLOAT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip_regions` | `CLIPREGION` | — |
| 必填 | `mask_token` | `STRING` | 文本 |
| 必填 | `strict_mask` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `start_from_masked` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `token_normalization` | `COMBO` | 下拉选项 |
| 必填 | `weight_interpretation` | `COMBO` | 下拉选项 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

<a name="node-4"></a>

### Cutoff Set Regions

工作流标识 `BNK_CutoffSetRegions`　·　菜单 `conditioning/cutoff`

```mermaid
flowchart LR
    N["Cutoff Set Regions"]
    A["clip_regions · CLIPREGION<br/>region_text · STRING<br/>target_text · STRING<br/>weight · FLOAT"] -->|必填| N
    N -->|输出| Z["CLIPREGION"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip_regions` | `CLIPREGION` | — |
| 必填 | `region_text` | `STRING` | 文本 |
| 必填 | `target_text` | `STRING` | 文本 |
| 必填 | `weight` | `FLOAT` | -10.0 ～ 10.0 |
| 输出 1 | `CLIPREGION` | `CLIPREGION` | — |

[返回节点索引](../README.md#catalog)
