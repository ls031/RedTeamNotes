
## 靶机描述

这是一台标榜难度为困难的开源靶机。故事背景发生在欧洲，一群网络罪犯控制了整个欧洲电网设施。作为安全服务人员，我们需要渗透进入犯罪团伙的服务器，获得 root 权限。在一切都不算太晚前，阻止黑客团伙启动恶意软件。据目前获得的情报所知，这个黑客团伙有时会采用弱密码。所以我们应该调整攻击的优先级，选择适合的攻击方向。这要求我们采用合理工具和攻击思路。我们没有时间浪费了。
接下来，就是作者的呼吁”不幸的是，这个罪犯团伙启动了 3小时倒计时。你可以在罪犯们部署恶意软件摧毁证据前，进入服务器吗？“
我们要渗透的是犯罪团伙的服务器，不是欧洲电网的服务器。让我们整装待发，拿下这些罪犯的 C2 服务器。

```
Cyber criminals have taken over the energy grid across Europe. As a member of the security service, you’re tasked with breaking into their server, gaining root access, and preventing them from launching their malware before it’s too late. 
We know from previous intelligence that this group sometimes use weak passwords. We recommend you look at this attack vector first – make sure you configure your tools properly. We do not have time to waste. 
Unfortunately, the criminals have started a 3 hour clock. Can you get to their server in time before their malware is deployed and they destroy the evidence on their server?
```

![des](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202174740981.png)

## 信息收集

1. 端口扫描

```
# Nmap 7.99 scan initiated Fri Nov  6 16:20:20 2026 as: /usr/lib/nmap/nmap --min-rate 10000 -sT -p- -oA nmapscan/TCPS 192.168.1.22
Nmap scan report for 192.168.1.22
Host is up (0.00025s latency).
Not shown: 65532 closed tcp ports (conn-refused)
PORT    STATE SERVICE
80/tcp  open  http
143/tcp open  imap
993/tcp open  imaps
MAC Address: 00:0C:29:B8:75:D0 (VMware)

# Nmap done at Fri Nov  6 16:20:22 2026 -- 1 IP address (1 host up) scanned in 2.63 seconds
```

2. 详细信息扫描

对于 TCP 扫描出来的结果 80，143，993，我们需要进一步做信息详细信息的枚举扫描。这里 -sV 选项表示 nmap 出来显示端口运行的服务名外，还会读取端口的 banner ，通过匹配 banner ，向端口发送针对该服务的请求探针，然后获取响应后，确认当前运行服务的具体版本。-O 表示枚举具体的操作系统版本。在红队行动中，-sC 的参数使用也要极为克制。如果只是想获得当前 http 的title ，则使用 --script 参数具体指定 http-title 的 nse 脚本名。如果是想要知道 https 采用的 tls 版本。可以使用 ssl-cert 这个 nse 脚本名。

```shell
sudo nmap -sS -n -Pn -sC -sV -O -p80,143,993 --reason 192.168.1.22 -oA nmapscan/details
```

![details](vulnhubScreenShot/信息收集/IMG-20261202145015714.png)

比如，这台 PowerGrid 这台靶机的扫描结果。我们在 80 端口的细节描述中，我们发现 http 服务器的响应标题是 “不给钱就关你的灯”。这一描述很贴合勒索团队的口吻。服务的请求头标明 Apache 2.4.38 这个版本，我们推测当前服务器操作系统版本是 Debian 10 左右。在下方的143，993 服务暴露许多有趣信息。这是邮件服务的两个端口。可以看到这两个端口服务都采用了 ssl 证书。下方的证书时间描述的很清楚。

```txt
143/tcp open  imap     syn-ack ttl 64 Dovecot imapd
|_imap-capabilities: more IDLE have post-login listed LOGIN-REFERRALS STARTTLS Pre-login IMAP4rev1 ENABLE SASL-IR OK ID LOGINDISABLEDA0001 LITERAL+ capabilities
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=powergrid
| Subject Alternative Name: DNS:powergrid
| Not valid before: 2020-05-19T16:49:55
|_Not valid after:  2030-05-17T16:49:55
993/tcp open  ssl/imap syn-ack ttl 64 Dovecot imapd
|_imap-capabilities: IDLE more have AUTH=PLAINA0001 post-login listed LOGIN-REFERRALS IMAP4rev1 ENABLE Pre-login OK ID SASL-IR LITERAL+ capabilities
| ssl-cert: Subject: commonName=powergrid
| Subject Alternative Name: DNS:powergrid
| Not valid before: 2020-05-19T16:49:55
|_Not valid after:  2030-05-17T16:49:55
|_ssl-date: TLS randomness does not represent time
```

证书的合法期间在 2020 到 2030 之间。十年之间的存续期，这个信息表示服务器的管理员很可能采用固定的方案管理这台服务器。这比那些滚动发行的操作系统服务器更容易找到 n day 漏洞。

## WEB 渗透

![p1](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202175432328.png)

界面展示了，黑客团伙嚣张的宣言。这里 TCP 扫描还有详细脚本扫描没有给我们额外的信息。结果作者的标语，我们知道当务之急，我们需要找到一个刻意的登录页面，尝试碰撞弱密码。

