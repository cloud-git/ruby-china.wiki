[rbenv 命令参考][rbenv-command-ref]

## OS X

### 10.9+

先安装 Xcode Command line tools:

```sh
$ xcode-select --install
```

安装 homebrew:

```sh
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
```

安装 rbenv:

```sh
brew update
brew install rbenv ruby-build
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
echo 'export PATH="$HOME/.rbenv/shims:$PATH"' >> ~/.bash_profile
source ~/.bash_profile
```

安装 Ruby 2.1.1:

```sh
rbenv install 2.1.1
```

**小贴士**: `rbenv install -l` 可以列出所有可用版本。

全域预设使用 Ruby 2.1.1:

```sh
rbenv global 2.1.1
```

## Linux


## 延伸阅读

[使用 rbenv 安装管理 Ruby by Andor Chen](http://about.ac/2012/04/install-ruby-with-rbenv.html)


[rbenv-command-ref]: https://github.com/sstephenson/rbenv#command-reference