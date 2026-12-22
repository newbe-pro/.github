# .github

newbe-pro 的 GitHub 组织主页仓库。访客在组织页面上看到的介绍是 [`profile/README.md`](profile/README.md)。

## 维护

- 主页内容手工维护，没有构建、测试或 CI 检查。`.gitea/workflows/sync-main.yml` 只负责把 NAS 上的 `main` 快进同步到 GitHub。
- 主页只链接公开仓库，写进去的说法都要能在被链接的仓库或网站上查到。
- 组织头像、简介、网站链接和置顶仓库在 GitHub 的组织设置里，不在本仓库中。
- 怎么写主页、怎么检查，见 pas-if 的 `github-profile` skill。本仓库在 `.hagicode/project.yaml` 里声明了这个 skill 所在的 Skill Kit。
