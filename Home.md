Welcome to the MedgeClaw wiki!

# MedgeClaw Project Wiki

## 📖 Project Overview

**MedgeClaw** is a powerful biomedical research automation platform that integrates K-Dense Scientific Skills (147+ scientific skills) with the OpenClaw workflow engine. This project transforms AI agents into professional biomedical research assistants capable of executing complex multi-step scientific workflows.

### Core Features
- 🔬 **147+ Scientific Skills**: Covering bioinformatics, drug discovery, clinical research, multi-omics analysis, and financial/SEC research
- 🤖 **AI-Powered**: Integrated with Claude Code and OpenClaw for intelligent research automation
- 🐳 **Containerized Environment**: Docker-based analysis environment with RStudio Server and JupyterLab
- 📊 **Complete Toolchain**: End-to-end support from data processing to visualization and report generation

---

## 🚀 Quick Start

### System Requirements
- **Node.js**: Version 22+
- **Docker**: Installed and running
- **Operating System**: macOS, Linux, or Windows (WSL2)
- **Python**: 3.9+ (3.12+ recommended)
- **uv**: Python package manager

### Installation Steps

#### 1. Clone the Repository
```bash
git clone <repository-url>
cd <project-directory>
```

#### 2. Run the Setup Script
```bash
bash setup.sh
```

The setup script automatically performs the following operations:
- ✅ Checks and configures Node.js and Docker dependencies
- ✅ Configures npm global installation permissions (no sudo required)
- ✅ Creates `.env` configuration file from template (requires manual API key entry)
- ✅ Initializes K-Dense Scientific Skills git submodule
- ✅ Installs OpenClaw and Claude Code globally
- ✅ Configures Claude Code model provider settings
- ✅ Builds Docker analysis environment (may take 10-20 minutes)
- ✅ Configures OpenClaw workspace with biomed-dispatch skill

#### 3. Configure API Keys
After the first run of `setup.sh`, a `.env` file is created from the template. You must edit it to fill in necessary API keys:
```bash
nano .env
```

