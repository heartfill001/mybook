# 发布成网页

方案二的核心逻辑只有一句：**先有静态站点，再交给托管服务。**

本机已经跑通了本地构建，这一章讲怎么把它推到公网。完整的分步操作在
`/home/ZGYD/jupyterbook/发布到GitHub操作手册.md`，这里只讲结构和取舍。

## 已经准备好的东西

仓库骨架不是从零搭的，这几样已经在 `demo1/` 里了：

| 文件 | 作用 |
| --- | --- |
| `.gitignore` | 排除 `_build/`，产物不污染仓库 |
| `.github/workflows/deploy.yml` | 云端构建 + 发布到 `gh-pages` 分支 |
| `README.md` | 仓库首页说明 |

`/home/ZGYD/jupyterbook/publish.sh` 负责本地的 git 提交与推送。

## 关键取舍：构建放本地还是放云端

| | 本地构建后推产物 | 推源码、云端构建 |
| --- | --- | --- |
| 仓库体积 | 大（每次 7.5MB 全量覆盖） | 小（几十 KB 源文件） |
| 本机依赖 | 需要完整的 Python 环境 | 不需要 |
| 麒麟特有问题 | 可能踩到 | 完全无关 |
| 发布速度 | 快 | 等 1–2 分钟 |

选后者。原因是这台机器的限制（架构、安全策略、Node 的权限问题）在云端全部不存在，
GitHub 用的是标准 x86 Ubuntu，`pip install` 一把过。

## 云端那一步做了什么

`deploy.yml` 的逻辑很直白，四步：

1. `actions/checkout` 拉源码
2. `setup-python` 装 3.11
3. `pip install "jupyter-book<2"` + `jupyter-book build .`
4. `peaceiris/actions-gh-pages` 把 `_build/html` 推到 `gh-pages` 分支

之后在仓库 Settings → Pages 里把源指向 `gh-pages` 分支，网站就活了。

```{admonition} 一个容易配错的地方
:class: warning

Pages 的 Source 要选 **Deploy from a branch** → `gh-pages` / `(root)`。
如果选成 "GitHub Actions"，但工作流里用的是 `peaceiris` 而不是官方 `deploy-pages`，
页面会一直显示"尚未部署"，且不报错——纯静默失败，很难查。
```

## 以后更新的节奏

改 `demo1/` 下的 `.md` → 运行 `./publish.sh` → 等两分钟。

**注意：本地 `_build/html` 可以不重新构建**，云端会自己构建。
本地构建的作用只是预览效果（`./jb.sh preview`）。

## 不装任何软件也能改：网页端编辑

因为构建全部在云端完成，**改稿这件事完全可以离开本机**。三个入口，按场景选：

### 改几个字：GitHub 网页

打开 <https://github.com/heartfill001/mybook>，点进目标 `.md`，右上角**铅笔图标**，
改完点 **Commit changes** 提交到 `main` 即可。

新建文件走 **Add file → Create new file**；插图直接把图片**拖进编辑框**，会自动上传。

### 新增章节或批量改：github.dev

在仓库页面按键盘 **`.`**（英文句点），会直接进入网页版 VS Code：
<https://github.dev/heartfill001/mybook>

左侧有文件树，能同时打开多个文件，Markdown 可以按 `Ctrl+Shift+V` 预览。
**新建章节必须用它或本地**——因为要同时改 `_toc.yml`，网页单文件模式做不到。

### 想预览真实效果：仍然得靠本地

网页端两个入口都**看不到 Jupyter Book 构建后的样子**：网页编辑器只显示 Markdown 源码，
github.dev 的预览用的是通用 Markdown 渲染，不认识 `{note}`、`{tab-set}` 这类指令。

所以调排版时还是老老实实用本地 `./jb.sh watch`。

```{admonition} 网页编辑唯一要记住的坑
:class: warning

新建章节是**两步**：① 建 `.md` 文件 ② 在 `_toc.yml` 的 `chapters:` 下加一行 `- file: 文件名`
（不带 `.md` 后缀）。

只做第一步，提交会成功、构建也成功，但那一章**不会出现在书上**，而且没有任何报错。
```

## 三种托管方式的横向对比

| 方式 | 适用 | 代价 |
| --- | --- | --- |
| GitHub Pages | 外网展示、长期维护 | 需要 GitHub 账号与 Token，仓库必须公开 |
| 内网 Nginx | 公司内部文档 | 需要一台常开的机器，无鉴权 |
| 本地 HTTP 服务 | 自己写稿预览 | 关机即失效，无法分享 |

`gh-pages` 分支上的内容就是纯静态 HTML，**将来想搬到内网服务器，直接下载那个分支即可**，
不需要重新构建——这一点比想象中有用，等于免费得到一份可迁移的备份。
