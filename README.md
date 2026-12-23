# 硬件工程仓库（嘉立创 EDA `.eprj3` 框架）

本仓库基于 **嘉立创 EDA 专业版 `.eprj3` 文件夹化工程格式** 管理多块硬件板卡，沉淀跨板卡复用的元器件选型库与 PCB 绘制规范，确保后续新建板卡与改板迭代可快速复用、目录清爽。

---

## 1. 仓库目录结构

```text
.
├── AGENTS.md                        # AI/Codex 自动加载的仓库级硬件设计指令
├── README.md                        # 仓库总览、框架规范与板卡索引（本文件）
├── .gitignore                       # 屏蔽备份、缓存、单文件包与临时调试文件
├── .gitattributes
├── standards/                       # 跨板卡复用基线
│   ├── component-library.md         # 优选元器件选型库（立创料号/型号/封装/避坑）
│   └── design-rules.md              # 原理图、PCB、工艺与验收硬性规范
└── boards/                          # 各板卡独立目录
    └── <board-slug>/                # 例如 foc-revb
        ├── README.md                # 本板规格、下单复核清单与测试说明
        ├── <ProjectName>/           # 立创 .eprj3 文件夹工程（仅保留最基本源文件）
        │   ├── <ProjectName>.eprj3  # 工程索引（文件名与目录名及 JSON name 一致）
        │   ├── sch/                 # 原理图源文件（.esch2 / .ecfg）
        │   ├── pcb/                 # PCB 源文件（.epcb2）
        │   └── panel/               # 拼板源文件（.epan2）
        └── docs/                    # 本板查阅与维护文档（PDF/CSV/JSON/PNG/SVG）
```

---

## 2. 板卡索引

| 板卡 | 规格 | 状态 | 工程入口 | 查阅文档 |
| --- | --- | --- | --- | --- |
| [FOC Rev B](boards/foc-revb/README.md) | Ø42 mm · 六层 · 3S～6S 三相 FOC 驱动板 | 首板定版（原生 DRC 0，待实测 10 A / 32 V） | [FOC-RevB.eprj3](boards/foc-revb/FOC-RevB/FOC-RevB.eprj3) | [docs/](boards/foc-revb/docs/) |

---

## 3. 框架核心规范（维护必读）

详细条款见 [`standards/design-rules.md`](standards/design-rules.md) 与 [`standards/component-library.md`](standards/component-library.md)，核心规则汇总如下：

1. **统一 `.eprj3` 工程格式**：
   - 所有工程均采用嘉立创专业版文件夹格式（`.eprj3`），方便 Git diff、脚本检查与 AI 协同。
   - 工程目录名、`.eprj3` 索引文件名、`.eprj3` JSON 内的 `"name"` 字段三者必须一致。
   - 仓库内仅保留最基本的工程源文件（`.eprj3`、`sch/`、`pcb/`、`panel/`），**不提交** `*_backup/`、`*.epro2`、`*-source.zip`、`.work/`、`.easyeda/` 及过程调试文件。
2. **选型优先复用**：
   - 新板卡默认沿用 [`standards/component-library.md`](standards/component-library.md) 中已验证的主控、电源、栅驱、MOS、采样、通信、保护与 0603 阻容料号。
   - 禁止凭印象混用同名不同厂料号（如 FD6288T 须用峰岹 `C97683`，严禁混用杰盛微 `C5804616`）；未确认参数不得猜测。
3. **原理图与 PCB 硬性要求**：
   - 原理图按功能分页、优先用立创自带库；母线储能电容分行矩阵排列，Buck 器件分区留距。
   - PCB **禁止自动布线、禁止直角走线、禁止放宽规则消 DRC**；默认全板 **12/20 mil 过孔**；六层板保持 L2 为完整 GND 平面；盘中孔须核验板厂 POFV 树脂塞孔盖铜工艺。
4. **文档隔离与验收门禁**：
   - 导出给维护与打板复核用的 PDF、BOM、网表、坐标、检查 JSON 与预览图统一放入对应板卡的 `docs/` 目录，禁止堆放根目录。
   - 每次定版/提交前，必须经过**保存 → 重载 → 原生 DRC 0 → 逐脚网表核对**，并将检查结果写入 `docs/*-checks.json`。

---

## 4. 新建或迭代板卡流程

1. 在 `boards/` 下新建目录，例如 `boards/<new-board>/`，并在其下创建 `docs/` 与同名 `.eprj3` 工程目录 `boards/<new-board>/<NewBoard>/`。
2. 编写 `boards/<new-board>/README.md`，记录板卡规格、下单复核清单与关键电路说明。
3. 原理图与 PCB 设计直接沿用 `standards/component-library.md` 与 `standards/design-rules.md`；在 Codex 会话中会自动通过 `AGENTS.md` 加载这些要求。
4. 完成保存重载与原生 DRC 校验后，将导出文档归档到 `boards/<new-board>/docs/`，更新本文件第 2 节的板卡索引，然后提交 Git。