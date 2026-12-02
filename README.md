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

## 三种编辑方式

### 1. 网页直接改（无需任何软件）

打开 https://github.com/heartfill001/mybook ，点进任意 `.md` 文件，右上角铅笔图标即可编辑。
改完点 **Commit changes** 提交到 `main` 分支，云端自动重建，约 1～2 分钟后线上更新。

新建文件：仓库首页 → **Add file** → **Create new file**。

### 2. 网页版 VS Code（github.dev）

在仓库页面按键盘 **`.`**（英文句点），或直接访问
https://github.dev/heartfill001/mybook

左侧有完整文件树，可同时编辑多个文件、上传图片、预览 Markdown（`Ctrl+Shift+V`）。
适合新增章节（需要同时改 `_toc.yml`）这类多文件操作。

### 3. 本地编辑（功能最全）

```bash
cd /home/ZGYD/jupyterbook
./jb.sh new 04-xxx "章节标题"   # 新建章节
./jb.sh preview                 # 本地预览
./publish.sh                    # 发布
```

## 注意

网页编辑**看不到构建后的真实效果**，只有提交后等云端构建完才能预览。
需要反复调排版时，建议用本地 `./jb.sh watch`。

新建章节务必两步都做：① 建 `.md` 文件 ② 往 `_toc.yml` 的 `chapters:` 下加一行
`- file: 文件名`（不带 `.md` 后缀）。漏掉第二步，文件能提交成功但不会出现在书上。
