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

幫 linux user postgres 建立密碼：

```sh
sudo passwd postgres
```

於 Postgres 建立新使用者與新資料庫給自己的 linux user(以我的 aaron 為例)：

```sh
# 切換成 linux user postgres 執行 createuser
# 詳見 https://www.postgresql.org/docs/current/app-createuser.html
sudo -u postgres createuser -P -s -e aaron
# 再回到 linux user aaron 建立一個 aaron 的資料庫
createdb aaron
```

# 服務啟用與停用

```sh
sudo service postgresql stop
sudo service postgresql start
sudo service postgresql restart
```