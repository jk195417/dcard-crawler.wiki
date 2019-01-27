當前最新的版本為 Ubuntu 18.04.1 LTS (Bionic Beaver)，[下載連結](https://www.ubuntu.com/download)，燒入 USB 做成開機光碟，進入主機板的 Boot Menu 透過 USB 開機安裝，安裝前建議先切出硬碟。

> 為了能使用顯示卡，請不要透過虛擬機安裝，直接安裝在硬碟上。

更新 apt：

```sh
sudo apt update
sudo apt upgrade
```

安裝常用套件：

```sh
sudo apt-get install curl ca-certificates git gnupg2
```