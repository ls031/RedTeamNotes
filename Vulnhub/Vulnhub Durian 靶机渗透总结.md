## 靶机描述

这是一台标榜难度为困难的开源靶机。我们的目标是获取 root 权限和 root 目录下面的 flag 文件。

![des](../vulnhubScreenShot/Vulnhub%20Durian%20靶机渗透总结/IMG-20261126152052302.png)


## 信息收集

1. 端口扫描

目标开放了 22，80，7080，8088 端口。

```
# Nmap 7.99 scan initiated Mon Nov  2 22:24:41 2026 as: /usr/lib/nmap/nmap --min-rate 10000 -p- -oA nmapscan/TCPS 192.168.1.18
Nmap scan report for 192.168.1.18
Host is up (0.0012s latency).
Not shown: 65531 closed tcp ports (reset)
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
7080/tcp open  empowerid
8088/tcp open  radan-http
MAC Address: 00:0C:29:7F:5B:75 (VMware)

# Nmap done at Mon Nov  2 22:24:47 2026 -- 1 IP address (1 host up) scanned in 5.44 seconds
```


2. 详细信息扫描

当前靶机运行这 LiteSpeed CMS 服务。我们可以通过搜索引擎查看 CMS 是否有存在的 N day 漏洞。

```
# Nmap 7.99 scan initiated Mon Nov  2 22:26:29 2026 as: /usr/lib/nmap/nmap -sT -sV -O -sC -p22,80,7080,8088 -oA nmapscan/details 192.168.1.18
Nmap scan report for 192.168.1.18
Host is up (0.00079s latency).

PORT     STATE SERVICE       VERSION
22/tcp   open  ssh           OpenSSH 7.9p1 Debian 10+deb10u2 (protocol 2.0)
| ssh-hostkey: 
|   2048 28:1c:64:fa:9c:c3:d2:d4:bb:76:3d:3b:10:e2:b1:25 (RSA)
|   256 da:b2:e1:7f:7c:1b:58:cf:fd:4f:74:e9:23:6d:51:d7 (ECDSA)
|_  256 41:e1:0c:2b:d4:26:e8:d3:71:bb:9d:f9:61:56:63:c0 (ED25519)
80/tcp   open  http          Apache httpd 2.4.38 ((Debian))
|_http-server-header: Apache/2.4.38 (Debian)
|_http-title: Durian
7080/tcp open  ssl/empowerid LiteSpeed
|_ssl-date: TLS randomness does not represent time
| http-title: LiteSpeed WebAdmin Console
|_Requested resource was /login.php
| ssl-cert: Subject: commonName=durian/organizationName=LiteSpeedCommunity/stateOrProvinceName=NJ/countryName=US
| Not valid before: 2020-09-08T02:05:32
|_Not valid after:  2022-12-07T02:05:32
| tls-alpn: 
|   h2
|   spdy/3
|   spdy/2
|_  http/1.1
|_http-server-header: LiteSpeed
| fingerprint-strings: 
|   GetRequest: 
|     HTTP/1.0 302 Found
|     x-powered-by: PHP/5.6.36
|     x-frame-options: SAMEORIGIN
|     x-xss-protection: 1;mode=block
|     referrer-policy: same-origin
|     x-content-type-options: nosniff
|     set-cookie: LSUI37FE0C43B84483E0=62c02910b4fd8a610710af97203152a3; path=/; secure; HttpOnly
|     expires: Thu, 19 Nov 1981 08:52:00 GMT
|     cache-control: no-store, no-cache, must-revalidate, post-check=0, pre-check=0
|     pragma: no-cache
|     set-cookie: LSID37FE0C43B84483E0=deleted; expires=Thu, 01-Jan-1970 00:00:01 GMT; Max-Age=0; path=/
|     set-cookie: LSPA37FE0C43B84483E0=deleted; expires=Thu, 01-Jan-1970 00:00:01 GMT; Max-Age=0; path=/
|     set-cookie: LSUI37FE0C43B84483E0=deleted; expires=Thu, 01-Jan-1970 00:00:01 GMT; Max-Age=0; path=/
|     location: /login.php
|     content-type: text/html; charset=UTF-8
|     content-length: 0
|     date: Mon, 02 Nov 2026 14:26:52 GMT
|     server: LiteSpeed
|     alt-svc: quic=":7080"; ma=2592000; v="43,46", h3-Q043=":7080";
|   HTTPOptions: 
|     HTTP/1.0 302 Found
|     x-powered-by: PHP/5.6.36
|     x-frame-options: SAMEORIGIN
|     x-xss-protection: 1;mode=block
|     referrer-policy: same-origin
|     x-content-type-options: nosniff
|     set-cookie: LSUI37FE0C43B84483E0=5ee097a39b698428359c6fae738ca961; path=/; secure; HttpOnly
|     expires: Thu, 19 Nov 1981 08:52:00 GMT
|     cache-control: no-store, no-cache, must-revalidate, post-check=0, pre-check=0
|     pragma: no-cache
|     set-cookie: LSID37FE0C43B84483E0=deleted; expires=Thu, 01-Jan-1970 00:00:01 GMT; Max-Age=0; path=/
|     set-cookie: LSPA37FE0C43B84483E0=deleted; expires=Thu, 01-Jan-1970 00:00:01 GMT; Max-Age=0; path=/
|     set-cookie: LSUI37FE0C43B84483E0=deleted; expires=Thu, 01-Jan-1970 00:00:01 GMT; Max-Age=0; path=/
|     location: /login.php
|     content-type: text/html; charset=UTF-8
|     content-length: 0
|     date: Mon, 02 Nov 2026 14:26:53 GMT
|     server: LiteSpeed
|_    alt-svc: quic=":7080"; ma=2592000; v="43,46", h3-Q043=":7080";
8088/tcp open  radan-http    LiteSpeed
|_http-title: Durian
|_http-server-header: LiteSpeed
| fingerprint-strings: 
|   GetRequest: 
|     HTTP/1.0 200 OK
|     etag: "2fd-5f56ea13-40590;;;"
|     last-modified: Tue, 08 Sep 2020 02:18:59 GMT
|     content-type: text/html
|     content-length: 765
|     accept-ranges: bytes
|     date: Mon, 02 Nov 2026 14:26:36 GMT
|     server: LiteSpeed
|     connection: close
|     <html>
|     <body bgcolor="white">
|     <head>
|     <title>Durian</title>
|     <meta name="description" content="We Are Still Alive!">
|     <meta name="keywords" content="Hacked by Ind_C0d3r">
|     <meta name="robots" content="index, follow">
|     <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
|     <meta name="language" content="English">
|     </head>
|     <link href="https://fonts.googleapis.com/css?family=Righteous|Saira+Stencil+One&display=swap" rel="stylesheet">
|     <style type="text/css">
|     @font-face {
|     font-family: 'Righteous', cursive;
|     font-family: 'Saira Stencil One', cursive;
|     </style>
|     <center><br><br>
|     <img src="https://www.producemarketguide.com/sites/default/files/Commoditi
|   Socks5: 
|     HTTP/1.1 400 Bad Request
|     content-type: text/html
|     cache-control: private, no-cache, max-age=0
|     pragma: no-cache
|     content-length: 1209
|     date: Mon, 02 Nov 2026 14:26:36 GMT
|     server: LiteSpeed
|     connection: close
|     <!DOCTYPE html>
|     <html style="height:100%">
|     <head>
|     <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
|     <title> 400 Bad Request
|     </title></head>
|     <body style="color: #444; margin:0;font: normal 14px/20px Arial, Helvetica, sans-serif; height:100%; background-color: #fff;">
|     <div style="height:auto; min-height:100%; "> <div style="text-align: center; width:800px; margin-left: -400px; position:absolute; top: 30%; left:50%;">
|     style="margin:0; font-size:150px; line-height:150px; font-weight:bold;">400</h1>
|     style="margin-top:20px;font-size: 30px;">Bad Request
|     </h2>
|     <p>It is not a valid request!</p>
|_    </div></div><div style="color:#f0f0
2 services unrecognized despite returning data. If you know the service/version, please submit the following fingerprints at https://nmap.org/cgi-bin/submit.cgi?new-service :
==============NEXT SERVICE FINGERPRINT (SUBMIT INDIVIDUALLY)==============
SF-Port7080-TCP:V=7.99%T=SSL%I=7%D=11/2%Time=6AE89DAC%P=x86_64-pc-linux-gn
SF:u%r(GetRequest,430,"HTTP/1\.0\x20302\x20Found\r\nx-powered-by:\x20PHP/5
SF:\.6\.36\r\nx-frame-options:\x20SAMEORIGIN\r\nx-xss-protection:\x201;mod
SF:e=block\r\nreferrer-policy:\x20same-origin\r\nx-content-type-options:\x
SF:20nosniff\r\nset-cookie:\x20LSUI37FE0C43B84483E0=62c02910b4fd8a610710af
SF:97203152a3;\x20path=/;\x20secure;\x20HttpOnly\r\nexpires:\x20Thu,\x2019
SF:\x20Nov\x201981\x2008:52:00\x20GMT\r\ncache-control:\x20no-store,\x20no
SF:-cache,\x20must-revalidate,\x20post-check=0,\x20pre-check=0\r\npragma:\
SF:x20no-cache\r\nset-cookie:\x20LSID37FE0C43B84483E0=deleted;\x20expires=
SF:Thu,\x2001-Jan-1970\x2000:00:01\x20GMT;\x20Max-Age=0;\x20path=/\r\nset-
SF:cookie:\x20LSPA37FE0C43B84483E0=deleted;\x20expires=Thu,\x2001-Jan-1970
SF:\x2000:00:01\x20GMT;\x20Max-Age=0;\x20path=/\r\nset-cookie:\x20LSUI37FE
SF:0C43B84483E0=deleted;\x20expires=Thu,\x2001-Jan-1970\x2000:00:01\x20GMT
SF:;\x20Max-Age=0;\x20path=/\r\nlocation:\x20/login\.php\r\ncontent-type:\
SF:x20text/html;\x20charset=UTF-8\r\ncontent-length:\x200\r\ndate:\x20Mon,
SF:\x2002\x20Nov\x202026\x2014:26:52\x20GMT\r\nserver:\x20LiteSpeed\r\nalt
SF:-svc:\x20quic=\":7080\";\x20ma=2592000;\x20v=\"43,46\",\x20h3-Q043=\":7
SF:080\";\x20")%r(HTTPOptions,430,"HTTP/1\.0\x20302\x20Found\r\nx-powered-
SF:by:\x20PHP/5\.6\.36\r\nx-frame-options:\x20SAMEORIGIN\r\nx-xss-protecti
SF:on:\x201;mode=block\r\nreferrer-policy:\x20same-origin\r\nx-content-typ
SF:e-options:\x20nosniff\r\nset-cookie:\x20LSUI37FE0C43B84483E0=5ee097a39b
SF:698428359c6fae738ca961;\x20path=/;\x20secure;\x20HttpOnly\r\nexpires:\x
SF:20Thu,\x2019\x20Nov\x201981\x2008:52:00\x20GMT\r\ncache-control:\x20no-
SF:store,\x20no-cache,\x20must-revalidate,\x20post-check=0,\x20pre-check=0
SF:\r\npragma:\x20no-cache\r\nset-cookie:\x20LSID37FE0C43B84483E0=deleted;
SF:\x20expires=Thu,\x2001-Jan-1970\x2000:00:01\x20GMT;\x20Max-Age=0;\x20pa
SF:th=/\r\nset-cookie:\x20LSPA37FE0C43B84483E0=deleted;\x20expires=Thu,\x2
SF:001-Jan-1970\x2000:00:01\x20GMT;\x20Max-Age=0;\x20path=/\r\nset-cookie:
SF:\x20LSUI37FE0C43B84483E0=deleted;\x20expires=Thu,\x2001-Jan-1970\x2000:
SF:00:01\x20GMT;\x20Max-Age=0;\x20path=/\r\nlocation:\x20/login\.php\r\nco
SF:ntent-type:\x20text/html;\x20charset=UTF-8\r\ncontent-length:\x200\r\nd
SF:ate:\x20Mon,\x2002\x20Nov\x202026\x2014:26:53\x20GMT\r\nserver:\x20Lite
SF:Speed\r\nalt-svc:\x20quic=\":7080\";\x20ma=2592000;\x20v=\"43,46\",\x20
SF:h3-Q043=\":7080\";\x20");
==============NEXT SERVICE FINGERPRINT (SUBMIT INDIVIDUALLY)==============
SF-Port8088-TCP:V=7.99%I=7%D=11/2%Time=6AE89D9C%P=x86_64-pc-linux-gnu%r(Ge
SF:tRequest,3EC,"HTTP/1\.0\x20200\x20OK\r\netag:\x20\"2fd-5f56ea13-40590;;
SF:;\"\r\nlast-modified:\x20Tue,\x2008\x20Sep\x202020\x2002:18:59\x20GMT\r
SF:\ncontent-type:\x20text/html\r\ncontent-length:\x20765\r\naccept-ranges
SF::\x20bytes\r\ndate:\x20Mon,\x2002\x20Nov\x202026\x2014:26:36\x20GMT\r\n
SF:server:\x20LiteSpeed\r\nconnection:\x20close\r\n\r\n<html>\n<body\x20bg
SF:color=\"white\">\n<head>\n<title>Durian</title>\n<meta\x20name=\"descri
SF:ption\"\x20content=\"We\x20Are\x20Still\x20Alive!\">\n<meta\x20name=\"k
SF:eywords\"\x20content=\"Hacked\x20by\x20Ind_C0d3r\">\n<meta\x20name=\"ro
SF:bots\"\x20content=\"index,\x20follow\">\n<meta\x20http-equiv=\"Content-
SF:Type\"\x20content=\"text/html;\x20charset=utf-8\">\n<meta\x20name=\"lan
SF:guage\"\x20content=\"English\">\n</head>\n<link\x20href=\"https://fonts
SF:\.googleapis\.com/css\?family=Righteous\|Saira\+Stencil\+One&display=sw
SF:ap\"\x20rel=\"stylesheet\">\n<style\x20type=\"text/css\">\n@font-face\x
SF:20{\n\tfont-family:\x20'Righteous',\x20cursive;\n\tfont-family:\x20'Sai
SF:ra\x20Stencil\x20One',\x20cursive;\n}\n</style>\n<center><br><br>\n<img
SF:\x20src=\"https://www\.producemarketguide\.com/sites/default/files/Comm
SF:oditi")%r(Socks5,58E,"HTTP/1\.1\x20400\x20Bad\x20Request\r\ncontent-typ
SF:e:\x20text/html\r\ncache-control:\x20private,\x20no-cache,\x20max-age=0
SF:\r\npragma:\x20no-cache\r\ncontent-length:\x201209\r\ndate:\x20Mon,\x20
SF:02\x20Nov\x202026\x2014:26:36\x20GMT\r\nserver:\x20LiteSpeed\r\nconnect
SF:ion:\x20close\r\n\r\n<!DOCTYPE\x20html>\n<html\x20style=\"height:100%\"
SF:>\n<head>\n<meta\x20name=\"viewport\"\x20content=\"width=device-width,\
SF:x20initial-scale=1,\x20shrink-to-fit=no\">\n<title>\x20400\x20Bad\x20Re
SF:quest\r\n</title></head>\n<body\x20style=\"color:\x20#444;\x20margin:0;
SF:font:\x20normal\x2014px/20px\x20Arial,\x20Helvetica,\x20sans-serif;\x20
SF:height:100%;\x20background-color:\x20#fff;\">\n<div\x20style=\"height:a
SF:uto;\x20min-height:100%;\x20\">\x20\x20\x20\x20\x20<div\x20style=\"text
SF:-align:\x20center;\x20width:800px;\x20margin-left:\x20-400px;\x20positi
SF:on:absolute;\x20top:\x2030%;\x20left:50%;\">\n\x20\x20\x20\x20\x20\x20\
SF:x20\x20<h1\x20style=\"margin:0;\x20font-size:150px;\x20line-height:150p
SF:x;\x20font-weight:bold;\">400</h1>\n<h2\x20style=\"margin-top:20px;font
SF:-size:\x2030px;\">Bad\x20Request\r\n</h2>\n<p>It\x20is\x20not\x20a\x20v
SF:alid\x20request!</p>\n</div></div><div\x20style=\"color:#f0f0");
MAC Address: 00:0C:29:7F:5B:75 (VMware)
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Device type: general purpose
Running: Linux 4.X|5.X
OS CPE: cpe:/o:linux:linux_kernel:4 cpe:/o:linux:linux_kernel:5
OS details: Linux 4.15 - 5.19
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Mon Nov  2 22:28:22 2026 -- 1 IP address (1 host up) scanned in 112.28 seconds

```

