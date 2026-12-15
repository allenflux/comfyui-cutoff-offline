# Cutoff

简体中文 · [English](README.en.md)

## 简介

在提示词中指定修饰词应作用的文本片段，减少多个主体之间颜色或属性的混用。

**主要功能**

- 将修饰词限定在指定的提示词片段
- 为每组目标词单独设置权重
- 提供基础与高级条件编码节点

<a name="catalog"></a>

[查看全部 4 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>为多个主体分别指定属性</summary>

相关节点　[Cutoff Base Prompt](docs-cn/ports-01.md#node-1) · [Cutoff Set Regions](docs-cn/ports-01.md#node-4) · [Cutoff Regions To Conditioning](docs-cn/ports-01.md#node-2)

![为多个主体分别指定属性](docs-cn/art/workflow.svg)

![Cutoff Base Prompt 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [Cutoff Base Prompt](docs-cn/ports-01.md#node-1)。

当画面里有多个主体时，先写出完整提示词，再为每个主体指定目标词组和修饰词。例如，分别约束两件衣服的颜色，减少串色。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-cutoff-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Cutoff Set Regions`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-cutoff-offline

Offline-ready, memory-guarded repackaging of [ComfyUI_Cutoff](https://github.com/BlenderNeko/ComfyUI_Cutoff) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
