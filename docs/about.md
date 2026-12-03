# 关于本项目

## 项目目标

实现从 Markdown 文档到公开网站的自动化发布。

具体来说，我希望达到三个效果：

1. 文档源码用 Git 管理，每次修改都有提交记录可追溯；
2. 推送到 `main` 分支后无需任何手动操作，网站自动构建并发布；
3. 任何人通过公开链接都能访问，不需要登录或安装任何工具。

## 技术组成

| 工具 | 作用 |
| --- | --- |
| Markdown | 编写文档内容 |
| MkDocs Material | 将文档构建成静态网站 |
| GitHub Actions | 自动执行安装、构建和部署 |
| GitHub Pages | 托管并提供网站访问地址 |

## 源码、构建产物、工作流与网站的关系

这四者的关系可以概括为一条单向流水线：

```text
docs/*.md + mkdocs.yml   （源码：我手工编写和维护）
        │  git push
        ▼
GitHub Actions 工作流    （.github/workflows/deploy.yml：自动化说明书）
        │  mkdocs build --strict
        ▼
site/                    （构建产物：机器生成的静态 HTML，不提交进仓库）
        │  upload-pages-artifact + deploy-pages
        ▼
GitHub Pages 网站        （托管结果：公网可访问的最终页面）
```

我唯一需要维护的是最上层的源码；`site/` 每次都由工作流在云端重新生成，所以它被写进了 `.gitignore`，永远不进入 `main` 分支。

## 作者的话

这个项目是我在开源软件实践课上独立完成的。之前我对 CI/CD 的理解只停留在名词上，这次亲手配置了 `permissions`、`needs`、`concurrency` 这些字段，又盯着 Actions 日志看它一步步装依赖、构建、上传、部署，才真正理解"持续部署"就是把人从重复劳动里解放出来。完整的实践过程和截图见仓库中的 [个人实验报告](https://github.com/kioren1/my-docs/blob/main/report/README.md)。