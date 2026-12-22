# newbe.pro

[newbe.pro](https://www.newbe.pro) 网站和相关工具所在的组织。网站本身的仓库不公开。

The organization behind [newbe.pro](https://www.newbe.pro). The website repository is private.

## 公开仓库

- [syncer-action](https://github.com/newbe-pro/syncer-action)：在 GitHub Actions 里把 GitHub Release 的文件同步到 123 云盘。要同步的仓库写在仓库里的 YAML 配置中。发布元数据以 JSON 存进 Cloudflare R2，其他应用可以读取同一份 `manifest.json` 和 `index.json`。
