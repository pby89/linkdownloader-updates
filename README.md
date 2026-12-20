# linkdownloader-updates

链接下载器（Android）公开更新仓库（**备用源**）。

- 主源：Gitee `pengbiyun89/linkdownloader-updates`（`master` 分支）
- 备用：本仓库（`main` 分支）

只放 `update.json` 与发行版（Release）里的安装包，不放源码。

App 检查更新时按 Gitee → GitHub → jsDelivr 的顺序尝试清单；下载安装包按 `update.json` 里 `apkUrls` 的顺序回退，并用 `size` + `sha256` 校验。
