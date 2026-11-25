## 靶机描述

_这是一台标榜难度为中级的开源靶机。靶机的渗透流程围绕着网络取证调查展开。作者在描述中说，希望我们通过不同的调查取证手段获得 flag。靶机一共有四个 flag，并且作者在描述中，强调我们的目标不是获得 root 权限，而是找齐 4 个 flag。_

![des](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124180027762.png)


## 信息收集

1. 端口扫描

```txt
# Nmap 7.99 scan initiated Sun Nov 22 18:20:41 2026 as: /usr/lib/nmap/nmap --min-rate 10000 -p- -oA nmapscan/TCPS 192.168.1.27
Nmap scan report for 192.168.1.27
Host is up (0.00040s latency).
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http
MAC Address: 00:0C:29:B0:80:C2 (VMware)

# Nmap done at Sun Nov 22 18:20:46 2026 -- 1 IP address (1 host up) scanned in 4.38 seconds
```

目标开放了 22，80 端口。一般来说 80 端口会暴露许多信息，我们更容易获得立足点。

2. 详细信息扫描

```
# Nmap 7.99 scan initiated Sun Nov 22 18:21:34 2026 as: /usr/lib/nmap/nmap -sT -sV -O -sC -p22,80 -oA nmapscan/details 192.168.1.27
Nmap scan report for 192.168.1.27
Host is up (0.00073s latency).

PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 7.6p1 Ubuntu 4ubuntu0.3 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   2048 e4:53:67:0b:a4:0b:55:cd:23:7f:d1:07:bf:99:c2:44 (RSA)
|   256 04:76:53:52:aa:63:f9:05:89:a8:9b:2d:ef:61:fa:e0 (ECDSA)
|_  256 28:84:37:14:8a:25:8e:53:c2:6b:cc:6f:04:77:fd:da (ED25519)
80/tcp open  http    Apache httpd 2.4.29 ((Ubuntu))
|_http-title: HA:Forensics
|_http-server-header: Apache/2.4.29 (Ubuntu)
MAC Address: 00:0C:29:B0:80:C2 (VMware)
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Device type: general purpose
Running: Linux 3.X|4.X
OS CPE: cpe:/o:linux:linux_kernel:3 cpe:/o:linux:linux_kernel:4
OS details: Linux 3.2 - 4.14
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Sun Nov 22 18:21:43 2026 -- 1 IP address (1 host up) scanned in 8.66 seconds
```

3. 漏洞脚本扫描

```txt
# Nmap 7.99 scan initiated Sun Nov 22 18:24:06 2026 as: /usr/lib/nmap/nmap --script=vuln -p22,80 -oA nmapscan/vulns 192.168.1.27
Nmap scan report for 192.168.1.27
Host is up (0.00099s latency).

PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http
|_http-stored-xss: Couldn't find any stored XSS vulnerabilities.
|_http-dombased-xss: Couldn't find any DOM based XSS.
|_http-csrf: Couldn't find any CSRF vulnerabilities.
| http-enum: 
|   /images/: Potentially interesting directory w/ listing on 'apache/2.4.29 (ubuntu)'
|_  /style/: Potentially interesting directory w/ listing on 'apache/2.4.29 (ubuntu)'
| http-internal-ip-disclosure: 
|_  Internal IP Leaked: 127.0.1.1
MAC Address: 00:0C:29:B0:80:C2 (VMware)

# Nmap done at Sun Nov 22 18:24:37 2026 -- 1 IP address (1 host up) scanned in 31.47 seconds
```

详细信息扫描和漏洞脚本扫描并没有暴露出来太多的信息。为了直观的展现网页漏洞挖掘的过程，我们使用浏览器访问这个站点。


## WEB 渗透

### 网站路径爆破

使用这条命令，我们指定 gobuster 工具对站点的 php，html，js，txt，zip 为后缀的文件进行测试访问。

```shell
gobuster dir -u http://192.168.1.27/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,js,html,txt,zip
```

![p1](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124195142019.png)

