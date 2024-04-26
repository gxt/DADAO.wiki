
# 安装指南

以下操作是基于Ubuntu 22.04操作系统。

## 安装前的准备

DADAO系统的构建过程建议 ***提前*** 将所需的官方代码仓库下载到本地。

大部分仓库都可以从github上下载，qemu及其submodules需要从gitlab上下载。
下载完成后，请把以下配置添加到个人目录下的 `.gitconfig` 文件，以便后续的 `git clone` 和 `git submodule` 等命令可以从本地获取仓库。

```ini
[url "file:///pub/GITHUB/"]
    insteadOf = https://github.com/
[url "file:///pub/GITLAB/"]
    insteadOf = https://gitlab.com/
```

- 这里采用的目录是 `/pub/GITHUB/` 和 `/pub/GITLAB/` ，请根据实际目录进行修改
- 需要保持相同的子目录结构和名称，以解决仓库中含有submodule时的情况
- 小技巧：部分代码仓库太大，而且下载速度慢，下载的时候经常在超过1GB时出错退出；因此，在无需构建完整的源代码仓库的情况下，可以在git-clone或git-fetch命令时增加选项 `--depth 100`。

构建一台开发服务器，需要安装一些必要的软件包，如下：

```sh
sudo apt install build-essential flex bison m4 libtool texinfo
sudo apt install autoconf2.64 autoconf2.69
```

### 工具链：Toolchain

工具链包括以下系统软件：`gcc` `binutils` `newlib`

构建gcc需要安装以下软件包：

```sh
sudo apt install libgmp-dev libmpfr-dev libmpc-dev
```

### 运行环境：Environment

运行环境包括以下系统软件：`linux`

### 模拟环境：Simulation

模拟环境包括以下系统软件：`qemu`

构建qemu还需要安装以下软件包：

```sh
sudo apt install pkg-config libglib2.0-dev ninja-build libpixman-1-dev libncurses-dev
```

### 仿真环境

仿真环境包括：`chipyard`

构建chipyard还需要安装以下软件包：

```sh
sudo apt install device-tree-compiler default-jre scala verilator
```

## 安装过程

DADAO已经将需要执行的命令整理到Makefile中，因此，以下的make命令都需要在DADAO的目录下执行。

### 工具链的构建和安装

当前版本支持 `dadao-unknown-elf` 工具链的构建，命令如下：

```sh
make tch-elf-highfive
```

- `dadao-unknown-elf` 工具链采用的是 `newlib` 库，并且只支持静态链接
- 工具链的构建需要 *提前* 准备好内核的头文件，相关命令已包含在newlib的构建命令中

### 模拟环境的构建和安装

Qemu模拟环境的构建，命令如下：

```sh
make sim-highfive
```

### 仿真环境的构建

Chipyard仿真环境的构建，命令如下：

```sh
make soc-highfive
```

## 测试方法

### 指令系统测试

在模拟环境和仿真环境下，分别采用以下两个命令进行指令系统的测试：

```sh
make tests-isa-qemu-highfive
make tests-isa-bare-highfive
```

其中，qemu指的是qemu模拟环境，bare指的是chipyard仿真环境。
如果一切顺利的话，会在终端上看到每条指令的测试输出，PASS或FAIL。

### 基准测试程序

在模拟环境下，可以测试多个基准测试程序：

```sh
make tests-bmarks-qemu-dhrystone-highfive
make tests-bmarks-qemu-embench-highfive
make tests-bmarks-qemu-coremark-highfive
make tests-bmarks-qemu-mibench-highfive
```

在仿真环境下，可以运行dhrystone测试：

```sh
make tests-bmarks-bare-highfive
make chipyard-0107-run-binary
```

前一个命令是编译过程，后一个命令是仿真过程。

## 遇到问题如何解决

遇到错误，首先需要查看和分析Makefile运行到哪个命令，在此过程中，需要查看 `__log` 目录下的对应输出，包括 `stdout` 输出和 `stderr` 输出。
