# linkdownloader-updates

链接下载器（Android）公开更新仓库，**只放 `update.json` 与发行版里的安装包，不放源码**。

- 主源：Gitee `pengbiyun89/linkdownloader-updates`（`master` 分支）
- 备用：GitHub `pby89/linkdownloader-updates`（`main` 分支）

App 检查更新时依次尝试 Gitee → GitHub → jsDelivr 的 `update.json`，下载安装包时按 `apkUrls` 顺序回退，并用 `size` + `sha256` 校验，源失败或包损坏会自动换下一个。

## 当前版本

| 项目 | 值 |
|---|---|
| versionName | 2.4 |
| versionCode | 15 |
| 大小 | 12,416,869 字节 |
| sha256 | `5d177f2bc9fe8d5eb4c95eb1efac2ccefbaff435c657fdf5132fab5970e314b5` |
| 安装包 | 发行版 `v2.4` 附件 `linkdownloader-v2.4.apk` |
| 更新内容 | 修复更新后微信连接器断连/微信端显示未连接：每 60 秒续报在线、覆盖安装与重启后自动拉起连接器、凭据失效如实提示并可重新扫码绑定、重绑复用旧机器人不再顶掉会话 |

> 历史版本：v2.3（vc14，买断价 9.9 元）、v2.2（vc13）、v1.8（vc9）、v1.6（vc7）。
