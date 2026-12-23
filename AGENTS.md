# AGENTS.md

给 agent 看的指南。面向人的概述见 [README.md](README.md)。

## 仓库是什么

newbe-pro 组织的 `.github` 仓库。GitHub 在组织页面上显示 `profile/README.md`。没有应用代码。

## 目录

- `profile/README.md`：组织主页，中文为主，附英文简介。
- `README.md`：本仓库自身的说明，不显示在组织主页上。
- `.hagicode/project.yaml`：在 `skillKits` 里声明 `hagicode-extend`（workflow 为 `local-hub-source`）和 pas-if 的 Kit（固定名称 `newbe:pas-if`，里面有 `github-profile` skill）。
- `.gitea/workflows/sync-main.yml`：把 NAS 上的 `main` 快进同步到 GitHub。

## 检查

没有构建、测试脚本。改完主页后用 `github-profile` skill 的脚本检查：

- `scripts/check-local.sh <本仓库路径>`：本地链接和图片引用是否存在。
- `scripts/audit.sh newbe-pro`：组织简介、网站、主页长度、置顶仓库的打分。

## 约定

- 只链接公开仓库。私有仓库的名字和内容不要写进主页。
- 主页里的每个说法（功能、数字、状态）都要能在被链接的仓库 README 或网站上查到。不编造数字，不加统计卡片之类的动态徽章。
- 仓库状态变了（公开、归档、停更），同步改主页。

## 陷阱

- 根目录 `README.md` 不是组织主页，改主页要改 `profile/README.md`。
- 组织头像、简介、网站链接、置顶仓库在 GitHub 组织设置里，仓库里改不到。头像和置顶仓库只能在网页上改。
- Git 远端：工作流形态是 `local-hub-source`。`origin` 是 NAS（`http://192.168.50.148:30500/newbe-pro/.github.git`），`github` 是 GitHub。在 `main` 上提交，`git push origin main`。不要直接推送到 `github`，不要强制推送。
