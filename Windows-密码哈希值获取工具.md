
1 . GetHashes简介
     GetHashes是insidepro.com公司早起开放的提取密码工具，目前最新版本为1.6，已经停止更新，其工具在SAMInside中可以获取。软件下载链接： [百度云  ](https://pan.baidu.com/s/1s8k9iv_pKf2udmwma_I69A )  （提取码 9bs8） [谷歌](https://drive.google.com/file/d/1zUNDpyEWFo4Mv-1jmlJTaP6T16XLsyCL/view?usp=sharing)

2 . gsecdump 简介 
     gsecdump目前最新版本为v2.0b5。由于其使用广泛，因此被谷歌浏览器及很多杀毒软件定义为病毒。现官方网站已经不提供下载地址，可以给官方（info@truesec.co） 发邮件获取。软件下载链接：[百度](https://pan.baidu.com/s/11CevpsAixZb-5tJr7pwBZw )  （提取码：h1p1）  [谷歌](https://drive.google.com/file/d/1gclw2EkKT4iw7oBAx7jZysyXeBzZyVn1/view?usp=sharing)

3 . Quarks PwDump 简介 
    Quarks PwDump 是 Quarkslab出品的一款用户密码获取开源的工具，目前最新版本为0.2b， 其完整源代码可以从 [GitHub](https://github.com/quarkslab/quarkspwdump) 上获取。 目前它支持windows/xp/2003/VIsta/7/8，且相当稳定。它可以获取windows 平台下多种类型的用户凭证，包括本地账户，域账号，缓存的域账户和 Bitlocker  详细见[维基百科](https://zh.wikipedia.org/zh-cn/BitLocker)

[使用方法](https://www.cnblogs.com/-qing-/p/10517286.html)   软件下载： [百度](https://pan.baidu.com/s/1i_XQx5Qh2ZHehNwOjP9lYA ) （提取码：igxp）  [谷歌 ](https://drive.google.com/file/d/1eTzF0dlQYJyUH6X78MV_zjoUWE0PcB_M/view?usp=sharing)

4. Pwdump 简介 
    [Pwdump使用例子](https://blog.csdn.net/whimewcm/article/details/85179264)
   Pwdump 4.02版本中有两个文件， [一个是 Pwd4.dll, 另外一个是Pwdump4.exe ](https://www.cnblogs.com/choi/archive/2006/08/11/474139.html)。在早期版本中其dll文件为lsaext.dll，“骨灰级”黑客玩家可能会知道这个工具。

5 . mimukatz 简介
    Mimikatz是法國人benjamin開發的一款功能強大的輕量級調試工具，本意是用來個人測試，但由於其功能強大，能夠直接讀取WindowsXP-2012等作業系統的明文密碼而聞名於滲透測試，可以說是滲透必備工具，從早期1.0版本到現在的2.1.1 20180205版本，其功能得到了很大的提升和擴展，最新版下載地址：[传送门](https://github.com/gentilkiwi/mimikatz/releases)

6 . Windows Credentials Editor (WCE) 简介 
    WCE 是一款功能强大的 Windows 平台内网渗透工具，它可以列举登录会话，并且可以添加、改变和删除相关凭据（如 LM/NT hashes）。这些功能在内网渗透中能够被利用，例如，在 Windows 平台上执行绕过 hash 或者从内存中获取 NT/LM hashes（也可以从交互式登录、服务、远程桌面连接中获取）以用于进一步的攻击，而且体积也非常小，是内网渗透手必备工具。

7 . 用 [reg](https://www.jb51.net/article/30078.htm) 命令导出文件
    通过执行reg命令将SAM，SYSTEM 和 SECURITY文件内容导入到文件中命令执行如下：
SAM `reg save hklm\sam sam.hive`
SYSTEM `reg save hklm\system system.hive`\
SECURITY `reg save hklm\security security.hive`

8 . PowerShell获取方法
    powershell 加载 mimikatz 模块获取密码，Clymb3r等开发了Windows server 2008 及以上版本到powershell下到密码获取脚本工具。

9 .procdump.exe + mimikatz
    procdump 和 mimikatz配合获取密码，命令如下：
`procdump.exe -accepteula -ma lsass.exe lsass.dmp //For 32 bits`
`procdump.exe -accepteula -64 -ma lsass.exe lsass.dmp //For 64 bits sekurlsa ::minudump lsass.dmp`
`mimikatz # sekurlsa::logonPassword`


10 .MSF反弹hashdump及mimikatz获取方法
    通过MSF生成反弹shell或直接溢出获取反弹shell， 在meterpreter 下执行 hashdump即可 。


