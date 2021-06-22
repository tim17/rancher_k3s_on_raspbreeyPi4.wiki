# Raspberry Pi4 集群 基于Ubuntu20.04 搭建K3S集群和Rancher2.3.5

## 写在前面
设备使用的是4台树莓派4B 8G版
原本是想在树莓派中直接烧录**rancherOS**，但是烧录之后无法启动。google了一下发现截止到当前版本**1.5.8**，**官方的镜像并不能支持树莓派4**。
rancher os git官方 [https://github.com/rancher/os](https://github.com/rancher/os)

**1.5.5**版提供了**rancheros-raspberry-pi64的镜像支持树莓派3**，但是同样**不支持树莓派4**.
手里有树莓派3的朋友可以去尝试。
地址在这里 [https://github.com/rancher/os/releases/download/v1.5.5/rancheros-raspberry-pi64.zip](https://github.com/rancher/os/releases/download/v1.5.5/rancheros-raspberry-pi64.zip)

关于树莓派4玩家关于这个问题的讨论与挣扎在这里 [Cannot boot RancherOS on Raspberry Pi 4 #2875](https://github.com/rancher/os/issues/2875)

期待未来能够早日在树莓派4上玩到rancherOS。

另外，git评论中有人提到**基于K3S在Pi和其他IOT设备**上运行的另一个Rancher的项目——**k3OS**，有兴致的朋友可以自己去尝试。








