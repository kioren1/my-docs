# 使用指南

## 更新网站的完整流程

1. 修改 docs 目录中的 Markdown 文件。
2. 在本地预览并检查页面及链接。
3. 提交修改并推送到 main 分支。
4. 在 Actions 页面查看构建与部署状态。
5. 打开网站检查内容是否更新。

## 常用命令

- python -m mkdocs serve：本地预览。
- python -m mkdocs build --strict：构建网站并严格检查警告。

第一次配置环境时，建议在仓库根目录创建独立虚拟环境，避免污染系统 Python：

```bash
# 创建并激活虚拟环境（Windows PowerShell）
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 安装依赖并本地预览
python -m pip install -r requirements.txt
python -m mkdocs serve
```

浏览器打开 `http://127.0.0.1:8000/` 即可看到与线上完全一致的页面。

## 我自己踩过的几个注意点

- **nav 路径**：`mkdocs.yml` 里 `nav` 的路径是相对 `docs/` 的，写成 `docs/index.md` 会直接报错。
- **YAML 缩进**：只能用空格，混入 Tab 会导致工作流或配置解析失败。
- **触发范围**：工作流只监听 `docs/**`、`mkdocs.yml`、`requirements.txt` 和工作流文件本身，只改 `report/` 或根目录 `README.md` 不会触发部署——这是有意设计，避免改报告也白白跑一次构建。
- **缓存**：推送后网站偶尔看起来"没更新"，先用无痕窗口或强制刷新排除浏览器缓存，再去查 Actions 日志。