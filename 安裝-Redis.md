# 安裝

```sh
sudo apt update
sudo apt install redis-server
```

# 設定
到 `/etc/redis/redis.conf` 把 supervised 改成 `systemd`，並且確認 dir 的值為 `/var/lib/redis`：

```.conf
supervised systemd
dir /var/lib/redis
```

# 參考
https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-redis-on-ubuntu-18-04