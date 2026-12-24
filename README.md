# G5 前沿与开源复用调研 · 千界花园


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Markdown` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-survey/commits/main) · **千界花园 G5 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

把「大规模调研 + GitHub 该抄的抄」做成**常态化项目**：维护复用矩阵、采纳清单与跟踪台账，服务 G0–G4 全部研究线。

**规范文档**：[`docs/立项说明书.md`](docs/立项说明书.md)、[`docs/项目立项论文.md`](docs/项目立项论文.md)、[`docs/结项报告.md`](docs/结项报告.md)。模板：`templates/`；纪律：`docs/数据纪律.md`；复用：`docs/复用矩阵.md`；台账：`ledger/ledger.csv`。

> `patents/` 下的专利说明书草案为**公开模板**（供任何人申请专利参考），本账号不申请专利、不持有相关权益。

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | G5 前沿与开源复用调研：复用矩阵、GitHub 采纳清单、20 篇前沿论文跟踪；服务全部花园研究线 |
| 所属体系 | 千界花园 G5 系 |
| 主语言 | Markdown |
| 提交 / 最近推送 | 14 次提交 / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `ledger/` `patents/` `templates/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `docs/` | 前沿与开源复用调研、结项报告、项目立项论文、数据纪律、复用矩阵 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# 语法与结构自检（与 CI 一致）
python3 -m compileall -q .

# 台账校验（与 CI 的 ledger validation 步骤一致）
python3 - <<'PY'
import csv
rows = list(csv.reader(open("ledger/ledger.csv", encoding="utf-8")))
h = rows[0]
need = ["record_id", "device_id", "research_phase", "instrument", "verdict", "raw_sha256"]
assert all(c in h for c in need), "ledger 缺少列"
assert all(len(r) == len(h) for r in rows[1:]), "行长度不一致"
assert all(r[h.index("verdict")] in ("通过", "未通过", "跳过", "受阻", "未运行") for r in rows[1:]), "verdict 不在五态内"
assert all(r[h.index("research_phase")] in ("Exploratory", "Confirmatory")
           for r in rows[1:]), "research_phase 非法"
assert all(not r[h.index("raw_sha256")] or len(r[h.index("raw_sha256")]) == 64
           for r in rows[1:]), "raw_sha256 必须是 64 位 hex"
print("ledger OK (%d rows)" % (len(rows) - 1))
PY
```

未在本机验证：无。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-fcf](https://github.com/YIMENGLAOSHI/garden-fcf) | FCF schema |
| [garden-index](https://github.com/YIMENGLAOSHI/garden-index) | 目录索引 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
