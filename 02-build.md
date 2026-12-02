# 本地构建

## 目录结构

Jupyter Book 1.x 的项目只要三样东西：内容文件（`.md` / `.ipynb`）、`_config.yml`、`_toc.yml`。

```
demo1/
├── _config.yml          # 书名、作者、执行策略
├── _toc.yml             # 章节目录（书的骨架）
├── index.md             # 首页
├── 01-python.md
├── 02-build.md
├── 03-publish.md
└── demo-notebook.ipynb
```

`_toc.yml` 决定目录树，注意**文件后缀不写**：

```yaml
format: jb-book
root: index
chapters:
  - file: 01-python
  - file: 02-build
```

## 构建

```bash
cd /home/ZGYD/jupyterbook/demo1
../.venv1/bin/jupyter-book build .
```

产物在 `_build/html/`，是纯静态文件。**构建完就不再需要 Python**——
这一点很重要：整套 HTML 可以直接拷到任意服务器，包括一台没装 Python 的机器。

## 本地预览

这一步有个坑：不能直接双击 `index.html`。浏览器的 `file://` 协议会拦住一部分请求，
搜索框、侧边栏折叠会失效。必须起一个 HTTP 服务：

```bash
cd _build/html
python3 -m http.server 8000
```

然后浏览器访问 `http://localhost:8000`。

本机已经配好两个脚本，放在 `/home/ZGYD/jupyterbook/`：

| 脚本 | 作用 |
| --- | --- |
| `build-book.sh` | 重新构建整本书 |
| `serve-book.sh` | 起本地预览服务（默认 8000 端口） |

## 写稿时的迭代节奏

改完 `.md` 必须重新 `build` 一次，然后刷新浏览器。没有热更新——
这是 1.x 的短板，2.x 的 `jupyter-book start` 有热更新，但 2.x 在本机构建受限（见首页说明）。

实际用起来影响不大：这本书 4 页，构建耗时约 20 秒。

## 常见坑

**`execute_notebooks`**：`_config.yml` 里默认会**执行** notebook 来更新输出，
这会要求环境里装了对应的内核，容易报错。如果只想渲染已有输出，设成：

```yaml
execute:
  execute_notebooks: "off"
```

**中文显示**：Sphinx 默认主题对中文支持正常，但搜索索引的分词是按空格切的，
中文长句搜不出结果。正文里适度用词条式标题（`## 术语`）比长句更容易被检索到。

**路径含中文**：工作目录尽量用纯英文路径。本机的 `/home/ZGYD/jupyterbook/` 就是为此选的。
