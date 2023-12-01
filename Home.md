支持协议列表
VMess-TCP
VMess-mKCP
VMess-QUIC
VMess-H2-TLS
VMess-WS-TLS
VMess-gRPC-TLS
VLESS-H2-TLS
VLESS-WS-TLS
VLESS-gRPC-TLS
Trojan-H2-TLS
Trojan-WS-TLS
Trojan-gRPC-TLS
Shadowsocks
VMess-TCP-dynamic-port
VMess-mKCP-dynamic-port
VMess-QUIC-dynamic-port

机场推荐
如果你只是单纯的翻，墙需求，可以购买机场的，不用自己搭建什么的，省心省力。

机场推荐： [Just My Socks](https://on.affpass.com/go/jms)

[Just My Socks](https://on.affpass.com/go/jms) 是搬瓦工提供的 Shadowsocks & V2Ray 服务，不怕跑路，非国人商家，无须担心 IP 被墙问题。

购买教程： [Just My Socks 详细图文购买教程](https://bwgjms.com/post/how-to-buy-justmysocks/)

Xray 脚本
推荐使用 Xray 脚本，以使用最新的 VLESS-XTLS-uTLS-REALITY 协议

请看：[Xray 一键安装脚本](https://github.com/233boy/Xray/wiki/Xray%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85%E8%84%9A%E6%9C%AC)

搭建教程
如果是新手，请看：[V2Ray搭建详细图文教程](https://github.com/233boy/v2ray/wiki/V2Ray%E6%90%AD%E5%BB%BA%E8%AF%A6%E7%BB%86%E5%9B%BE%E6%96%87%E6%95%99%E7%A8%8B)

安装
系统支持：Ubuntu，Debian，CentOS，推荐使用 Ubuntu 22，谨慎使用 CentOS，脚本可能无法正常运行！

执行如下命令：
```
bash <(wget -qO- -o- https://git.io/v2ray.sh)
```

安装完成
当你执行了上面的安装命令，并且没有错误提示的话，那么你就能看到类似下面的图片
![image](https://github.com/vicoqi/vpn-v2ray/assets/17984364/f0c60702-fdcf-48e1-b393-35fa9928aeb3)


V2Ray 脚本安装完成
脚本特意弄了一个时间显示，给反馈用来检测安装时间的…

理论上，绝大多数情况下 15 秒内会安装完成，条件允许的情况下仅需一秒即可完成安装！

超过 15 秒的你应该考虑换 VPS 了，推荐使用 [搬瓦工 VPS](https://on.affpass.com/go/bwg)

为方便你快速使用，脚本在安装完成后会自动创建一个 VMess-TCP 配置。

此时你可以复制 URL 到相关软件 (例如 v2rayN) 去测试一下是否正常使用。

如果无法正常使用，请尝试使用 v2ray add ss 添加一个 SS 来再测试一下