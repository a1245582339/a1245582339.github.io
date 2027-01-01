# Zhipeng 的博客

基于 [Hexo](https://hexo.io/) 与 [Hexo Theme Meow](https://github.com/chanwj/hexo-theme-meow) 构建的个人博客，托管于 GitHub Pages：

- 访问地址：https://a1245582339.github.io/

## 本地开发与写作

```bash
# 克隆仓库（包含 Meow 主题子模块）
git clone --recursive https://github.com/a1245582339/a1245582339.github.io.git
cd a1245582339.github.io

# 安装依赖
npm install

# 新建文章
npx hexo new "文章标题"

# 本地预览（默认 http://localhost:4000）
npx hexo server

# 本地生成静态文件
npx hexo clean && npx hexo generate
```

## 自动部署

推送到 `main` 分支后，GitHub Actions（`.github/workflows/pages.yml`）会自动拉取主题子模块、执行 `hexo generate` 并发布到 GitHub Pages。

## 主要配置文件

- `_config.yml`：Hexo 站点基础配置与站内搜索配置
- `_config.meow.yml`：Meow 主题配置（配色、横幅、导航栏、侧边栏、文章与页脚等）
