# 实践项目2：个人实验报告

## 1. 基本信息

- GitHub 登录名：kioren1
- 姓名：黄家聪
- 个人仓库地址：<https://github.com/kioren1/my-docs>
- 最终网站地址：<https://kioren1.github.io/my-docs/>
- 实验日期：2026-12-03

## 2. 实践过程与关键截图

### 2.1 仓库创建

在 GitHub 右上角 `+` → `New repository` 中以本人账号 kioren1 创建了仓库 `my-docs`，选择 **Public**，勾选添加 README，默认分支为 `main`。随后在本地 `git clone` 下来，并配置了仓库级 `user.name` / `user.email`（使用 GitHub 提供的 noreply 邮箱）。

![个人仓库](images/01-repository.png)

截图中可以看到仓库所有者 kioren1、仓库名 my-docs 和 Public 标识，文件列表中已包含本次提交的全部源码。

### 2.2 项目结构与 MkDocs 配置

按作业要求创建了如下结构：`docs/` 放四页 Markdown 文档，`.github/workflows/deploy.yml` 放自动部署工作流，`report/` 放本报告和截图，根目录放 `mkdocs.yml`、`requirements.txt`、`.gitignore` 和 `README.md`。

![mkdocs.yml 配置](images/02-mkdocs-config.png)

三个关键部分的作用（用自己的话解释）：