3. 漏洞脚本扫描

漏洞脚本扫描没有给我们展示出太多的信息。

```
# Nmap 7.99 scan initiated Mon Nov  2 22:30:34 2026 as: /usr/lib/nmap/nmap --script=vuln -p22,80,7080,8088 -oA nmapscan/vulns 192.168.1.18
Nmap scan report for 192.168.1.18
Host is up (0.00063s latency).

PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
|_http-stored-xss: Couldn't find any stored XSS vulnerabilities.
|_http-csrf: Couldn't find any CSRF vulnerabilities.
|_http-dombased-xss: Couldn't find any DOM based XSS.
| http-enum: 
|   /blog/: Blog
|_  /blog/wp-login.php: Wordpress login page.
7080/tcp open  empowerid
|_http-aspnet-debug: ERROR: Script execution failed (use -d to debug)
| http-litespeed-sourcecode-download: 
| Litespeed Web Server Source Code Disclosure (CVE-2010-2333)
| /index.php source code:
| <html><head><title>400 Bad Request</title></head><body>
| <h2>HTTPS is required</h2>
| <p>This is an SSL protected page, please use the HTTPS scheme instead of the plain HTTP scheme to access this URL.<br />
| <blockquote>Hint: The URL should starts with <b>https</b>://</blockquote> </p>
| <hr />
| Powered By LiteSpeed Web Server<br />
| <a href='http://www.litespeedtech.com'><i>http://www.litespeedtech.com</i></a>
|_</body></html>
| http-slowloris-check: 
|   VULNERABLE:
|   Slowloris DOS attack
|     State: LIKELY VULNERABLE
|     IDs:  CVE:CVE-2007-6750
|       Slowloris tries to keep many connections to the target web server open and hold
|       them open as long as possible.  It accomplishes this by opening connections to
|       the target web server and sending a partial request. By doing so, it starves
|       the http server's resources causing Denial Of Service.
|       
|     Disclosure date: 2009-09-17
|     References:
|       http://ha.ckers.org/slowloris/
|_      https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2007-6750
8088/tcp open  radan-http
| http-slowloris-check: 
|   VULNERABLE:
|   Slowloris DOS attack
|     State: LIKELY VULNERABLE
|     IDs:  CVE:CVE-2007-6750
|       Slowloris tries to keep many connections to the target web server open and hold
|       them open as long as possible.  It accomplishes this by opening connections to
|       the target web server and sending a partial request. By doing so, it starves
|       the http server's resources causing Denial Of Service.
|       
|     Disclosure date: 2009-09-17
|     References:
|       http://ha.ckers.org/slowloris/
|_      https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2007-6750
MAC Address: 00:0C:29:7F:5B:75 (VMware)

# Nmap done at Mon Nov  2 22:36:00 2026 -- 1 IP address (1 host up) scanned in 325.85 seconds
```


