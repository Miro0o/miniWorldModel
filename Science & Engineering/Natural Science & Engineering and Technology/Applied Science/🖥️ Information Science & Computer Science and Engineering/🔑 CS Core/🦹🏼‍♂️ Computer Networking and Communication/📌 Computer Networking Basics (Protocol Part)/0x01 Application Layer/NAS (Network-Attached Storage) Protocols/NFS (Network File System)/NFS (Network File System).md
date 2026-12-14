# NFS (Network File System)

[TOC]



## Res
### Related Topics
↗ [File & File System](../../../../../👷🏾‍♂️%20Computer%20%28Host%29%20System/Operating%20System%20&%20OS%20Kernel%20%28Theory%20Part%29/OS%20IO%20System/IO%20Generality%20%28via%20Abstraction%29/File%20&%20File%20System/File%20&%20File%20System.md)

↗ [ONC RPC (Sun RPC)](../../../../Network%20Programming%20&%20RPC/RPC%20Frameworks/ONC%20RPC%20%28Sun%20RPC%29.md)
↗ [Kerberos](../../../../../../CyberSecurity/Network%20%28&%20Communication%29%20Security/Network%20Security%20Mechanisms/🏇%20Network%20Security%20Protocol%20Stacks/📱%20Application%20Layer%20Security%20Protocols/Authentication%20Protocols/Kerberos/Kerberos.md)



## Intro
### Protocol Development
> 🔗 https://en.wikipedia.org/wiki/Network_File_System



## Ref
[NFS网络文件系统简介]: https://cloud-atlas.readthedocs.io/zh_CN/latest/infra_service/nfs/intro_nfs.html

为解决本地文件系统的限制 (磁盘空间有限、无法多客户端共享访问)，网络文件系统(Network File System, NFS)被发明出来:
- 多个客户端可以共享访问服务器上相同的文件
- 非常便于集中管理NFS服务器上的文件(提供一定的安全性)，例如集中备份、冗灾等'

网络文件系统(NFS)是一个守护进程，它允许其他计算机在另一台远程计算机上 `挂载` 磁盘文件系统目录，并像访问本地文件和文件夹一样访问这些文件。
NFS最早是Sun Microsystems公司于1984年发明

[1. NFS简介]: https://www.huweihuang.com/linux-notes/tools/nfs-usage.html

[👍 一个 NFS 的简介]: https://planet.ustclug.org/post/217

[NFS介绍与配置]: https://www.plob.org/article/125.html

[👍 认识 NFS 文件共享协议]: https://zhuanlan.zhihu.com/p/31626338


[Network File System | Wikipedia]: https://en.wikipedia.org/wiki/Network_File_System


