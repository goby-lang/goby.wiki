## Setup `$GOBY_ROOT`

Goby requires environment variable `$GOBY_ROOT` for installing libraries. Add the following line to your shell config file, either `~/.bashrc`, `~/.bash_profile`, or `~/.zshrc` if you're using zsh.

```
export GOBY_ROOT=/usr/local/goby
```

You can set any path as your `$GOBY_ROOT`.

The most common messages you'll see if you do not set `$GOBY_ROOT` are 'library not found'. For example:

```ruby
require 'net/http' 
# => Internal Error: open lib/net/http/response.gb: no such file or directory
```

## Install From Source

1. You must have Golang installed
2. You must have set `$GOPATH`
3. Add your $GOPATH/bin into $PATH
4. Run following command 

```
$ go get github.com/goby-lang/goby
```

5. Run `goby -v` to verify.

## Via homebrew

**Please checkout the [latest release](https://github.com/goby-lang/goby/releases) before using this approach**

```
brew tap goby-lang/goby
brew install goby
```

However, we recommend installing `Goby` from source for now because we are evolving quickly and we don't have time to release it frequently.
