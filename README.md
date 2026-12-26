# study-comments

见微学堂（https://study.giscafer.com）的评论与留言板数据仓库。内容以 GitHub Discussions 的形式保存，不存放站点源码。

- 文章评论：分类 `Announcements`，giscus 以文章路径（pathname）关联 Discussion。
- 留言板：分类 `General`，giscus 以固定 term `guestbook` 关联 Discussion。
- 前端配置与接入代码在站点仓库 `giscafer/study` 的 `assets/comments.js`。
- 本仓库的 `giscus.json` 只允许 `study.giscafer.com`、本地静态预览和 Vercel 预览域名加载评论。

请保持仓库为公开仓库，并确保 giscus GitHub App 已安装到本仓库，否则站点无法加载评论。
