# Extra API

简体中文 · [English](README.en.md)

## 简介

向外部应用提供 Checkpoint 与 LoRA 列表、输出图片查询及 PNG 元数据读取接口。

**主要功能**

- 通过接口查询基础模型、LoRA 与输出图片
- 读取 PNG 中的生成参数
- 将外部请求拆成采样参数、图像与蒙版

<details>
<summary>常用参数的可选值</summary>

- [Simple Gen Image Interface](#node-1) · `scheduler`  
  `simple` · `sgm_uniform` · `karras` · `exponential` · `ddim_uniform` · `beta` · `normal` · `linear_quadratic` · `kl_optimal`

</details>

<a name="catalog"></a>

[查看参数与接线图](#ports)

## 示例

<details>
<summary>读取成图中的生成参数</summary>

相关节点　[Simple Gen Image Interface](#node-1)

![读取成图中的生成参数](docs-cn/art/workflow.svg)

![Simple Gen Image Interface 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [Simple Gen Image Interface](#node-1)。

外部应用可查询模型和成图列表，读取指定 PNG 中的生成参数。也可以将生成请求拆成提示词、尺寸、图像与蒙版，分别接入工作流。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-extra-api-offline@0.1.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Simple Gen Image Interface`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>Simple Gen Image Interface</summary>

工作流标识 `SimpleGenImageInterface`　·　菜单 `extrapi`

![Simple Gen Image Interface · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `negative_prompt` | `STRING` | 文本 |
| 必填 | `width` | `INT` | 64 ～ 4096 |
| 必填 | `height` | `INT` | 64 ～ 4096 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `steps` | `INT` | 1 ～ 10000 |
| 必填 | `cfg` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `sampler_name` | `COMBO` | 下拉选项 |
| 必填 | `scheduler` | `COMBO` | 下拉选项 |
| 必填 | `denoise` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `img2img_base64` | `STRING` | 文本 |
| 输出 1 | `model` | `STRING` | 文本 |
| 输出 2 | `prompt` | `STRING` | 文本 |
| 输出 3 | `negative_prompt` | `STRING` | 文本 |
| 输出 4 | `width` | `INT` | 整数 |
| 输出 5 | `height` | `INT` | 整数 |
| 输出 6 | `seed` | `INT` | 整数 |
| 输出 7 | `steps` | `INT` | 整数 |
| 输出 8 | `cfg` | `FLOAT` | 浮点数 |
| 输出 9 | `sampler_name` | `STRING` | 文本 |
| 输出 10 | `scheduler` | `STRING` | 文本 |
| 输出 11 | `denoise` | `FLOAT` | 浮点数 |
| 输出 12 | `image` | `IMAGE` | 图像批次 |
| 输出 13 | `mask` | `MASK` | 遮罩 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-extra-api-offline

Offline-ready, memory-guarded repackaging of [comfyui_extra_api](https://github.com/injet-zhou/comfyui_extra_api) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`3` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
