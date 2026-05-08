# Winter GitHub Pages Demo

这是一个基于 GitHub Pages 的静态网站项目。

## 📁 项目结构

```
winter-ghp-demo/
├── index.html          # 主页文件
├── style.css           # 样式文件
├── .github/
│   └── workflows/
│       └── deploy.yml  # GitHub Actions 自动部署配置
└── README.md           # 项目说明文档
```

## 🚀 部署说明

### 方法1：手动部署

1. 将此项目推送到 GitHub 仓库
2. 进入仓库 **Settings** → **Pages**
3. 在 **Source** 中选择 **GitHub Actions**
4. 推送代码到 `main` 分支即可自动部署

### 方法2：配置自定义域名（可选）

1. 在 **Settings** → **Pages** 中添加自定义域名
2. DNS 配置：
   - A 记录：`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - CNAME：`your-username.github.io`

## ⚙️ 本地预览

直接在浏览器中打开 `index.html` 文件即可预览。

## 🔧 自定义修改

- 修改 `index.html` 中的内容
- 修改 `style.css` 中的样式
- 修改 `.github/workflows/deploy.yml` 中的部署配置

## 📝 许可证

MIT License
