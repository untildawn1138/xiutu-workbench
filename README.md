# 影像工作台 · 修图记工（桌面版）

这个仓库只用来放安装包和更新清单，给桌面版的自动更新当下载源。

## 下载

最新版：<https://github.com/untildawn1138/xiutu-workbench/releases/latest>

装好之后不用再管，软件自己会发现新版、后台下载，点一下「重启并安装」就更新完了。

## 更新清单

软件读的是 `releases/latest/download/version.json`，里面记着版本号、安装包地址和 sha256。
安装包下完会先校验 sha256，对不上就不装，避免装到半截包。