Required fields include:
- `ANTHROPIC_API_KEY`: Your Anthropic API key
- `ANTHROPIC_BASE_URL`: API base URL (default: https://api.anthropic.com)
- `MODEL`: Model name to use (e.g., claude-sonnet-4-20240514)
- `RSTUDIO_PASSWORD`: Password for RStudio Server
- `JUPYTER_TOKEN`: Access token for JupyterLab

**Important**: If using a third-party API proxy, also set:
- `ANTHROPIC_SMALL_FAST_MODEL`: Set to your model name to prevent Claude Code from hanging on bash commands

After configuring, re-run the setup:
```bash
bash setup.sh
```

#### 4. Start Services
```bash
# Reload shell configuration
source ~/.bashrc

# Start Docker analysis environment
docker compose up -d
# Or use: docker-compose up -d (for older Docker installations)

# Start OpenClaw onboarding
openclaw onboard
```

---

## 🌐 Accessing Services

After installation, access the following services:

| Service | URL | Credentials |
|---------|-----|-------------|
| **RStudio Server** | http://localhost:8787 | User: `rstudio`, Password: `$RSTUDIO_PASSWORD` |
| **JupyterLab** | http://localhost:8888 | Token: `$JUPYTER_TOKEN` |

---

## 📁 Directory Structure

```
project-root/
├── data/                 # Place input data files here
├── outputs/              # Analysis output results
├── skills/               # Custom skills directory
│   └── biomed-dispatch/  # Biomedical dispatch skill
├── scientific-skills/    # K-Dense Scientific Skills library (git submodule)
├── setup.sh              # Installation and configuration script
├── README.md             # Project documentation
├── .env                  # Environment variables (created from .env.template)
└── .env.template         # Environment variable template
```

---

## 🔬 Available Skill Categories

The project integrates 147+ scientific skills organized into the following categories:

### Bioinformatics & Genomics (16+ skills)
- **Sequence Analysis**: BioPython, pysam, scikit-bio, BioServices
- **Single-Cell Analysis**: Scanpy, AnnData, scvi-tools, Arboreto, Cellxgene Census
- **Genomic Tools**: gget, geniml, gtars, deepTools, FlowIO, Zarr, TileDB-VCF
- **Phylogenetics**: ETE Toolkit

### Cheminformatics & Drug Discovery (11+ skills)
- **Molecular Manipulation**: RDKit, Datamol, Molfeat
- **Deep Learning**: DeepChem, TorchDrug
- **Docking & Screening**: DiffDock
- **Cloud Quantum Chemistry**: Rowan (pKa, docking, cofolding)
- **Drug-likeness**: MedChem
- **Benchmarks**: PyTDC

### Proteomics & Mass Spectrometry (2 skills)
- **Spectral Processing**: matchms, pyOpenMS

### Clinical Research & Precision Medicine (12+ skills)
- **Clinical Databases**: ClinicalTrials.gov, ClinVar, ClinPGx, COSMIC, FDA Databases
- **Healthcare AI**: PyHealth, NeuroKit2, Clinical Decision Support
- **Clinical Documentation**: Clinical Reports, Treatment Plans
- **Variant Analysis**: Ensembl, NCBI Gene

### Medical Imaging & Digital Pathology (3 skills)
- **DICOM Processing**: pydicom
- **Whole Slide Imaging**: histolab, PathML

### Neuroscience & Electrophysiology (1 skill)
- **Neural Recordings**: Neuropixels-Analysis

### Machine Learning & AI (15+ skills)
- **Deep Learning**: PyTorch Lightning, Transformers, Stable Baselines3, PufferLib
- **Classical ML**: scikit-learn, scikit-survival, SHAP
- **Time Series**: aeon
- **Bayesian Methods**: PyMC
- **Optimization**: PyMOO
- **Graph ML**: Torch Geometric
- **Dimensionality Reduction**: UMAP-learn
- **Statistical Modeling**: statsmodels

### Materials Science, Chemistry & Physics (7 skills)
- **Materials**: Pymatgen
- **Metabolic Modeling**: COBRApy
- **Astronomy**: Astropy
- **Quantum Computing**: Cirq, PennyLane, Qiskit, QuTiP

### Engineering & Simulation (4 skills)
- **Numerical Computing**: MATLAB/Octave
- **Computational Fluid Dynamics**: FluidSim
- **Discrete-Event Simulation**: SimPy
- **Data Processing**: Dask, Polars, Vaex

### Data Analysis & Visualization (14+ skills)
- **Visualization**: Matplotlib, Seaborn, Plotly, Scientific Visualization
- **Geospatial Analysis**: GeoPandas
- **Network Analysis**: NetworkX
- **Symbolic Math**: SymPy
- **Document Processing**: Document Skills (PDF, DOCX, PPTX, XLSX)
- **Data Access**: Data Commons
- **Exploratory Data Analysis**: EDA workflows
- **Statistical Analysis**: Statistical Analysis workflows

### Laboratory Automation (3 skills)
- **Liquid Handling**: PyLabRobot
- **Protocol Management**: Protocols.io
- **LIMS Integration**: Benchling, LabArchives

### Multi-omics & Systems Biology (5+ skills)
- **Pathway Analysis**: KEGG, Reactome, STRING
- **Multi-omics Integration**: Denario, HypoGeniC
- **Data Management**: LaminDB

### Protein Engineering & Design (2 skills)
- **Protein Language Models**: ESM
- **Cloud Laboratory Platform**: Adaptyv

### Scientific Communication (20+ skills)
- **Literature Search**: OpenAlex, PubMed, bioRxiv, Literature Review
- **Web Search**: Perplexity Search
- **Scientific Writing**: Scientific Writing, Peer Review
- **Document Processing**: XLSX, MarkItDown, Document Skills
- **Publishing**: Paper-2-Web, Venue Templates
- **Presentations**: Scientific Slides, LaTeX Posters, PPTX Posters
- **Diagrams**: Scientific Schematics
- **Citations**: Citation Management
- **Illustration**: Generate Image (FLUX.2 Pro, Gemini 3 Pro)

### Scientific Databases (28+ skills)
- **Protein**: UniProt, PDB, AlphaFold DB
- **Chemical**: PubChem, ChEMBL, DrugBank, ZINC, HMDB
- **Genomic**: Ensembl, NCBI Gene, GEO, ENA, GWAS Catalog
- **Literature**: bioRxiv (preprints)
- **Clinical**: ClinVar, COSMIC, ClinicalTrials.gov, ClinPGx, FDA Databases
- **Pathways**: KEGG, Reactome, STRING
- **Targets**: Open Targets
- **Metabolomics**: Metabolomics Workbench
- **Enzymes**: BRENDA
- **Patents**: USPTO

### Infrastructure & Platforms (6+ skills)
- **Cloud Compute**: Modal
- **Genomics Platforms**: DNAnexus, LatchBio
- **Microscopy**: OMERO
- **Automation**: Opentrons
- **Resource Detection**: Get Available Resources

### Research Methodology & Planning (8+ skills)
- **Ideation**: Scientific Brainstorming, Hypothesis Generation
- **Critical Analysis**: Scientific Critical Thinking, Scholar Evaluation
- **Funding**: Research Grants
- **Discovery**: Research Lookup
- **Market Analysis**: Market Research Reports

### Regulatory & Standards (1 skill)
- **Medical Device Standards**: ISO 13485 Certification

### Financial & SEC Research (4 skills) ⭐ *New*
- **SEC Filings**: edgartools (10-K, 10-Q, 8-K, 13F, Form 4, XBRL, insider trading, institutional holdings)
- **U.S. Fiscal Data**: usfiscaldata (national debt, Treasury statements, auctions, interest rates)
- **Hedge Fund Monitoring**: hedgefundmonitor (OFR Hedge Fund Monitor API)
- **Global Market Data**: alpha-vantage (stocks, options, forex, crypto, commodities, technical indicators)

---

## 💡 Usage Examples

### Drug Discovery Workflow
**Goal**: Find novel EGFR inhibitors for lung cancer treatment

**Prompt**:
```
Use available skills you have access to whenever possible. Query ChEMBL for EGFR 
inhibitors (IC50 < 50nM), analyze structure-activity relationships with RDKit, 
generate improved analogs with datamol, perform virtual screening with DiffDock 
against AlphaFold EGFR structure, search PubMed for resistance mechanisms, check 
COSMIC for mutations, and create visualizations and a comprehensive report.
```

**Skills Used**: ChEMBL, RDKit, datamol, DiffDock, AlphaFold DB, PubMed, COSMIC, scientific visualization

---

### Single-Cell RNA-seq Analysis
**Goal**: Comprehensive analysis of 10X Genomics data with public data integration

**Prompt**:
```
Use available skills you have access to whenever possible. Load 10X dataset with 
Scanpy, perform QC and doublet removal, integrate with Cellxgene Census data, 
identify cell types using NCBI Gene markers, run differential expression with 
PyDESeq2, infer gene regulatory networks with Arboreto, enrich pathways via 
Reactome/KEGG, and identify therapeutic targets with Open Targets.
```

**Skills Used**: Scanpy, Cellxgene Census, NCBI Gene, PyDESeq2, Arboreto, Reactome, KEGG, Open Targets

---

### Clinical Variant Interpretation
**Goal**: Analyze VCF file for hereditary cancer risk assessment

**Prompt**:
```
Use available skills you have access to whenever possible. Parse VCF with pysam, 
annotate variants with Ensembl VEP, query ClinVar for pathogenicity, check COSMIC 
for cancer mutations, retrieve gene info from NCBI Gene, analyze protein impact 
with UniProt, search PubMed for case reports, check ClinPGx for pharmacogenomics, 
generate clinical report with document processing tools, and find matching trials 
on ClinicalTrials.gov.
```

**Skills Used**: pysam, Ensembl, ClinVar, COSMIC, NCBI Gene, UniProt, PubMed, ClinPGx, Document Skills, ClinicalTrials.gov

---

### Multi-Omics Biomarker Discovery
**Goal**: Integrate RNA-seq, proteomics, and metabolomics to predict patient outcomes

**Prompt**:
```
Use available skills you have access to whenever possible. Analyze RNA-seq with 
PyDESeq2, process mass spec with pyOpenMS, integrate metabolites from 
HMDB/Metabolomics Workbench, map proteins to pathways (UniProt/KEGG), find 
interactions via STRING, correlate omics layers with statsmodels, build predictive 
model with scikit-learn, and search ClinicalTrials.gov for relevant trials.
```

**Skills Used**: PyDESeq2, pyOpenMS, HMDB, Metabolomics Workbench, UniProt, KEGG, STRING, statsmodels, scikit-learn, ClinicalTrials.gov

---

### Virtual Screening Campaign
**Goal**: Discover allosteric modulators for protein-protein interactions

**Prompt**:
```
Use available skills you have access to whenever possible. Retrieve AlphaFold 
structures, identify interaction interface with BioPython, search ZINC for 
allosteric candidates (MW 300-500, logP 2-4), filter with RDKit, dock with 
DiffDock, rank with DeepChem, check PubChem suppliers, search USPTO patents, 
and optimize leads with MedChem/molfeat.
```

**Skills Used**: AlphaFold DB, BioPython, ZINC, RDKit, DiffDock, DeepChem, PubChem, USPTO, MedChem, molfeat

---

## ⚙️ Configuration

### Environment Variables (.env)

```bash
# Anthropic API Configuration
ANTHROPIC_API_KEY=your_api_key_here
ANTHROPIC_BASE_URL=https://api.anthropic.com
MODEL=claude-sonnet-4-20240514

# Optional: Third-party proxy configuration
ANTHROPIC_SMALL_FAST_MODEL=claude-3-haiku-20240307

# Service Authentication
RSTUDIO_PASSWORD=your_secure_password
JUPYTER_TOKEN=your_secure_token
```

### Claude Code Configuration

The setup script automatically creates configuration in `~/.claude/settings.json`:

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

**Note**: If using a third-party API proxy, ensure `ANTHROPIC_SMALL_FAST_MODEL` is set to prevent Claude Code from hanging on bash commands.

### OpenClaw Configuration

Configuration file located at `~/.openclaw/openclaw.json`:

```json
{
  "skills": {
    "load": {
      "extraDirs": ["/path/to/project/skills"]
    }
  }
}
```

The setup script automatically configures this to include the project's `skills/` directory.

---

## 🔧 Troubleshooting

### Common Issues

**Problem: Skills not loading**
- Verify skill folders are in the correct directory (see [Getting Started](#quick-start))
- Each skill folder must contain a `SKILL.md` file
- Restart your agent/IDE after copying skills
- In Cursor, check Settings → Rules to confirm skills are discovered

**Problem: Missing Python dependencies**
- Check the specific `SKILL.md` file for required packages
- Install dependencies: `uv pip install package-name`

**Problem: API rate limits**
- Many databases have rate limits. Review the specific database documentation
- Consider implementing caching or batch requests

**Problem: Authentication errors**
- Some services require API keys. Check the `SKILL.md` for authentication setup
- Verify your credentials and permissions

**Problem: Claude Code hangs when using third-party proxy**
- Add to `.env`: `ANTHROPIC_SMALL_FAST_MODEL=${MODEL}`
- This ensures BashTool pre-flight check uses a supported model

**Problem: Outdated examples**
- Report the issue via GitHub Issues
- Check the official package documentation for updated syntax

---

## ❓ FAQ

### General Questions

**Q: Is this free to use?**  
A: Yes! This repository is MIT licensed. However, each individual skill has its own license specified in the `license` metadata field within its `SKILL.md` file—be sure to review and comply with those terms.

**Q: Can I use this for commercial projects?**  
A: The repository itself is MIT licensed, which allows commercial use. However, individual skills may have different licenses—check the `license` field in each skill's `SKILL.md` file to ensure compliance with your intended use.

**Q: Do all skills have the same license?**  
A: No. Each skill has its own license specified in the `license` metadata field within its `SKILL.md` file. These licenses may differ from the repository's MIT License. Users are responsible for reviewing and adhering to the license terms of each individual skill they use.

**Q: Can I use this with other AI models?**  
A: The skills follow the open [Agent Skills](https://agentskills.io/) standard and work with any compatible agent, including Cursor, Claude Code, and Codex.

### Installation & Setup

**Q: Do I need all the Python packages installed?**  
A: No! Only install the packages you need. Each skill specifies its requirements in its `SKILL.md` file.

**Q: What if a skill doesn't work?**  
A: First check the [Troubleshooting](#troubleshooting) section. If the issue persists, file an issue on GitHub with detailed reproduction steps.

**Q: Do the skills work offline?**  
A: Database skills require internet access to query APIs. Package skills work offline once Python dependencies are installed.

### Contributing

**Q: Can I contribute my own skills?**  
A: Absolutely! We welcome contributions. See the [Contributing](#contributing) section for guidelines and best practices.

**Q: How do I report bugs or suggest features?**  
A: Open an issue on GitHub with a clear description. For bugs, include reproduction steps and expected vs actual behavior.

---

## 🤝 Contributing

We welcome contributions to expand and improve this scientific skills repository!

### Ways to Contribute
- ✨ **Add New Skills**: Create skills for additional scientific packages or databases
- 📚 **Improve Existing Skills**: Enhance documentation, add examples and workflows
- 🐛 **Report Issues**: Submit detailed bug reports and improvement suggestions

### Contribution Process
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-skill`)
3. Follow the existing directory structure and documentation patterns
4. Ensure all new skills include comprehensive `SKILL.md` files
5. Test your examples and workflows thoroughly
6. Commit your changes (`git commit -m 'Add amazing skill'`)
7. Push to your branch (`git push origin feature/amazing-skill`)
8. Submit a pull request with a clear description of your changes

### Contribution Guidelines
- ✅ Adhere to the [Agent Skills Specification](https://agentskills.io/specification)
- ✅ Maintain consistency with existing skill documentation format
- ✅ Ensure all code examples are tested and functional
- ✅ Follow scientific best practices in examples and workflows
- ✅ Update relevant documentation when adding new capabilities
- ✅ Provide clear comments and docstrings in code
- ✅ Include references to official documentation

### Recognition
Contributors are recognized in our community and may be featured in:
- Repository contributors list
- Special mentions in release notes
- K-Dense community highlights

---

## 📚 Resources

- [K-Dense Web](https://k-dense.ai) - Complete AI co-scientist platform with 200+ skills
- [Agent Skills Standard](https://agentskills.io/) - Open skills specification
- [Scientific Skills Documentation](docs/scientific-skills.md) - Detailed skill descriptions
- [Usage Examples](docs/examples.md) - Comprehensive workflow examples
- [Open Source Sponsors](docs/open-source-sponsors.md) - Projects we depend on
- [Getting Started Video](https://youtu.be/ZxbnDaD_FVg) - Quick walkthrough tutorial

---

## 💬 Community Support

- 🐛 **Bug Reports**: [GitHub Issues](https://github.com/K-Dense-AI/claude-scientific-skills/issues)
- 💡 **Feature Requests**: [Submit a feature request](https://github.com/K-Dense-AI/claude-scientific-skills/issues/new)
- 🌐 **Slack Community**: [Join our Slack](https://join.slack.com/t/k-densecommunity/shared_invite/zt-3iajtyls1-EwmkwIZk0g_o74311Tkf5g)
- 💼 **Enterprise Support**: Contact [K-Dense](https://k-dense.ai/) for commercial support

---

## 📄 License

This project is licensed under the **MIT License**.

**Copyright © 2026 K-Dense Inc.** ([k-dense.ai](https://k-dense.ai/))

### Key Points:
- ✅ Free for any use (commercial and noncommercial)
- ✅ Open source - modify, distribute, and use freely
- ✅ Permissive - minimal restrictions on reuse
- ⚠️ No warranty - provided "as is" without warranty of any kind

See [LICENSE.md](LICENSE.md) for full terms.

### Individual Skill Licenses

⚠️ **Important**: Each skill has its own license specified in the `license` metadata field within its `SKILL.md` file. These licenses may differ from the repository's MIT License and may include additional terms or restrictions. Users are responsible for reviewing and adhering to the license terms of each individual skill they use.

---

## 📖 Citation

If you use MedgeClaw in your research or project, please cite it as:

**BibTeX**:
```bibtex
@software{medge_claw_2026,
  author = {{MedgeAI Inc.}},
  title = {MedgeClaw Suite: A Comprehensive Collection of Scientific Tools with OpenClaw and ClaudeCode},
  year = {2026},
  url = {https://github.com/xjtulyc/MedgeClaw},
  note = {skills covering databases, packages, integrations, and analysis tools}
}
```

**APA**:
```
K-Dense Inc. (2026). Claude Scientific Skills: A comprehensive collection of 
scientific tools for Claude AI [Computer software]. 
https://github.com/K-Dense-AI/claude-scientific-skills
```

---

## ⭐ Support the Open Source Community

MedgeClaw is powered by 50+ incredible open source projects maintained by dedicated developers and research communities worldwide. Projects like Biopython, Scanpy, RDKit, scikit-learn, PyTorch Lightning, and many others form the foundation of these skills.

If you find value in this repository, please consider supporting the projects that make it possible:

- ⭐ Star their repositories on GitHub
- 💰 Sponsor maintainers via GitHub Sponsors or NumFOCUS
- 📝 Cite projects in your publications
- 💻 Contribute code, docs, or bug reports

[View the full list of projects to support](docs/open-source-sponsors.md)

---

*Last Updated: 2026 | Maintained by: K-Dense Inc.*