### 网站资源路径爆破

在渗透测试过程中，我们常使用 gobuster 这个工具来枚举网络资源路径信息。为了让请求更加符合一个真实用户，我们采用 firefox 的console 中，输入一下命令，获得当前用户的 agent 头部。

```js
copy(navigator.userAgent)
```

![webPath](../vulnhubScreenShot/WEB%20漏洞利用/IMG-20261202173313432.png)

将这个值添加到我们的 gobuster 命令参数中，这样做的好处是，当我们从服务器的日志中看到请求信息时，请求头的 agent 将是 firefox 的参数头，而不是默认的 gobuster 参数头。我们的请求被伪装成一个访问速度偏快的 firefox 用户。

```shell
gobuster dir -u http://192.168.1.22 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -useragent 'Mozilla/5.0 (X11; Linux x86_64; rv:140.0) Gecko/20100101 Firefox/140.0' -x php,txt,zip,html,js,tar
```

![urlpath](../vulnhubScreenShot/WEB%20漏洞利用/IMG-20261202173827316.png)

这里我们找到了 zmail 这个资源路径我们非常感兴趣。我们访问后发现这是要一个服务登录页面。

![p2](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202175730358.png)

### 限时 3h 的字典构建策略

常规的扫描已经耗费我们不少时间，因此，我们不能执意使用 rockyou 这种大体量字典。

我们只能针对当前的业务场景，针对性的构造我们自己的词典。基于红队的视角，我们可以先通过手工提取网页关键字，通过部分规则变换我们的字典词条。在自制字典体量，hydra 工具并发测试工程量这些因素的考量下，我们增删字典或者是修改核心关键词，最终在保证目标服务安全的情况下，渗透测试以至于获得立足点。

首先通过手工提取业务关键词放入 dict1 这个 文件中。我们选用 hashcat 的 best66 这条规则，因为这条规则会将词典文件中的记录进行大小写替换或者是替换成 leetspeek 的写法。通过 hashcat 的命令，我们将 dict1 的词典扩充，更名为 dict1.best66.txt 。

```
ln -s /usr/share/hashcat/rules/best66.rule ./
hashcat --stdout dict1 -r best66.rule > dict1.best66.txt
```

![creds](../vulnhubScreenShot/凭据猜解/IMG-20261202165625306.png)

我们继续加入 fasttrack 字典，现在自制字典已经到达了 262 的体量。我们还可以继续添加。我们可以选取 rockyou 部分相关联的词条添加进入我们的自制字典。

![p1](../vulnhubScreenShot/凭据猜解/IMG-20261202170310219.png)

```shell
cat fasttrack.txt > dict1.best66.txt
grep -iE 'elec|grid|power' rockyou.txt >> dict1.best66.txt
```

-i 参数表示忽略参数大小写匹配。现在词典的体量来到了 8565条。我们制作的过程中采纳了不同的词典，这些词典或多或少会有重复，因此我们采用 awk 这个文本处理工具，将第二次显示过程的词条设置为 false 从而实现过滤的效果。最终，我们的攻击词典，剩下了 8547 条。

![p2](../vulnhubScreenShot/凭据猜解/IMG-20261202171400720.png)

```
hydra -L dict -P final_attack.txt 192.168.1.22 http-get /zmail -e nsr
```

![p3](../vulnhubScreenShot/凭据猜解/IMG-20261202172506043.png)

从结果来看，hydra 使用最高 16 线程，每个线程尝试 1604 条登录，整个过程耗时 2 分钟。最终获得登录凭据 p48:electrico 。

登录后台后，我们发现了一份重要邮件。

```
Listen carefully. We are close to our attack date. Nothing is going to stop us now. Our malware is heavily planted in each power grid across Europe. All it takes is a signal from this server after the timer has stopped, and nothing is going to stop that now. For information, I have setup a backup server located on the same network - you shouldn't need to access it for now, but if you do, scan for its local IP and use the SSH key encrypted below (it is encrypted with your GPG key, by the way). The backup server has root access to this main server - if you need to make any backups, I will leave it for you to work out how. I haven't got time to explain - we are too close to launching our hack.
听好了。我们距离预定的攻击日期已经很近了。现在，没有任何力量能阻止我们。我们的恶意软件已经深度植入欧洲各地的电网系统。一旦倒计时结束，只需从这台服务器发送一个信号，一切便已成定局，无法阻挡。另外，我在同一网络内设置了一台备份服务器——目前你们应该还用不上它，但如果确实需要，请扫描获取其局域网 IP，并使用下方加密的 SSH 密钥（顺便提一下，该密钥是用你们的 GPG 密钥加密的）。这台备份服务器拥有对主服务器的 root 访问权限——如果需要进行备份，具体操作方式就留给你们自己去研究了。我没时间多解释了——我们马上就要发动这次攻击了。
```

邮件中说了一些我们很感兴趣的信息，这群黑客团伙的内网中还有一台备份服务器，里面可能存在当前 C2 服务器的内容备份。备份服务器对主服务器有 root 访问权限。接下来就是给我们的登录密钥。不过是通过 GPG 加密的。这些信息对我们后面的渗透测试提供了方向。

