# MedgeClaw 项目维基
欢迎来到 MedgeClaw 维基！

## 📖 项目概述

**MedgeClaw** 是一个强大的生物医学研究自动化平台，它将 K-Dense 科学技能库（147+ 科学技能）与 OpenClaw 工作流引擎相结合。该项目将 AI 智能体转化为专业的生物医学研究助手，能够执行复杂的多步骤科学工作流。

### 核心功能
- 🔬 **147+ 科学技能**：涵盖生物信息学、药物发现、临床研究、多组学分析以及金融/SEC 研究
- 🤖 **AI 驱动**：集成 Claude Code 和 OpenClaw，实现智能研究自动化
- 🐳 **容器化环境**：基于 Docker 的分析环境，包含 RStudio Server 和 JupyterLab
- 📊 **完整工具链**：从数据处理到可视化和报告生成的端到端支持

---

## 🚀 快速开始

### 系统要求
- **Node.js**：22+ 版本
- **Docker**：已安装并运行
- **操作系统**：macOS、Linux 或 Windows (WSL2)
- **Python**：3.9+（推荐 3.12+）
- **uv**：Python 包管理器

### 安装步骤

#### 1. 克隆仓库
```bash
git clone <仓库地址>
cd <项目目录>
```

#### 2. 运行设置脚本
```bash
bash setup.sh
```

设置脚本会自动执行以下操作：
- ✅ 检查并配置 Node.js 和 Docker 依赖
- ✅ 配置 npm 全局安装权限（无需 sudo）
- ✅ 从模板创建 `.env` 配置文件（需要手动输入 API 密钥）
- ✅ 初始化 K-Dense 科学技能 git 子模块
- ✅ 全局安装 OpenClaw 和 Claude Code
- ✅ 配置 Claude Code 模型提供者设置
- ✅ 构建 Docker 分析环境（可能需要 10-20 分钟）
- ✅ 使用 biomed-dispatch 技能配置 OpenClaw 工作区

#### 3. 配置 API 密钥
首次运行 `setup.sh` 后，会从模板创建 `.env` 文件。您必须编辑它以填入必要的 API 密钥：
```bash
nano .env
```

必填字段包括：
- `ANTHROPIC_API_KEY`：您的 Anthropic API 密钥
- `ANTHROPIC_BASE_URL`：API 基础 URL（默认：https://api.anthropic.com）
- `MODEL`：要使用的模型名称（例如：claude-sonnet-4-20240514）
- `RSTUDIO_PASSWORD`：RStudio Server 密码
- `JUPYTER_TOKEN`：JupyterLab 访问令牌

**重要提示**：如果使用第三方 API 代理，还需设置：
- `ANTHROPIC_SMALL_FAST_MODEL`：设置为您的模型名称，以防止 Claude Code 在 bash 命令上卡住

配置完成后，重新运行设置：
```bash
bash setup.sh
```

#### 4. 启动服务
```bash
# 重新加载 shell 配置
source ~/.bashrc

# 启动 Docker 分析环境
docker compose up -d
# 或者使用：docker-compose up -d（适用于较旧版本的 Docker）

# 启动 OpenClaw 入职流程
openclaw onboard
```

---

## 🌐 访问服务

安装完成后，可以访问以下服务：

| 服务 | URL | 凭据 |
|---------|-----|-------------|
| **RStudio Server** | http://localhost:8787 | 用户：`rstudio`，密码：`$RSTUDIO_PASSWORD` |
| **JupyterLab** | http://localhost:8888 | 令牌：`$JUPYTER_TOKEN` |

---

## 📁 目录结构

```
project-root/
├── data/                 # 放置输入数据文件
├── outputs/              # 分析输出结果
├── skills/               # 自定义技能目录
│   └── biomed-dispatch/  # 生物医学调度技能
├── scientific-skills/    # K-Dense 科学技能库（git 子模块）
├── setup.sh              # 安装和配置脚本
├── README.md             # 项目文档
├── .env                  # 环境变量（从 .env.template 创建）
└── .env.template         # 环境变量模板
```

---

## 🔬 可用技能类别

该项目集成了 147+ 科学技能，分为以下几类：

### 生物信息学与基因组学（16+ 技能）
- **序列分析**：BioPython、pysam、scikit-bio、BioServices
- **单细胞分析**：Scanpy、AnnData、scvi-tools、Arboreto、Cellxgene Census
- **基因组工具**：gget、geniml、gtars、deepTools、FlowIO、Zarr、TileDB-VCF
- **系统发育学**：ETE Toolkit

