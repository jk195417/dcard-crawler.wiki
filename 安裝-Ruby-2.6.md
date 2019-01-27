透過 RVM 安裝 Ruby 非常的簡單。

# 透過 apt 安裝可能會用到的套件

```sh
sudo apt-get install libgdbm-dev libncurses5-dev automake libtool bison libffi-dev
```

# 安裝 RVM

官方網站 [https://rvm.io/](https://rvm.io/)

```sh
# 新增 GPG key
gpg2 --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
# 安裝 rvm
\curl -sSL https://get.rvm.io | bash -s stable
# 安裝後執行此腳本
source ~/.rvm/scripts/rvm
```

# 安裝 Ruby 2.6

```sh
rvm install 2.6
rvm use 2.6 --default
ruby -v
```

# 安裝 Bundler

```sh
gem install bundler
```