其中 image/  tips.txt  flag.zip 文件我们非常感兴趣。

### 图片注释 flag1

我们将 image/ 目录下面的所有图片下载到 KALI 上面。然后使用 exiftool 工具，我们尝试的寻找是否图片元数据中，隐藏一些我们感兴趣的事情。

```shell
exiftool *.jpg
```

我们成功在 fingerprint.jpg 这张图片下面找到了 flag1。

![p2](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124200214796.png)

### 下载 flag.zip 获得 flag2

我们先在网页中下载这个 flag.zip 文件。结果在解压提取的过程中，我们发现这个 zip 文件要密码。我们想尝试使用 john-the-ripper 这个工具破解解压口令。

![p3](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124200420312.png)

我使用如下命令

```shell
zip2john flag.zip > flagzip.hash
john flagzip.hash
```

![p4](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124200618624.png)

最终，我们获得了解压口令 for007 。我们解压文件后，发现了第二个 flag。

![p5](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124200822227.png)


## 获得立足点

flag.zip 文件中，还泄露了一个文件。lsass.DMP 这是一个小部分的内存映像文件。这个文件中包含了系统崩溃一瞬间，内存中，应用程序的大量信息。这个 lsass 程序名暗示我们这个程序和登录凭据很有关系。

我们使用 pypykatz 工具查找泄露的密码 hash。我们找到了 jasoos 用户的 NT 值。我们想到使用 john 工具破解明文值。

![p6](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124203732021.png)

```shell
john --wordlist=/usr/share/wordlists/rockyou.txt --format=NT ntlm.txt
```

![p7](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124203929525.png)

我们获得了 jasoos 用户的明文密码。我们尝试使用这个凭据登录 ssh 服务器。

![p8](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124204154485.png)



### 磁盘部分分区获得 flag3

获得立足点后，我们对目标网络进行枚举，发现存在 172.17.0.1/16 的网段。这个网段下很有可能存在我们感兴趣的 flag。

![p9](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124204304960.png)

在权限枚举的过程中，我们发现了 172.17.0.2 服务器上运行着 ftp 服务。

![p10](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124204653526.png)

我们首先想到，ftp 服务器是否存在匿名用户登录的漏洞。结果，一下子就成功进来了！！！

![p11](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124204840686.png)

![p12](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124204930209.png)

ftp 服务给出了一个 saboot.001 文件。根据 file 命令的描述，我们发现这是磁盘分区的部分内容。

#### autopsy 操作取证

![p13](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124205151918.png)

有两个我们很感兴趣的文件，第一个是 creds.txt ,另一个是 flag3.txt 文件。

其中我们获得了 flag3

![p14](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124205252332.png)

![p15](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124205314186.png)

我们使用在线网站破解这个 creds.txt 文件。我们获得了 jeenaliisagoodgirl 这个字符串。

![p16](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124205354802.png)


## 提权获得 root flag4

经过尝试，这个 jeenaliisagoodgirl 字符串是 forensic 的登录凭据。我们使用这条命令枚举这个用户的全部权限。

```shell
sudo -l
```

我们发现 forensic 能够执行 root 的完整权限。

![p17](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124205741513.png)

我们直接提权到 root。

![p18](vulnhubScreenShot/(纯)Vulnhub%20HA%20Forensic%20靶机渗透实战/IMG-20261124205940788.png)

## 总结

这台靶机的题材非常新颖，整体围绕这“网络调查取证”而展开。我们通过信息收集，发现了目标开放了 22，80 端口，通过对 80 端口进一步枚举，我们发现了网站图片路径下藏着的 flag1 文件。在枚举过程中，我们需要使用 pypykatz 工具处理内存崩溃时产生的 dmp 文件。从中发现 ssh 登录凭据。在获取立足点后，我们使用网络枚举，我们发现了内网 ftp 服务器。在服务器上找到了磁盘的分区文件。我们成功获得了 flag3 和 forensic 用户的凭据。最终成功获得了所有的 flag 和 靶机的 root 权限。