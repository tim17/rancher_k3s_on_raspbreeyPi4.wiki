# Raspberry Pi4 集群 基于Raspbian Buster 搭建K3S集群和Rancher2.3.5

## 写在前面
设备使用的是4台树莓派4B 8G版<br>
原本是想在树莓派中直接烧录**rancherOS**，但是烧录之后无法启动。<br>
google了一下发现截止到当前版本**1.5.8**，**官方的镜像并不能支持树莓派4**。<br>
rancher os git官方 [https://github.com/rancher/os](https://github.com/rancher/os)<br>

**1.5.5**版提供了**rancheros-raspberry-pi64的镜像支持树莓派3**，但是同样**不支持树莓派4**.<br>
手里有树莓派3的朋友可以去尝试。<br>
地址在这里 [https://github.com/rancher/os/releases/download/v1.5.5/rancheros-raspberry-pi64.zip](https://github.com/rancher/os/releases/download/v1.5.5/rancheros-raspberry-pi64.zip)<br>

关于树莓派4玩家关于这个问题的讨论与挣扎在这里 [Cannot boot RancherOS on Raspberry Pi 4 #2875](https://github.com/rancher/os/issues/2875)<br>

期待未来能够早日在树莓派4上玩到rancherOS。<br>

另外，git评论中有人提到**基于K3S在Pi和其他IOT设备**上运行的另一个Rancher的项目——**k3OS**<br>
有兴致的朋友可以自己去尝试。<br>
<img width="800" alt="image" src="https://user-images.githubusercontent.com/1888585/122863172-ea817b80-d354-11eb-9525-2960fa34e266.png">
<br><br>

k3OS的中文官网<br>
[https://www.rancher.cn/k3os/](https://www.rancher.cn/k3os/)<br>
关于rancherOS和k3OS区别的一些讨论可以看这里<br>
[https://github.com/rancher/k3os/issues/201](https://github.com/rancher/k3os/issues/201)<br>
<img width="800" alt="image" src="https://user-images.githubusercontent.com/1888585/122863406-44824100-d355-11eb-8861-391111c5cad8.png">
<br><br>


## 正式开始

# 往SD卡上刷系统
首先，我在树莓派4上最终烧录的系统是 Raspbian Buster <br>
通过这个链接进去找最新的镜像来下载<br>
[http://downloads.raspberrypi.org/raspios_arm64/images/](http://downloads.raspberrypi.org/raspios_arm64/images/)<br>
我们这里用到的是这个 [2021-05-07-raspios-buster-arm64](http://downloads.raspberrypi.org/raspios_arm64/images/raspios_arm64-2021-05-28/2021-05-07-raspios-buster-arm64.zip)<br>
<img width="500" alt="image" src="https://user-images.githubusercontent.com/1888585/122952907-e4b98380-d3b0-11eb-9c1e-bfc8c64a4e19.png">
<br><br>
烧录工具使用官方的imager或者balena的etcher都可以，etcher会快一些<br>

下载地址<br>

<img height ="50" alt="image" src="https://user-images.githubusercontent.com/1888585/122865252-a7c1a280-d358-11eb-9b66-92eb3ee3c910.png"> [Raspberry Pi Imager ](https://www.raspberrypi.org/software/)
<br>
<img height ="50" alt="image" src="https://user-images.githubusercontent.com/1888585/122865289-b740eb80-d358-11eb-9f76-0840a05a8f7f.png"> [balenaEtcher](https://www.balena.io/etcher/)
<br><br>


烧录过程就非常简单
<br>
1、选择操作系统——选择"擦除"
<br>
2、选择SD卡
<br>
3、烧录 (这一步就是格式化一下这张SD卡)
<br>
<img width="600" alt="image" src="https://user-images.githubusercontent.com/1888585/122865792-87deae80-d359-11eb-83b7-648388efd021.png">

接下来继续
<br>
1、选择操作系统——选择"使用自定义镜像" 选取刚才下载到的镜像
<br>
2、选择SD卡
<br>
3、烧录 (确认后会要求输入一次密码)
<br>
<img width="600" alt="image" src="https://user-images.githubusercontent.com/1888585/122953843-850fa800-d3b1-11eb-9b79-b40b90f420cc.png">
<br><br>
等几分钟就好 
<br><br>
<img width="600" alt="image" src="https://user-images.githubusercontent.com/1888585/122954005-a83a5780-d3b1-11eb-893e-742da2bff429.png">
<br><br>
这就算弄好了 
<br><br>
<img width="600" alt="image" src="https://user-images.githubusercontent.com/1888585/122955761-f69c2600-d3b2-11eb-967f-006af791e863.png">
<br><br>
别急着拔掉SD卡，还差一步<br>
在SD卡的根目录下创建一个命名为ssh的空文件<br>
只要有这个文件，系统启动的时候就会自动开启ssh<br>
<img width="600" alt="image" src="https://user-images.githubusercontent.com/1888585/122956223-63172500-d3b3-11eb-80fc-4ca7d29acb56.png">
<br><br>

# 进入Raspbian Buster

系统刷好之后，给树莓派插上SD卡。<br>
无屏幕的情况下，有了刚才在系统boot目录下放进去的ssh空文件，这时候直接插上电源和网线就可以直接通过终端SSH访问了 <br><br>

但是首先我们要知道它自动获取的IP地址<br>
最简单的方式可以直接从路由器里找到这台新接入的设备<br>
<img width="600" alt="image" src="https://user-images.githubusercontent.com/1888585/122957073-27308f80-d3b4-11eb-8b1a-dde2c1853804.png">
<br><br>
以上面从路由里看到的IP为例<br>

通过终端直接远程登录 默认的用户名就是pi <br>

**ssh -p22 pi@192.168.31.178**

<br>
顺便一提，如果这个IP之前使用SSH登陆过的话，会出现错误（接下来第一次登入另外三台树莓派的时候默认分配到了同一个地址就会遇到） <br>

**ECDSA host key for 192.168.31.178 has changed and you have requested strict checking.**<br>
**Host key verification failed.**<br>

这是因为当前这台机器保留了上一次登录的目标服务器的缓存和公钥，清除就好<br>

终端执行命令  **ssh-keygen -R 192.168.31.178**<br>

回到 **ssh -p22 pi@192.168.31.178** 这里<br>

登录时会给你一个新的 ECDSA key 输入 **yes** 继续<br>
首次登陆的默认密码是 raspberry<br>

成功登陆后，会提示建议修改当前密码<br>
输入当前密码(raspberry) 再输入两次新密码就可以了。<br>
再次 ssh -p22 ubuntu@192.168.31.98 这次用新密码登录就可以了 
<br><br><br>


# 开启root用户登录

首先要说的是，Ubuntu发行版默认锁定了root用户，普通用户也是可以通过**sudo + 命令**来获取到root权限去执行命令。<br>
如果希望继续使用普通用户账号的话，后面如果遇到权限不足的情况，命令前面请加上**sudo**<br>
说一千道一万最终目的就是怕你把系统给玩儿坏了捅娄子。<br>
但是在家自己折腾树莓派，就不用那么谨慎了。<br>

总之，先看看这篇文章，接受一下**生产安全教育**。<br>
[Ubuntu 中的 root 用户：你应该知道的重要事情](https://zhuanlan.zhihu.com/p/104469251)<br>
<br>
三思之后，我们最终走到了这一步。<br>

**sudo su** 切换到 root 用户<br>
<img width="315" alt="image" src="https://user-images.githubusercontent.com/1888585/122872557-33d8c780-d363-11eb-9643-df8749aef983.png">
<br><br>
接着先要给root用户设置一个密码
**passwd**
<br>
<img width="400" alt="image" src="https://user-images.githubusercontent.com/1888585/122873822-d3e32080-d364-11eb-9464-d8f20582871c.png">
<br><br>

然后去修改sshd配置<br>
**vi /etc/ssh/sshd_config**<br>

找到 **PermitRootLogin prohibit-password** <br>

修改为 **PermitRootLogin yes**<br>
<img width="500" alt="image" src="https://user-images.githubusercontent.com/1888585/122873035-e0b34480-d363-11eb-9ad1-5c9b98fc78e1.png">
<br><br>

重启sshd<br>

**systemctl restart sshd**<br>

退出登录，使用root账号密码重新登入<br>
**ssh -p22 root@192.168.31.98**<br>

这下root用户就开启成功了 <br>



# 设置静态IP<br>
这一步我们继续给这台树莓派设置一个静态IP<br>
去编辑 netplan 配置文件<br>
**vi /etc/netplan/50-cloud-init.yaml**<br>
添加IP地址，网关，DNS 这里我设置为 192.168.31.81 以此为例<br>
说明:<br>
addresses: [192.168.31.81/24]  IP/24是子网掩码255.255.255.0<br>
gateway4: 192.168.31.1 这是我的路由器地址<br>
nameservers :  addresses: [114.114.114.114] 可以用 114.114.114.114 也可以用 8.8.8.8<br>
<br>
            addresses: [192.168.31.81/24]<br>
            dhcp4: no<br>
            gateway4: 192.168.31.1<br>
            optional: true<br>
            nameservers :<br>
                    addresses: [114.114.114.114]<br>
<br>
最后是这样 <br>
<br>
<img width="569" alt="image" src="https://user-images.githubusercontent.com/1888585/122874693-dabe6300-d365-11eb-80ac-39ff52444848.png">
<br>
执行 **netplan apply** 让配置生效

<br><br>
# 设置时区
通过 **date**  查看一下系统时间<br>
<img width="245" alt="image" src="https://user-images.githubusercontent.com/1888585/122878596-84075800-d36a-11eb-89be-6566b316d775.png"><br>
目前是默认的 世界标准时间(UTC) 我们需要回到亚洲来
执行 **tzselect** <br>
选择 4(Asia) 9(China) 1(Beijing) 1(Yes)<br> 
<img width="550" alt="image" src="https://user-images.githubusercontent.com/1888585/122879133-245d7c80-d36b-11eb-8684-0684a5747747.png">
<br><br>
还差一步<br>
复制文件到/etc/localtime目录下<br>
**cp /usr/share/zoneinfo/Asia/Shanghai  /etc/localtime**<br>
再看一下 **date**<br>
<img width="500" alt="image" src="https://user-images.githubusercontent.com/1888585/122879525-9209a880-d36b-11eb-906a-98ca236cfa71.png">
<br>
这就对了 <br><br>


# 切换下载源<br><br>
因为众所周知的网络原因，默认的下载源速度会很慢或无法访问。因此我们需要切换为国内的下载源。<br>
**需要注意的是**，树莓派上的ubuntu系统需要的是 **ubuntu-ports** 镜像源<br>
这里使用**中科大**的镜像地址 http://mirrors.ustc.edu.cn/ubuntu-ports <br>
[Ubuntu Ports 源使用帮助](http://mirrors.ustc.edu.cn/help/ubuntu-ports.html)<br><br>
步骤如下：<br>
**cd /etc/apt**<br>
先备份一下<br>
**cp sources.list ./sources.list.backup**<br>
然后编辑 sources.list <br>
**vi sources.list**<br>
<br>
<img width="550" alt="image" src="https://user-images.githubusercontent.com/1888585/122876724-6b963e00-d368-11eb-8d99-b2e331519951.png">
<br>
全换掉<br>
替换内容如下 <br><br>
`# 默认注释了源码仓库，如有需要可自行取消注释`<br>
`deb https://mirrors.ustc.edu.cn/ubuntu-ports/ xenial main restricted universe multiverse`<br>
`# deb-src https://mirrors.ustc.edu.cn/ubuntu-ports/ xenial main main restricted universe multiverse`<br>
`deb https://mirrors.ustc.edu.cn/ubuntu-ports/ xenial-updates main restricted universe multiverse`<br>
`# deb-src https://mirrors.ustc.edu.cn/ubuntu-ports/ xenial-updates main restricted universe multiverse`<br>
`deb https://mirrors.ustc.edu.cn/ubuntu-ports/ xenial-backports main restricted universe multiverse`<br>
`# deb-src https://mirrors.ustc.edu.cn/ubuntu-ports/ xenial-backports main restricted universe multiverse`<br>
`deb https://mirrors.ustc.edu.cn/ubuntu-ports/ xenial-security main restricted universe multiverse`<br>
`# deb-src https://mirrors.ustc.edu.cn/ubuntu-ports/ xenial-security main restricted universe multiverse`<br>
<br>
<img width="750" alt="image" src="https://user-images.githubusercontent.com/1888585/122876902-9d0f0980-d368-11eb-9505-971ff12a2f40.png">
<br>

更改完 sources.list 之后执行 

**sudo apt-get update**

更新索引使其生效

<br><br><br>
# 安装Docker

Docker官网 Ubuntu相关链接如下<br> 
[https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)
<br>
我们需要的是 **Ubuntu Focal 20.04 (LTS)** 这个版本<br>
<img width="624" alt="image" src="https://user-images.githubusercontent.com/1888585/122884877-2591a800-d371-11eb-9eae-9b9be40727b1.png">
<br><br>
如果机器上有旧版本，可以通过下面命令来删除<br>
**sudo apt-get remove docker docker-engine docker.io containerd runc**<br>
<br><br>
下面我们来用官方推荐的 Install using the repository 进行安装 <br>
先更新一下现有的package <br>
**sudo apt update** <br>
再安装一些依赖的包 HTTPS相关<br>
**sudo apt install apt-transport-https ca-certificates curl gnupg software-properties-common**<br>
<img width="298" alt="image" src="https://user-images.githubusercontent.com/1888585/122885723-eb74d600-d371-11eb-9a97-f094945798a2.png">
<br>
执行时在安装**apt-transport-https**的时候有可能会出现错误提示
**apt-transport-https : Depends: libapt-pkg5.0 (>= 1.1~exp15) but it is not going to be installed**<br>
<img width="700" alt="image" src="https://user-images.githubusercontent.com/1888585/122888299-4e676c80-d374-11eb-832a-fca6d2ed40eb.png">
<br>
不要慌，通过 **apt list --installed** 命令能发现实际上是因为系统已经安装了更高版本的 libapt<br>
<img width="538" alt="image" src="https://user-images.githubusercontent.com/1888585/122888866-d51c4980-d374-11eb-854c-be3f82f8e224.png">
<br><br>

下一步来添加Docker官方的GPG key<br>
**`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg`**<br>
<br>
还没完，继续将源导到入系统中 <br>
**`echo "deb [arch=arm64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`**
<br><br>

接下来就可以开始安装 Docker Engine 了 <br>
<br>
先执行 
**sudo apt-get update** 
把刚才添加的源更新 <br>
<br>
开始安装docker-ce<br>
**sudo apt-get install docker-ce docker-ce-cli containerd.io**
<br><br><br>
# 替换Docker镜像源
同样原因，我们需要把docker的镜像源换成国内镜像。<br>
这里依旧使用科大的镜像源 [https://docker.mirrors.ustc.edu.cn](https://docker.mirrors.ustc.edu.cn)<br>

操作方法<br>
进入/etc/docker 去查找 daemon.json 并进行修改，如果没有这个文件就直接新建一个<br>
**vi /etc/docker/daemon.json**<br>
内容如下<br>
{<br>
"registry-mirrors":["https://docker.mirrors.ustc.edu.cn"]<br>
}<br>
<br>
<img width="400" alt="image" src="https://user-images.githubusercontent.com/1888585/122892892-65a85900-d378-11eb-8d94-6e8f30f657d8.png">
<br><br>

顺便设置一下docker随开机自启动<br>
**systemctl enable docker**<br>
重启docker<br>
**systemctl restart docker**<br>
查看状态<br>
**systemctl status docker**<br>













