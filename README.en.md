# Cutoff

[简体中文](README.md) · English

## About

Bind modifiers to selected phrases in a prompt to reduce attribute leakage between subjects.

**Features**

- Bind modifiers to selected prompt fragments
- Weight each target phrase independently
- Choose basic or advanced conditioning encoders

<a name="catalog"></a>

[Browse all 4 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Assign attributes to individual subjects</summary>

Nodes · [Cutoff Base Prompt](docs-en/ports-01.md#node-1) · [Cutoff Set Regions](docs-en/ports-01.md#node-4) · [Cutoff Regions To Conditioning](docs-en/ports-01.md#node-2)

![Assign attributes to individual subjects (Chinese diagram)](docs-cn/art/workflow.svg)

![Cutoff Base Prompt wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [Cutoff Base Prompt](docs-en/ports-01.md#node-1).

1. Write a prompt with multiple subjects.
2. Select the target phrases.
3. Set the modifier weights.
4. Encode conditioning for sampling.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-cutoff-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Cutoff Set Regions`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
