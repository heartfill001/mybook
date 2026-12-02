# Python 环境的真实情况

## 系统本来就带 Python

麒麟 V10 SP1 基于 Debian，预装 `/usr/bin/python3.8`。很多"麒麟装不了 Python"的说法，
其实是把两件事混在了一起：

1. **没有 Python** —— 假的，`python3 --version` 直接能出结果。
2. **没有能直接 pip 装包的 Python** —— 部分成立。系统的 Python 出于稳定考虑不装 pip，
   也不建议往上硬装第三方包，容易污染系统工具链，之后 `apt` 升级会互相打架。

正确的做法不是"装 Python"，而是**另起一个独立的 Python 环境**，和系统那个彻底隔开。

## 三条可走的路

### 路线 A：uv（本机采用）

`uv` 是用 Rust 写的 Python 版本与依赖管理器，原生支持 aarch64，单文件二进制，不需要 root：

```bash
uv venv --python 3.11 .venv1              # 自动下载 CPython 3.11
uv pip install "jupyter-book<2"
```

优点：快（几十个包十几秒）、能自己下载解释器、不依赖系统 Python。
本机已按这条路装好，环境在 `/home/ZGYD/jupyterbook/.venv1`。

如果官方源慢，加一个国内镜像：

```bash
export UV_DEFAULT_INDEX=https://pypi.tuna.tsinghua.edu.cn/simple
```

### 路线 B：miniforge（后续要装重依赖时更好）

conda-forge 对 aarch64 的预编译包覆盖最全。如果之后要装 `numpy`、`scipy`、`geopandas`
这类带 C/Fortran 扩展的包，conda 系比 pip 省心。

```bash
bash Miniforge3-Linux-aarch64.sh          # 下载地址在 conda-forge 官网
conda create -n jb python=3.11
conda activate jb
pip install "jupyter-book<2"
```

### 路线 C：系统 Python 3.8 + ensurepip

最将就。3.8 太老，Jupyter Book 1.0.4 要求 Python ≥ 3.9，走不通。不推荐。

## 关于"国产系统没有适配版"

需要拆成三层看，很多误解就出在把它们混为一谈：

| 层次 | 实际情况 |
| --- | --- |
| 解释器本身 | CPython 源码在任何 Linux 上都能编译，aarch64 是上游一等公民 |
| 预编译轮子（wheel） | PyPI 上主流科学包都已发布 `manylinux_aarch64` 轮子，无需现场编译 |
| 厂商自带的软件源 | 麒麟 / 统信的 apt 源更新慢，`apt install python3-pip` 可能装到很老的版本 |

真正让人误判"不适配"的是第三层：**源里没有，不等于装不上**。
绕开系统源，用 uv 或 conda 自建环境，问题就消失了。
