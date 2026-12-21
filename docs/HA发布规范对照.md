# HA 发布规范对照

本文件记录本仓库按 Home Assistant 官方规范做的整理，以及发布到社区市场（HACS）与官方 Core 的差距清单。代码里不留这类说明，统一放这里。

## 一、已按官方规范落实的部分

| 项 | 现状 |
| --- | --- |
| 仓库结构 | `custom_components/hdl_link/` 单集成目录，`hacs.json` 在仓库根，`README.md`、`LICENSE`、`brand/`、`translations/` 齐全 |
| manifest 字段 | `domain`、`name`、`codeowners`、`config_flow`、`dependencies`、`documentation`、`integration_type`、`iot_class`、`issue_tracker`、`loggers`、`version`；键按字母序排列，去掉空的 `after_dependencies` 与 `requirements` |
| 集成类型 | `integration_type: hub`（一个 config entry 对应一台网关，向下挂功能点实体） |
| 连接方式 | `iot_class: local_polling`，实际状态由网关主动上报，轮询默认 0 |
| 翻译 | `strings.json` 是英文源，必须与 `translations/en.json` 逐字一致；中文放 `zh-Hans.json`（旧版把中文写进 `strings.json`，不符合规范，已改） |
| 品牌资源 | `custom_components/hdl_link/brand/` 内 `icon.png`、`icon@2x.png`、`logo.png`、`dark_icon.png`、`dark_icon@2x.png`、`dark_logo.png` |
| 许可 | Apache License 2.0（企业主体，含专利授权条款） |
| CI | `hassfest.yaml`（结构校验）、`hacs.yaml`（HACS 准入校验）、`tests.yaml`（Python 测试脚本 + 前端语法检查） |
| 仓库配套 | issue 模板（bug / feature）、PR 模板、`CODEOWNERS` |

## 二、发布到 HACS 的路径

1. 本仓库已是合法的 HACS 自定义仓库，用户按 README 添加 `hdl-ha/hdl_link` 即可安装。
2. 想进入 HACS 默认商店（default store），需向 `hacs/default` 提交 PR，前置条件：
   - 仓库公开、有 LICENSE、有 `hacs.json`、有 `brand/`；
   - 通过 HACS Action 校验（本仓库 CI 已覆盖）；
   - 有 release（tag + release notes），`manifest.json` 的 `version` 与 tag 一致；
   - 集成有 README 说明安装与配置。

## 三、发布到 HA Core（官方集成）的差距

HA 官方没有「第三方付费上架」通道，Core 集成只能通过 `home-assistant/core` 的 PR 合入。按官方 developer 文档与 quality scale，当前差距：

| 规则 | 状态 | 说明 |
| --- | --- | --- |
| config-flow | 已有 | 三步向导 + 选项流程 |
| unique-config-entry | 需核对 | 同一网关重复添加需按 unique_id 拒绝 |
| reauthentication-flow | 缺 | 账号登录失效时需有 `reauth` 步骤 |
| config-entry-unloading | 需核对 | 必须实现 `async_unload_entry` 清理全部平台 |
| runtime-data | 缺 | 数据需放 `entry.runtime_data`，不再挂在 `hass.data` |
| has-entity-name | 需核对 | 实体必须有 `_attr_has_entity_name` 与 `translation_key` |
| entity-translations | 缺 | 实体名称、状态走 `strings.json` 的 `entity` 段翻译 |
| icon-translations | 缺 | 图标走 `icons.json` |
| config-flow-test-coverage | 缺 | 需要 `pytest-homeassistant-custom-component` 的流程测试 |
| test-before-setup | 缺 | 首次建 entry 与重载时都要验证网关可达 |
| log-when-unavailable | 已有 | 设备/网关离线会标不可用并记日志 |
| docs-* | 部分 | README 已有安装、配置、移除说明，Core 要求放在 `home-assistant.io` 文档仓库 |
| brands | 待提交 | Core 集成的品牌图要提到 `home-assistant/brands` 仓库，不接受放在集成目录里 |

结论：当前定位是 **HACS 自定义仓库 + 通过 hassfest/HACS 校验**；要进 Core 需要先补上表「缺」的四项（reauth、runtime_data、entity/icon translations、config-flow 测试），并把文档迁到官方文档仓库。

## 四、后续可做的规范化项

- 增加 `diagnostics.py` 与 `async_get_config_entry_diagnostics`，便于用户一键导出排障信息。
- 增加 `quality_scale.yaml` 并逐条标注，之后再在 manifest 声明 `quality_scale`（未逐条落实前不声明，避免虚标）。
- 打首个 release：`v1.0.0`（HA 市场首发号，与 HDL Studio 的 3.9.x 版本线分开），release notes 用中文，附升级说明。
- 把 `docs/迭代与修改记录.md` 与用户手册 `HDL LINK 集成使用手册.docx` 的版本号与 release 对齐。

## 五、CI 实测结果（2026-12-21）

仓库 `https://github.com/hdl-ha/hdl_link` 三个工作流已全部通过：

| 工作流 | 结果 | 关键修复 |
| --- | --- | --- |
| Hassfest | 通过 | `manifest.json` 声明 `after_dependencies: ["lovelace"]`（代码里读 `LOVELACE_DATA` 建仪表盘，hassfest 要求显式声明） |
| HACS | 通过 | 仓库 topics 从空补到 `home-assistant / hacs / hacs-integration / hdl / smart-home / home-automation` |
| Tests | 通过 | 15 个测试脚本全绿：测试桩补 `online` 与写成功返回值、地板 preset 断言改中文标签与 35 ℃ 上限、`load_credentials` 不再缓存失败结果 |

本地跑测试用隔离 virtualenv（`pip install "homeassistant>=2025.1"`），CI 的 `tests.yaml` 同样先装 HA 再逐个跑 `tests/test_*.py`。
