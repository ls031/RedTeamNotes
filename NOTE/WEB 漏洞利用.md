
### 任意文件读取漏洞

1. 常用参考的资源库文件
 [Auto_Wordlists](https://github.com/carlospolop/Auto_Wordlists)


2. 在php 环境中，如果文件采用 inclue 来进行文件包含的话，那么没法读取 php文件功能的代码。


3. bash 环境低于 4.3 ，可以考虑使用 shellshock 漏洞






密码破解

```text
sudo gunzip /usr/share/wordlists/rockyou.txt.gz

john --wordlist=/usr/share/wordlists/rockyou.txt --format=Raw-MD5 creds.txt
```


## 网站资源路径爆破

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
