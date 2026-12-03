# my-docs｜我的技术文档

开源软件实践课项目2：使用 MkDocs Material 搭建四页文档网站，通过 GitHub Actions 自动构建并部署到 GitHub Pages，实现"推送文档 → 自动构建 → 自动部署 → 网页更新"。

- 作者：kioren1（黄家聪）
- 在线网站：<https://kioren1.github.io/my-docs/>
- [个人实验报告](report/README.md)（含关键步骤截图与原理说明）

## 项目结构

```text
my-docs/
├── .github/workflows/deploy.yml   # 自动部署工作流
├── docs/                          # 网站内容（四页 Markdown）
├── report/                        # 作业报告与截图
├── mkdocs.yml                     # MkDocs 配置
├── requirements.txt               # Python 依赖
└── .gitignore
```

## 本地预览

```bash
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# Git Bash / macOS / Linux: source .venv/bin/activate（Git Bash 为 .venv/Scripts/activate）
python -m pip install -r requirements.txt
python -m mkdocs serve
```

浏览器打开 `http://127.0.0.1:8000/`。严格构建检查：`python -m mkdocs build --strict`。