# 咔藏 KaCang 官网

一个为「咔藏 KaCang」产品设计的静态官网，可直接部署到 GitHub Pages。

## 文件结构

```
.
├── index.html          # 官网首页
├── styles.css          # 样式（紫色主题 / 响应式）
├── script.js           # 交互（导航、滚动动画）
├── assets/
│   └── app-main.png    # 产品界面截图
└── .nojekyll           # 告诉 GitHub Pages 跳过 Jekyll 构建
```

## 部署到 GitHub Pages

### 方式一：直接推送（推荐）

1. 在 GitHub 上创建一个新仓库，例如 `kacang-site`。
2. 在本目录执行：

```bash
git init
git add .
git commit -m "Initial commit: KaCang website"
git branch -M main
git remote add origin https://github.com/<你的用户名>/kacang-site.git
git push -u origin main
```

3. 进入仓库 **Settings → Pages**，Source 选择 **Deploy from a branch**，分支选 `main`、目录选 `/ (root)`，保存。
4. 等待几十秒后访问 `https://<你的用户名>.github.io/kacang-site/`。

### 方式二：自定义域名

在仓库根目录新建 `CNAME` 文件，内容为你的域名（如 `www.example.com`），并在域名服务商处配置 CNAME 解析指向 `<你的用户名>.github.io`。

## 自定义内容

- **微软商店下载链接**：编辑 `index.html` 中 `id="storeLink"` 的 `href`（当前为占位 `#`），替换为你的微软商店商品页链接。
- **产品名称 / 文案**：直接修改 `index.html` 中的文字。
- **配色**：修改 `styles.css` 顶部 `:root` 里的 CSS 变量。
- **产品截图**：替换 `assets/app-main.png`（保持同名即可，无需改代码）。

## 本地预览

```bash
python3 -m http.server 8899
```

然后打开 `http://localhost:8899`。
