---
icon: lucide/network
date: 2026-12-22
---

# 修网络的一些破事
最近在网络工作站工作，发现一些奇特的故障，希望本文对你有所帮助。
<!-- more -->

## 单主报告网络时有时无，无法上网时天翼报错109

检查网络ip地址发现能够获取到地址。

```cmd
C:\Users\Administrator>ipconfig
Windows IP 配置
以太网适配器 以太网:
   连接特定的 DNS 后缀 . . . . . . . :
   本地链接 IPv6 地址. . . . . . . . : fe80::****:****:****
   IPv4 地址 . . . . . . . . . . . . : 172.16.***.***
   子网掩码  . . . . . . . . . . . . : 255.255.255.0
   默认网关. . . . . . . . . . . . . : 172.16.***.***
```

但是拨号一直报错109，尝试使用命令nslookup检查。发现：
```cmd
C:\Users\Administrator>nslookup
默认服务器:  [fe80::2]
Address:  fe80::2
```
这显然是不正确的。进行修复：
```cmd
>server 202.96.128.86
默认服务器:  cache-a.guangzhou.gd.cn
Address:  202.96.128.86

>www.baidu.com
服务器:  cache-a.guangzhou.gd.cn
Address:  202.96.128.86

非权威应答:
名称:    www.a.shifen.com
Addresses:  240e:ff:e020:99b:0:ff:b099:cff1
          240e:ff:e020:98c:0:ff:b061:c306
          183.2.172.177
Aliases:  www.baidu.com
```
应答成功，定位为dns问题，其转到了fe80::2这一错误的地址上

于是笔者将其电脑ipv6先行关闭。这样dns不会获取到fe80的dns，获取到正确的dns地址
 
问题得到解决

## 单主报告网络访问过慢
同样的，使用nslookup检查是否为dns问题
```cmd
C:\Users\Administrator>nslookup
默认服务器:  Unknown
Address:  172.16.2.1
```
由于学校dns~~日常发电~~导致服务访问过慢，dns回传较慢导致网速过慢

所以将dns更改为广州电信的dns`202.96.128.86；202.96.128.166`

通过控制面板修改dns问题得到解决

