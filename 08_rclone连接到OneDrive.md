# 1. OneDrive获取API

1. 点击应用注册

登录azure，点击`所有服务`，在`标识`分类中找到`应用注册`

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240116-165811.png" alt="Image Description" width="700">
</p>


2. 点击新注册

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



# 2. 在本地获取rclone token

### 1. 在本地获取rclone用于onedrive账户验证token

1. 下载rclone

网址：https://rclone.org/downloads/

选择windows版本的的压缩包`rclone-v1.65.1-windows-amd64.zip`

2. 解压缩并授权账户

对rclone压缩包进行解压缩，进入到解压缩后的文件夹中，打开cmd窗口，运行如下命令

```
rclone authorize "onedrive" "Client_ID" "Client_secret"
```

将`"Client_ID" "Client_secret"`替换为上述申请OneDrive API时获取的`客户端ID和密码`

3. 运行上述命令后会在默认浏览器中打开如下窗口进行确认

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240117-161603.png" alt="Image Description" width="350">
</p>

点击而接受后会返回如下success的提示，并在cmd窗口中返回token，该token之后会被用于云服务器上rclone对于onedrive账号的验证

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

# 3. 云服务器安装和配置rclone

Linux/macOS/BSD系统上安装rclone的脚本如下，查看[官方安装教程](https://rclone.org/install/)

```
sudo -v ; curl https://rclone.org/install.sh | sudo bash
```
安装成功后会有如下提示

```
rclone v1.65.1 has successfully installed.
Now run "rclone config" for setup. Check https://rclone.org/docs/ for more details.
```

### 1. 云服务器配置rclone

1. 输入如下命令进行rclone配置

```
rclone config
```

```
(base) root@ubuntu-s-1vcpu-1gb-sgp1-01:/home/00_software/rclone# rclone confi
2024/01/17 17:14:56 NOTICE: Config file "/root/.config/rclone/rclone.conf" no
No remotes found, make a new one?
n) New remote
s) Set configuration password
q) Quit config
n/s/q> n
```

2. `n/s/q> `选择`n`，新建一个远程连接，下面提示输入自定义远程连接的名字`do1-1`

```
Enter name for new remote.
name> do1-1
```

3. 然后会列出多种云存储服务，输入`Microsoft OneDrive`对应的序号 34 即可

```
Option Storage.
Type of storage to configure.
Choose a number from below, or type in your own value.
 1 / 1Fichier
   \ (fichier)
 2 / Akamai NetStorage
   \ (netstorage)
 3 / Alias for an existing remote
   \ (alias)
 4 / Amazon Drive
   \ (amazon cloud drive)
 5 / Amazon S3 Compliant Storage Providers including AWS, Alibaba, ArvanCloud, Ceph, ChinaMobile, Cloudflare, DigitalOcean, Dreamhost, GCS, HuaweiOBS, IBMCOS, IDrive, IONOS, LyveCloud, Leviia, Liara, Linode, Minio, Netease, Petabox, RackCorp, Rclone, Scaleway, SeaweedFS, StackPath, Storj, Synology, TencentCOS, Wasabi, Qiniu and others
   \ (s3)
 6 / Backblaze B2
   \ (b2)
 7 / Better checksums for other remotes
   \ (hasher)
 8 / Box
   \ (box)
 9 / Cache a remote
   \ (cache)
10 / Citrix Sharefile
   \ (sharefile)
11 / Combine several remotes into one
   \ (combine)
12 / Compress a remote
   \ (compress)
13 / Dropbox
   \ (dropbox)
14 / Encrypt/Decrypt a remote
   \ (crypt)
15 / Enterprise File Fabric
   \ (filefabric)
16 / FTP
   \ (ftp)
17 / Google Cloud Storage (this is not Google Drive)
   \ (google cloud storage)
18 / Google Drive
   \ (drive)
19 / Google Photos
   \ (google photos)
20 / HTTP
   \ (http)
21 / Hadoop distributed file system
   \ (hdfs)
22 / HiDrive
   \ (hidrive)
23 / ImageKit.io
   \ (imagekit)
24 / In memory object storage system.
   \ (memory)
25 / Internet Archive
   \ (internetarchive)
26 / Jottacloud
   \ (jottacloud)
27 / Koofr, Digi Storage and other Koofr-compatible storage providers
   \ (koofr)
28 / Linkbox
   \ (linkbox)
29 / Local Disk
   \ (local)
30 / Mail.ru Cloud
   \ (mailru)
31 / Mega
   \ (mega)
32 / Microsoft Azure Blob Storage
   \ (azureblob)
33 / Microsoft Azure Files
   \ (azurefiles)
34 / Microsoft OneDrive
   \ (onedrive)
35 / OpenDrive
   \ (opendrive)
36 / OpenStack Swift (Rackspace Cloud Files, Blomp Cloud Storage, Memset Memstore, OVH)
   \ (swift)
37 / Oracle Cloud Infrastructure Object Storage
   \ (oracleobjectstorage)
38 / Pcloud
   \ (pcloud)
39 / PikPak
   \ (pikpak)
40 / Proton Drive
   \ (protondrive)
41 / Put.io
   \ (putio)
42 / QingCloud Object Storage
   \ (qingstor)
43 / Quatrix by Maytech
   \ (quatrix)
44 / SMB / CIFS
   \ (smb)
45 / SSH/SFTP
   \ (sftp)
46 / Sia Decentralized Cloud
   \ (sia)
47 / Storj Decentralized Cloud Storage
   \ (storj)
48 / Sugarsync
   \ (sugarsync)
49 / Transparently chunk/split large files
   \ (chunker)
50 / Union merges the contents of several upstream fs
   \ (union)
51 / Uptobox
   \ (uptobox)
52 / WebDAV
   \ (webdav)
53 / Yandex Disk
   \ (yandex)
54 / Zoho
   \ (zoho)
55 / premiumize.me
   \ (premiumizeme)
56 / seafile
   \ (seafile)
```

4. 接下来提示输入`客户端ID`和`客户端密码`，将onedrive api申请时获取的client_id和client_secret输入即可

```
Option client_id.
OAuth Client Id.
Leave blank normally.
Enter a value. Press Enter to leave empty.
client_id> 8acxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

Option client_secret.
OAuth Client Secret.
Leave blank normally.
Enter a value. Press Enter to leave empty.
client_secret> 69xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

5. 提示选择onedrive云服务的区域，选择`Microsoft Cloud Global`对应的序号1即可

```
Option region.
Choose national cloud region for OneDrive.
Choose a number from below, or type in your own string value.
Press Enter for the default (global).
 1 / Microsoft Cloud Global
   \ (global)
 2 / Microsoft Cloud for US Government
   \ (us)
 3 / Microsoft Cloud Germany
   \ (de)
 4 / Azure and Office 365 operated by Vnet Group in China
   \ (cn)
region> 1
```

6. 提示是否需要进行高级配置，选择 n 对应的 No 即可

```
Edit advanced config?
y) Yes
n) No (default)
y/n> n
```

7. 提示是否要用web浏览器进行rclone对远程连接的验证？由于是在ubuntu云服务器上操作，选择 n 即可，后续可以通过token进行验证

```
Use web browser to automatically authenticate rclone with remote?
 * Say Y if the machine running rclone has a web browser you can use
 * Say N if running rclone on a (remote) machine without web browser access
