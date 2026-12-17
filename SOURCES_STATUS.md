# 配置与插件来源状态

- 本次检查：2026-12-17 01:52:01 UTC
- 登记来源：13 个，成功 13 个，失败 0 个
- 同步范围：五个平台主目录下的配置目录与各自命名的插件目录
- **不包含** `rule/` 与三大规则 list，这些永远不动

> 这个文件每天都会更新。只要它在变，就说明同步任务还在正常跑。

## 各平台内容

| 平台 | 配置目录 | 文件数 | 插件叫法 | 插件目录 | 文件数 |
| --- | --- | ---: | --- | --- | ---: |
| Loon | `Config/` | 2 | 插件 | `Plugin/` | 2 |
| Surge | `Config/` | 1 | 模块 | `Module/` | 6 |
| Stash | `Config/` | 2 | 覆写 | `Rewrite/` | 2 |
| QuantumultX | `Config/` | 2 | 重写 | `Plugin/` | 283 |
| ShadowRocket | `Config/` | 1 | 模块 | `Module/` | 7 |

## 来源明细

| 来源 | 平台 | 类别 | 文件 | 上游最后提交 | 停更天数 | 结果 |
| --- | --- | --- | ---: | --- | ---: | --- |
| `loon_config_pure` | Loon | config | 1 | 2026-12-17T01:32:48Z | 0 | 正常 |
| `qx_config_template` | QuantumultX | config | 1 | 2026-12-02T04:46:53Z | 14 | 正常 |
| `stash_config_parser` | Stash | config | 1 | 2026-12-17T01:32:49Z | 0 | 正常 |
| `hub_loon` | Loon | plugins | 1 | 2026-12-03T14:08:18Z | 13 | 正常 |
| `hub_surge` | Surge | plugins | 1 | 2026-12-03T14:08:18Z | 13 | 正常 |
| `hub_stash` | Stash | plugins | 1 | 2026-12-03T14:08:18Z | 13 | 正常 |
| `hub_qx` | QuantumultX | plugins | 1 | 2026-12-03T14:08:18Z | 13 | 正常 |
| `hub_sr` | ShadowRocket | plugins | 1 | 2026-12-03T14:08:18Z | 13 | 正常 |
| `limbo_surge` | Surge | plugins | 4 | 2026-11-30T16:00:18Z | 16 | 正常 |
| `limbo_sr` | ShadowRocket | plugins | 2 | 2026-11-30T16:00:18Z | 16 | 正常 |
| `limbo_qx` | QuantumultX | plugins | 4 | 2026-11-30T16:00:18Z | 16 | 正常 |
| `gmoogway_sr` | ShadowRocket | plugins | 3 | 2026-12-16T09:57:27Z | 0 | 正常 |
| `dee_qx_rewrite` | QuantumultX | plugins | 277 | 2026-12-17T01:32:48Z | 0 | 正常 |

## 停更提醒

- `qx_config_template` 已停更 **14 天**（curtinp118/QuantumultX）
- `hub_loon` 已停更 **13 天**（Script-Hub-Org/Script-Hub）
- `hub_surge` 已停更 **13 天**（Script-Hub-Org/Script-Hub）
- `hub_stash` 已停更 **13 天**（Script-Hub-Org/Script-Hub）
- `hub_qx` 已停更 **13 天**（Script-Hub-Org/Script-Hub）
- `hub_sr` 已停更 **13 天**（Script-Hub-Org/Script-Hub）
- `limbo_surge` 已停更 **16 天**（limbopro/Adblock4limbo）
- `limbo_sr` 已停更 **16 天**（limbopro/Adblock4limbo）
- `limbo_qx` 已停更 **16 天**（limbopro/Adblock4limbo）

---

历史旧文件已全量清理，删除清单与替代来源见 `LEGACY_CLEANUP_REPORT.md`；`DEAD_LINKS.md` 保留为历史记录占位。
