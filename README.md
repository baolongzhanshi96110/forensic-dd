# `forensic-dd` — 企业深度法证审查 Agent Skill 与实测报告库

本仓库收录专门用于**公司公开信息穿透审查与深度法证尽调**的开源 Agent Skill（[`skills/forensic-dd/`](skills/forensic-dd/)），以及在 **Neon 模型** 下实测生成并通过离线门禁脚本（`audit_report.py`）校验的示范审查报告（[`reports/`](reports/)）。

后续针对新目标公司运行完审查报告后，可直接将报告放入 `reports/` 并追加至下方索引持续归档。

---

## 1. Skill 定位与测试环境

- **核心用途**：面向中国境内上市公司、新三板及非上市企业，基于公开工商股权、司法执行、招投标、财报公告、专利软著及线上产物执行穿透式企业审查，并输出四维零基量化评估报告（资本投资推荐率、底层科技贡献率、真实社会贡献率、企业独立存在价值率）。
- **测试模型**：本 Skill 规范与配套示范报告均已在 **Neon 模型** 下完成实测验证（推荐运行于 `Neon` 或同级高推理能力模型）。
- **自动化离线门禁**：内置纯 Python 标准库脚本（零外部依赖），在交付前执行国标 GB 32100-2015 Mod-31 统一社会信用代码校验、ICP 格式校验、软著泡沫比测算、实测 URL 完整度检查与 CommonMark 排版完整性检查。

---

## 2. 仓库目录结构

```text
forensic-dd/
├── README.md                                        # 项目说明与报告总索引
├── skills/
│   └── forensic-dd/
│       ├── SKILL.md                                 # 主技能规范（企业深度法证审查协议）
│       ├── README.md                                # Skill 安装与脚本使用说明
│       ├── requirements.txt                         # 零登录本地开源增强工具依赖清单
│       └── scripts/
│           ├── verify_identifiers.py                # 离线：Mod-31 信用代码 / ICP / 软著泡沫验真
│           └── audit_report.py                      # 离线：报告事实真伪、链接完整度与排版门禁
└── reports/                                         # 已通过 audit_report.py PASS 校验的企业审查报告
```

---

## 3. 已收录企业审查报告（全部通过 `audit_report.py` PASS 门禁）

| 序号 | 审查目标主体 | 报告文件 | 门禁校验 |
| :---: | :--- | :--- | :---: |
| 1 | 北京千方集团有限公司 | [`reports/forensic_dd_beijing_qianfang_group.md`](reports/forensic_dd_beijing_qianfang_group.md) | PASS |
| 2 | 中铁十九局集团有限公司 | [`reports/forensic_dd_cr19g_group.md`](reports/forensic_dd_cr19g_group.md) | PASS |
| 3 | 中铁十九局集团广州工程有限公司 | [`reports/forensic_dd_cr19g_guangzhou.md`](reports/forensic_dd_cr19g_guangzhou.md) | PASS |
| 4 | 中电金信软件有限公司 | [`reports/forensic_dd_gientech_software.md`](reports/forensic_dd_gientech_software.md) | PASS |
| 5 | 北京华品博睿网络技术有限公司 | [`reports/forensic_dd_huapin_borui.md`](reports/forensic_dd_huapin_borui.md) | PASS |
| 6 | 苏州天工数智科技有限公司 | [`reports/forensic_dd_suzhou_tiangong_shuzhi.md`](reports/forensic_dd_suzhou_tiangong_shuzhi.md) | PASS |
| 7 | 上海烁乐信息科技有限公司 | [`reports/forensic_dd_shanghai_shuole.md`](reports/forensic_dd_shanghai_shuole.md) | PASS |
| 8 | 上海魔治技术服务有限公司 | [`reports/forensic_dd_shanghai_mozhi.md`](reports/forensic_dd_shanghai_mozhi.md) | PASS |

---

## 4. 快速使用与后续新增报告流程

### 安装 Skill 可选开源工具依赖

核心校验脚本（`verify_identifiers.py`、`audit_report.py`）仅依赖 Python 3.8+ 标准库，无需安装额外包；如需启用完整本地检索、财报拉取与财务排雷能力，可执行：

```bash
pip install -r skills/forensic-dd/requirements.txt
```

### 后续新增公司审查报告（3 步）

1. 将 Skill 目录 `skills/forensic-dd/` 加载至 Agent 环境，在 **Neon 模型**下对目标公司生成 Markdown 审查报告，保存为 `reports/forensic_dd_<company_slug>.md`。
2. 运行离线门禁脚本确认返回 `PASS`（退出码 `0`）：
   ```bash
   python skills/forensic-dd/scripts/audit_report.py reports/forensic_dd_<company_slug>.md
   ```
3. 在本 `README.md` 索引表中追加一行并提交推送：
   ```bash
   git add reports/forensic_dd_<company_slug>.md README.md
   git commit -m "docs(report): add forensic-dd report for <company_slug>"
   git push origin main
   ```
