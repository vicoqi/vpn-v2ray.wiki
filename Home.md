也可以参考这个文件：https://toutyrater.github.io/prep/install.html
里面有时间校准的方式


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

## 管理面板
安装完成后，输入 v2ray 就能看到管理面板，如下图片所示
![image](https://github.com/vicoqi/vpn-v2ray/assets/17984364/879f4d69-6251-44ee-9ae4-c6cd8ebd6e5b)

提示，如果你不想执行任何功能，直接按 Enter 回车退出即可。

## 无法使用
无法使用一般都是两种情况，一是无法连接上端口，二是客户端内核支持有问题。

如果你的 VPS 有外部防火墙，请确保你已经开放了端口

测试端口是否能连接上：

打开：https://tcp.ping.pe/

写上你的 VPS IP 跟端口；内容为 ip:端口，示例：1.1.1.1:443，然后点击 Go；或者直接回车

如果显示 successful；证明端口能连接；如果显示 failed；那是无法连接上端口。

提醒，你可以使用 v2ray ip 查看 VPS IP。

关闭防火墙，执行如下命令：
```
systemctl stop firewalld; systemctl disable firewalld; ufw disable
```

关闭防火墙之后再测试一下端口是否通，如果不通，你可能还有外部防火墙没关，必须要能连接上端口才能正常使用。

如果能连接上端口，那就继续

使用 `v2ray add ss` 添加一个 SS 看看能不能正常使用，如果正常使用，证明运行没有问题。

提醒，默认安装的 V2Ray 内核为最新版本

如果无法使用，可能是你客户端的内核太旧

请尝试使用不同的客户端进行测试；比如 v2rayN；v2rayNG 等

请尝试设置 VMessAEAD，某些客户端会有相关选项

某些客户端得把 额外id(alterid) 填写为 0；比如垃圾苹果那边的东西

解决方案一，请尝试将服务器端的内核版本降级

使用 v2ray update core 4.45.2 降级即可

解决方案二，升级客户端内核
`备注，请尽量将客户端内核和服务器端内核保持一致！内核版本低于 5 可能会出现莫名其妙的问题`

## 快速入门

V2Ray 脚本简化了很多流程，例如我们常用的是 (添加、更改、查看、删除) 配置，以下内容让你可以快速掌握使用

添加配置：

v2ray add -> 添加配置

v2ray add ss -> 添加一个 Shadowsocks 配置

v2ray add tcp -> 添加一个 VMess-TCP 配置

v2ray add kcpd -> 添加一个 VMess-mKCP-dynamic-port 动态端口配置

备注，使用 v2ray add 添加配置的时候，仅 *TLS 相关协议配置必须提供域名，其他均可自动化处理。

如需查看更多 add 参数用法，请查看下面的 add 说明

–

更改配置：

v2ray change -> 更改配置

v2ray change tcp -> 更改 TCP 相关配置

v2ray change tcp port auto -> 更改 TCP 相关配置的端口，端口使用自动创建，也可以使用 v2ray port tcp auto

v2ray change kcp id auto -> 更改 mKCP 相关配置的 UUID，UUID 使用自动创建，也可以使用 v2ray id tcp auto

如需查看更多 change 参数用法，请查看下面的 change 说明

–

查看配置：

v2ray info -> 查看配置

v2ray info tcp -> 查看 TCP 相关配置

v2ray info kcp -> 查看 kcp 相关配置

–

删除配置：

v2ray del -> 删除配置

v2ray del kcp -> 删除 KCP 相关配置

v2ray del tcp -> 删除 TCP 相关配置

提醒，谨慎使用 del 参数

–

非常棒！你已经掌握最常用的功能 (添加、更改、查看、删除)

add / change / info / del ： 添加、更改、查看、删除

对于绝大多数用户来说

使用 v2ray add 添加配置，使用 v2ray change v2ray info v2ray del 来 (更改、查看、删除) 配置即可。
`提醒，如果只匹配到一个配置时则自动选择该配置，否则将显示匹配到的配置列表，要求选择其中一个配置`

## add

#### add 参数是用来添加配置的

备注：可选参数中使用 auto 代替即是让脚本自动化处理相关参数

用法：`v2ray add [protocol] [args... | auto]`

举例：
v2ray add
v2ray add h2
v2ray add ws
v2ray add ss
v2ray add tcp
v2ray add kcpd

提醒，当 `可选参数` 不存在时，即默认为 auto，仅 *TLS 协议配置的域名无法自动处理。

例如，`v2ray add tcp` 等于 `v2ray add tcp auto auto auto`



#### 添加一个 VMess-(TCP/mKCP/QUIC) 配置
可选参数：端口，UUID，伪装类型
用法：v2ray add [tcp | kcp | quic] [port] [uuid] [type]
举例：

v2ray add tcp -> 添加一个 VMess-TCP 配置

v2ray add kcp -> 添加一个 VMess-mKCP 配置

v2ray add quic -> 添加一个 VMess-QUIC 配置

v2ray add tcp 233 auto http -> 端口使用 233，伪装类型使用 http

v2ray add kcp 234 auto dtls -> 端口使用 234，伪装类型使用 dtls

v2ray add quic 235 auto wechat-video -> 端口使用 235，伪装类型使用 wechat-video


#### 添加一个 VMess-(TCP/mKCP/QUIC) 动态端口配置
可选参数：端口，UUID，伪装类型，动态开始端口，动态结束端口
用法：v2ray add [tcpd | kcpd | quicd] [port] [uuid] [type] [start] [end]
举例：

v2ray add tcpd -> 添加一个 VMess-TCP 动态端口配置

v2ray add kcpd -> 添加一个 VMess-mKCP 动态端口配置

v2ray add quicd -> 添加一个 VMess-QUIC 动态端口配置

v2ray add tcpd 223 auto http 2333 3333 -> 端口使用 233，伪装类型使用 http，动态端口使用 2333-3333

v2ray add kcpd auto auto dtls 2333 2444 -> 伪装类型使用 dtls，动态端口 2333-2444

v2ray add quicd 456 auto dtls 4567 5678 -> 端口使用 456，伪装类型使用 dtls，动态端口使用 4567-5678

