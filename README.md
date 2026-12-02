# 麒麟系统上的 Jupyter Book

在银河麒麟桌面操作系统 V10 SP1（aarch64）上构建并发布的 Jupyter Book 站点。

推到 GitHub 后，由 GitHub Actions 自动构建并发布到 GitHub Pages。

## 本地构建

```bash
pip install "jupyter-book<2"
jupyter-book build .
```

产物在 `_build/html/`。

## 说明

- `_config.yml` —— 书名、作者、执行策略
- `_toc.yml` —— 目录结构
- `.github/workflows/deploy.yml` —— 云端构建与发布流程
