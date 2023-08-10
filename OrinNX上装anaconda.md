
![输入图片说明](https://foruda.gitee.com/images/1691649260301691946/cf1b809c_8668676.png "屏幕截图")



在 Ubuntu 18.04 上安装 Anaconda，您可以按照以下步骤进行操作：

1. 在浏览器中打开 Anaconda 官方网站：https://www.anaconda.com/products/individual#linux。
2. 在网页上滚动到 "Anaconda Installers" 部分，并找到 "Linux" 标签下的 "64-Bit (x86) Installer"。点击该链接以下载安装程序（通常是一个.sh 文件）。
3. 打开终端。您可以使用快捷键 Ctrl + Alt + T 打开一个新的终端窗口。
4. 导航到您下载安装程序的目录。例如，如果您将安装程序保存在 "Downloads" 文件夹中，则可以使用以下命令导航到该目录：
   
   ```
   cd ~/Downloads
   ```

5. 授予安装程序执行权限。运行以下命令来为安装程序添加执行权限：
   
   ```
   chmod +x Anaconda*.sh
   ```

6. 运行安装程序。使用以下命令来运行安装程序，并按照安装向导中的提示进行操作：
   
   ```
   ./Anaconda*.sh
   ```

7. 安装过程会要求您阅读许可协议并接受它。然后，将会询问您选择安装路径，默认情况下是在用户主目录下创建 ".conda" 文件夹。您可以根据需要进行更改。
8. 安装完成后，您需要关闭并重新启动终端，以使环境变量生效。或者，您可以运行以下命令来刷新当前终端的环境变量：
   
   ```
   source ~/.bashrc
   ```

9. 您可以通过运行以下命令来验证 Anaconda 是否安装成功：
   
   ```
   conda --version
   ```

   如果显示了 Conda 的版本号，则表示安装成功。

现在您已经成功在 Ubuntu 18.04 上安装了 Anaconda。您可以使用 conda 命令来管理和创建 Python 环境，并安装所需的包和库。请注意，在使用 Anaconda 进行开发时，建议使用 conda 创建和管理环境，以隔离项目的依赖关系并确保环境的一致性。

https://blog.csdn.net/weixin_54251829/article/details/120672177
![输入图片说明](https://foruda.gitee.com/images/1691651154185930604/8e61d513_8668676.png "屏幕截图")

https://betheme.net/houduan/88845.html?action=onClick
![输入图片说明](https://foruda.gitee.com/images/1691651240775842965/e938e525_8668676.png "屏幕截图")


https://www.anaconda.com/download#downloads
![输入图片说明](https://foruda.gitee.com/images/1691649316639175973/4e66ed93_8668676.png "屏幕截图")

下下来就是一个.sh

![输入图片说明](https://foruda.gitee.com/images/1691651373134999125/646af778_8668676.png "屏幕截图")

我发现这对应的python3.11


![输入图片说明](https://foruda.gitee.com/images/1691653668924766081/fb90283a_8668676.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1691653800179078284/77b40925_8668676.png "屏幕截图")\
![输入图片说明](https://foruda.gitee.com/images/1691653822046003392/3ff3f4aa_8668676.png "屏幕截图")

![输入图片说明](https://foruda.gitee.com/images/1691653873536976777/fdffec7f_8668676.png "屏幕截图")