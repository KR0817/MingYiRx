# MingYiRx

## 0.14.2 local dashboard revision

Medication search now filters the trajectory and detailed lists consistently,
with a scope label and a clear action. Annual metric changes retain the selected
medication and show an unavailable state when its public data are absent.
The HTML builder includes only declared aggregate fields and rejects identifier
headers or malformed CSV rows. These checks do not replace source governance
or minimum-cell suppression. Node.js, when installed, runs the JavaScript
interaction regressions as part of the Python test suite.

This revision is a local review build. The public website remains at 0.14.1
until a separately verified deployment is performed.

MingYiRx 是一个本地运行、默认隐私安全的名老中医纵向处方分析项目。它把一次性论文脚本拆成可配置的数据入口和稳定的分析定义，用于描述：

- 不同记录标签表型的首次处方药味结构；
- 经过隐私阈值和患者重抽样稳定性筛选的首次处方药对与三药组合；
- 使用共享布局和预设阈值网格审计的稳定高频药味共现网络；
- 主网络中三病共享、两病共享和单病种药味/药对的成员模式及两两Jaccard；
- 同一患者相邻复诊处方的延续与加减；
- 患者等权的逐药加药与减药倾向；
- 单病种/合并病、性别和首诊年龄分层的公开临床复盘；
- 每名患者每年一次的年度处方构成，以及患者—年度等权的加减演变；
- 首诊、复诊加减和年度视图中经过独立隐私门槛、患者等权的最常记录克数；
- 加药、减药、记录剂量改变和处方修改负担；
- 不同疾病组的处方分布重叠；
- 患者内相邻处方与匹配的不同患者处方背景之间的差值；
- 患者不重叠的前后时期稳定性。

它不分析疗效、安全性、处方合理性、机制或诊断性能。

当前版本为 `0.16.0`：除既有纵向、组合和网络分析外，支持严格主队列之外的精确单病种/合并病临床表型、性别与首诊年龄分层、合并病与相应单病种的患者等权加减差，以及患者—年度处方构成和加减演变。年度页面使用折线图展示所选药味的年度覆盖率或患者等权加减频率，未公开年份断线且不补零。首诊、加味、减味、合并病对照和年度页面显示患者等权的最常记录克数、该值的患者数和占比；组内并列最高频值会全部标注。只接受明确记录为 `g` 的数值，单独执行公开门槛，不换算、不插补，也不输出推荐剂量。

本仓库的通用代码与合成示例采用 [MIT + NO CLAUDE License（MITNC-1.0）](LICENSE)，不附带患者数据或当前临床研究网页。历史网页演示不代表最新软件版本。

## 为什么不是直接整理原论文脚本

原脚本同时包含陶主任专属文件路径、疾病规则、期刊图表和投稿逻辑。直接公开会难以复用，也容易把敏感数据边界与分析代码混在一起。MingYiRx只保留可泛化的分析核心；论文、网络图和期刊打包属于下游模块。

## 快速开始

要求 Python 3.11 或更高版本，不需要第三方依赖或包安装。

```powershell
$env:PYTHONPATH = "$PWD\src"
python -m unittest discover -s tests -v
python -m mingyirx validate `
  --config configs\example.json `
  --input data\synthetic\prescriptions.csv
python -m mingyirx run `
  --config configs\example.json `
  --input data\synthetic\prescriptions.csv `
  --output outputs\demo
python -m mingyirx dashboard `
  --input-dir outputs\demo `
  --output outputs\demo\clinical_review.html