### 化学信息学与药物发现（11+ 技能）
- **分子操作**：RDKit、Datamol、Molfeat
- **深度学习**：DeepChem、TorchDrug
- **对接与筛选**：DiffDock
- **云量子化学**：Rowan（pKa、对接、共折叠）
- **药物相似性**：MedChem
- **基准测试**：PyTDC

### 蛋白质组学与质谱分析（2 技能）
- **光谱处理**：matchms、pyOpenMS

### 临床研究与精准医疗（12+ 技能）
- **临床数据库**：ClinicalTrials.gov、ClinVar、ClinPGx、COSMIC、FDA 数据库
- **医疗 AI**：PyHealth、NeuroKit2、临床决策支持
- **临床文档**：临床报告、治疗计划
- **变异分析**：Ensembl、NCBI Gene

### 医学影像与数字病理学（3 技能）
- **DICOM 处理**：pydicom
- **全切片成像**：histolab、PathML

### 神经科学与电生理学（1 技能）
- **神经记录**：Neuropixels-Analysis

### 机器学习与人工智能（15+ 技能）
- **深度学习**：PyTorch Lightning、Transformers、Stable Baselines3、PufferLib
- **经典机器学习**：scikit-learn、scikit-survival、SHAP
- **时间序列**：aeon
- **贝叶斯方法**：PyMC
- **优化**：PyMOO
- **图机器学习**：Torch Geometric
- **降维**：UMAP-learn
- **统计建模**：statsmodels

### 材料科学、化学与物理学（7 技能）
- **材料**：Pymatgen
- **代谢建模**：COBRApy
- **天文学**：Astropy
- **量子计算**：Cirq、PennyLane、Qiskit、QuTiP

### 工程与仿真（4 技能）
- **数值计算**：MATLAB/Octave
- **计算流体动力学**：FluidSim
- **离散事件仿真**：SimPy
- **数据处理**：Dask、Polars、Vaex

### 数据分析与可视化（14+ 技能）
- **可视化**：Matplotlib、Seaborn、Plotly、科学可视化
- **地理空间分析**：GeoPandas
- **网络分析**：NetworkX
- **符号数学**：SymPy
- **文档处理**：文档技能（PDF、DOCX、PPTX、XLSX）
- **数据访问**：Data Commons
- **探索性数据分析**：EDA 工作流
- **统计分析**：统计分析工作流

### 实验室自动化（3 技能）
- **液体处理**：PyLabRobot
- **方案管理**：Protocols.io
- **LIMS 集成**：Benchling、LabArchives

### 多组学与系统生物学（5+ 技能）
- **通路分析**：KEGG、Reactome、STRING
- **多组学整合**：Denario、HypoGeniC
- **数据管理**：LaminDB

### 蛋白质工程与设计（2 技能）
- **蛋白质语言模型**：ESM
- **云实验室平台**：Adaptyv

### 科学交流（20+ 技能）
- **文献检索**：OpenAlex、PubMed、bioRxiv、文献综述
- **网络搜索**：Perplexity Search
- **科学写作**：科学写作、同行评审
- **文档处理**：XLSX、MarkItDown、文档技能
- **出版**：Paper-2-Web、期刊模板
- **演示文稿**：科学幻灯片、LaTeX 海报、PPTX 海报
- **图表**：科学示意图
- **引用**：引用管理
- **插图**：生成图像（FLUX.2 Pro、Gemini 3 Pro）

### 科学数据库（28+ 技能）
- **蛋白质**：UniProt、PDB、AlphaFold DB
- **化学物质**：PubChem、ChEMBL、DrugBank、ZINC、HMDB
- **基因组**：Ensembl、NCBI Gene、GEO、ENA、GWAS Catalog
- **文献**：bioRxiv（预印本）
- **临床**：ClinVar、COSMIC、ClinicalTrials.gov、ClinPGx、FDA 数据库
- **通路**：KEGG、Reactome、STRING
- **靶点**：Open Targets
- **代谢组学**：Metabolomics Workbench
- **酶**：BRENDA
- **专利**：USPTO

### 基础设施与平台（6+ 技能）
- **云计算**：Modal
- **基因组平台**：DNAnexus、LatchBio
- **显微镜**：OMERO
- **自动化**：Opentrons
- **资源检测**：获取可用资源

