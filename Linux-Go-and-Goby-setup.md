These are the steps required in order to prepare Go (1.9) and Goby on a clean Linux installation.

#### Install go from source (in `/usr/local`)

    $ wget https://storage.googleapis.com/golang/go1.9.linux-amd64.tar.gz -O /tmp/golang-1.9.tar.gz
    $ sudo tar xv -C /usr/local -f /tmp/golang-1.9.tar.gz
    $ sudo mv /usr/local/go /usr/local/go-1.9

#### Set the paths

The most generic solution is to use `$HOME/.bashrc`.  

Setting the `GOPATH` to `$HOME` is a common setup, and will result in the go workspace being created as `$HOME/go`.

    $ echo 'export GOPATH=$HOME' >> $HOME/.bashrc
    $ echo 'export GOBY_ROOT=$GOPATH/src/github.com/goby-lang/goby' >> $HOME/.bashrc

Add the go workspace binaries to the path:

    $ echo 'export PATH=$PATH:$GOPATH/bin' >> $HOME/.bashrc

Note that if your terminal is set to run as login shell, then you'll need to modify `$HOME/.bash_profile` instead.

#### Optionally add a shell function for selecting the Go version

    $ cat <<<'STR' >> $HOME/.bashrc
    # Switch go version; assumes that go versions are installed as `/usr/lib/go-1.X`
    function goswitch {
      if [[ "$#" != 1 ]] || [ "$1" = "-h" ] || [ "$1" = "--help" ]; then
        echo 'Usage: goswitch <version>'
      else
        export PATH=$(perl -pe 's/:\/usr\/lib\/go-\d\.\d+\/bin//' <<< $PATH)
        export PATH=$PATH:/usr/lib/go-$1/bin
      fi
    }

    # Select go
    goswitch 1.9
    STR

doing so will automatically select Go 1.9 on terminal invocation.

#### Reload the shell configuration, and download the repository:

    $ source ~/.bashrc
    $ go get github.com/goby-lang/goby

#### Happy hacking!