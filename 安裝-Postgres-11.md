# 安裝 Postgres 11

建立檔案 /etc/apt/sources.list.d/pgdg.list 把 Postgres  的 repository 加入 apt 的來源中：

```sh
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
```

新增 apt key：

```sh
curl https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
```

安裝 Postgres 11

```sh
sudo apt-get update
sudo apt-get install postgresql-11
```

安裝 libpq 套件：

```sh
sudo apt-get install libpq-dev
```

# 設定



# 服務啟用與停用

```sh
sudo service postgresql stop
sudo service postgresql start
sudo service postgresql restart
```