WSL安装记录：

0.控制面板设置

1. windows power shell
   >>wsl --set-default-version 2
   
2.>>wsl --update

3.>>wsl >>shutdown

4.https://mirrors.tuna.tsinghua.edu.cn/ubuntu-releases/22.04.5/
镜像源下载whl文件包。版本Ubuntu22.04.05 LTS
双击安装，设置密码之类

5.查看已经安装版 本 powershell
 >>wsl -l -v
 
6.设置需要默认进去的版本 powershell
>>wsl --set-default ubuntu-22.04
>>wsl 
以后进去就是 22.04版本的ubuntu

7.挂载D盘
>>cd /mnt/d