### 研究方法与规划（8+ 技能）
- **创意构思**：科学头脑风暴、假设生成
- **批判性分析**：科学批判性思维、学者评估
- **资金申请**：研究资助
- **发现**：研究查询
- **市场分析**：市场研究报告

### 法规与标准（1 技能）
- **医疗器械标准**：ISO 13485 认证

### 金融与 SEC 研究（4 技能）⭐ *新增*
- **SEC 备案**：edgartools（10-K、10-Q、8-K、13F、Form 4、XBRL、内幕交易、机构持股）
- **美国财政数据**：usfiscaldata（国债、财政部声明、拍卖、利率）
- **对冲基金监控**：hedgefundmonitor（OFR 对冲基金监控 API）
- **全球市场数据**：alpha-vantage（股票、期权、外汇、加密货币、大宗商品、技术指标）

---

## 💡 使用示例

### 药物发现工作流
**目标**：寻找用于肺癌治疗的新型 EGFR 抑制剂

**提示**：
```
尽可能使用您可用的技能。查询 ChEMBL 获取 EGFR 抑制剂（IC50 < 50nM），
使用 RDKit 分析构效关系，用 datamol 生成改进的类似物，
使用 DiffDock 针对 AlphaFold EGFR 结构进行虚拟筛选，
在 PubMed 中搜索耐药机制，在 COSMIC 中检查突变，
并创建可视化和综合报告。
```

**使用的技能**：ChEMBL、RDKit、datamol、DiffDock、AlphaFold DB、PubMed、COSMIC、科学可视化

---

### 单细胞 RNA-seq 分析
**目标**：对 10X Genomics 数据进行综合分析并与公共数据整合

**提示**：
```
尽可能使用您可用的技能。使用 Scanpy 加载 10X 数据集，
执行质量控制和双细胞去除，与 Cellxgene Census 数据整合，
使用 NCBI Gene 标记识别细胞类型，使用 PyDESeq2 运行差异表达分析，
使用 Arboreto 推断基因调控网络，通过 Reactome/KEGG 富集通路，
并使用 Open Targets 识别治疗靶点。
```

**使用的技能**：Scanpy、Cellxgene Census、NCBI Gene、PyDESeq2、Arboreto、Reactome、KEGG、Open Targets

---

### 临床变异解读
**目标**：分析 VCF 文件以评估遗传性癌症风险

**提示**：
```
尽可能使用您可用的技能。使用 pysam 解析 VCF，
使用 Ensembl VEP 注释变异，查询 ClinVar 获取致病性，
在 COSMIC 中检查癌症突变，从 NCBI Gene 获取基因信息，
使用 UniProt 分析蛋白质影响，在 PubMed 中搜索病例报告，
在 ClinPGx 中检查药物基因组学，使用文档处理工具生成临床报告，
并在 ClinicalTrials.gov 上查找匹配的试验。
```

**使用的技能**：pysam、Ensembl、ClinVar、COSMIC、NCBI Gene、UniProt、PubMed、ClinPGx、文档技能、ClinicalTrials.gov

---

### 多组学生物标志物发现
**目标**：整合 RNA-seq、蛋白质组学和代谢组学以预测患者预后

**提示**：
```
尽可能使用您可用的技能。使用 PyDESeq2 分析 RNA-seq，
使用 pyOpenMS 处理质谱数据，从 HMDB/Metabolomics Workbench 整合代谢物，
将蛋白质映射到通路（UniProt/KEGG），通过 STRING 查找相互作用，
使用 statsmodels 关联组学层，使用 scikit-learn 构建预测模型，
并在 ClinicalTrials.gov 上搜索相关试验。
```

**使用的技能**：PyDESeq2、pyOpenMS、HMDB、Metabolomics Workbench、UniProt、KEGG、STRING、statsmodels、scikit-learn、ClinicalTrials.gov

---

### 虚拟筛选活动
**目标**：发现蛋白质 - 蛋白质相互作用的变构调节剂

**提示**：
```
尽可能使用您可用的技能。检索 AlphaFold 结构，
使用 BioPython 识别相互作用界面，在 ZINC 中搜索变构候选物（MW 300-500，logP 2-4），
使用 RDKit 过滤，使用 DiffDock 对接，使用 DeepChem 排名，
在 PubChem 中检查供应商，搜索 USPTO 专利，
并使用 MedChem/molfeat 优化先导化合物。
```

**使用的技能**：AlphaFold DB、BioPython、ZINC、RDKit、DiffDock、DeepChem、PubChem、USPTO、MedChem、molfeat

---