If not sure try Y. If Y failed, try N.

y) Yes (default)
n) No
y/n> n
```

8. 提示输入token进行验证，将之前获取的`{"xxxxxxxxxxxxxxxxxxxxxx"}`token输入即可

```
Option config_token.
For this to work, you will need rclone available on a machine that has
a web browser available.
For more help and alternate methods see: https://rclone.org/remote_setup/
Execute the following on the machine with the web browser (same rclone
version recommended):
	rclone authorize "onedrive" "eyJjbGllbnRfaWQiOiI4YWNhNzkzYy1hODRiLTQ5NWYtYmI3Yi1jN2NmYzk3ZGNiMDgiLCJjbGllbnRfc2VjcmV0IjoiNjlIOFF+a2o2LVJ4eXZYZHljRDM4eTVPMnZfdGx3V3VQdXlidmR6bSJ9"
Then paste the result.
Enter a value.
config_token> {"access_token":"xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx","expiry":"2024-01-17T17:17:36.4788128+08:00"}
```

9. 选择验证类型，结合自身情况，选择` 1 / OneDrive Personal or Business`即可

```
Option config_type.
Type of connection
Choose a number from below, or type in an existing string value.
Press Enter for the default (onedrive).
 1 / OneDrive Personal or Business
   \ (onedrive)
 2 / Root Sharepoint site
   \ (sharepoint)
   / Sharepoint site name or URL
 3 | E.g. mysite or https://contoso.sharepoint.com/sites/mysite
   \ (url)
 4 / Search for a Sharepoint site
   \ (search)
 5 / Type in driveID (advanced)
   \ (driveid)
 6 / Type in SiteID (advanced)
   \ (siteid)
   / Sharepoint server-relative path (advanced)
 7 | E.g. /teams/hr
   \ (path)
config_type> 1
```

10. 接着需要进一步选择核对自己的onedrive账户

```
Option config_driveid.
Select drive you want to use
Choose a number from below, or type in your own string value.
Press Enter for the default (afd2dca4aabf9e92).
 1 /  (personal)
   \ (afd2dca4aabf9e92)
config_driveid> 1

Drive OK?

Found drive "root" of type "personal"
URL: https://onedrive.live.com/?cid=xxxxxxxxxxxxxxxxx

