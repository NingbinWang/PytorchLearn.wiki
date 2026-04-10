# 基础环境
## Anaconda
安装完成Anaconda，这里就不再叙述。
## 用anacode控制python的版本
> conda create -n pytorch python==3.8

查看以下所有的环境

> conda env list

激活pytorch的相关环境

> activate pytoch

安装pytorch

> conda install pytorch==1.10.1 torchvision==0.11.2 torchaudio==0.10.1 cudatoolkit=11.3 -c pytorch

查看环境包

> conda list


## 用命令行查看英伟达显卡的支持 cuda 驱动的支持最高版本 cuda tookit

按下 win+R 组合键，打开 cmd 命令窗口。输入如下的命令：

> nvidia-smi

