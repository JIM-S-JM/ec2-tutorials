# EC2 Tutorials · 电子电路 2 交互练习

TU/e 5ECE0 Electronic Circuits 2 的中英双语交互学习网站：94 道练习题（243 个小问），23 个知识点，每个知识点带讲解、公式、步骤、易错点、例子和可调参数的交互图。

上线后的网址：**https://jim-s-jm.github.io/ec2-tutorials/**

---

## 文件说明

| 文件 | 作用 |
|---|---|
| `index.html` | 整个网站（题目、讲解、图片都在这一个文件里） |
| `robots.txt` | 允许搜索引擎收录，并告诉它 sitemap 在哪 |
| `sitemap.xml` | 网站地图，方便 Google 发现页面 |
| `.nojekyll` | 让 GitHub Pages 原样发布文件，不做额外处理 |
| `README.md` | 就是这份说明 |

> 注意：`.nojekyll` 是隐藏文件（文件名以点开头）。在 Mac 的访达里按 `Cmd + Shift + .` 可以显示隐藏文件。没上传它网站一般也能用，但最好一起传。

---

## 上线步骤（网页操作，不用装任何软件）

### 1. 新建仓库
1. 登录 GitHub（用户名 `JIM-S-JM`），右上角点 **+** → **New repository**。
2. **Repository name** 填：`ec2-tutorials`
3. 选 **Public**（GitHub Pages 免费版只支持公开仓库）。
4. 其他选项不用勾，点 **Create repository**。

### 2. 上传文件
1. 在新仓库页面点 **uploading an existing file**（或 **Add file → Upload files**）。
2. 把解压后的 `ec2-tutorials` 文件夹**里面的所有文件**拖进去（不是拖整个文件夹）：`index.html`、`robots.txt`、`sitemap.xml`、`.nojekyll`、`README.md`。
3. 拉到底部点 **Commit changes**。

### 3. 打开 GitHub Pages
1. 仓库里点 **Settings** → 左侧 **Pages**。
2. **Source** 选 **Deploy from a branch**。
3. **Branch** 选 `main`，文件夹选 `/ (root)`，点 **Save**。
4. 等 1–3 分钟，刷新这个页面，顶部会显示网址 `https://jim-s-jm.github.io/ec2-tutorials/`，点开就能用。

### 4. 让 Google 搜得到（可选）
1. 打开 [Google Search Console](https://search.google.com/search-console)，用 Google 账号登录。
2. 选 **网址前缀（URL prefix）**，填 `https://jim-s-jm.github.io/ec2-tutorials/`。
3. 验证方式选 **HTML 文件**：下载 Google 给的 `googleXXXX.html`，按第 2 步同样的方法上传到仓库根目录，回到 Search Console 点 **验证**。
4. 验证成功后，左侧 **站点地图（Sitemaps）** 里填 `sitemap.xml` 提交。
5. 收录一般要几天到两周，期间搜不到是正常的。

---

## 以后更新网站
把新的 `index.html` 按第 2 步再上传一次（同名文件会被覆盖），提交后 1–3 分钟生效。如果浏览器还显示旧版，按 `Ctrl + F5`（Mac：`Cmd + Shift + R`）强制刷新。

## 常见问题
- **打开是 404**：确认第 3 步已经保存，并且 `index.html` 在仓库根目录（不在子文件夹里）。
- **公式显示成 `$...$` 原文**：公式由 MathJax 从网上加载，网络慢时会晚几秒出现；刷新一次即可。
- **做题进度没了**：进度只保存在当前浏览器里（localStorage）。换浏览器、换设备或清理浏览器数据后不会保留。
- **想改仓库名**：网址会变成 `https://jim-s-jm.github.io/新名字/`，需要把 `index.html` 里的 canonical 链接、`robots.txt` 和 `sitemap.xml` 里的网址一起改掉。
