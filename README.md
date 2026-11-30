# biao.chat 网站

本仓库是 **biao.chat** 网站的实体存储仓库（GitHub Pages 静态站点）。

- 卷纸计算工具：https://biao.chat/o/lc
- 主站：https://biao.chat

## 结构
- `o/lc.html`：卷纸计算工具（单文件离线网页，手机/PC 直接打开）
- `index.html`：主站占位页
- `CNAME`：自定义域名 `biao.chat`

页面为纯静态单文件，零外部依赖。更新方式：替换 `o/lc.html` 后推送到 `main` 分支，GitHub Pages 自动重建。
