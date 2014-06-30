RVM 是一个用于安装、管理 Ruby，并且允许在多个版本间切换的命令行工具。项目主页为：https://rvm.io/ 。

当前 RVM 支持主流 Linux 发行版和 Mac OS X，并不支持 Windows。2.0 版本 RVM 计划添加 Windows 支持。

## RVM 是否必须？

RVM 让安装特定版本 Ruby 的过程更简单，但没有 RVM 也可以用其他方法安装：

- 某些 Linux 发行版预装了 Ruby，可以在命令行输入 `ruby -v` 查看版本，或者阅读 [[Linux 上安装 Ruby]]
- Mac OS X 已经预装了 Ruby，可以在命令行输入 `ruby -v` 查看版本。
- Windows 没有预装 Ruby，http://rubyinstaller.org/ 项目，提供了简化的安装包。
- 从源码安装 https://www.ruby-lang.org/zh_cn/downloads/

## 安装 RVM

在终端输入：

```
$ \curl -sSL https://get.rvm.io | bash
```

要注意的是，RVM 默认需要 [[login shell]] 载入配置文件，你需要把终端设置成 login shell 模式，不同的终端设置方法如下：

- [gnome-terminal](https://rvm.io/integration/gnome-terminal) （适用于 Ubuntu）
- [Konsole](https://rvm.io/integration/konsole)（适用于 Kubuntu）

## 使用

列出所有支持的 Ruby 版本：

```
$ rvm list known
```

安装 MRI 2.1.2 版本的 Ruby：

```
$ rvm install 2.1.2
```

将 MRI 2.1.2 设置为默认：

```
$ rvm use --default 2.1.2
```

使用系统预装的 Ruby：

```
$ rvm use system
```

更多的使用方法，阅读官方文档 https://rvm.io/ 。