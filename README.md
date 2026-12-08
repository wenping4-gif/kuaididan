# Parcel Label Audit Skill

面单图片整理与独立审计的 Codex 技能。

当前版本：**1.4**

每次技能更新都生成新版本，依次递增第二段：`1.1` → `1.2` → `1.3`……；`1.9` 后为 `1.10`。不可覆盖或复用旧版本号。每次发布都要同步更新 `SKILL.md` frontmatter、此处版本、`CHANGELOG.md`，在 `versions/<版本号>/` 归档三份版本文件，创建匹配的 Git commit 和 `v<版本号>` 标签，并推送提交和标签。根目录的 `SKILL.md` 始终保持当前最新版。

## 内容

- `SKILL.md`：整理原则、表格字段规则、重复处理和保存后独立审计清单。
- 每次审计增加“是否少单”闭环对账：照片清点、批次序号核对、唯一运单与纳入/排除集合核对，并记录未匹配图片。
- 台账使用带筛选下拉按钮的 Excel 表格，可从表头对每列排序或筛选。

## 安装

将此文件夹复制到 Codex 的个人技能目录：

- Windows：`%USERPROFILE%\.codex\skills\parcel-label-audit\SKILL.md`
- macOS/Linux：`~/.codex/skills/parcel-label-audit/SKILL.md`

重新启动或刷新 Codex 后，技能会根据描述自动匹配面单整理与审计任务；也可以在提示中明确提及 `parcel-label-audit`。

## 适用范围

本技能给出整理与审计规则，不内置 OCR 引擎，也不会替代对原始面单图像的核验。任何不能从该运单自己的清晰图片确认的信息都不应猜填。
