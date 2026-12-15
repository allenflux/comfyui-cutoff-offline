# Cutoff · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Cutoff Base Prompt](#node-1) | `BNK_CutoffBasePrompt` | 2 / 0 | `CLIPREGION` |
| [Cutoff Regions To Conditioning](#node-2) | `BNK_CutoffRegionsToConditioning` | 4 / 0 | `CONDITIONING` |
| [Cutoff Regions To Conditioning (ADV)](#node-3) | `BNK_CutoffRegionsToConditioning_ADV` | 6 / 0 | `CONDITIONING` |
| [Cutoff Set Regions](#node-4) | `BNK_CutoffSetRegions` | 4 / 0 | `CLIPREGION` |

<a name="node-1"></a>

### Cutoff Base Prompt

Workflow ID `BNK_CutoffBasePrompt` · Menu `conditioning/cutoff`

![Cutoff Base Prompt · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Required | `clip` | `CLIP` | Text encoder |
| Output 1 | `CLIPREGION` | `CLIPREGION` | — |

<a name="node-2"></a>

### Cutoff Regions To Conditioning

Workflow ID `BNK_CutoffRegionsToConditioning` · Menu `conditioning/cutoff`

![Cutoff Regions To Conditioning · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip_regions` | `CLIPREGION` | — |
| Required | `mask_token` | `STRING` | Text |
| Required | `strict_mask` | `FLOAT` | 0.0 to 1.0 |
| Required | `start_from_masked` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

<a name="node-3"></a>

### Cutoff Regions To Conditioning (ADV)

Workflow ID `BNK_CutoffRegionsToConditioning_ADV` · Menu `conditioning/cutoff`

![Cutoff Regions To Conditioning (ADV) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip_regions` | `CLIPREGION` | — |
| Required | `mask_token` | `STRING` | Text |
| Required | `strict_mask` | `FLOAT` | 0.0 to 1.0 |
| Required | `start_from_masked` | `FLOAT` | 0.0 to 1.0 |
| Required | `token_normalization` | `COMBO` | Dropdown |
| Required | `weight_interpretation` | `COMBO` | Dropdown |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

<a name="node-4"></a>

### Cutoff Set Regions

Workflow ID `BNK_CutoffSetRegions` · Menu `conditioning/cutoff`

![Cutoff Set Regions · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip_regions` | `CLIPREGION` | — |
| Required | `region_text` | `STRING` | Text |
| Required | `target_text` | `STRING` | Text |
| Required | `weight` | `FLOAT` | -10.0 to 10.0 |
| Output 1 | `CLIPREGION` | `CLIPREGION` | — |

[Node index](nodes.md)
