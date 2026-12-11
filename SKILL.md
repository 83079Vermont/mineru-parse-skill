---
name: mineru-parse
description: 使用本地 MinerU 4.4 解析文档（DSH/Windows 用 parse.ps1，WSL/Linux 用 parse.sh）。当用户输入或附带 PDF、DOCX、PPTX、XLSX、TIFF/TIF 或批量图片（jpg/jpeg/png/bmp/tif/tiff）文件时，默认调用 MinerU 将其解析为 Markdown 再读取；单张 jpg/jpeg/png/bmp 图片直接用 Read 工具读取；其他格式使用 DSH 默认解析。触发词：mineru、pdf、docx、pptx、xlsx、tiff、解析、parse、parse_docs。
---

# MinerU 文档解析

> 本技能面向 **MinerU 4.4**（`mineru-kit` CLI）。实测 4.4.4 的 `mineru-kit parse --help` 与 4.1.7
> 参数、产物语义完全一致，只有表格排版变化（`inputs` 由 `<str>` 变成 `<list[str]>`、布尔开关标注
> `<bool>`）；4.2 / 4.3 / 4.4 都是改进解析质量与服务的次版本，CLI 解析契约没动。如果解析报参数错误，
> 先用 `mineru-kit parse --help` 核对当前安装的 CLI 契约（4.x 与 3.x 参数完全不同）。

当用户向 DSH 输入文件时，按扩展名（不区分大小写）选择解析方式：

## 格式判定

| 类型 | 处理方式 |
|---|---|
| `pdf`, `docx`, `pptx`, `xlsx`, `tif`, `tiff` | 走 MinerU 解析流程 |
| 单张 `jpg`/`jpeg`/`png`/`bmp` | **直接用 Read 工具读取**（模型可看图，无需 OCR） |
| 批量图片，或用户明确要求提取文字 | 走 MinerU 解析流程（图片按顺序合成一个文档处理） |
| 其他（txt、md、代码、json、csv 等） | 直接 Read，本技能不干预 |

多个文件混合输入时，对每个文件分别按扩展名选择解析方式。

## 解析流程

**DSH 跑在 Windows，默认一律用 PowerShell 版 `parse.ps1`**（脚本内置探测、缓存、批处理、清理、
结果校验，与 bash 版行为及输出标记完全一致）：

```powershell
& "C:\Users\wanji\.dsh\skills\mineru-parse\scripts\parse.ps1" -Paths <文件1>,<文件2> [参数]
```

> **多个文件必须用逗号分隔**（PowerShell 数组语法）：`-Paths a.pdf,b.docx`。
> 写成 `-Paths a.pdf b.docx` 会报「找不到接受自变量的位置参数」——这是 PowerShell 的参数绑定规则，
> 不是脚本缺陷。bash 版 `parse.sh` 则用空格分隔：`-Paths a.pdf b.docx`。

路径直接用 Windows 写法（`D:\a\b.pdf` 或 `D:/a/b.pdf`），**不要**转成 `/mnt/d/...`。

只有在明确要走 WSL 本地 MinerU 时才用 bash 版：

```bash
wsl.exe -d Ubuntu-26.10 -- bash /mnt/c/Users/wanji/.dsh/skills/mineru-parse/scripts/parse.sh \
    -Paths /mnt/d/docs/paper.pdf [参数]
```

`<本技能目录>` 指当前 skill 的根目录 `C:\Users\wanji\.dsh\skills\mineru-parse`（内含 `SKILL.md`、
`scripts/`、`docs/`）。**本机两侧均已部署 MinerU 4.4.4**：

| 平台 | 安装根 | 解析入口 | 配置 |
|---|---|---|---|
| Windows | `D:\MinerU` | `D:\MinerU\mineru-kit.bat` | `D:\MinerU\config.yaml`（`MINERU_CONFIG`） |
| WSL | `~/MinerU` | `~/MinerU/mineru-kit.sh` | `~/MinerU/config.yaml` |

技能目录下的 `mineru.config.json` / `scripts/mineru.config.linux.json` 已指向它们，通常无需再走部署流程。

### 参数

