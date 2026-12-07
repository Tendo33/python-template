<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.svg">
  <img alt="python-template" src="docs/assets/hero-light.svg" width="100%">
</picture>

<br/>

<p><strong>面向工程实践的 Python 3.10+ 与 React 19 全栈项目模板：预置分层后端包、前端 Starter、静态检查、发版流水线与 AI 协作入口。</strong></p>

<p>
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/Version-0.2.3-3776AB?style=flat-square&labelColor=18181B" alt="Version 0.2.3" /></a>
  <a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/Python-3.10%2B-27272A?style=flat-square&labelColor=18181B&logo=python&logoColor=E4E4E7" alt="Python 3.10+" /></a>
  <a href="https://github.com/astral-sh/uv"><img src="https://img.shields.io/badge/Toolchain-uv%20%2B%20Ruff%20%2B%20mypy-27272A?style=flat-square&labelColor=18181B" alt="uv + Ruff + mypy" /></a>
  <a href="frontend/package.json"><img src="https://img.shields.io/badge/Frontend-React%2019%20%2B%20Vite%208-27272A?style=flat-square&labelColor=18181B&logo=vite&logoColor=E4E4E7" alt="React 19 + Vite 8" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3F3F46?style=flat-square&labelColor=18181B" alt="MIT License" /></a>
</p>

<p>
  <a href="#核心能力">核心能力</a> &nbsp;&middot;&nbsp;
  <a href="#快速开始">快速开始</a> &nbsp;&middot;&nbsp;
  <a href="#架构设计">架构设计</a> &nbsp;&middot;&nbsp;
  <a href="#派生指南">派生指南</a> &nbsp;&middot;&nbsp;
  <a href="#参考手册">参考手册</a>
</p>

</div>

---

## 核心能力

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>01 · 分层 Python 包基线</h3>
      <code>src/python_template/</code> 已按 <code>config</code>、<code>contracts</code>、<code>core</code>、<code>models</code>、<code>observability</code>、<code>utils</code> 划分清晰边界，内置 <code>pydantic-settings</code>、<code>loguru</code>、上下文管理与文件/JSON/日期工具，打包声明 <code>py.typed</code>。
    </td>
    <td width="50%" valign="top">
      <h3>02 · 即用 React 19 前端 Starter</h3>
      <code>frontend/</code> 基于 <code>pnpm</code>、React 19、TypeScript 5.9、Vite 8、Tailwind CSS v4 与 shadcn/ui 风格组件（含深浅色切换、OKLCH token 与 Vitest 测试初始化），无冗余业务代码。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>03 · 全链路质量门禁与 CI</h3>
      后端以 <code>uv</code> 管理依赖，配置 <code>ruff</code>（lint + format）、<code>mypy</code>、<code>pytest</code>（含覆盖率与异步标记）；GitHub Actions 覆盖 Python 3.10–3.13 矩阵与前端 lint / typecheck / build。
    </td>
    <td width="50%" valign="top">
      <h3>04 · 派生与发版自动化脚本</h3>
      <code>scripts/</code> 提供一键改包名、前后端版本号同步、<code>pre-commit</code> 初始化、<code>vulture</code> 死代码扫描与 tag 驱动的 Release Notes 生成（支持 OpenAI 摘要与确定性回退）。
    </td>
  </tr>
</table>

---

## 快速开始

### 1. 克隆并安装依赖

```bash
git clone https://github.com/Tendo33/python-template.git
cd python-template

uv sync --all-extras
pnpm --prefix frontend install
cp .env.example .env
```

### 2. 运行基线测试与前端开发服务

```bash
uv run pytest
pnpm --prefix frontend test
pnpm --prefix frontend dev
```

### 3. 复用内置后端模块

```python
from python_template.config.settings import get_settings
from python_template.observability.log_config import get_logger, setup_logging
from python_template.utils import read_json, read_text_file, write_json, write_text_file

settings = get_settings()
setup_logging(level=settings.LOG_LEVEL, log_file=settings.LOG_FILE)
logger = get_logger(__name__)
logger.info("service started")
```

> [!TIP]
> 在 GitHub 上点击 **Use this template** 创建新仓库后，建议在编写任何业务代码前先运行 `python scripts/rename_package.py --dry-run <your_package>`，一次性替换前后端包名与配置引用。

---

## 架构设计

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#18181B', 'primaryTextColor': '#F4F4F5', 'primaryBorderColor': '#3F3F46', 'lineColor': '#71717A', 'secondaryColor': '#27272A', 'tertiaryColor': '#09090B', 'fontFamily': 'ui-sans-serif, system-ui, sans-serif'}}}%%
flowchart LR
    subgraph PY["src/python_template/"]
        CFG["config · pydantic-settings"]
        CORE["core · context & runtime"]
        MOD["models · contracts · utils"]
        OBS["observability · loguru"]
    end

    subgraph FE["frontend/"]
        UI["React 19 + Vite 8 + Tailwind v4"]
    end

    subgraph OPS["Automation & Quality"]
        SCR["scripts/ (rename · version · release)"]
        CI[".github/workflows/ (ci.yml · release.yml)"]
    end

    CFG --> CORE
    CORE --> MOD
    CORE --> OBS
    PY --> CI
    FE --> CI
    SCR --> PY
    SCR --> FE

    classDef surface fill:#18181B,stroke:#3F3F46,color:#F4F4F5,stroke-width:1.2px
    classDef accent fill:#3776AB,stroke:#3776AB,color:#FFFFFF,stroke-width:1.2px
    class CFG,MOD,OBS,UI,SCR,CI surface
    class CORE accent
