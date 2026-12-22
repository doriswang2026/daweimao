# 大尾猫箱包官网

英文官网源码，托管在 Cloudflare Workers（静态资源）。

- 正式网址：https://www.daweimao.com
- 部署方式：Cloudflare Workers Builds 连接本仓库 `main` 分支，push 后自动部署
- 构建命令：`npx wrangler deploy`
- 配置文件：`wrangler.jsonc`（assets 目录为当前目录，`.assetsignore` 排除非网站文件）

## 目录结构

- `index.html` — 主页面
- `data/products.json` — 产品数据（141 个产品 / 5 个分类）
- `images/` — 产品图、证书图、工厂图
- `videos/` — 产品与工厂视频
- `pdf-share/` — 可下载的目录 PDF

询盘表单通过 Web3Forms 发送到 doris@daweimao.com。