| 参数 | 说明 |
|---|---|
| `-Paths` | 输入文件绝对路径（可多个，批处理合并为一次 MinerU 调用，模型只加载一次）。**PowerShell 用逗号分隔**（`-Paths a.pdf,b.docx`），bash 用空格分隔 |
| `-OutDir` | 输出根目录。缺省时：单文件输出到源文件所在目录；多文件输出到临时目录并把产物复制回各自源目录 |
| `-Tier` | `auto`（默认）/ `flash` / `basic` / `standard` / `advanced`，取代 3.x 的 `-Backend` |
| `-Pages` | PDF 页范围，如 `1-5,8` / `r3-r1`（`r1` 为末页）/ `all`；缺省为 MinerU 默认（全部页） |
| `-Format` | `markdown`（默认）/ `middle_json` / `zip`；`zip` 会落盘 `markdown.md` + `images/` + `middle_json.json`（4.1 起不再产出 `model_output.json`） |
| `-OcrMode` | `auto`（默认）/ `txt` / `ocr`，取代 3.x 的 `-Method` |
| `-NoImageAnalysis` | 关闭图像分析（近似取代 3.x 的 `-NoFormula`） |
| `-Force` | 忽略缓存，强制重新解析 |

**档位语义（4.4）**

| 档位 | 用途 | 依赖 |
|---|---|---|
| `flash` | 原生文本层解析 + 扫描件 Flash OCR；4.3 起按逐页「伪置信度」对困难页回落布局模型（样本约 7% 页面） | 无需 VLM 权重，最快 |
| `basic` | OCR、公式、表格（小模型） | 小模型；可纯 CPU |
| `standard` | 复杂版面（小模型 + VLM） | 还需 VLM 权重 |
| `advanced` | 更高精度（更多推理算力） | 同 standard，无需单独下载模型 |

`-Tier auto` 的选择规则：非 PDF（Office/图片）→ `flash`；PDF 且总页数 < 10 → `basic`；否则 `standard`。

> **为什么 PDF 默认不用 flash**：flash 对带公式的 PDF 会把整页当图片内联成 base64。4.4.4 实测
> `808真题汇编（2013-2025）作答版.pdf` 第 1–2 页：flash **28 KB / 19 行**（正文变图片，不可检索），
> 同页 `basic` / `standard` 均 **0.6 KB / 17 行** 且公式是可读 LaTeX；4.0 时代 `Homework9.pdf`
> （3 页数学作业）复现同一规律：flash 573 KB vs basic 3.6 KB。文本型 PDF 一律用 `basic`。

**已废弃的 3.x 参数**（仍被接受，会打印 `WARN_DEPRECATED` 并自动映射，不会报错）：
`-Backend`（pipeline→basic、hybrid-engine/vlm-engine→standard）、`-Method`（→`-OcrMode`）、
`-Effort high`（→`advanced`）、`-NoFormula`（→`-NoImageAnalysis`）、`-KeepImages`（4.x markdown
会把图片内联为 base64，已无 `images/` 目录可留；要图片文件请用 `-Format zip`）、`-Lang`（4.x 已移除，
OCR 语言自动，忽略）。

### 超时设置

脚本会输出 `RECOMMENDED_TIMEOUT_SECONDS=NNN`（flash 约 30+3×页数、basic 30+8×页数、
standard/advanced 30+15×页数）。执行时命令超时应设为该值以上（`pwsh` 工具用 `timeoutMs`），
避免默认 120s 截断。实测 4.4.4：Windows（RTX 4060，含模型加载）basic 单页约 25s、basic / standard
双页约 16–17s；WSL（含冷启动）standard 双页约 20s，standard 首次跑要加载 llama.cpp VLM，
偶发 100s 级；flash 单文件约 0.5–4s。

### 缓存

脚本检查 `<OutDir>/<文件名>.md` 或源目录下的同名 `.md` 是否比源文件新，命中则直接复用，不再调用
MinerU。需重新解析时用 `-Force`。

### MinerU 定位链

- Windows（`parse.ps1`）：环境变量 `MINERU_KIT_BAT` → 脚本同级 `mineru.config.json` 的 `mineruKitBat`
  → `mineru.bat` 同目录的 `mineru-kit.bat`/`.cmd`/`.exe` → PATH 中 `mineru-kit`