```

---

## 派生指南

基于本模板初始化新项目时，按以下顺序完成定制：

1. **预览并重命名包名与项目标识**

   ```bash
   python scripts/rename_package.py --dry-run my_new_project
   python scripts/rename_package.py my_new_project
   ```

   该脚本会重命名 `src/python_template/`，替换文本/配置/文档中的包名与项目名，并同步更新 `frontend/package.json` 的 `name` 与 `frontend/index.html` 的 `<title>`。

2. **更新项目元信息与初始版本**

   检查 `pyproject.toml` 中的 `description`、`authors`、`urls`，更新 `README.md` 仓库链接，然后同步版本号：

   ```bash
   python scripts/update_version.py --dry-run 0.1.0
   python scripts/update_version.py 0.1.0
   ```

3. **启用本地提交前检查**

   ```bash
   python scripts/setup_pre_commit.py --all
   ```

4. **可选：为前端 UI 引入视觉规范**

   如需统一后续 UI 风格，可从 [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) 选择预设（默认推荐 Linear 风格），在根目录运行 `npx getdesign@latest add linear.app` 生成 `DESIGN.md` 供 AI 助手遵循。

> [!IMPORTANT]
> 本仓库内置跨工具 AI 协作入口：[`AGENTS.md`](AGENTS.md) 定义目录分层、命令与派生规则，[`CLAUDE.md`](CLAUDE.md) 指向同一入口。如修改模板本身，请注意改动会外溢到未来派生项目，不要往模板中写入具体业务逻辑或密钥。

---

## 参考手册

<details>
<summary><strong>项目目录结构（Project Structure）</strong></summary>

```text
python-template/
├── src/python_template/          # Python 包主体（含 py.typed）
│   ├── config/                   # pydantic-settings 配置加载
│   ├── contracts/                # Protocol 协议定义
│   ├── core/                     # 运行时 context 基础设施
│   ├── models/                   # Pydantic 基础模型与示例
│   ├── observability/            # loguru 日志初始化
│   └── utils/                    # common / date / decorator / file / json 工具
├── tests/                        # pytest 测试套件
├── scripts/                      # 派生、版本、质量与发版脚本
├── frontend/                     # React 19 + TypeScript + Vite 8 + Tailwind v4
│   ├── src/app/                  # 页面入口与 App.test.tsx
│   ├── src/components/           # theme-toggle 与 ui/button.tsx
│   ├── src/lib/                  # 样式合并等工具
│   ├── src/styles/               # globals.css (OKLCH token)
│   └── src/test/                 # Vitest 初始化
├── .github/workflows/            # ci.yml（Python 3.10–3.13 + Frontend）与 release.yml
├── AGENTS.md / CLAUDE.md         # AI 协作规范入口
├── pyproject.toml                # Hatchling 构建、Ruff、Mypy、Pytest 配置
└── .env.example                  # 默认环境变量模板
```

</details>

<details>
<summary><strong>维护脚本参考（Scripts Reference）</strong></summary>

| 脚本命令 | 用途 |
| :--- | :--- |
| `python scripts/rename_package.py --dry-run my_new_project` | 预览包名与项目名替换范围 |
| `python scripts/rename_package.py my_new_project` | 执行 `src/` 重命名与前后端文本替换 |
| `python scripts/update_version.py 0.2.3` | 同步更新后端与前端版本号 |
| `python scripts/setup_pre_commit.py --all` | 安装、更新并校验 pre-commit hooks |
| `python scripts/run_vulture.py --min-confidence 80` | 扫描疑似未使用的 Python 代码 |
| `python scripts/generate_release_notes.py --tag v0.2.3 --output .github/release-notes.md` | 生成 Release Notes（无 `OPENAI_API_KEY` 时确定性回退） |

</details>

<details>
<summary><strong>环境变量与默认配置（Environment Variables）</strong></summary>

`.env.example` 提供最小运行基线：

| 变量名 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `ENVIRONMENT` | `development` | 运行环境标识 |
| `LOG_LEVEL` | `INFO` | `loguru` 日志级别 |
| `LOG_FILE` | `logs/app.log` | 日志输出文件路径 |

</details>

<details>
<summary><strong>全量本地验证与发版流程（Verification & Release）</strong></summary>

**全量本地验证（与 `.github/workflows/ci.yml` 对齐）：**

```bash
# 后端检查
uv run ruff check src tests scripts
uv run ruff format --check src tests scripts
uv run mypy src
uv run pytest

# 前端检查
pnpm --prefix frontend lint
pnpm --prefix frontend typecheck
pnpm --prefix frontend test
pnpm --prefix frontend build
```

**推荐发版流程：**

```bash
python scripts/update_version.py --dry-run 0.2.4
python scripts/update_version.py 0.2.4
uv run pytest
pnpm --prefix frontend test
uv build --out-dir /tmp/python-template-build --clear
git add -A
git commit -m "chore: release v0.2.4"
git tag v0.2.4
git push origin main
git push origin v0.2.4
```

推送 `v*` tag 后，[`.github/workflows/release.yml`](.github/workflows/release.yml) 会校验 tag 格式、运行 `scripts/generate_release_notes.py`（配置 `OPENAI_API_KEY` 时生成模型摘要，否则确定性回退）并创建或更新 GitHub Release。完整变更记录见 [`CHANGELOG.md`](CHANGELOG.md)。

</details>

---

<div align="center">
  <sub>Released under the <a href="LICENSE">MIT License</a> &middot; Built by <a href="https://github.com/Tendo33">Tendo33</a></sub>
</div>
