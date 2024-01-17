# 1. OneDrive获取API

1. 应用注册

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240116-165811.png" alt="Image Description" width="700">
</p>


2. 新注册

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240116-171113.png" alt="Image Description" width="700">
</p>

3. 注册应用程序

填写名称，选择账户类型以及重定向URL，参考图中参数进行设置

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240116-171551.png" alt="Image Description" width="700">
</p>


4. 获取应用程序ID

创建成功后，复制并保存好应用程序ID，注意此处的ID为**客户端ID**，后续配置rclone时会用到

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240116-171926.png" alt="Image Description" width="700">
</p>


5. 点击证书和密码，添加**客户端密码**（有效期24个月）

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240116-173242.png" alt="Image Description" width="700">
</p>


6. 复制保存客户端密码

注意此处的值对应**客户端密码**，后续配置rclone时会用到

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240116-173545.png" alt="Image Description" width="700">
</p>

7. 设置API权限

点击 Microsofr Graph

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240116-174848.png" alt="Image Description" width="700">
</p>

选择`委托的权限`

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240116-175108.png" alt="Image Description" width="700">
</p>

选择相应权限，可在搜索栏中快速检索权限

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240116-175734.png" alt="Image Description" width="700">
</p>

添加如下所示的6个权限

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240116-175603.png" alt="Image Description" width="700">
</p>


### 参考资料

1. OneDrive API 申请：https://kkxz.xyz/index.php/archives/83.html
2. Onedrive云存储自建API：https://blog.csdn.net/Roger_Spencer/article/details/134001696



# 2. 在本地和云服务器安装配置rclone

### 1. 本地配置rclone

1. 下载rclone

网址：https://rclone.org/downloads/

2. 解压缩并授权账户

对**rclone-v1.65.1-windows-amd64.zip**进行解压缩，进入到解压缩后的文件夹中代开cmd窗口，运行如下命令

```
rclone authorize "onedrive" "Client_ID" "Client_secret"
```

将`"Client_ID" "Client_secret"`替换为上述申请OneDrive API时获取的客户端ID和密码

3. 运行上述命令后会在默认浏览器中打开如下窗口进行确认

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240117-161603.png" alt="Image Description" width="350">
</p>

点击而接受后会返回如下success的提示

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240117-161757.png" alt="Image Description" width="500">
</p>

4. cmd窗口返回token

成功后返回的字符串如下，复制`{xxxxxxxxx}`之间的部分

```
Paste the following into your remote machine --->
{"access_token":"xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx","expiry":"2024-01-17T17:17:36.4788128+08:00"}
<---End paste
```

### 2. 云服务器安装rclone

Linux/macOS/BSD系统上安装rclone的脚本如下

```
sudo -v ; curl https://rclone.org/install.sh | sudo bash
```
安装成功后会有如下提示

```
rclone v1.65.1 has successfully installed.
Now run "rclone config" for setup. Check https://rclone.org/docs/ for more details.
```

### 3. 云服务器配置rclone

```
rclone config
```

```

```





### 参考资料

- Rclone 进阶使用教程 - 自建私有 API 挂载 OneDrive ：https://p3terx.com/archives/rclone-connect-onedrive-with-selfbuilt-api.html