```

也可以直接运行封装好的演示脚本：

```powershell
powershell -ExecutionPolicy Bypass -File scripts\run_demo.ps1
```

`pyproject.toml` 允许在已有 `setuptools` 或可联网获取构建工具时执行 `python -m pip install -e .`，但这不是运行分析的前提。

## 接入一位新的名老中医数据

1. 将真实数据放在仓库之外，并保持原文件只读；多份文件分别使用一个 `--input`。
2. 复制 `configs/example.json`，填写新的 `project_id`、`dataset_id` 和 `cohort_version`。
3. 修改 `columns`，把本地源表字段映射到规范字段；普通表头使用名称，重复表头使用从0开始的列位置。
4. 用完整诊断历史定义 `groups` 的正则表达式；不要根据用药反推疾病。
5. 将 `synthetic_mode` 设为 `false`，真实研究的 `min_public_n` 保持至少10。
6. 先运行 `validate`，核对患者数、重叠组、未匹配患者、日期和剂量警告。
7. 多文件时明确选择 `append` 或 `max_multiplicity`，冻结配置和输入哈希后再运行 `run`。
8. 启用匹配参照时映射 `physician_id`；单医师历史数据缺少该列时，只有在来源已确认后才设置 `assume_single_physician=true`。
9. 预先填写 `early_end_year` 和包含该年份的升序 `temporal_cutpoints`；不要根据结果寻找“最佳”分界点。
10. 如有药师确认的药名字典，在 `item_normalization` 中记录版本、相对/绝对路径和SHA-256；真实数据无权威文件时保持显式的 `source-string` 模式。
11. 在 `combination_analysis` 中预设组合阶数和稳定性概率阈值；不要根据结果事后调整 `core_prevalence`。
12. 在 `network_analysis` 中预设主cosine阈值以及节点流行率/cosine敏感性网格；网络成员变化应与网络规模一起报告。
13. 跨病种比较只使用同一主阈值；“单病种成员”表示仅在该阈值下入选，不能写成该病专用或其他病种未使用。
14. 如需临床探索视图，配置 `clinical_phenotype_analysis`、一致的性别映射和不重叠年龄段；合并病来自完整诊断历史中的精确目标疾病组合，并单独排除配置的其他结缔组织病。
15. 展示克数前核对源单位：当前汇总只接受明确为 `g` 的可解析值；首诊每名患者一次，重复加减先在患者内取唯一众数。可解析患者总数和最高频精确克数的患者数均须达到 `min_public_n`；组内并列众数全部显示。

规范输入为一行一个处方药味，必需字段是：

```text
patient_id, visit_id, visit_date, diagnosis_text, item_name
```

可选字段是：

```text
dose, unit, physician_id, sex, birth_date
```

患者键只在内存中用于链接，不会写入公开结果。

重复表头、多文件重叠和逐文件溯源的完整约定见 [input-contract.md](docs/input-contract.md)。

陶庆文两份锁定的GB18030导出可使用 [tao_qingwen_gb18030.template.json](configs/tao_qingwen_gb18030.template.json)。模板只包含列位置、文件哈希、记录标签规则和饮片资格规则，不包含文件路径或患者数据。

## 输出

核心运行产生十八张科学汇总表、一个Markdown报告和一个运行清单。启用临床表型层时再增加九张公开汇总表：

- `cohort_summary.csv`
- `first_prescription_item_prevalence.csv`
- `frequent_item_combinations.csv`
- `network_nodes.csv`
- `network_edges.csv`
- `network_threshold_sensitivity.csv`
- `network_group_overlap.csv`
- `network_membership.csv`
- `longitudinal_summary.csv`
- `longitudinal_item_change_tendency.csv`
- `transition_mode_summary.csv`
- `cross_group_similarity.csv`
- `temporal_stability.csv`
- `temporal_cutpoint_sensitivity.csv`
- `matched_reference_summary.csv`
- `matched_reference_sensitivity.csv`
- `item_normalization_audit.csv`
- `dose_conflict_audit.csv`
- `clinical_phenotype_summary.csv`
- `clinical_first_prescription_item_prevalence.csv`
- `clinical_frequent_item_combinations.csv`
- `clinical_longitudinal_summary.csv`
- `clinical_item_change_tendency.csv`
- `clinical_item_change_comparison.csv`
- `clinical_year_summary.csv`
- `clinical_year_item_prevalence.csv`
- `clinical_year_item_change_tendency.csv`
- `report.md`
- `run_manifest.json`

`outputs/`、`work/` 和真实数据目录默认被Git忽略。

## 本地临床复盘界面

`dashboard` 命令把已经通过隐私扫描的公开汇总CSV打包为一个自包含HTML，不启动服务器，也不读取原始处方、患者键或 `run_manifest.json`。用浏览器打开生成的 `clinical_review.html` 后，可以：

- 切换记录标签病种，查看首次处方常用药味；
- 查看单病种与合并病表型、公开性别/年龄构成及一维分层；
- 按药味切换年度常用、年度加药和年度减药折线轨迹；缺失年份断线且不补零；
- 输入诊断、性别和年龄，在本地检索总体、性别和年龄的一维历史处方参照；
- 查看首诊、加减、组合构成药味和年度轨迹中达到独立公开门槛、患者等权的最常记录克数；
- 搜索药味或组合，并筛选药对、三药组合和显示数量；
- 对照首诊处方骨架，查看复诊中常见的逐药加药与减药方向；
- 展开计算依据，核对患者数、相邻复诊数、公开阈值后的分母和解释限制。

页面用于医师回顾自己的历史群体处方模式。诊断、性别和年龄输入只存在于当前浏览器页面，用来检索已经公开的聚合分层；不保存、不传输，也不会把性别与年龄合成未经估计的联合模型。页面显示的是对应群体的历史记录克数，不生成个体处方、推荐剂量、禁忌或疗效建议。某一药味的“常加”或“常减”只表示在本数据集复诊患者中的记录频率，不能直接用于当前患者。

网络图是可选下游步骤，只读取已通过隐私扫描的汇总CSV。当前机器使用独立的CNSPlots环境：

```powershell
& 'C:\Users\glah1\.codex\tools\cnsplots\.venv\Scripts\python.exe' `
  scripts\plot_networks.py `
  --input-dir outputs\demo `
  --output-dir outputs\demo\figures `
  --groups ra sjd as
