# Todo 清单 · Arch Linux

[Todo 清单官网](https://todo.evestudio.cn/) · [GitHub Releases](https://github.com/ovo4096/todo-list-arch/releases/latest)

本仓库只提供 Arch Linux x86_64 原生安装包和签名，不包含应用源码。首个版本为 **4.1.0-1**。

## 加入仓库

1. 下载 [发布公钥](https://github.com/ovo4096/todo-list-arch/releases/latest/download/repo-signing-key.asc)，核对公钥指纹：

```
9936 0EFC DA7F D990 ABDE D1DC 4220 E779 67AD D626
```

```sh
gpg --show-keys --fingerprint repo-signing-key.asc
sudo pacman-key --add repo-signing-key.asc
sudo pacman-key --lsign-key 99360EFCDA7FD990ABDED1DC4220E77967ADD626
```

2. 在 `/etc/pacman.conf` 末尾添加：

```ini
[todo-list]
SigLevel = Required TrustedOnly
Server = https://github.com/ovo4096/todo-list-arch/releases/latest/download
```

3. 安装：

```sh
sudo pacman -Syu todo-list
```

安装后可从应用菜单打开，不需要手动注册图标。日常运行 `sudo pacman -Syu` 即可随系统升级。这个安装包不适用于 ARM64。

## 卸载

```sh
sudo pacman -R todo-list
```
