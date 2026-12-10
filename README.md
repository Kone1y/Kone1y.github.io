# Kone1y.github.io

个人博客站点仓库(用户主页站点,部署后访问地址:<https://kone1y.github.io>)。

站点源码不在本仓库,而是来自 [Kone1y/My_Blog](https://github.com/Kone1y/My_Blog)(Nuxt 3 + @nuxt/content)。

## 工作原理

`.github/workflows/deploy.yml` 在运行时:

1. checkout 本仓库
2. checkout 公开的 `Kone1y/My_Blog` 源码仓库
3. `npm ci` + `nuxt generate` 静态化构建
4. 将 `blog/.output/public` 通过 GitHub Pages 官方 Actions 部署

## 如何发布新文章

1. 在 My_Blog 的 `content/` 下新增或修改 Markdown,推送到 `main`
2. 触发本仓库工作流(两种方式任选):
   - 网页:本仓库 Actions → Deploy blog to GitHub Pages → Run workflow
   - 命令行:`gh workflow run deploy.yml -R Kone1y/Kone1y.github.io`

约 2 分钟后线上生效。
