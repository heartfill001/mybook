# 麒麟系统上的 Jupyter Book

这是在一台 **银河麒麟桌面操作系统 V10 SP1（aarch64）** 上实际跑通的 Jupyter Book 站点，
构建过程没有任何"理论可行"，每一步都有产物。

```{admonition} 一句话结论
:class: tip

"麒麟装不了 Python""装不了 Jupyter Book"——这两个说法都不成立。
真正卡住的环节是 Node.js 的文件拷贝，而那一环可以绕过去。
```

## 三件事的实测结果

| 疑问 | 实测结论 |
| --- | --- |
| 麒麟有没有 Python？ | 有。系统自带 `3.8.10`，另有 uv 管理的 `3.11` / `3.12` |
| 能不能装 Jupyter Book？ | 能。**Jupyter Book 1.0.4** 已装好并构建成功 |
| 能不能出网页？ | 能。产物是纯静态 HTML，放到任何 Web 服务器上都能跑 |

## 关键判断：选 1.x 还是 2.x

Jupyter Book 有两条产品线，差别不是版本号，而是**内核换了个语言**：

- **1.x（Sphinx 内核，纯 Python）**：装完就能用，构建全程不碰 Node。
- **2.x（MyST 内核，Node.js）**：功能更新，但 Python 包只是一层壳，真正干活的是 Node 进程。

本机实测：2.x 能装上、命令能跑，但**构建阶段 Node 复制前端资源时返回 `EPERM`**。
同样的拷贝用 `cp`、用 Python 都正常，唯独 Node 走不通——这是系统安全策略对特定系统调用路径的限制，
不是 Jupyter Book 的问题。所以本机采用 **1.x**，稳妥可用。

若以后确实需要 2.x 的新特性，正确姿势是把构建放到云端（GitHub Actions），本机只负责写稿和推代码。

## 阅读顺序

1. [Python 环境的真实情况](01-python.md)
2. [本地构建](02-build.md)
3. [发布成网页](03-publish.md)
4. [Notebook 混排示例](demo-notebook.ipynb)