![p4](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202180614158.png)


### Roundcube 1.2.2 邮件后台 RCE 利用

![p5](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202184516711.png)

我们将 webshell 写入 1.php 文件。通过使用 curl 工具访问立足点。

![p6](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202184704531.png)


## 获得 p48 登录凭据

获得立足点后，我们在 /var/www 目录下，获得了第一枚 flag1.txt 。

![flag1](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202205234874.png)

它提示我们代理中转，哦，前面说过有服务器的内网中有一台备份服务器。经过 ip a 命令的探测，我们发现了当前主服务器通向了 172.17.0.1/16 这个网段。由于是在勒索团伙的服务器上渗透，我们基于 live off the land 的理念，使用 bash 脚本枚举存活主机。

```shell
for i in {1..254};do ping -c 1 -W 1 172.17.0.$i 2>&1 | grep "from";done
```

![p8](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202184901289.png)

这台 172.17.0.2 就是备份服务器了，当然现在我们需要赶快找到 p48 用户的私钥。我们切换用户，尝试寻找。

![p9](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202185434132.png)

我们成功找到了 p48 用户的 gpg 私钥。我们将它保存下来。

![P10](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202202124609.png)

![p11](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202202228782.png)

### PGP 私钥解密

PGP 是一种混合加密方式，它融合了对称加密和非对称加密的方式，为通过不安全通道传输和转储文件提供数据机密性。在kali 上 PGP 的实现方式是 GPG。

```shell
gpg --import p48.private_key
导入密钥

gpg -d enc_mes.txt
解密密文
```

一般情况下，会找我们要 password。导入成功后，我们要通过 --list 参数查看当前的密钥文件。

![BGP](../vulnhubScreenShot/渗透常见工具的使用/IMG-20261202201516403.png)

![GPG1](../vulnhubScreenShot/渗透常见工具的使用/IMG-20261202201650372.png)

接下来，我们开开始解密文件，通过刚刚我们获得的私钥，我们可以指定 -o 参数将解密后的内容填充到新的文件中。

![GPG2](../vulnhubScreenShot/渗透常见工具的使用/IMG-20261202201828109.png)

## 获得内网备份服务器立足点

我们使用刚获得的 ssh 私钥登录备份服务器。在用户目录下，我们发现了第二个 flag2.txt 文件。
它提示我们的权限太低了。那么接下来就清晰了，我们需要提升我们的权限。通过 sudo -l 命令，我们发现我们当前用户能够使用 sudo 命令执行 rsync 工具。

![p12](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202202906136.png)

通过搜索 GTFOBINS 网站，我们找到了提权命令。

```shell
sudo /usr/bin/rsync -e '/bin/sh -c "/bin/sh 0<&2 1>&2"' x:x
```

成功提权到 root 用户。

![p13](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202203229367.png)

我们成功在 /root 目录下面找到了第三个 flag3.txt 文件。这个文件告诉我们 “做的非常好获得了第三个 flag。你是否也擅长做向后代理呢？”

![p14](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202203344472.png)


## 获得主服务器立足点

结合上问，邮件箱里面的提示，备份服务器能够以 root 身份访问主服务器。并且主服务器开放了 22 端口。我们可以想到通过 ssh 反向连回主服务器这个思路。

![p15](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202203800069.png)

接着我们在主服务器的 /root 目录下，发现了第四个 flag4.txt 文件和还有恶意软件源码。

![p16](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202204010502.png)


## 删除计时文件完成目标

我们可以使用 lsattr 这个命令查看这个 startTime 文件状态。我们一共是执行两次操作，最终成功删除了 startTime.txt 文件，停止了倒计时。

![p17](../vulnhubScreenShot/Vulnhub%20PowerGrid%201.0.1%20靶机渗透总结/IMG-20261202204715859.png)

## 总结

这是一台挺困难的靶机。在信息收集过程，我们发现了服务器界面中，暴露了 p48,all2等黑客团伙名，经过已经掌握的线索来看，当前这些黑客团伙会使用弱密码。这给我们指明了方向。通过目录爆破，我们发现了服务的 zmail 邮件服务后台。但是信息收集，消耗了我们不少的时间。我们必须通过精心构造字典，来尝试弱口令。在进入邮件后台后，我们发现这是 Roundcube 1.2.2 版本，这个版本存在一个已经知道的 RCE 漏洞。通过这个漏洞，我们获得了第一个立足点。
我们在 /var/www 目录下找到了第一个 flag 文件，接下来作者提示我们需要使用代理技术进入内网网段。我们参考邮件提示，使用 p48 的 gpg 密钥解密获得了 p48 用户的 ssh 私钥。通过这个私钥，我们获得了备份服务器的立足点，获得了第二个 flag 文件。接着，我们利用管理员对于 rsync 这个工具权限配置疏忽，我们成功提权到了 root 权限，获得了第三个 flag 文件。根据 flag3 的提示，我们采用反向登录的方法获得了主服务器的 root 权限，获得了第四个 flag，以及恶意文件源码证据。通过 flag4 的 chattr 命令提示，删除了计时文件，完成目标。