---
title: "sandbox"
output: html_document
---
## Install R
### 前期准备
1. 判断自己的计算机是32位还是64位系统,具体操作如下：
  + 右击我的电脑->属性->系统类型->查看计算机是32为操作系统还是64位操作系统

### 安装步骤
1. 通过R的官网,[进入R的下载界面](https://mirrors.shu.edu.cn/CRAN/)
2. 判断自己的计算机是Windows系统，还是Mac系统(本次下载以Windows系统为例),因此选择**"Download R for Windows"**
3. 在"Subdirectories"列表中选择"base Binaries for base distribution. This is what you want to **install R for the first time**"选项
4. 选择最新3.5版本,因此点击["Download R 3.5.0 for Windows"](https://mirrors.shu.edu.cn/CRAN/bin/windows/base/R-3.5.0-win.exe),软件开始下载
5. 安装时首先选择使用语言：**中文(简体)**,点击确定
6. 安装路径注意不做修改,以**默认路径**直接下一步
7. 安装组件界面默认为用户安装,判断计算机是64位系统还是32位系统,64位系统则在下拉菜单中选择**64bit 默认安装**,32位系统选择**32bit 默认安装**
8. 之后一直选择**下一步**,选项中不做任何修改


## Install R Studio
### 安装步骤
1. 通过RStudio的官网,[进入RStudio的下载界面](https://www.rstudio.com/products/rstudio/download/)
2. 选择**"RStudio Desktop Open Source License"**选项下的**"DOWNLOAD"**按钮
3. 在*"Installers for Supported Platforms"*列表中选择适合本机的系统(本次下载以Windows系统为例),因此选择["RStudio 1.1.453 - Windows Vista/7/8/10"](https://download1.rstudio.org/RStudio-1.1.453.exe)开始下载
4. 安装路径界面直接选择**默认路径**点击"下一步"
5. 点击**"确定安装"**加载组件,进度条加载成功后完成安装

### 遭遇问题
1. 如果在运行RStudio时遇到截图所示的错误时需要进行如下修改![ERROR 5](https://github.com/Wenliang-He/quantbook/blob/master/wiki_images/install_RStudio_error5.png)
  + 表示软件操作权限不够,右击rstudio.exe->属性->兼容性->以管理员身份运行
2. 第一次利用RStudio创建RMarkdown时需要新加载一些程序包,因此遇到下图的选项界面选择"YES"![ERROR 5](https://github.com/Wenliang-He/quantbook/blob/master/wiki_images/install_RStudio_choose.png)


