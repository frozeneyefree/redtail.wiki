`$ sudo chmod +x redtail/tools/install/ZED_SDK_Tegra_JP44_v3.2.2.run`

`$ ./redtail/tools/install/ZED_SDK_Tegra_JP44_v3.2.2.run`

`cd /etc`

`sudo gedit hosts`

在文件末尾添加

151.101.84.133 raw.githubusercontent.com

然后保存文件退出即可。

`sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak `#为防止误操作后无法恢复，先备份原文件sources.list

`sudo gedit /etc/apt/sources.list` #打开sources.list，将原来的内容使用”#”符号全部注释掉，然后在文件结尾出添加中国科学技术大学或清华的源

* 默认注释了源码镜像以提高 apt update 速度，如有需要可自行取消注释 

`deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ bionic main restricted universe multiverse `

`# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ bionic main restricted universe multiverse`

`deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ bionic-updates main restricted universe multiverse `

`# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ bionic-updates main restricted universe multiverse `

`deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ bionic-backports main restricted universe multiverse `

`# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ bionic-backports main restricted universe multiverse `

`deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ bionic-security main restricted universe multiverse `

`# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ bionic-security main restricted universe multiverse`

`sudo apt-get update`

本项目由**建模**和**平台实现**两大部分组成。

## 建模
The project's AI that enables autonomous navigation is based on a deep neural network (DNN) which can be trained from scratch using publicly available data. A few [pre-trained DNNs](../blob/master/models/pretrained/) are also available as a part of this project. In case you want to train TrailNet DNN from scratch, follow the steps on [this page](./Models).

## 平台实现
The following platforms are currently supported:
* [阿木实验室无人车](https://item.taobao.com/item.htm?spm=a312a.7700824.w5003-22617251033.7.7af0f907ub8Jgj&id=605161981364&scene=taobao_shop)

一般来说，任何使用[Pixhawk](https://pixhawk.org/)飞控的平台都可以进行部署。

# Getting started
Building a complete autonomous drone platform requires proper hardware and software configuration. 

## Jetson setup
The NVIDIA Jetson platform is used to run most of the components, such as DNN inference, the controller, and video streaming. The [Jetson setup guide](./Jetson-Setup) describes steps to install all required software and dependencies.

## GCS (Ground Control Station) setup
A laptop is a convenient way to run GCS software like [QGroundControl](http://qgroundcontrol.com/) as well to control the drone using an NVIDIA Shield or an XBox controller. Follow [these steps](./GCSSetup) to setup GCS machine.

## Simulation
It is usually a good idea to test your code in a simulator. Follow [these steps](./testing-in-simulator) to run simulations using Gazebo.

## Flying
Once the hardware and software setup steps are complete, it's time to take off! Follow [these steps](./Launch-Sequence-and-Flying) to fly the drone.

## References
* [arXiv paper](https://arxiv.org/abs/1705.02550)
* Our GTC 2017 talk: [slides](http://on-demand.gputechconf.com/gtc/2017/presentation/s7172-nikolai-smolyanskiy-autonomous-drone-navigation-with-deep-learning.pdf), [video](http://on-demand.gputechconf.com/gtc/2017/video/s7172-smolyanskiy-autonomous-drone-navigation-with-deep-learning%20(1).PNG.mp4)
* [Demo video showing 250 m autonomous flight, DNN activation and control](https://www.youtube.com/watch?v=H7Ym3DMSGms)
* [Demo video showing our record making 1 kilometer autonomous flight](https://www.youtube.com/watch?v=USYlt9t0lZY)
* [Demo video showing generalization to ground vehicle control and other environments](https://www.youtube.com/watch?v=ZKF5N8xUxfw)
* Stereo DNN, GTC18 talk: [arXiv paper](https://arxiv.org/abs/1803.09719), [Stereo DNN video demo](https://youtu.be/0FPQdVOYoAU)
