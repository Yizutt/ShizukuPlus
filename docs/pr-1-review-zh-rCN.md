# PR #1 审查结论：`i18n(zh-rCN): complete Simplified Chinese translation`

> 审查时间：2026-12-03 · 审查人：Yizutt（fork 维护者）
> PR 来源：`Roiyaru/ShizukuPlus:i18n/zh-rCN-yizutt` → `Yizutt/ShizukuPlus:master`
> 结论：**建议关闭**，改为走 Crowdin 流程补充；理由见下。

## 1. 背景：中文翻译已被上游采纳

本 fork 的中文翻译早已进入上游 `thejaustin/ShizukuPlus`：

| 上游提交 | 内容 |
|---|---|
| `bcd3dc0a` | `i18n(zh-rCN): fill 128 missing translations, fix brand name consistency, and add Chinese README (#543)` —— 本 fork 维护者 Yizutt 提交 |
| `087baf88` | `i18n: fill missing strings in zh-CN (machine-assisted, marked for review)` |
| `5f19ff0e` | `i18n: fill missing strings for zh-TW (machine-assisted, marked for review)` |
| `b3315714` | `New Crowdin translations by GitHub Action (#691)` —— 每周自动同步 |

上游 README 的翻译贡献者表已列出 3 位中文译者：`Yizutt`、`JeffioZ`、`qianyumeng0228`。

**上游当前的翻译工作流**（见上游 `TRANSLATING.md`）：

1. 新增英文串进入 `master` 后自动发往 Crowdin；
2. 每周由 Crowdin Bot 自动开 PR 带回译文；
3. 直接改 XML 的译文**不会**自动回传 Crowdin，需要在 PR 里说明；
4. 未复核的机器草稿放在 `values-<locale>/strings_machine_translated.xml`，人工复核后移入 `strings.xml`。

PR #1 直接提交 `values-zh-rCN/*.xml`，与这条流程是并行且冲突的两条路径。

## 2. 数据核对

对 PR #1 的提交 `ea0f70dd` 与上游 `master` 做逐 key 比对：

### 2.1 已翻译内容：几乎完全重复

`manager/src/main/res/values-zh-rCN/strings.xml`，两个版本交集 863 个 key：

| 类别 | 数量 |
|---|---|
| 译文完全相同 | 846 |
| 译文不同 | 17 |

17 条差异**全部是上游更优**：

| key | 上游 | PR #1 |
|---|---|---|
| `action_stop` | 停止 Shizuku**+** | 停止 Shizuku |
| `home_automation_title` | 使用自动化应用控制 Shizuku**+** | 使用自动化应用程序控制 Shizuku |
| `settings_restart_dialog_message` | Shizuku**+** 需要重启才能应用此设置。 | Shizuku 需要重启才能应用此设置。 |
| `settings_watchdog_summary` | 在崩溃或意外停止后自动重启 Shizuku**+**。当底层网络断开时…无法重新连接。 | 如果 Shizuku 崩溃，则自动重启 |
| `toast_shizuku_already_starting` | Shizuku**+** 已在后台启动 | Shizuku 已在后台启动 |

即 PR #1 丢失了品牌名的 `+`（这正是上游 PR #543 专门修正过的缺陷），并把若干完整描述截短。

### 2.2 过期 key：合并会引入构建风险

PR #1 基于 2026-09-25 的旧基线，包含上游已删除的 key：

| 文件 | key 总数 | 英文基准已无（过期） |
|---|---|---|
| `core/ui/src/main/res/values-zh-rCN/strings.xml` | 782 | **215** |
| `manager/src/main/res/values-zh-rCN/strings.xml` | 1168 | **251** |

过期 key 样例：`about_dialog_button_close`、`accessibility_action_collapse`、`accessibility_action_expand`、`accessibility_button_activity_log`、`accessibility_icon_close` 等。

同时，PR #1 **缺少上游新增的 300 余个 key**（例如 `activity_log_type_app_mgmt`、`accessibility_card_hide`、`accessibility_move_card_up`、`settings_expressive_motion_scheme` 等）。

结论：直接合并 PR #1 会用旧译文覆盖上游新译文，同时把上游已清理掉的 key 写回去。

## 3. 当前真实覆盖率

以同步后的上游 `master` 为基准，脚本 `scripts/i18n/missing_keys.py` 的口径：

| 语言 | 人工翻译 | 机器草稿 | 未译（回落英文） |
|---|---|---|---|
| `zh-rCN` | 1188 (57.3%) | 227 (10.9%) | 659 (31.8%) |
| `zh-rTW` | 360 (17.4%) | 1055 (50.9%) | 659 (31.8%) |

两种语言的**总覆盖完全相同**（均为 1415 / 2074 = 68.2%），差别只在人工与机器草稿的划分。

> 注：上游 `README.zh-CN.md` 里「已收录字符串 2095 / 2095，覆盖率 100.00%，9 个 `values-zh-rCN/*.xml`」这一表述与仓库实际状态不符——实际 `values-zh-rCN` 只有 6 个文件，且未译比例约三成。建议上游一并更正。

## 4. 建议

1. **关闭本 PR**，其内容已由上游 Crowdin 流程覆盖。
2. 补齐剩余 659 条时，**在 Crowdin 上完成**（`https://crowdin.com/project/ShizukuPlus`），由 Bot 每周自动带回，可同时覆盖 `zh-rCN` 与 `zh-rTW`。
3. 若坚持直接提 XML PR，则请基于**最新 `master`**（而非 2026-09-25 的基线）重建分支，且只提交 `strings_machine_translated.xml`（标记待复核），复核后再移入 `strings.xml`。
4. 提交前请跑通上游门禁：
   ```bash
   python3 scripts/i18n/check_translations.py manager/src/main/res core/ui/src/main/res compat/src/main/res
   python3 scripts/i18n/check_arrays.py
   ```