- Linux/WSL（`parse.sh`）：环境变量 `MINERU_KIT_BIN` → 脚本同级 `mineru.config.linux.json` 的
  `mineruKitBin` → `mineru` 同目录的 `mineru-kit` → PATH 中 `mineru-kit`

两份配置文件相互独立（`.json` / `.linux.json`），Windows 与 WSL 可各自部署、互不干扰。在 WSL 中解析走 WSL 本地 MinerU（GPU 直通），不跨系统调用 `D:\MinerU`。

## 产物定位

脚本输出每行 `RESULT\t<源文件>\t<产物路径>\t<字节>\t<行数>`。

MinerU 4.4 的产物规则（已实测）：

| 场景 | `-o` 语义 | 结果 |
|---|---|---|
| 单文件 + `markdown` | 指向具体文件 | `<OutDir>\<文件名>.md` |
| 单文件 + `zip`/`middle_json` | 指向目录 | `<OutDir>\<文件名>.zip` / `.json` |
| 目录/多文件输入 | 指向目录 | `<OutDir>\<每个文件名>.md` |

markdown 形态是**单文件自包含**的：图片以 base64 data URI 内联，不产生 `images/` 等辅助文件
（因此 3.x 时代「删除中间产物」的清理逻辑已无对象）。需要把图片单独落盘时用 `-Format zip`。
4.4 的 zip 内为 `markdown.md`、`middle_json.json`、`structured_content.json`、`images/`（有图片时）等，
原始模型输出 `model_output.json` 自 4.1 起不再写入产物。4.4.0 起长图/超长页会先自动分页，HTTP/Tasks
结果包额外附带 `pagination/source.pdf` 与 `plan.json`（记录实际解析的 PDF 与源页映射）；CLI zip 实测无该目录。

## 结果校验与上下文管理

- `WARNING_EMPTY`：产物小于 1KB，可能是空白/扫描失败，此时回退直接 Read 原文件
- `.md` 大于 2000 行：分块读取或先读开头摘要，避免撑爆上下文
- `NO_MD`：未定位到产物，视为失败

## 沙箱与资源注意

- **命名管道**：DSH 的 Windows 沙箱禁止进程创建命名管道，MinerU 内部使用
  `ProcessPoolExecutor`（PDF 渲染）时会报 `WinError 5`。本技能已在 `scripts/sandbox/` 放置
  `sitecustomize.py` 修复临时目录问题（`os.mkdir(path, mode)` 在沙箱下会产生不可访问目录），
  `parse.ps1` 会自动通过 `PYTHONPATH` 注入。若某个档位仍在沙箱内因管道失败，改用 `-Tier flash`
  （无需模型进程池），或在工作区外的普通终端里运行。
- **显存**：RTX 4060 只有 8GB。`standard`/`advanced` 需要 VLM，长文档请分批解析；显存不足时降级
  `-Tier basic`。Windows + LMDeploy 在 8GB 卡上首次 warm-up 可能打印一行
  `[TM][ERROR] Warm-up for 8320 tokens failed`，属非致命告警，解析仍会继续并正常出产物。
- **ONNX 设备（4.1 新增）**：`model.onnx_device: auto|cpu|gpu`（或环境变量 `MINERU_MODEL_ONNX_DEVICE`）
  控制 ONNX 小模型走哪个设备；线程可用 `MINERU_INTRA_OP_NUM_THREADS` / `MINERU_INTER_OP_NUM_THREADS` 限制。
  本机两侧都是 `small_backend: torch`，无需设置。
- **长页 / 长截图分页（4.4.0 默认开启）**：超长 PDF 页面或网页长截图会先切成接近常规比例的页再解析
  （原生 PDF 走矢量切分，保留文字层；超高表格在完整行边界处切分）。单页高度上限默认 `3400` px，
  用 `MINERU_LONG_PAGE_PAGINATION=off|none|0` 关闭、`MINERU_LONG_PAGE_MAX_HEIGHT_PX=<int≥64>` 调整。
  分页后 `-Pages` 仍按**原 PDF 页**选页（4.4.2 起按页范围解析也会检查原始 PDF），同一源页可能产出多段内容；
  本技能 `parse.ps1` / `parse.sh` 不设置该变量，即走默认 `auto`。

