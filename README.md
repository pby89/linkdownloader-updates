# linkdownloader-updates

链接下载器（Android）公开更新仓库，**只放 `update.json` 与发行版里的安装包，不放源码**。

- 主源：Gitee `pengbiyun89/linkdownloader-updates`（`master` 分支）
- 备用：GitHub `pby89/linkdownloader-updates`（`main` 分支）

App 检查更新时依次尝试 Gitee → GitHub → jsDelivr 的 `update.json`，下载安装包时按 `apkUrls` 顺序回退，并用 `size` + `sha256` 校验，源失败或包损坏会自动换下一个。

## 当前版本

| 项目 | 值 |
|---|---|
| versionName | 2.3 |
| versionCode | 14 |
| 大小 | 12,408,713 字节 |
| sha256 | `682f4570e9a4520ac72703e1dfe254d4fe962750a86550d50176fbbbb74748c0` |
| 安装包 | 发行版 `v2.3` 附件 `linkdownloader-v2.3.apk` |
| 更新内容 | 买断价格调整为 9.9 元；沿用 v2.2 的微信连接器扫码修复、系统分享直达、视频号卡片提示 |

> 历史版本：v2.2（vc13）、v1.8（vc9）、v1.6（vc7）。
