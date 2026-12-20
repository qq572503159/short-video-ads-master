# short-video-ads-master

> 短视频投流（巨量引擎 / 巨量千川）行业 Master OS Skill。基于公开资料蒸馏，提供心智模型、决策规则、研究工作流、CLI 工具和 3 个专项 sub-skills。

## 来源与版本

- 上游仓库：[swaylq/master-skill](https://github.com/swaylq/master-skill)
- 固定版本：`3dd8a77bcf2d6c415a30e8d2093d3b09823ea136`
- 原目录：`prototypes/short-video-ads-master`
- Skill 版本：`1.3`（`meta.json` 记录 `last_research_date: 2026-05-03`）
- 许可：MIT，见 [LICENSE](LICENSE)（原版权声明保留）

这是从上游仓库抽取并整理成的独立安装副本，不是官方仓库，也不代表原作者对本副本的更新或背书。上游后续更新不会自动同步到本仓库。

## 安装

把本目录放到 Agent Skills 目录即可，目录名保持 `short-video-ads-master`：

- Claude Code / 通用 Agent Skills：`~/.claude/skills/short-video-ads-master` 或 `~/.agents/skills/short-video-ads-master`
- OpenClaw：`~/.openclaw/skills/short-video-ads-master`
- Codex：`~/.codex/skills/short-video-ads-master`
- DeepSeek Harness：`~/.dsh/skills/short-video-ads-master`

```bash
git clone https://github.com/qq572503159/short-video-ads-master.git ~/.agents/skills/short-video-ads-master
```

安装后需要新开一个会话（或重启 Agent），让它重新加载 skills 目录。

## 触发方式

在支持 Skill 的 Agent 中提问与以下主题相关的问题时会匹配本 skill：

`投流`、`巨量引擎`、`千川`、`信息流`、`创意素材`、`ROAS`、`完播率`、`跑量`

也可以直接点名：`用 short-video-ads-master 分析这个投流问题`。

## 目录内容

| 路径 | 说明 |
|---|---|
| `SKILL.md` | 主 skill：心智模型、决策规则、工作流、表达 DNA、更新协议 |
| `meta.json` | 结构化元数据、触及词、子 skill 清单 |
| `sub-skills/` | 三个专项视角：巨量千川官方、罗永浩 / 交个朋友、董宇辉 / 东方甄选 |
| `cli/` | 上游生成的 Bash 交互工具（决策、协议、SOP 走查） |
| `references/research/` | 六路调研笔记（人物、工具、工作流、正典、信息源、术语） |
| `references/synthesis.md` | 蒸馏综合稿 |
| `references/extraction-framework.md` | 上游的抽取方法论参考 |

## 参考链接

- [上游仓库](https://github.com/swaylq/master-skill)
- [上游 README](https://github.com/swaylq/master-skill/blob/main/README.md)
- [固定版本路径](https://github.com/swaylq/master-skill/tree/3dd8a77bcf2d6c415a30e8d2093d3b09823ea136/prototypes/short-video-ads-master)

## 说明

- `cli/` 里的脚本是上游自动生成的离线交互工具，不包含联网、安装或删除逻辑；其参数和文案保持上游原样。
- `SKILL.md` 中部分研究记录日期为 2026-05-03，平台规则、工具和投放指标会变化；用于真实投放决策前，请按 skill 内的 Agentic Protocol 核对最新官方后台和平台数据。