## WEB 渗透


经过目录爆破，我们发现了藏在 /cgi-bin 路径下面的 file 包含参数。

![p1](../vulnhubScreenShot/Vulnhub%20Durian%20靶机渗透总结/IMG-20261126154017590.png)

![p2](../vulnhubScreenShot/Vulnhub%20Durian%20靶机渗透总结/IMG-20261126154109632.png)


这个文件包含参数调用了 include 这个函数，我们可以使用这个函数包含有 php 代码的文件，让 php 代码得到执行。从而实现 RCE。服务器上，能让我们直接写入 php 代码的方式并不多。我们最该想得到的是在日志文件中写入我们的 php 代码。首先可考量的点是，日志文件设置的读取权限一般比较低，常见的 web 用户可以很方便的读取。其次是，当前站点使用 http 协议的服务比较多，写入的过程比较简便。基于以上几点，我们选择 LFI 读取日志文件为攻击路线。

### 确认污染的日志文件路径

经过前面的信息收集，我们发现目标站点开放了 Apache 服务器。他的日志文件，并不能被读取。我们想到了 autowords 这个词典，但是经过尝试，也没有发现可以利用的路径。这是我们想到了LiteSpeed 这个 CMS 的日志。这个 CMS 的站点是管理员新建的。没有固定的日志路径。为了攻击能够走下去，我们需要找到这个 CMS 的攻击路径。

