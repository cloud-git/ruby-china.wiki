默认情况下，Mac OS X 系统已经安装好 Ruby（最新的 Mavericks 随机的 Ruby 版本为 `2.0.0p247`），安装在 `/System/Library/Frameworks/Ruby.framework/Versions/Current
` 目录下。
`**加粗**`、`*斜体*`、`~~删除线~~`
在命令行下可以直接通过以下命令，确认系统 Ruby 的版本信息：

``` bash
$ ruby --version
ruby 2.0.0p247 (2013-06-27 revision 41674) [universal.x86_64-darwin13]
```

但是，由于默认的 Ruby 安装在 `/System` 目录下，过深的、与 *nix 约定不同的目录结构对日常的开发、维护都带来许多不便。

所以，在 Mac OS X 上推荐使用 [homebrew](http://brew.sh) 来安装、管理 Ruby 的版本。

## 通过 homebrew 安装 Ruby

### 1. 首先，需要在系统上安装 homebrew

在命令行下，执行以下命令即可完成 homebrew 的安装（安装过程中将提示输入当前用户的密码）：

``` bash
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

该命令将会从 homebrew 的 GitHub 仓库抓取最新版本并自动完成安装。安装成功后，即可使用 `brew` 命令来安装 Ruby 的最新版本，以及其他工具。

> homebrew 的默认安装目录为 /usr/local，所有通过 `brew` 安装的程序都会默认安装到 `/usr/local/Cellars/程序名/版本号/` 目录下

### 2. 通过 brew 安装 Ruby 最新版本

在命令行下依次执行以下命令，即可自动完成最新版本 Ruby 的安装：

``` bash
brew update
brew install ruby
```

说明：

1. `brew update` 将会从 GitHub 上更新 brew 所支持的所有软件的版本信息，保证你能够安装到最新的版本
2. `brew install ruby` 将会从 Ruby 的 GitHub 仓库抓取最新版本的代码，并编译安装

安装成功后，重新执行 `ruby --version` 确认已成功安装了最新版本的 Ruby：

``` bash
$ ruby --version
ruby 2.1.1p76 (2014-02-24 revision 45161) [x86_64-darwin13.0]
```

### 3. 安装 Rails

和其他平台一样，通过 `gem` 命令完成 Rails 的安装：

``` bash
$ gem install rails
```

至此，你已经在你的 Mac OS X 系统上完成最新的 Ruby 以及 Rails 的安装和设置。Enjoy It！