## 系统包管理器

### ArchLinux

Archlinux 官方源已经包含最新版本的 Ruby，可以通过 `pacman` 安装：

```
$ sudo pacman -S ruby
```

### 基于 Debian 的系统

如 Ubuntu、Debian，可以通过 `apt-get` 安装：

```
$ sudo apt-get update
$ sudo apt-get install ruby-dev
```

### 基于 RedHat 的系统

如 CentOS、RHEL 或 Fedora，可以通过 `yum` 安装：

```
$ sudo yum install ruby
```

## 版本管理

如果需要安装特定版本 Ruby，或者需要在多版本间切换，可以使用 [[RVM]] 或 [[rbenv]]。