y) Yes (default)
n) No
y/n> y
```

11. 最后会显示输入的客户端ID，密码和token，进行最后的确认

```
Configuration complete.
Options:
- type: onedrive
- client_id: 8xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
- client_secret: 69xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
- token: {"access_token":"xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx","expiry":"2024-01-17T18:24:42.074970193+08:00"}
- drive_id: axxxxxxxxxxxxx
- drive_type: personal
Keep this "do1-1" remote?
y) Yes this is OK (default)
e) Edit this remote
d) Delete this remote
y/e/d> y
```

12. 输入 y 创建远程连接，显示如下，输入 q 可以退出配置

```
Current remotes:

Name                 Type
====                 ====
do1-1                onedrive

e) Edit existing remote
n) New remote
d) Delete remote
r) Rename remote
c) Copy remote
s) Set configuration password
q) Quit config
e/n/d/r/c/s/q> q
```

### 2. 上传和下载测试

1. 上传测试，替换`do1-1`为上述创建的远程name，提前在onedrive上创建好`01_test/`目录

在本地创建一个文本文件，然后通过 rclone 工具将该文件复制到远程位置的指定目录下。

```sh
echo "Hello, this is a test file" > test.txt && rclone copy test.txt do1-1:01_test/
```

其中：

- `echo "Hello, this is a test file" > test.txt`: 创建一个名为 "test.txt" 的文本文件，并将字符串 "Hello, this is a test file" 写入该文件。

- `rclone copy test.txt do1-1:01_test/`: 使用 rclone 工具将本地的 "test.txt" 文件复制到远程位置 "do1-1" 下的 "01_test" 目录中。


2. 下载测试

将远程位置 `"do1-1:01_test/test.txt"` 下载到当前目录下

```
rclone copy do1-1:01_test/test.txt ./
```

3. 查看远程目录结构

```
rclone ls do1-1:
```

4. 远程复制

使用 rclone 将本地 `/home/01_html/05_image` 目录下的所有文件复制到 `cc1-1` 远程位置下的 `cc1-1/05_image` 目录下

```
rclone copy /home/01_html/05_image cc1-1:cc1-1/05_image
```

在 rclone 中，冒号（:）用于指示远程名称和路径的分隔。




### 3. `cp`命令行参数

```sh
cp --help

Usage: cp [OPTION]... [-T] SOURCE DEST
  or:  cp [OPTION]... SOURCE... DIRECTORY
  or:  cp [OPTION]... -t DIRECTORY SOURCE...
Copy SOURCE to DEST, or multiple SOURCE(s) to DIRECTORY.

Mandatory arguments to long options are mandatory for short options too.
  -a, --archive                same as -dR --preserve=all
      --attributes-only        don't copy the file data, just the attributes
      --backup[=CONTROL]       make a backup of each existing destination file
  -b                           like --backup but does not accept an argument
      --copy-contents          copy contents of special files when recursive
  -d                           same as --no-dereference --preserve=links
  -f, --force                  if an existing destination file cannot be
                                 opened, remove it and try again (this option
                                 is ignored when the -n option is also used)
  -i, --interactive            prompt before overwrite (overrides a previous -n
                                  option)
  -H                           follow command-line symbolic links in SOURCE
  -l, --link                   hard link files instead of copying
  -L, --dereference            always follow symbolic links in SOURCE
  -n, --no-clobber             do not overwrite an existing file (overrides
                                 a previous -i option)
  -P, --no-dereference         never follow symbolic links in SOURCE
  -p                           same as --preserve=mode,ownership,timestamps
      --preserve[=ATTR_LIST]   preserve the specified attributes (default:
                                 mode,ownership,timestamps), if possible
                                 additional attributes: context, links, xattr,
                                 all
      --no-preserve=ATTR_LIST  don't preserve the specified attributes
      --parents                use full source file name under DIRECTORY
  -R, -r, --recursive          copy directories recursively
      --reflink[=WHEN]         control clone/CoW copies. See below
      --remove-destination     remove each existing destination file before
                                 attempting to open it (contrast with --force)
      --sparse=WHEN            control creation of sparse files. See below
      --strip-trailing-slashes  remove any trailing slashes from each SOURCE
                                 argument
  -s, --symbolic-link          make symbolic links instead of copying
  -S, --suffix=SUFFIX          override the usual backup suffix
  -t, --target-directory=DIRECTORY  copy all SOURCE arguments into DIRECTORY
  -T, --no-target-directory    treat DEST as a normal file
  -u, --update                 copy only when the SOURCE file is newer
                                 than the destination file or when the
                                 destination file is missing
  -v, --verbose                explain what is being done
  -x, --one-file-system        stay on this file system
  -Z                           set SELinux security context of destination
                                 file to default type
      --context[=CTX]          like -Z, or if CTX is specified then set the
                                 SELinux or SMACK security context to CTX
      --help     display this help and exit
      --version  output version information and exit
```



### 参考资料

- Rclone 进阶使用教程 - 自建私有 API 挂载 OneDrive ：https://p3terx.com/archives/rclone-connect-onedrive-with-selfbuilt-api.html
- [rclone配置onedrive和google drive上传教程](https://hechuan.me/rclone/)





