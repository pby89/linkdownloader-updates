# linkdownloader-updates

链接下载器（Android）公开更新仓库，**只放 `update.json` 与发行版里的安装包，不放源码**。

- 主源：Gitee `pengbiyun89/linkdownloader-updates`（`master` 分支）
- 备用：GitHub `pby89/linkdownloader-updates`（`main` 分支）

App 检查更新时依次尝试 Gitee → GitHub → jsDelivr 的 `update.json`，下载安装包时按 `apkUrls` 顺序回退，并用 `size` + `sha256` 校验，源失败或包损坏会自动换下一个。

## 当前版本

| 项目 | 值 |
|---|---|
| versionName | 2.2 |
| versionCode | 13 |
| 大小 | 12,408,717 字节 |
| sha256 | `228440953f6fb53fbf8e1ab0d916fd69279cefdb40459320fd60c210e6a8b859` |
| 安装包 | 发行版 `v2.2` 附件 `linkdownloader-v2.2.apk` |