- **docs/**：网站的"源稿"。我写的每一页 Markdown 都在这里，MkDocs 只把这个目录里的文件渲染成网页。
- **nav**：`mkdocs.yml` 里的导航清单，决定网站顶部/侧边栏出现哪些页面、叫什么名字、按什么顺序排。路径相对 `docs/`，所以写 `index.md` 而不是 `docs/index.md`。
- **site/**：`mkdocs build` 生成的静态 HTML 产物，是"机器输出"而不是"手写内容"。它被 `.gitignore` 排除，不进入 main 分支；云端工作流每次都会重新生成它。

四页文档均包含实质内容：首页和关于页有我写的介绍与体会，关于页和 API 页含表格，使用指南和 API 页含代码块，页面之间用相对链接互相跳转。

### 2.3 本地构建与预览

在仓库根目录执行 `python -m venv .venv` 创建虚拟环境，PowerShell 中用 `.\.venv\Scripts\Activate.ps1` 激活，然后 `python -m pip install -r requirements.txt` 安装依赖。`python -m mkdocs build --strict` 严格构建通过（0.33 秒，无警告报错），再用 `python -m mkdocs serve` 启动本地预览。

![本地预览](images/03-local-preview.png)

因为 `site_url` 带了 `/my-docs/` 路径，本地预览地址是 `http://127.0.0.1:8000/my-docs/`。我逐页打开了首页、关于、使用指南、API 参考，检查了：导航四个入口齐全、关于页技术组成表格渲染正常、API 页 JSON 代码块高亮正常、首页表格中的页间链接可点击跳转。

### 2.4 Pages 设置

进入个人仓库 `Settings` → `Pages` → `Build and deployment` → `Source`，把默认的 "Deploy from a branch" 改选为 **GitHub Actions**，页面提示 "GitHub Pages source saved."。这一步告诉 GitHub：本站不用分支托管，而是接收工作流上传的构建产物来发布。

![Pages 来源设置](images/04-pages-source.png)

我没有创建 gh-pages 分支，也没有改动仓库默认权限或勾选创建/批准 PR 的选项——部署权限由工作流里的 `permissions` 字段单独授予。

### 2.5 Actions 首次构建和部署

把源码和 `deploy.yml` 一起提交推送到 main（提交 `c9a76d5`），push 命中工作流的 `paths` 过滤条件，自动触发了第 1 次运行。

![首次运行成功](images/05-actions-first-run.png)

运行记录：<https://github.com/kioren1/my-docs/actions/runs/47080975140>。`build` 任务 29 秒（取源码 → 装 Python 3.12 → 装依赖 → `mkdocs build --strict` → 上传 site 产物），`deploy` 任务 9 秒（把产物发布到 Pages），总耗时 49 秒，状态 Success。

### 2.6 网站访问与四页导航检查

打开 `https://kioren1.github.io/my-docs/`，首页正常渲染。

![公开网站](images/06-website.png)

我逐一点击了导航中的关于、使用指南、API 参考三个入口并返回首页，四页全部可访问：Material 主题样式加载正常、表格和代码块显示正常、页间相对链接跳转正确、右上角 GitHub 仓库链接可用。

### 2.7 第二次推送与自动更新验证

在 `docs/index.md` 末尾新增了一节"自动部署验证"，写入一句容易辨认的话："自动部署验证：这是我第二次推送后更新的内容。（黄家聪，2026-12-03）"。提交 `846de73` 并 push 后，**没有点任何手动运行按钮**，Actions 页面自动出现了第 2 次运行并成功（build 16s + deploy 10s，共 38s）。

![第二次运行成功](images/07a-second-run.png)

刷新公开网站（用锚点 `#_4` 定位到新小节），新增文字已出现：

![网站更新效果](images/07b-website-updated.png)

- 对应提交链接：<https://github.com/kioren1/my-docs/commit/846de73b157210f84979439b2ee18dc3f54e3fad>
- 对应 Actions 运行链接：<https://github.com/kioren1/my-docs/actions/runs/47081601729>

这证明了"推送文档 → 自动构建 → 自动部署 → 网页更新"整条链路无人工干预即可闭环。

## 3. 问题与解决

1. **本地预览地址不是根路径**：第一次打开 `http://127.0.0.1:8000/` 以为没启动成功，看终端日志才发现 serve 输出的是 `http://127.0.0.1:8000/my-docs/`。原因是 `mkdocs.yml` 中 `site_url` 带项目路径 `/my-docs/`，MkDocs 会按这个 base path 提供服务。按日志里的完整地址访问即解决。
2. **Actions 出现 2 条 warning**：两次运行的 Annotations 都提示 "Node.js 20 is deprecated…forced to run on Node.js 24"，涉及 `actions/configure-pages@v5`、`actions/upload-artifact`、`actions/deploy-pages@v4`。阅读日志后确认这是 GitHub 官方 action 运行时升级的弃用提醒，被强制在 Node 24 上正常运行，不影响构建与部署结果，故未改动作业给定的工作流版本。
3. **核对过的配置与日志**：确认 Pages Source 为 GitHub Actions（截图④）；确认 `deploy.yml` 的 `paths` 只监听 docs、mkdocs.yml、requirements.txt 和工作流自身；确认 build 日志中 `mkdocs build --strict` 无警告；确认 deploy 日志输出部署地址 `https://kioren1.github.io/my-docs/`；确认只提交报告类文件的推送不会出现在运行列表里（见第 4 节第 4 问）。

## 4. 原理理解

1. **docs/ 和 site/ 各保存什么？为什么不用手工修改 site/？**
   `docs/` 保存我手写的 Markdown 源稿，是唯一需要人维护的内容；`site/` 保存 MkDocs 把源稿渲染出来的静态 HTML/CSS/JS 产物。不手工改 `site/` 是因为它每次构建都会被整体重新生成，手工改动会在下一次构建时被覆盖丢失；正确做法永远是改 `docs/` 里的源稿，让机器重新生成产物。所以 `site/` 还被写进 `.gitignore`，根本不进仓库。

2. **本次工作流在什么情况下自动运行？**
   两种情况：一是向 `main` 分支 push 且改动命中 `paths` 过滤（`docs/**`、`mkdocs.yml`、`requirements.txt`、`.github/workflows/deploy.yml`）时自动运行；二是在 Actions 页面通过 `workflow_dispatch` 手动触发。本次两次运行都是 push 自动触发，没有用过手动按钮。

3. **build 与 deploy 两个任务有什么区别？**
   `build` 负责"生产产物"：检出源码、配置 Python、安装依赖、执行 `mkdocs build --strict`、把 `site/` 打包上传为 Pages artifact，它只需要 `contents: read` 权限。`deploy` 负责"发布产物"：通过 `needs: build` 等 build 成功后，用 `pages: write` 和 `id-token: write` 权限把 artifact 发布到 `github-pages` 环境，得到公开网址。拆成两个任务体现了最小权限原则——构建代码的过程拿不到发布权限，发布环节也不接触源码构建。

4. **只修改 report/README.md 会触发部署吗？为什么？**
   不会。`on.push.paths` 白名单里没有 `report/**`，GitHub 会跳过这次工作流。这是有意设计：报告、截图这类文件不影响网站内容，没必要为它们白跑一次构建和部署。本报告推送后 Actions 列表没有新增运行，正是预期行为。

5. **本次方案为何无需创建 gh-pages 分支？**
   传统分支发布模式要把构建产物 commit 到 gh-pages 分支供 Pages 读取；而本方案把 Pages 的 Source 设为 GitHub Actions 后，产物走的是"工作流上传 artifact → deploy-pages 官方动作发布"的通道，产物以 artifact 形式直接交给 Pages 服务，仓库里不需要也不应该存在存放产物的分支。这样 main 分支保持纯源码，历史干净，也避免了给工作流开分支写权限。

## 5. 实践体会

这次作业最大的收获是把"CI/CD"从名词变成了手感：改一行 Markdown、push、等几十秒、刷新网页看到变化，整个反馈回路短得让人上瘾。过程中也养成了看日志定位问题的习惯——预览地址、弃用警告都是靠读终端和 Actions 输出弄明白的，而不是瞎试。以后我的课程笔记和项目文档都打算用这套流水线来维护。