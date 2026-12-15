# Cutoff · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### conditioning/cutoff

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Cutoff Base Prompt](ports-01.md#node-1) | `BNK_CutoffBasePrompt` | 2 / 0 | `CLIPREGION` |
| [Cutoff Regions To Conditioning](ports-01.md#node-2) | `BNK_CutoffRegionsToConditioning` | 4 / 0 | `CONDITIONING` |
| [Cutoff Regions To Conditioning (ADV)](ports-01.md#node-3) | `BNK_CutoffRegionsToConditioning_ADV` | 6 / 0 | `CONDITIONING` |
| [Cutoff Set Regions](ports-01.md#node-4) | `BNK_CutoffSetRegions` | 4 / 0 | `CLIPREGION` |
