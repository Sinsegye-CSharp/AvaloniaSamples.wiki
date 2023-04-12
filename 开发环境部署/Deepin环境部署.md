[[_TOC_]]

# Deepin下开发环境部署

如果要在Deepin上进行相应项目开发，需要先进行相应的dotnet环境部署，然后使用跨平台IDE Rider进行开发，由于平台限制，dotnet需要选取.net 6及以上版本。

## 1、dotnet环境安装
打开终端，并运行以下命令，添加dotnet仓库
```Bash
wget https://packages.microsoft.com/config/debian/11/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb
```
确保安装完成后，进行SDK的安装：
```Bash
sudo apt-get update && \
  sudo apt-get install -y dotnet-sdk-6.0
```
这里安装的是.net 6.0,如有需要可以运行命令``sudo apt-get install -y dotnet-sdk-7.0``安装.net 7。  

安装完成后，可以通过命令``dotnet --list-sdks``查看已安装的SDK。
## 2、Avalonia相关项目模板安装
当dotnet SDK安装完成后，就可以进行Avalonia项目的开发，但是Avalonia有其特殊的目录结构，所以他提供了一些项目模板，供我们方便快捷的进行项目创建：  

如果已经安装了.net 7 SDK，则运行以下命令进行项目模板安装：
```
dotnet new install Avalonia.Templates
```
如果只安装了.net 6未安装.net 7,则需要运行以下命令来进行安装：
```
dotnet new -i Avalonia.Templates
```
## 3、开发利器，Rider安装
[Rider](https://www.jetbrains.com.cn/rider/)是JetBrains推出的一款跨平台.net IDE，它对Avalonia具有天然的支持，我们强烈建议您使用Rider进行开发，在Linux上，目前也仅有这一款软件可以进行Avalonia开发（在Windows上，Visual Studio也支持），不过它是收费软件，提供30天的试用期，您可以试用后进行购买（Rider也会有预览版推出，不需要收费，并且可以体验Rider一些尚在开发的新功能）。

在Deepin上进行Rider安装非常简单，因为Rider已经存在于Deepin的应用商店，打开Deepin的应用商店进行安装即可。

## 4、可视化设计器安装
当上述步骤都完成以后，距离开发我们就只差一步，Avalonia插件安装，这个插件为Rider提供了可视化设计器的功能，有了这个插件，您就可以在Rider里面享受在VS中开发WPF/Winform一样的开发体验。  

首先打开您的Rider软件，在项目选择界面，找到左下角的``Configure``按钮，打开下拉框，打开``Plugins``界面
在``Plugins``界面中，搜索``Avalonia``,然后找到``AvaloniaRider``插件，点击进行安装，然后按照要求重启。   


进行完上面这几步后，恭喜您已经完成整个开发环境的搭建，接下来就可以进行项目开发了。