# 🍽️ 美味餐厅 - 部署指南

## 快速部署到互联网

### 方法一：使用 Netlify（推荐，完全免费）

1. **注册 Netlify 账号**
   - 访问 https://www.netlify.com/
   - 使用 GitHub/GitLab/Email 注册账号

2. **创建新项目**
   - 点击 "Add new site" → "Deploy manually"
   - 拖拽整个 `603` 文件夹到上传区域
   - 等待部署完成

3. **访问网站**
   - 部署完成后，Netlify 会提供一个类似 `https://xxxxxx.netlify.app` 的域名
   - 你的网站已经可以在互联网上访问了！

### 方法二：使用 Vercel

1. **注册 Vercel 账号**
   - 访问 https://vercel.com/
   - 使用 GitHub 账号登录

2. **创建新项目**
   - 点击 "New Project"
   - 选择 "Import Third-Party Git Repository" 或直接拖拽文件

3. **部署完成**
   - Vercel 会自动部署并提供域名

### 方法三：使用 GitHub Pages

1. **创建 GitHub 仓库**
   - 访问 https://github.com/new
   - 创建一个名为 `restaurant-menu` 的仓库

2. **上传文件**
   - 将 `index.html` 和 `netlify.toml` 文件上传到仓库

3. **启用 GitHub Pages**
   - 进入仓库设置 → "Pages"
   - 选择 "main" 分支和 "/" 目录
   - 点击 "Save"
   - 等待几分钟后，网站会在 `https://yourusername.github.io/restaurant-menu/` 上线

---

## 网站功能

- ✅ 搜索菜品功能
- ✅ 分类筛选（盖饭、面条、包子、饺子）
- ✅ 厨师信息展示（👨🍳 谭惜）
- ✅ 购物车和结算
- ✅ 欢迎弹窗
- ✅ 响应式设计

## 自定义域名

部署成功后，你可以在平台设置中添加自己的域名，让网站更容易被搜索到！
