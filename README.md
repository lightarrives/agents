# ReadyAgent 官方数字员工

当前只发布 **小知**。旧数字员工已从当前目录、人设源码和头像资源中移除，Git 历史保留。

- [小知人设](agents/xiaozhi/AGENT.md)：唯一在线人设内容源。
- [目录元数据](catalog/v1/employees.json)：名称、简介、欢迎语、头像、执行引擎和稳定 UUID。
- `assets/agents/`：与当前客户端一致的原始头像，按 SHA-256 命名。

小知保持 UUID `5f8c5061-6df0-4ff1-9b7b-e9629f46c930`。客户端更新官方资料时保留用户的聊天记录、模型选择、权限、工作目录和已添加技能。用户自建数字员工不受目录清理影响。

六个技能统一由 [lightarrives/skills](https://github.com/lightarrives/skills) 发布；小知没有默认自动安装的技能引用，用户可按需添加。

## 校验与发布

```sh
python3 scripts/build.py --skills-catalog ../skills/catalog/v1/skills.json --check
python3 scripts/build.py --skills-catalog ../skills/catalog/v1/skills.json
```

构建将人设展开到 `_site/catalog/v1/employees.json`，`collection_version: 2` 标识当前目录。客户端匿名读取 [官方目录](https://lightarrives.github.io/agents/catalog/v1/employees.json) 和头像。首次离线使用客户端随包快照，联网后同步当前官方资料。

PR CI 只校验；main 推送或手动 Deploy Pages 才发布。先发布 skills 再发布 agents；不提交 `_site/`，不创建 Release 或标签。远端推送由仓库所有者执行。

维护规则见 [贡献指南](CONTRIBUTING.md)。本仓库只提供数据，不控制客户端布局和样式。