## ⚙️ 配置

### 环境变量 (.env)

```bash
# Anthropic API 配置
ANTHROPIC_API_KEY=your_api_key_here
ANTHROPIC_BASE_URL=https://api.anthropic.com
MODEL=claude-sonnet-4-20240514

# 可选：第三方代理配置
ANTHROPIC_SMALL_FAST_MODEL=claude-3-haiku-20240307

# 服务认证
RSTUDIO_PASSWORD=your_secure_password
JUPYTER_TOKEN=your_secure_token
```

### Claude Code 配置

设置脚本会自动在 `~/.claude/settings.json` 中创建配置：

```json
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "your_token",
    "ANTHROPIC_BASE_URL": "https://api.anthropic.com",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-4-20240514",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "claude-sonnet-4-20240514",
    "API_TIMEOUT_MS": "3000000"
  }
}
```

**注意**：如果使用第三方 API 代理，请确保设置 `ANTHROPIC_SMALL_FAST_MODEL` 以防止 Claude Code 在 bash 命令上卡住。

### OpenClaw 配置

配置文件位于 `~/.openclaw/openclaw.json`：

```json
{
  "skills": {
    "load": {
      "extraDirs": ["/path/to/project/skills"]
    }
  }
}
```

设置脚本会自动配置此项以包含项目的 `skills/` 目录。

---

## 🔧 故障排除

### 常见问题