## 首次使用与部署

**本机 Windows 与 WSL 两侧均已部署 MinerU 4.4.4**（`D:\MinerU\mineru-kit.bat`、
`~/MinerU/mineru-kit.sh` 均存在，技能配置已指向它们），正常情况下不需要执行本节。仅当解析报
`MINERU_UNAVAILABLE` 时，先按平台运行检测：

```powershell
& "<本技能目录>\scripts\deploy.ps1" -Scan          # Windows
```

```bash
"<本技能目录>/scripts/deploy.sh" --scan            # Linux / WSL / macOS
```

- 输出 `DONE_MinerU_PRESENT`：本机已有 MinerU，直接继续解析
- 输出 `DONE_MinerU_ABSENT`：MinerU 未部署。扫描报告会给出硬件信息（GPU/VRAM/CPU/内存/磁盘/Python）与推荐部署方案

未部署时执行半自动安装（交互确认；加 `--yes` 全程非交互，供 Agent 自动执行）：

```powershell
& "<本技能目录>\scripts\deploy.ps1" -Install [-MinerUDir <安装目录>] [-ModelDir <模型目录>] [-Backend GPU|CPU|auto]
```

```bash
"<本技能目录>/scripts/deploy.sh" --install --yes [--mineru-dir ~/MinerU] [--backend GPU|CPU|auto]
```

4.4 安装流程：`uv venv`（Python **3.11–3.14**，推荐 3.12；4.1 起已不支持 3.10）→
`uv pip install "mineru[full]==4.4.4"`（Linux 用 `mineru[torch]` + llama.cpp 亦可；Windows 的 `[full]` 走 LMDeploy）→
GPU torch（Windows 走 cu126，**download.pytorch.org 在国内极慢，用 SJTU 镜像**）→
`mineru-kit models download --tier standard --source modelscope` →
`mineru-kit models verify` → 生成 `config.yaml`、`mineru.bat`/`mineru-kit.bat`（Windows）或
`mineru.sh`/`mineru-kit.sh`（WSL）与技能配置。

> **国内镜像**：PyPI 用 `https://mirrors.cloud.tencent.com/pypi/simple`（uv 传 `--index-url` 或
> `--default-index`）。实测 2026-12-11：腾讯镜像已有 `mineru 4.4.4`，而 tuna / USTC / 阿里云 / 华为云
> 仍停在 4.4.3 —— 目标版本「不存在」时先换镜像，再怀疑版本号写错。

安装完成后会生成 `mineru.config.json`（Windows）或 `mineru.config.linux.json`（WSL/Linux），
供对应 parse 脚本定位。部署细节与故障排查见 `docs/DEPLOYMENT.md`。

### 自检（4.x，可选）

MinerU 4.1 起提供 `mineru-kit hardware`，排查「档位不可用 / 装没装好」时直接看它，不必猜：

```powershell
& "D:\MinerU\mineru-kit.bat" hardware detect   # 本机推荐档位上限
& "D:\MinerU\mineru-kit.bat" hardware info     # 系统 / GPU / torch / onnxruntime / lmdeploy / llama.cpp 详情
& "D:\MinerU\mineru-kit.bat" models show        # config.yaml 解析结果与模型仓库就绪状态
```

`hardware detect` 在 GPU 可用时给出 `flash, basic, standard, advanced` 四档与请求默认档位 `standard`；
纯 CPU 机器会按逻辑核数给出上限（<4 核仅 flash，4–11 核到 basic，≥12 核到 standard）。

### 4.2–4.4 演进（4.1.7 → 4.4.4）与本技能的关系

- **CLI 契约不变**：`mineru-kit parse --help` 的解析参数（`--tier` / `--pages` / `--format` /
  `--ocr-mode` / `--disable-image-analysis`）与 4.1.7 完全一致，`scripts/parse.*` 无需改动；
  差异只在帮助表格排版与 `inputs` 变成 `<list[str]>`（4.4 起 CLI 可直接收多个输入）。
- **解析质量（4.2）**：表外行内公式改由 VLM 识别（失败回退局部 MFR）、脚注公式与页边区域归属修复、
  嵌套/重叠区域与跨页表格改进、Tagged PDF 结构语义参与 flash 原生解析、空 ToUnicode 字符恢复。
