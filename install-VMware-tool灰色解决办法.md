网上很多文章说解压VMwareTools…tar.gz ；但我下载的Ubuntu 安装包里没有这个文件。综合网上文章做如下记录；

1.输入：sudo apt-get upgrade

2.输入：sudo apt-get install open-vm-tools-desktop -y

执行这两步以后发现已经安装了open-vm-tools-desktop

3.输入：sudo apt autoremove open-vm-tools //清除原先安装的 open-vm-tools

4.输入：sudo apt install open-vm-tools-desktop //重新安装

这是发现 install VMware tools 已经不是灰色了