**问题：技能未加载**
- 验证技能文件夹是否在正确的目录中（参见[快速开始](#快速开始)）
- 每个技能文件夹必须包含一个 `SKILL.md` 文件
- 复制技能后重启您的智能体/IDE
- 在 Cursor 中，检查设置 → 规则以确认技能已被发现

**问题：缺少 Python 依赖**
- 查看具体的 `SKILL.md` 文件以了解所需的包
- 安装依赖：`uv pip install package-name`

**问题：API 速率限制**
- 许多数据库都有速率限制。请查阅特定数据库的文档
- 考虑实施缓存或批量请求

**问题：认证错误**
- 某些服务需要 API 密钥。请查看 `SKILL.md` 以了解认证设置
- 验证您的凭据和权限

**问题：使用第三方代理时 Claude Code 卡住**
- 在 `.env` 中添加：`ANTHROPIC_SMALL_FAST_MODEL=${MODEL}`
- 这确保 BashTool 预检检查使用受支持的模型

**问题：过时的示例**
- 通过 GitHub Issues 报告问题
- 查看官方包文档以获取更新的语法

---

## ❓ 常见问题解答

### 一般问题

**问：这是免费使用的吗？**  
答：是的！此仓库采用 MIT 许可证。但是，每个单独的技能在其 `SKILL.md` 文件的 `license` 元数据字段中都有自己的许可证指定——请务必查看并遵守这些条款。

**问：我可以将此用于商业项目吗？**  
答：仓库本身采用 MIT 许可证，允许商业使用。但是，个别技能可能有不同的许可证——请检查每个技能 `SKILL.md` 文件中的 `license` 字段，以确保符合您的预期用途。

**问：所有技能都有相同的许可证吗？**  
答：不。每个技能在其 `SKILL.md` 文件的 `license` 元数据字段中都有自己的许可证指定。这些许可证可能与仓库的 MIT 许可证不同，用户有责任审查并遵守他们使用的每个单独技能的许可条款。

**问：我可以将此与其他 AI 模型一起使用吗？**  
答：这些技能遵循开放的 [Agent Skills](https://agentskills.io/) 标准，可与任何兼容的智能体一起使用，包括 Cursor、Claude Code 和 Codex。

### 安装与设置

**问：我需要安装所有 Python 包吗？**  
答：不需要！只需安装您需要的包。每个技能在其 `SKILL.md` 文件中指定了其要求。

**问：如果某个技能不起作用怎么办？**  
答：首先查看[故障排除](#故障排除)部分。如果问题仍然存在，请在 GitHub 上提交包含详细重现步骤的问题。

**问：技能可以离线工作吗？**  
答：数据库技能需要互联网访问来查询 API。包技能在安装 Python 依赖后可以离线工作。

### 贡献

**问：我可以贡献自己的技能吗？**  
答：当然可以！我们欢迎贡献。请参阅[贡献](#贡献)部分以获取指南和最佳实践。

**问：如何报告错误或建议功能？**  
答：在 GitHub 上创建一个问题，并提供清晰的描述。对于错误，请包括重现步骤以及预期行为与实际行为。

---

## 🤝 贡献

我们欢迎贡献以扩展和改进这个科学技能仓库！

### 贡献方式
- ✨ **添加新技能**：为其他科学包或数据库创建技能
- 📚 **改进现有技能**：增强文档、添加示例和工作流
- 🐛 **报告问题**：提交详细的错误报告和改进建议

### 贡献流程
1. Fork 仓库
2. 创建功能分支（`git checkout -b feature/amazing-skill`）
3. 遵循现有的目录结构和文档模式
4. 确保所有新技能都包含全面的 `SKILL.md` 文件
5. 彻底测试您的示例和工作流
6. 提交更改（`git commit -m 'Add amazing skill'`）
7. 推送到您的分支（`git push origin feature/amazing-skill`）
8. 提交拉取请求，并清晰描述您的更改

### 贡献指南
- ✅ 遵守 [Agent Skills 规范](https://agentskills.io/specification)
- ✅ 保持与现有技能文档格式的一致性
- ✅ 确保所有代码示例都经过测试且功能正常
- ✅ 在示例和工作流中遵循科学最佳实践
- ✅ 添加新功能时更新相关文档
- ✅ 在代码中提供清晰的注释和文档字符串
- ✅ 包含对官方文档的引用

### 认可
贡献者将在我们的社区中得到认可，并可能被特色展示在：
- 仓库贡献者列表
- 发布说明中的特别提及
- K-Dense 社区亮点

---

## 📚 资源

- [K-Dense Web](https://k-dense.ai) - 完整的 AI 合作科学家平台，拥有 200+ 技能
- [Agent Skills 标准](https://agentskills.io/) - 开放技能规范
- [科学技能文档](docs/scientific-skills.md) - 详细的技能描述
- [使用示例](docs/examples.md) - 全面的工作流示例
- [开源赞助商](docs/open-source-sponsors.md) - 我们依赖的项目
- [入门视频](https://youtu.be/ZxbnDaD_FVg) - 快速演练教程

---

## 💬 社区支持

- 🐛 **错误报告**：[GitHub Issues](https://github.com/xjtulyc/MedgeClaw/issues)
- 💡 **功能请求**：[提交功能请求](https://github.com/xjtulyc/MedgeClaw/issues/new)
- 💼 **企业支持**：联系 [K-Dense](https://www.medgeai.cn/) 获取商业支持

---

## 📄 许可证

本项目采用 **MIT 许可证**。

**版权所有 © 2026 K-Dense Inc.** ([medgeai.cn](https://www.medgeai.cn/))

### 关键点：
- ✅ 免费用于任何用途（商业和非商业）
- ✅ 开源 - 可自由修改、分发和使用
- ✅ 宽松 - 对复用的限制极少
- ⚠️ 无保修 - 按"原样"提供，不提供任何形式的保修

完整条款请参见 [LICENSE.md](LICENSE.md)。

### 单独技能许可证

⚠️ **重要提示**：每个技能在其 `SKILL.md` 文件的 `license` 元数据字段中都有自己的许可证指定。这些许可证可能与仓库的 MIT 许可证不同，并可能包含额外条款或限制。用户有责任审查并遵守他们使用的每个单独技能的许可条款。

---

## 📖 引用

如果您在研究或项目中使用 MedgeClaw，请按以下方式引用：

**BibTeX**：
```bibtex
@software{medge_claw_2026,
  author = {{MedgeAI Inc.}},
  title = {MedgeClaw Suite: A Comprehensive Collection of Scientific Tools with OpenClaw and ClaudeCode},
  year = {2026},
  url = {https://github.com/xjtulyc/MedgeClaw},
  note = {skills covering databases, packages, integrations, and analysis tools}
}
```

---

## ⭐ 支持开源社区

MedgeClaw 由全球 Dedicated 开发者和研究社区维护的 50+ 出色开源项目提供支持。像 Biopython、Scanpy、RDKit、scikit-learn、PyTorch Lightning 等项目构成了这些技能的基础。

如果您觉得此仓库有价值，请考虑支持使其成为可能的项目：

- ⭐ 在 GitHub 上为他们的仓库加星
- 💰 通过 GitHub Sponsors 或 NumFOCUS 赞助维护者
- 📝 在您的出版物中引用项目
- 💻 贡献代码、文档或错误报告

[查看要支持的项目完整列表](docs/open-source-sponsors.md)

---

*最后更新：2026 | 维护者：MedgeAI Inc.*