在实际测试过程中，upload 界面的一个小报错给了我们启发。

![p3](../vulnhubScreenShot/Vulnhub%20Durian%20靶机渗透总结/IMG-20261126155829202.png)

这个报错告诉我们 upload.php 的绝对路径。为了知道 LiteSpeed 的网站结构，我们下载了他的源码文件。具体版本信息是很好发现的。

其实一对照，我们发现管理员将这个资源文件安装在 /usr/local/ 下面。一般来说，路径都在 log 文件下面。

![p4](../vulnhubScreenShot/Pasted%20image%2020261126160342.png)

![p5](../vulnhubScreenShot/Screenshot_2026-11-05_13_10_57.png)

我们找到了 error.log 文件，那么如何写入我们的 php 代码呢？我们要找到一个能被 error.log 文件记录的 http 请求方式。这里我们注意到了 “Failed Login” 这个关键词，说明 error.log 文件会记录错误的登录信息。前面测试时，我们发现了一个登录界面。

![p6](../vulnhubScreenShot/Screenshot_2026-11-05_13_11_35.png)

测试一下，代码执行的结果。

![p7](../vulnhubScreenShot/Screenshot_2026-11-05_14_22_05.png)


## 构造反弹 shell 获得立足点

我们获得了靶机的立足点。

![p8](../vulnhubScreenShot/Screenshot_2026-11-05_14_26_32.png)

为了进一步获得更高的权限，我们进一步进行权限枚举。

![p9](../vulnhubScreenShot/Screenshot_2026-11-05_14_33_44.png)

我们的发现 当前用户有 gdb 的 Capabilities 权限。

![p10](../vulnhubScreenShot/Screenshot_2026-11-05_16_10_26.png)


## 总结

虽然说这台靶机是困难水平的，但是实际上和中级水平差不多。