# 01_lab-bdwork

百度搭子（DuMate）选题审核 Skill。

## dumate-topic-review

输入 GitHub 链接、工具资料或选题方向，核实核心用途与实际能力，匹配六类选题并执行明确禁推规则。

支持范围：制作／开发游戏软件、任务代劳、AI赚钱、办公学习提效、AI工作台／AI陪伴／桌宠、企业行业与职能提效。桌宠类明确支持，不要求具备 AI 对话能力。

## 安装

下载本仓库，将其中的 `dumate-topic-review/` 文件夹完整复制到 Codex 技能目录 `$CODEX_HOME/skills/`；未设置该环境变量时使用 `~/.codex/skills/`。文件夹内的 `SKILL.md` 和 `references/` 应一并保留。

## 使用

```text
$dumate-topic-review
请判断以下项目：
https://github.com/某用户/某项目
选题角度：……
```

最终只输出：

| 选题 | 判断 | 对应类别 | 原因 |
| --- | --- | --- | --- |
| 选题名称 | 支持／不支持 | 命中的类别或 — | 具体依据 |

案例库仅用于内部校准，不展示参考案例或对照过程。类别支持不等于已经实测成功或允许直接推广。

## 文件

- [审核规则](dumate-topic-review/SKILL.md)
- [案例库](dumate-topic-review/references/review-cases.md)
- [使用许可](LICENSE)

## 使用许可

允许从原仓库下载并安装到自己的 Agent 使用，以及为自身使用作本地配置或修改。未经作者书面许可，禁止在其他渠道转载、镜像、打包分享、再分发或转售 Skill 及修改版本；分享时请提供原仓库链接。GitHub 平台内查看与 Fork 权利不受此限制，完整条款见 LICENSE。

本仓库是特定选题审核口径，不是 DuMate 或第三方平台官方政策。功能判断应核实当前资料，规则变化时应同步更新。
