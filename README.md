# skill-publish-safety-check

在把 skill 提交到网上或发布到技能市场前做安全检查，清除生成环境痕迹。

## 功能

- **隐私泄漏扫描**：API key、token、真实邮箱、家目录绝对路径、内网主机名、公网 IP。
- **生成环境痕迹清理**：把 `.workbuddy` / `.claude` 路径、工作区绝对路径改写成读者需自行填写的占位符（如 `<你的技能目录>`）。
- **README 维护者脱敏**：删除维护者章节、字段行、本机配置行，以及 `<!-- publish:remove -->` 标注区块。
- **非破坏性**：只改暂存副本，绝不改动源 skill 目录。

## 安装

把本仓库的 `SKILL.md`、`scripts/`、`references/` 放到 WorkBuddy 用户级技能目录 `~/.workbuddy/skills/skill-publish-safety-check/` 即可。

## 用法

```bash
python3 scripts/skill_publish_check.py scan <skill目录>
python3 scripts/skill_publish_check.py sanitize <skill目录> --out <暂存目录>
python3 scripts/skill_publish_check.py verify <暂存目录>
```

`verify` 退出码为 0 才表示可发布。详见 `SKILL.md` 与 `references/rewrite-rules.md`。

## 许可

**允许个人自用，禁止商业使用。**

详见 [LICENSE](LICENSE)：可免费自用、修改与传播，但未取得书面许可不得用于任何商业目的（含在商业产品/服务中集成、调用或有偿提供）。