```

脚本生成三套紧凑PNG预览和可编辑SVG：三病种网络使用相同视觉编码和固定随机种子的独立布局，阈值热图显示具体边集合相对主分析的Jaccard，跨病种图则直接展示共享层级计数和节点/药对两两Jaccard。不同网络面板中的坐标位置不作跨病种解释。

## 论文分析的推荐顺序

1. 队列流程、缺失和记录质量。
2. 患者等权的首次处方药味结构。
3. 患者内相邻处方变化。
4. 患者等权的逐药加药/减药倾向。
5. 同医师不同患者背景参考及患者级bootstrap区间。
6. 患者不重叠的主时期比较和预设切点压力测试。
7. 用预设支持度和精确重抽样概率筛选稳定药对/三药组合。
8. 用预设节点/cosine阈值网格审计网络成员稳定性，并保持探索性解释。
9. 在同一主阈值下比较节点与药对成员重叠，区分共享药味与重新组合形成的病种差异。

具体边界见 [analysis-contract.md](docs/analysis-contract.md)，从公开汇总结果到论文段落/图表/代码证据的对应关系见 [data-to-paper-workflow.md](docs/data-to-paper-workflow.md)，原陶庆文研究到通用模块的映射见 [migration-map.md](docs/migration-map.md)。

## 自动验证

`.github/workflows/ci.yml` 在GitHub的push和pull request上使用Python 3.11与3.14运行编译、全部单元测试、只读验证和合成数据端到端分析。CI不安装绘图依赖，不读取真实数据、本地私有路径或任何凭据；真实分析仍只能在受控本地环境运行。

## Git发布边界

可以提交：代码、配置模板、合成数据、测试、分析契约和非敏感文档。

禁止提交：真实临床CSV/Excel、患者或就诊键、HMAC密钥、患者级中间表、精确日期、包含低频单元格的结果、伦理文件原件和任何凭据。

## Local research workbench 0.15.0

The local dashboard now supports single-item comparisons across the current public
stratum, separately selected strict-cohort matched analyses and co-occurrence
neighborhoods, quality and version review, and CSV/JSON export. See
[the implementation contract](docs/dashboard-research-0.15.0.md). Source artifact
hashes are checked when a run manifest is available; missing provenance is explicit.
The new local version has not been deployed to the public site.

The local 0.15.1 dashboard also exports standalone annual and primary-network SVGs,
including public provenance and interpretation context. This version remains local.
## Fixed-margin network background

`python scripts/run_network_null.py --baseline outputs/tao_user_final_b_20260909 --output outputs/network-null-new --thin-sweeps 10`

This optional secondary analysis preserves prescription sizes and item frequencies,
tests the complete primary-node pair family before disclosure, and emits separate
Monte Carlo diagnostics. It does not replace the descriptive graph. Read
[the analysis contract](docs/network-null-20260909.md) before interpreting the
exploratory p/q values. Output directories must be new; real inputs remain local.

## Terminology review commands

Prepare a pending vocabulary ledger from hash-verified public aggregates, then
compile only explicitly approved entries using the existing dictionary loader:

```powershell
python -m mingyirx dictionary-prepare --input-dir outputs/tao_preflight --output outputs/terminology-review
python -m mingyirx dictionary-compile --review outputs/terminology-review/terminology_review.csv --version reviewed-v1 --output outputs/reviewed-dictionary
```

The second command refuses an entirely pending ledger. Neither command applies a
dictionary or overwrites an existing output directory. The draft covers disclosed
first-prescription vocabulary only. See [the terminology contract](docs/terminology-review.md)
for review metadata, merge constraints and required baseline comparisons.


## Public release and installation

This revision uses the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE).
Earlier MIT releases retain their terms. Python 3.11 or newer is required.
The core has no third-party runtime dependencies. Install with `pip install .`;
workbook import additionally requires `pip install ".[excel]"`.

```sh
python -m mingyirx validate --config configs/example.json --input data/synthetic/prescriptions.csv
python -m mingyirx run --config configs/example.json --input data/synthetic/prescriptions.csv --output outputs/demo
python -m mingyirx dashboard --input-dir outputs/demo --output outputs/demo.html
python -m unittest discover -s tests -v
```

The included fixture is synthetic, not patient data. To compare two reviewed
aggregate exports in one interface without merging patients:

```sh
python -m mingyirx dashboard-sources --primary outputs/first.html --supplement outputs/second.html --output outputs/sources.html
```

All dynamic panels switch together. This is source selection, not patient linkage
or statistical pooling. The legacy `inpatient_import` module name does not establish
an inpatient setting: callers must provide a verified input hash and explicit
source metadata. Context loaders use a private `work/source_contexts.json` manifest
or an explicitly supplied path; no personal-machine path is required by the library.

See [CHANGELOG.md](CHANGELOG.md) and [SECURITY.md](SECURITY.md). The license covers
software, not clinical records, third-party articles, or private study outputs.