- **flash 增强（4.3）**：按逐页伪置信度对困难页回落布局模型（约 7% 页面），小页面按尺寸提高渲染
  分辨率，表格单元格文本与原生粗斜体保留。即便如此，flash 对公式页仍会把整页内联成图片，见上文。
- **长页分页（4.4.0，默认开启）**：长截图/超长 PDF 页自动切分为常规页再解析，见「沙箱与资源注意」。
- **4.4.2–4.4.4**：结构异常 PDF 跳过分页继续解析；`txt` 模式字体 Unicode 映射错误时对受影响横排片段
  重试 OCR（不可靠则保留原文），flash 文本模式按需识别受影响行；代码块（含首行）缩进修复。
- **服务侧（不影响 CLI）**：`--task-timeout`（默认 3600s）、Router `--worker-tier auto`、动态上游节点、
  Doclib 持久化 Bearer token、模型文件清单与离线校验、URL 输入 SSRF 加固、OOXML/XLSX 资源限额。
- **模型集合不变**：仍是 `MinerU-4_models_torch` / `_onnx` + `MinerU2.5-Pro-2605-1.2B`（GGUF/LMDeploy），
  升级后两侧 `models verify` 全绿，**不需要重新下载模型**。

## 失败回退

出现以下任一情况时，告知用户后回退到 DSH 默认解析方式（直接 Read）：

- `MINERU_UNAVAILABLE`：MinerU 不可用（未部署或探测失败）。先跑对应平台的 `deploy -Scan`/`deploy.sh --scan` 确认，未部署则按「首次使用与部署」流程处理
- `MINERU_ERROR`：退出码非零
- `NO_MD`：未找到 `.md` 产物
- 解析耗时异常或用户明确要求停止

## 边界情况

- **路径含空格/中文**：Windows 用 `&` 调用运算符并双引号包裹路径；Linux/WSL 用双引号包裹路径（脚本内部均已处理）
- **DSH 下路径**：直接用 `D:\x\y.pdf`，不要转成 `/mnt/d/x/y.pdf`（那会让 `parse.ps1` 找不到文件）；只有走 `wsl.exe ... parse.sh` 时才转成 `/mnt/d/...`
- **只读场景**：脚本需写输出，若源目录禁止写入，显式传 `-OutDir` 到可写目录并告知用户。注意 WSL 下 `/mnt/c`、`/mnt/d` 属 drvfs，大文件写入较慢，建议输出到 WSL 本地目录
- **解析前已有同名 .md**：MinerU 会覆盖；脚本以最新产物为准
- **CLI 更新提示（4.3 新增）**：交互式终端下 `mineru-kit` 会在后台检查稳定版并提示（限 3s、不阻塞）；
  本技能全程非交互调用，实测不触发。需要彻底关掉时在 `config.yaml` 写 `update_check: { enabled: false }`。

## 多 Harness 安装

本技能以单一 `SKILL.md` 为源，通过生成脚本为各 Agent Harness 生成原生副本（frontmatter/目录结构按各 harness 规范）：

```powershell
& "<本技能目录>\scripts\generate-harnesses.ps1" -Harness all [-Scope user|project] [-Force]
```

- `-Harness`：`all` 或逗号分隔列表（`opencode,claude,cline,codex,cherrystudio,gemini,zcode,dsh`）
- `-Scope`：`user`（用户级全局目录）或 `project`（当前项目目录）；未指定则交互询问
- `-TargetDir`：显式指定输出目录（调试用）
- 各 harness 支持情况与新增 harness 指南见 `docs/HARNESSES.md`
- OpenCode 的全局技能目录是 `~/.config/opencode/skills/<name>/SKILL.md`（本机已同步一份 `mineru-parse`）
- WSL/Linux 下无 PowerShell 时，可直接把技能目录复制/软链到目标 harness 的 skills 目录（脚本两平台 .ps1/.sh 均已随带）

## 部署与故障排查

环境安装细节、GPU/CUDA 配置、CPU 降级方法见 `docs/DEPLOYMENT.md`；多 harness 适配见 `docs/HARNESSES.md`。
