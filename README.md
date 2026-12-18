# Ye1 医学文献精读与汇报

[`0.1.0`](skills/ye1-medical-literature-reading/SKILL.md) · [`CC BY-NC 4.0`](LICENSING.md) · [源码](#source) · [更新](#changelog) · [反馈](https://github.com/Nzjye1/ye1-medical-literature-reading/issues)

从论文 PDF、可读网页、DOI、PMID 或已有文献清单开始，解读研究设计和关键图表，对比多篇研究，并将核实过的内容整理成中文精读报告、可编辑 PPT 或逐页播放的 HTML。

[**安装**](#install) · [图表解读](#figures) · [汇报格式](#slides) · [相关 Skill](#related)

## 阅读深度

| 任务 | 主要内容 |
| --- | --- |
| 快速概览 | 交代研究问题、方法、关键发现和有依据的亮点。仅取得摘要时，标为摘要解读。 |
| 全文精读 | 沿着研究设计、主要结果与作者结论，解释关键图表、具体优势、局限和证据能支持的范围。 |
| 指定段落或图表 | 直接定位到章节、图号、表号或可核实的 PDF 页码，解释指定内容与全文结论的关系。 |
| 多篇论文比较 | 先逐篇核对，再按可比的人群、设计、结局和时间制作对照表，说明结论相同或分歧的依据。 |

<a name="figures"></a>

## 从图表回到原文

1. **确认出处**　核对题名、作者、期刊、年份与 DOI 或 PMID，区分正文、补充材料和不同版本。可查询时核对相关更正或撤稿信息。
2. **读出比较关系**　解释各组、横纵轴、图例、单位、时间点、分母与误差标记，保留理解图表需要的脚注和比例尺。
3. **核对关键数字**　将图表与正文对应段落对照，把实测结果、作者解释和本次解读分开。主要结局和探索性发现分别说明。
4. **标明证据边界**　图表缺失、扫描件模糊或只读到部分正文时，明确哪些细节仍无法核实。仅凭摘要不能补出图中数值和页码。

多篇比较还会识别同一研究的不同报告、原试验与综述之间的重叠。研究对象或结局定义无法对齐时，分别呈现各自结果，避免合计重复样本。

<a name="slides"></a>

## 报告和汇报文件

| 形式 | 可交付内容 |
| --- | --- |
| 对话与 PDF | 默认直接呈现解读。需要独立报告且具备 PDF 工具时，导出中文文档并逐页核对字体、图表和分页。 |
| PowerPoint | 生成 `.pptx`。文字、形状和表格尽量使用原生可编辑元素。论文原图可作为独立图片移动，图内曲线仍属于图片。 |
| HTML | 生成浏览器可逐页播放的幻灯片，配套 [HTML 生成脚本](skills/ye1-medical-literature-reading/scripts/build_html.py) 与 [输入说明](skills/ye1-medical-literature-reading/references/html-input.md)。 |

PPT 和 HTML 均按汇报时长组织内容，逐页附出处和讲者备注。已有模板可在工具支持范围内沿用。科研图采用获准使用的原图或局部裁图，保留理解结果所需的标注。详见 [汇报制作与检查](skills/ye1-medical-literature-reading/references/presentation.md)。

### 离线播放与打印

[网页幻灯片工具](skills/ye1-medical-literature-reading/scripts/build_html.py) 将幻灯片内容和可用的本地 PNG、JPEG、WebP 图件打包进独立 HTML。播放时无需外部字体、脚本或图片服务。

| 操作 | 键盘 |
| --- | --- |
| 翻页 | 方向键或空格 |
| 显示或隐藏当前页的讲者备注 | `N` |
| 跳到首页或末页 | `Home` 或 `End` |
| 请求浏览器全屏 | `F` |

打印时逐页输出，讲者备注默认隐藏。PPT 则保留 PowerPoint 的备注区和可编辑元素。

<a name="install"></a>

## 安装

### 方式一 · 执行命令

```bash
npx skills add Nzjye1/ye1-medical-literature-reading
```

### 方式二 · 直接交给 Agent

```text
请安装这个 Skill https://github.com/Nzjye1/ye1-medical-literature-reading
```

命令行需要 [Node.js 22.20.0 或更高版本](https://github.com/vercel-labs/skills#readme)。交给 Agent 时，需要它能访问 GitHub 并导入 Skill。[指定 Agent](https://github.com/Nzjye1/ye1-clinical-article-assistant#agents) · [检查与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#manage)

<details>
<summary>手动导入</summary>

[下载通用 ZIP](https://raw.githubusercontent.com/Nzjye1/ye1-medical-literature-reading/main/downloads/ye1-medical-literature-reading-skill.zip)，解压后导入完整的 `ye1-medical-literature-reading` 文件夹。

</details>

## 运行与续读

可以直接处理手头论文，也可 [接续文献库或 Zotero](skills/ye1-medical-literature-reading/references/integration.md)。标识符需要联网解析，全文读取取决于访问权限。扫描识别、PDF 和 PPT 导出依赖 Agent 可用工具，随附脚本优先使用 Python 3.13 或兼容环境。

明确设为长期习惯的阅读形式、汇报格式和时长可按 [偏好设置](skills/ye1-medical-literature-reading/references/preferences.md) 留在本机。偏好文件不保存论文、账号或患者资料。

<a name="related"></a>

## 相关 Skill

| 项目 | 可接续的工作 |
| --- | --- |
| [Ye1 医学文献调研](https://github.com/Nzjye1/ye1-medical-literature-research) | 补找全文、核对版本或扩大检索范围。 |
| [Ye1 医学论文图形摘要](https://github.com/Nzjye1/ye1-graphical-abstract) | 把一篇论文的主要比较和关键面板组织成图形摘要。 |
| [Ye1 医学论文写作](https://github.com/Nzjye1/ye1-paper-writing) | 将已核实的文献结论和出处用于引言或讨论。 |

[临床文章助手 · 全部 15 项](https://github.com/Nzjye1/ye1-clinical-article-assistant#tools) · [安装与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#install)

<a name="source"></a>

## 仓库目录

[指引与工具](https://github.com/Nzjye1/ye1-medical-literature-reading/tree/main/skills/ye1-medical-literature-reading)位于 `skills/ye1-medical-literature-reading/`。

- [`SKILL.md`](skills/ye1-medical-literature-reading/SKILL.md)　精读、对比和制作汇报的选择规则。
- [`references/reading.md`](skills/ye1-medical-literature-reading/references/reading.md)　核对论文、图表与多篇研究的可比性。
- [`scripts/build_html.py`](skills/ye1-medical-literature-reading/scripts/build_html.py)　生成可离线播放的网页幻灯片。
- [`scripts/preferences.py`](skills/ye1-medical-literature-reading/scripts/preferences.py)　在本机读取和保存已明确的阅读及汇报偏好。

<a name="changelog"></a>

## 更新记录

- [2026-11-11](https://github.com/Nzjye1/ye1-medical-literature-reading/commit/54ce6cb14275a5b7903ffe341a36ebb0ba020860)　为 SkillHub 导入保留完整的许可文本。
- [2026-11-05](https://github.com/Nzjye1/ye1-medical-literature-reading/commit/2f33f661a2c9c5334dd9d4653607a52e243c7c63)　发布临床文章系列的独立 Skill。

[查看完整提交记录](https://github.com/Nzjye1/ye1-medical-literature-reading/commits/main/)

## 许可

Ye1 有权授权的自有内容采用 [CC BY-NC 4.0](LICENSE)（署名、非商业性使用）。第三方材料保留原许可，历史 MIT 授权继续有效。详见[许可说明](LICENSING.md)。

反馈请附系统、Agent、版本和脱敏后的问题描述。请勿提交患者记录、未公开稿件、账号信息或原始日志。

[查看仓库](https://github.com/Nzjye1/ye1-medical-literature-reading/tree/main) · [浏览 Issues](https://github.com/Nzjye1/ye1-medical-literature-reading/issues) · [报告问题或建议功能](https://github.com/Nzjye1/ye1-medical-literature-reading/issues/new) · [Ye1 主页](https://github.com/Nzjye1/Nzjye1)
