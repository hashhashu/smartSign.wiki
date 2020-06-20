## **虚拟机技术**

**Abstract**: Since the birth of virtual machine technology, it has brought a huge impact on people's lives from various aspects such as social life, business, technology and so on. As a hot technology today, virtual machine technology has received wide attention from all walks of life. In the process of computer technology development, software engineering, as an important product, plays an important role in various application fields. The knowledge covered includes system platform knowledge, programming language, software development technology, etc., making software engineering technology play a role Due value. As the application field puts forward higher requirements for the technology, it is very necessary to apply the virtual machine technology reasonably, which not only meets the needs of the application field, but also plays a certain role in promoting the development of software engineering. This paper studies the application of software engineering technology in the context of virtual machine technology from the development process of virtual machine technology.

**Key words:** virtual machine;Software engineering technology;virtual machine application

**摘要**: 虚拟机技术从诞生至今，从社会生活、商业、科技等各个方面给人们的生活带来了巨大的影响。虚拟机技术作为当今的热点技术，受到了各行各业的广泛关注。计算机技术开发的过程中， 软件工程作为重要的产物， 在各个应用领域中发挥着重要的作用， 其中所涵盖的知识包括系统平台知识、程序语言、软件开发技术等等， 使得软件工程技术发挥着应有的价值。随着应用领域对该技术提出了更高的要求，将虚拟机技术合理应用是非常必要的， 不仅满足了应用领域的需求， 对软件工程发发展也可以起到一定的促进作用。本文从虚拟机技术的发展历程中研究了在虚拟机技术背景下软件工程技术的应用。

**关键词**: 虚拟机技术;软件工程技术;虚拟机技术应用

### **简介**

本文主要从虚拟机技术概述，虚拟机技术在工业和学术界的先进代表，虚拟机技术如何推进软件工程，虚拟机技术在中国的发展和成长，虚拟机技术如何应用到软件产品以及软件产品范例，虚拟机技术的应用开发框架概述六个方面来讲．

### **正文**

1. #### **虚拟机技术概述；（起源、发展、成熟、现状等）**

   1. (虚拟机技术)虚拟机技术是虚拟化技术的一种，所谓虚拟化技术就是将事物从一种形式转变成另一种形式，最常用的虚拟化技术有[操作系统](https://baike.baidu.com/item/操作系统/192)中内存的虚拟化，实际运行时用户需要的内存空间可能远远大于物理机器的内存大小，利用内存的虚拟化技术，用户可以将一部分硬盘虚拟化为内存，而这对用户是透明的。又如，可以利用虚拟专用网技术（VPN）在公共网络中虚拟化一条安全，稳定的“隧道”，用户感觉像是使用私有网络一样

   2. (虚拟系统)[虚拟系统](https://baike.baidu.com/item/虚拟系统/6274030)通过生成现有[操作系统](https://baike.baidu.com/item/操作系统/192)的全新虚拟[镜像](https://baike.baidu.com/item/镜像/1574)，它具有真实[windows](https://baike.baidu.com/item/windows)系统完全一样的功能，进入虚拟系统后，所有操作都是在这个全新的独立的虚拟系统里面进行，可以独立安装运行[软件](https://baike.baidu.com/item/软件/12053)，保存数据，拥有自己的独立桌面，不会对真正的系统产生任何影响 ，而且具有能够在现有系统与虚拟镜像之间灵活切换的一类操作[系统](https://baike.baidu.com/item/系统/479832)。 [3] 流行的[虚拟机软件](https://baike.baidu.com/item/虚拟机软件/9003764)有[VMware](https://baike.baidu.com/item/VMware)([VMWare ACE](https://baike.baidu.com/item/VMWare ACE)）、[Virtual Box](https://baike.baidu.com/item/Virtual Box)和[Virtual PC](https://baike.baidu.com/item/Virtual PC)，它们都能在[Windows](https://baike.baidu.com/item/Windows)系统上虚拟出多个计算机。 [4] 虚拟系统和传统的虚拟机（[Parallels Desktop](https://baike.baidu.com/item/Parallels Desktop)，[Vmware](https://baike.baidu.com/item/Vmware)，[VirtualBox](https://baike.baidu.com/item/VirtualBox)，[Virtual pc](https://baike.baidu.com/item/Virtual pc)）不同在于：虚拟系统不会降低电脑的性能，启动虚拟系统不需要像启动[windows](https://baike.baidu.com/item/windows)系统那样耗费时间，运行程序更加方便快捷；虚拟系统只能模拟和现有[操作系统](https://baike.baidu.com/item/操作系统/192)相同的环境，而虚拟机则可以模拟出其他种类的操作系统；而且虚拟机需要模拟底层的硬件指令，所以在[应用程序](https://baike.baidu.com/item/应用程序/5985445)运行速度上比虚拟系统慢得多

   3. 虚拟机类别

      有不同种类的虚拟机，每种虚拟机具有不同的功能：

      - **[系统虚拟机](https://en.wikipedia.org/wiki/System_virtual_machine)**（也称为[完整虚拟化](https://en.wikipedia.org/wiki/Full_virtualization) VM）可替代真实计算机。它们提供了执行整个[操作系统](https://en.wikipedia.org/wiki/Operating_system)所需的功能。系统[管理程序](https://en.wikipedia.org/wiki/Hypervisor)使用[本机执行](https://en.wikipedia.org/wiki/Native_code)来共享和管理硬件，从而允许彼此隔离但存在于同一物理机器上的多个环境。现代虚拟机管理程序主要使用主机CPU使用[硬件辅助的虚拟化](https://en.wikipedia.org/wiki/Hardware-assisted_virtualization)，即特定于虚拟化的硬件。
      - **流程虚拟机**旨在在与平台无关的环境中执行计算机程序。

2. #### **虚拟机技术在工业和学术界的先进代表；（研究机构和人员、研究成果、承启关系等）**

   1. 在1960年代中期，IBM的[剑桥科学中心](https://en.wikipedia.org/wiki/Cambridge_Scientific_Center)开发了[CP-40](https://en.wikipedia.org/wiki/IBM_CP-40)，这是[CP / CMS](https://en.wikipedia.org/wiki/CP/CMS)的第一个版本。它于1967年1月投入生产使用[。CP-40](https://en.wikipedia.org/wiki/IBM_CP-40)从一开始就旨在实施[完全虚拟化](https://en.wikipedia.org/wiki/Full_virtualization)。这样做需要在S / 360-40上自定义硬件和微码，以提供必要的地址转换和其他虚拟化功能。[CP-40](https://en.wikipedia.org/wiki/IBM_CP-40)项目的经验为1965年宣布的[IBM System / 360-67](https://en.wikipedia.org/wiki/IBM_System/360-67)（及其[繁星的](https://en.wikipedia.org/wiki/IBM_System/360-67)操作系统[TSS / 360](https://en.wikipedia.org/wiki/TSS/360)）的开发提供了投入。[CP-40](https://en.wikipedia.org/wiki/IBM_CP-40)S / 360-67重新实现为CP-67，并且到1967年4月，这两个版本都已在日常生产中使用。1968年，作为不受支持的[IBM Type-III库的](https://en.wikipedia.org/wiki/IBM_Type-III_Library)一部分，[CP / CMS](https://en.wikipedia.org/wiki/CP/CMS)以源代码形式普遍提供给IBM客户。

   2. IBM 于1970年发布了[System / 370。](https://en.wikipedia.org/wiki/System/370)令[CP / CMS](https://en.wikipedia.org/wiki/CP/CMS)用户失望的是-与[System / 360](https://en.wikipedia.org/wiki/System/360)声明一样-该系列不包括[虚拟内存](https://en.wikipedia.org/wiki/Virtual_memory)。1972年，IBM改变了方向，宣布该选项将在所有S / 370型号上都可用，并且还宣布了多个虚拟存储操作系统，包括[VM / 370](https://en.wikipedia.org/wiki/VM_(operating_system))。到1970年代中期，[CP / CMS](https://en.wikipedia.org/wiki/CP/CMS)，VM和特立独行的[VP / CSS](https://en.wikipedia.org/wiki/VP/CSS)在许多大型IBM大型机上运行。据报道，到80年代后期，VM许可证已超过[MVS](https://en.wikipedia.org/wiki/MVS)许可证。

   3. 在1999年2月8日，VMware推出了第一个[x86虚拟化](https://en.wikipedia.org/wiki/X86_virtualization)产品*VMware Virtual Platform*，该产品是基于[斯坦福大学](https://en.wikipedia.org/wiki/Stanford_University)创始人的早期研究而得出的。

      #### VMware Workstation

      [VMware](https://baike.baidu.com/item/VMware/5461553)是[EMC](https://baike.baidu.com/item/EMC/4628754)公司旗下独立的软件公司，1998年1月，[Stanford](https://baike.baidu.com/item/Stanford/8480101)大学的Mendel Rosenblum教授带领他的学生Edouard Bugnion和Scott Devine及对虚拟机技术多年的研究成果创立了VMware公司，主要研究在工业领域应用的大型主机级的[虚拟技术](https://baike.baidu.com/item/虚拟技术/4968684)计算机，并于1999年发布了它的第一款产品:基于主机模型的虚拟机[VMware Workstation](https://baike.baidu.com/item/VMware Workstation/9884359)。尔后于2001年推出了面向服务器市场的VMware GSX Server和VMware ESX Server。今天[VMware](https://baike.baidu.com/item/VMware/5461553)是虚拟机市场上的领航者，其首先提出并采用的气球驱动程序(balloon driver)，影子页表(shadow page table)，虚拟设备驱动程序(Virtual Driver)等均已被后来的其它虚拟机如Xen采用。 

      使用[Vmware](https://baike.baidu.com/item/Vmware/5461553)，可以同时运行[Linux](https://baike.baidu.com/item/Linux/27050)各种发行版、Dos、Windows各种版本，Unix等，甚至可以在同一台计算机上安装多个Linux发行版、 多个[Windows](https://baike.baidu.com/item/Windows/165458)版本.

      **优点**

      1. 可同时在同一台PC上运行多个操作系统，每个OS都有自己独立的一个虚拟机， 就如同网络上一个独立的PC。 

      2. 在Windows NT/2000上同时运行两个VM，相互之间可以进行对话，也可以在全屏方式下进行虚拟机之间对话，不过此时另一个虚拟机在后台运行。  
      3. 在VM上安装同一种操作系统的另一发行版，不需要重新对硬盘进行分区。 
      4. 虚拟机之间共享文件、应用、网络资源等。 
      5. 可以运行C/S方式的应用，也可以在同一台计算机上，使用另一台虚拟机的所有资源。

      #### Parallels Desktop

      [Parallels Desktop](https://baike.baidu.com/item/Parallels Desktop/3600099)是适用于Mac OS平台上的虚拟机解决方案。无需重启即可在同时一台Mac电脑上随时访问Windows和Mac两个系统上的众多应用程序。与VMware最大的区别在于Parallels Desktop无需重启，两个系 统同时运行。两系统间可以实现文件互传，素材共用。

      [![Parallels Desktop](https://bkimg.cdn.bcebos.com/pic/4e4a20a4462309f7bd5c943b710e0cf3d7cad6e3?x-bce-process=image/resize,m_lfit,w_220,h_220,limit_1)](https://baike.baidu.com/pic/虚拟机/104440/0/4e4a20a4462309f7bd5c943b710e0cf3d7cad6e3?fr=lemma&ct=single)Parallels Desktop

      融合模式([Coherence](https://baike.baidu.com/item/Coherence/2813158))支持不显示[Windows](https://baike.baidu.com/item/Windows/165458)但是仍使用其应用程序，或者在Mac上保 留熟悉的Windows背景与开始菜单。两种同时运行Windows与Mac应用程序的方式都不会对 性能产生任何影响. 

      **多虚拟机支持:**[Windows](https://baike.baidu.com/item/Windows/165458)、Linux、[Chrome OS](https://baike.baidu.com/item/Chrome OS/7918727)、Mac OS、Android OS等。 

      **优点**

      ● 无缝集成。在Mac设备上也能使用Siri®与[Cortana](https://baike.baidu.com/item/Cortana/13209604)，它还支持[iCloud](https://baike.baidu.com/item/iCloud/1061722)、Dropbox与Google DriveTM。 

      ● 性能好。比如暂停虚拟机与重启操作系统的速度较[VMware Fusion](https://baike.baidu.com/item/VMware Fusion/5661746) 8.5快了3倍，可以实时优化虚拟磁盘，只有在实际需要 时才会占用空间。 

      ● 开发神器。免费为[Docker](https://baike.baidu.com/item/Docker/13344470)、[Jenkins](https://baike.baidu.com/item/Jenkins/10917210)和Chef等常用开发工具提供支持。  

      #### Virtual PC

       [Virtual PC](https://baike.baidu.com/item/Virtual PC/10646925)是微软公司([Microsoft](https://baike.baidu.com/item/Microsoft/125917))收购过来的，最早不是微软开发的。Virtual PC可以允许你在一个工作站上同时运行多个PC操作系统，当你转向一个新OS时，可以为你运行传统应用提供一个安全的环境以保持兼容性，它可以保存重新配置的时间，使得你的支持，开发，培训工作可以更加有效。 

      [Virtual PC](https://baike.baidu.com/item/Virtual PC/10646925)在使用[PowerPC](https://baike.baidu.com/item/PowerPC/7381773)处理器的[Mac OS X](https://baike.baidu.com/item/Mac OS X/470629)版本上，其模拟机“使用”Intel Pentium 4处理器及440BX系列的主板;而 在Windows版本上，会使用电脑本身的处理器。模拟电脑上使用一块标准的SVGA VESA图卡，并与S3 Trio 64 PCI 8 MByte Video [RAM](https://baike.baidu.com/item/RAM/144481)版本的兼容。主板使用American Megatrends (AMI)的BIOS。并有“内置”的Creative Labs Sound Blaster 16 PnP声卡(Vista上或运行模拟Vista环境时，则使用Vista本身的音效系统，因为Vista并不支援Creative Labs Sound Blaster)及DEC 21041或DEC 21140的Ethernet网卡。

      [Virtual PC](https://baike.baidu.com/item/Virtual PC/10646925)可以在你的电脑上能同时模拟多台电脑，虚拟的电脑使用起来与一台真实的电脑一样，可以进行bios设定，可以给它的硬盘进行分区，格式化，[操作系统](https://baike.baidu.com/item/操作系统/192)可以安装DOS，[Windows 95](https://baike.baidu.com/item/Windows 95/757614)，Windows 98，Windows ME，[Windows 2000](https://baike.baidu.com/item/Windows 2000/2769068)，[Windows XP](https://baike.baidu.com/item/Windows XP/191927)，[Windows Server 2003](https://baike.baidu.com/item/Windows Server 2003/761146)，[UNIX](https://baike.baidu.com/item/UNIX/219943)，[LINUX](https://baike.baidu.com/item/LINUX/27050)等等，可以在[Windows XP](https://baike.baidu.com/item/Windows XP/191927)里运行Linux。 

      **优点:**  

      ●兼容性好。和xp及其他微软的系统的兼容性是最好的。

      ●占用内存小，使用方便。

      ●对网络的支持好，安装完成系统后配置一下ip即可上网。 

      #### Oracle VM VirtualBox

       Oracle VM [VirtualBox](https://baike.baidu.com/item/VirtualBox/5842786)是由[Sun Microsystems](https://baike.baidu.com/item/Sun Microsystems/6064586)公司出品的软件([Sun Microsystems](https://baike.baidu.com/item/Sun Microsystems/6064586)于2010年被Oracle收购)，原由德国[innotek](https://baike.baidu.com/item/innotek/4492496)公司开发。2008年2月12日，Sun Microsystems宣布将以购买股票的方式收购德国Innotek软件公司，新版不再叫做Innotek VirtualBox，而改叫Sun xVM VirtualBox。2010年1月21日，欧盟终于同意Oracle收购Sun，VirtualBox再次改名变成Oracle VM VirtualBox。[VirtualBox](https://baike.baidu.com/item/VirtualBox/5842786)是开源软件。  

      VirtualBox 3.2.0支持的操作系统包括:Debian，Fedora，[Linux](https://baike.baidu.com/item/Linux/27050)，[Mac OS](https://baike.baidu.com/item/Mac OS/2840867) (Intel)，Mandriva，OpenSolaris，PCLiunxOS，[Red Hat](https://baike.baidu.com/item/Red Hat/7360805)，SUSE Linux，Solaris 10，Ubuntu，Windows，Xandros，openSUSE等。  

      Oracle VM VirtualBox支持的客户端操作系统包括:从3.1到Vista的所有版本的Windows、Linux 2.2、2.4和2.6内核、[Solaris x86](https://baike.baidu.com/item/Solaris x86/23734890)、OS/2、、[OpenBSD](https://baike.baidu.com/item/OpenBSD/6122227)、[Netware](https://baike.baidu.com/item/Netware/602929)、FreeBSD和DOS。在2007年1月，InnoTek以GNU General Public License (GPL)释出[VirtualBox](https://baike.baidu.com/item/VirtualBox/5842786)，并提供二进位版本及开放源码版本的代码。最新版本是VirtualBox 4.3.12-93733。  

      **优点:**   

      1.它小巧精悍，安装文件下载方便，安装起来占用的硬盘空间也小。 

      2.它支持的操作系统类型，更新的要比VMware WorkStation快。 

      3.它是免费的。 

      ### VMLite

      [VMLite](https://baike.baidu.com/item/VMLite/5112141)是全球首款中国人自己设计的高速虚拟机，[VMLite](https://baike.baidu.com/item/VMLite/5112141)发布的短短几周内已经吸引了全球上万名虚拟机玩家注册下载并使 用VMLite软件。 

      [VMLite](https://baike.baidu.com/item/VMLite/5112141)是一个虚拟机软件，其附带的VMLite XP模式与微软推出的[Windows XP](https://baike.baidu.com/item/Windows XP/191927)模式几乎一模一样，但是却不要求你的CPU非得支持虚拟化才能运行。VMLite允许你直接使用从微软网站上下载下来的Windows XP模式安装文件，来建立Windows XP虚 拟机。[VMLite](https://baike.baidu.com/item/VMLite/5112141) XP模式配置完成后，在Windows 7的开始菜单中也会出现虚拟机中安装的软件的快捷方式;在虚拟机中运行的程 序，可以无缝的在[Windows 7](https://baike.baidu.com/item/Windows 7/1083761)桌面上显示，看起来就跟在本机中运行一样。 

       VMLite已经包括VMLite XP Mode、VMLite Workstation、MyOldPCs、VMLite VirtualApps Studio、VMLite VirtualApps Player、VBoot六大产品，非常全面。   

      **优点: **

      1)VMLite是世界上运行速度最快的虚拟机

      2)VMLite对硬件安装没有任何要求，就是对你的计算机配置没有任何要求，比如不需要兼容VT-x或者AMD-V

      3)VMLite不运行远程程序所以速度非常快

      4)VMLite文件共享快

      5)VMLite拥有超大磁盘容量:2TB

      6)VMLite支持32位和64位系统

      7)VMLite支持多个虚拟[CPU](https://baike.baidu.com/item/CPU/120556)同时运行

      8)VMLite支持3D动画效果拥有32位高清晰显卡，可以高清晰度的欣赏[google earth](https://baike.baidu.com/item/google earth/359722)以及让玩家玩遍对画质要求高的最时尚的网游 [18]

3. #### **虚拟机技术如何推进软件工程；（在软件工程各个环节的推动发展情况）**

   [虚拟机](https://baike.baidu.com/item/虚拟机/104440)[虚拟化技术](https://baike.baidu.com/item/虚拟化技术)所能提供的优势取决于客户的目标、所选择的特殊[虚拟技术](https://baike.baidu.com/item/虚拟技术/4968684)以及现有的IT基础架构。并非所有的客户都能够从实现某一特殊虚拟化解决方案中获得同样的利益。现在，即使是使用虚拟化进行简单的服务器整合，客户们也经常可以在某种程度上获得以下很多利益：更高的[资源](https://baike.baidu.com/item/资源)利用率——虚拟可支持实现物理资源和[资源池](https://baike.baidu.com/item/资源池/4386889)的动态[共享](https://baike.baidu.com/item/共享)，提高资源利用率，特别是针对那些平均需求远低于需要为其提供专用资源的不同负载。

   #### 降低管理成本

   虚拟可通过以下途径提高工作人员的效率：减少必须进行管理的物理[资源](https://baike.baidu.com/item/资源)的数量;隐藏物理资源的部分复杂性;通过实现[自动](https://baike.baidu.com/item/自动)化、获得更好的信息和实现中央管理来简化[公共管理](https://baike.baidu.com/item/公共管理/5506788)任务;实现负载[管理自动化](https://baike.baidu.com/item/管理自动化/5880425)。另外，虚拟还可以支持在多个平台上使用公共的工具。

   #### 提高使用灵活性

   通过虚拟可实现动态的[资源](https://baike.baidu.com/item/资源)部署和重[配置](https://baike.baidu.com/item/配置)，满足不断变化的业务需求。

   #### 提高安全性

   虚拟可实现较简单的共享机制无法实现的隔离和划分，这些特性可实现对数据和服务进行可控和安全的访问。

   #### 更高的可用性

   虚拟可在不影响用户的情况下对物理[资源](https://baike.baidu.com/item/资源)进行删除、

   [![计算机虚拟化技术](https://bkimg.cdn.bcebos.com/pic/83025aafa40f4bfb284bb44a034f78f0f7361810?x-bce-process=image/resize,m_lfit,w_220,h_220,limit_1)](https://baike.baidu.com/pic/计算机虚拟化技术/2480791/0/f7426d8d7ad1263cb21bba72?fr=lemma&ct=single)计算机虚拟化技术

   升级或改变。

   #### 更高的可扩展性

   根据不同的产品，[资源](https://baike.baidu.com/item/资源)分区和汇聚可支持实现比个体物理资源小得多或大得多的[虚拟资源](https://baike.baidu.com/item/虚拟资源)，这意味着您可以在不改变物理资源配置的情况下进行规模调整。

   #### 互操作性和投资保护

   虚拟[资源](https://baike.baidu.com/item/资源)可提供底层物理资源无法提供的与各种接口和[协议](https://baike.baidu.com/item/协议)的兼容性。

   #### 改进资源供应

   与个体物理[资源](https://baike.baidu.com/item/资源)单位相比，虚拟能够以更小的单位进行[资源分配](https://baike.baidu.com/item/资源分配)。与物理资源相比，虚拟资源因其不存在硬件和操作系统方面的问题而能够在出现[崩溃](https://baike.baidu.com/item/崩溃)后更快地恢复。

4. #### **虚拟机技术在中国的发展和成长；（研究机构、研究成果、典型产品等）**

   1. #### 华为FusionSphere

      FusionSphere是[华为](https://baike.baidu.com/item/华为/298705)自主知识产权的[云操作系统](https://baike.baidu.com/item/云操作系统/7895471)，集虚拟化平台和云管理特性于一身，让[云计算](https://baike.baidu.com/item/云计算)平台建设和使用更加简捷，专门满足企业和运营商客户云计算的需求。华为云操作系统专门为云设计和优化，提供强大的虚拟化功能和资源池管理、丰富的云基础服务组件和工具、开放的[API](https://baike.baidu.com/item/API/10154)接口等，全面支撑传统和新型的企业服务，极大地提升IT资产价值和提高IT运营维护效率，降低运维成本。

      FusionSphere包括FusionCompute虚拟化引擎和FusionManager云管理等组件，能够为客户大大提高IT基础设施的利用效率，提高运营维护效率，降低IT成本。

      FusionCompute是云操作系统基础软件，主要由虚拟化基础平台和云基础服务平台组成，主要负责硬件资源的虚拟化，以及对虚拟资源、业务资源、用户资源的集中管理。它采用虚拟计算、虚拟存储、虚拟网络等技术，完成计算资源、存储资源、网络资源的虚拟化；同时通过统一的接口，对这些虚拟资源进行集中调度和管理，从而降低业务的运行成本，保证系统的安全性和可靠性，协助运营商和企业客户构建安全、绿色、节能的云数据中心。

      FusionCompute采用虚拟化管理软件，将计算、存储和网络资源划分为多个虚拟机资源，为用户提供高性能、可运营、可管理的虚拟机：

      - 支持虚拟机资源按需分配
      - 支持QoS策略保障虚拟机资源分配

   2. #### CNware

      CNware用于构建兼容各种虚拟化技术的资源池，包括资源统一管理软件(Wincenter)、云中间件（WCE）、虚拟化技术（Winserver）。 [2] 

      [![CNware功能架框图](https://bkimg.cdn.bcebos.com/pic/b64543a98226cffce22a88aabb014a90f603eaa2?x-bce-process=image/resize,m_lfit,w_220,h_220,limit_1)](https://baike.baidu.com/pic/CNware/12427596/0/b64543a98226cffce22a88aabb014a90f603eaa2?fr=lemma&ct=single)CNware功能架框图

      Wincenter针对数据中心各种资源池进行统一管理，实现资源弹性伸缩、安全高可靠、自动化运维等；

      WCE云中间件实现对X86和小型机等设备的自动发现与纳管，兼容跨厂商的虚拟化技术。

      Winserver是CNware自有的虚拟化技术，为云计算数据中心实现底层虚拟化。

   3. #### H3C CAS 虚拟化平台

      H3C CAS是面向数据中心自主研发的虚拟化平台，是下一代云数据中心的基石。H3C CAS采用全新电信级虚拟化内核，虚拟化平台的稳定可靠性及处理性能达到电信级要求——秒级故障检测、微秒级内核时延等。H3C CAS能够融合交付计算、存储、网络、安全虚拟化资源，高效整合数据中心基础架构资源，帮助客户迈向下一代云数据中心。H3C CAS采用裸金属架构，无需绑定操作系统即可搭建虚拟化平台。

5. #### **虚拟机技术如何应用到软件产品以及软件产品范例；（应用场景、典型软件产品或功能等）**

   1. **项目背景**

       

      内蒙农信自2005年成立以来，在信息化建设的支撑下，各项业务快速发展，信息系统逐年增加，开发测试环境设备规模不断扩大，设备类型包括小型机、PC服务器、SAN存储、网络设备等等，物理设备数量超过100台。由于大范围采用了虚拟化技术，小型机分区、PC服务器虚拟机数量已超过1000台，开发测试环境面临更高服务要求，包括资源弹性扩展，服务快速响应等。与此同时，机房空间紧张、资源回收不畅，资源浪费情况严重等问题日益凸显。

       

      ![img](http://www.winhong.com/UploadFiles/Images/2017/6/20170627104115218.png) **客户挑战**

       

      **建立开发测试云管理平台，**对现有的X86虚拟化资源池和PowerVM虚拟化资源池进行统一整合纳管，对现有的SAN存储资源实现统一管理。

      **建设一个自助云服务平台，**通过云平台来规范开发和测试环境的硬件资源使用。当用户的资源申请被批准后，云平台能自动按要求划分硬件资源，自动安装操作系统、数据库、中间件等产品，并能对资源进行全生命周期管理和监控。
      **实现资源分配自动化、资源调整自动化和资源回收自动化。**通过精细化、智能化的资源监控平台，实现数据中心资源的集中监控和容量管理、告警管理、报表管理，精细掌控数据中心资源运行情况。

       

      ![img](http://www.winhong.com/UploadFiles/Images/2017/6/2017062710549087.png) **解决方案**

       

      WinCloud云管理平台主要由业务运营管理、资源管理以及监控告警平台组成。运营管理平台与资源管理之间通过资源管理接口进行连接，资源管理与监控告警平台通过监控告警接口进行连接。WinCloud云管理平台可以管理多个资源，资源管理和监控告警平台可以管理和监控数据中心的资源池，资源池可以跨数据中心存在，一个数据中心也可以有多个资源池。云管理平台还提供系统管理、接口集成平台等支撑性模块。

       

      ![img](http://www.winhong.com/UploadFiles/Images/2017/6/20170627105515463.png) **客户价值**

       

      通过开发测试云管理平台的建设，在支撑业务系统的数量不变的情况下，能够做到节省机房空间20%，每月节省电能达30%左右；基础架构资源的交付速度，从以前人工交付的平均3天，缩短到目前自服务平台交付的平均3小时。开发测试云管理平台的建设有效提高了IT基础资源的交付效率，提高了运维部门的服务满意度，提高的各类IT资源的使用率，节省了大量资源，为内蒙农信业务发展保驾护航。

6. #### **虚拟机技术的应用开发框架概述；（经典开发框架、历史、发展和基本使用方法等）**

   #### 使用方法

   **安装VMware虚拟机**

   VMware最著名的产品为ESX，安装在裸[服务器](https://baike.baidu.com/item/服务器)上的强大server，系列产品升级，更名为vSphere系列，最新产品为vSphere 5.5。是VMware的企业级产品，该产品一直遥遥领先于[微软](https://baike.baidu.com/item/微软)[Hyper-V](https://baike.baidu.com/item/Hyper-V)跟思杰Xen。是构建大企业[数据中心](https://baike.baidu.com/item/数据中心)的不二之选，中国很大一部分商业银行，保险公司，电信公司以及政府部门都在使用。其架构也是[云计算](https://baike.baidu.com/item/云计算)的底层。

   VMware view是桌面产品，企业级产品。

   其次，VMware第二大产品为：[VMware Workstation](https://baike.baidu.com/item/VMware Workstation)[虚拟机](https://baike.baidu.com/item/虚拟机)是一个在Windows或Linux计算机上运行的[应用程序](https://baike.baidu.com/item/应用程序)，它可以模拟一个基于x86的标准PC环境。这个环境和真实的计算机一样，都有[芯片组](https://baike.baidu.com/item/芯片组)、CPU、内存、[显卡](https://baike.baidu.com/item/显卡)、[声卡](https://baike.baidu.com/item/声卡)、[网卡](https://baike.baidu.com/item/网卡)、[软驱](https://baike.baidu.com/item/软驱)、硬盘、[光驱](https://baike.baidu.com/item/光驱)、[串口](https://baike.baidu.com/item/串口)、[并口](https://baike.baidu.com/item/并口)、USB控制器、[SCSI控制器](https://baike.baidu.com/item/SCSI控制器)等设备，提供这个[应用程序](https://baike.baidu.com/item/应用程序)的窗口就是[虚拟机](https://baike.baidu.com/item/虚拟机)的[显示器](https://baike.baidu.com/item/显示器)。在使用上，这台[虚拟机](https://baike.baidu.com/item/虚拟机)和真正的物理主机没有太大的区别，都需要分区、格式化、安装[操作系统](https://baike.baidu.com/item/操作系统)、安装[应用程序](https://baike.baidu.com/item/应用程序)和软件，总之，一切操作都跟一台真正的计算机一样。

   #### 构建虚拟机

   下面通过例子，介绍使用VMware Workstation创建[虚拟机](https://baike.baidu.com/item/虚拟机)的方法与步骤。

   ⒈运行VMware Workstation 6，单击“File→New→Virtual Machine”命令，进入创建[虚拟机](https://baike.baidu.com/item/虚拟机)向导，或者直接按“Crtl+N”[快捷键](https://baike.baidu.com/item/快捷键)同样进入创建[虚拟机](https://baike.baidu.com/item/虚拟机)向导。

   ⒉在弹出的欢迎页中单击“下一步”按钮。

   ⒊在“Virtual machine configuration”选项区域内选择“Custom”[单选按钮](https://baike.baidu.com/item/单选按钮)。

   ⒋在Choose the Virtual Machine Hardware Compatibility页中，选择[虚拟机](https://baike.baidu.com/item/虚拟机)的硬件格式，可以在Hardware compatibility下拉列表框中，在VMware Workstation 6、VMware Workstation 5或VMware Workstation 4三者之间进行选择。通常情况下选择Workstation 6的格式，因为新的[虚拟机](https://baike.baidu.com/item/虚拟机)硬件格式支持更多的功能，选择好后单击“下一步”按钮。

   ⒌在Select a Guest Operating System对话框中，选择要创建[虚拟机](https://baike.baidu.com/item/虚拟机)类型及要运行的[操作系统](https://baike.baidu.com/item/操作系统)，这里选择Windows 2000 Professional操作系统，单击“下一步”按钮。

   ⒍在Name the Virtual Machine对话框中，为新建的[虚拟机](https://baike.baidu.com/item/虚拟机)命名并且选择它的保存路径。

   ⒎在Processors选项区域中选择[虚拟机](https://baike.baidu.com/item/虚拟机)中CPU的数量，如果选择Two，主机需要有两个CPU或者是[超线程](https://baike.baidu.com/item/超线程)的CPU。

   ⒏在Memory for the Virtual Machine页中，设置[虚拟机](https://baike.baidu.com/item/虚拟机)使用的内存，通常情况下，对于Windows 98及其以下的系统，可以设置64MB；对于Windows 2000/XP，最少可以设置96MB；对于Windows 2003，最低为128MB；对于Windows Vista[虚拟机](https://baike.baidu.com/item/虚拟机)，最低512MB。

   ⒐在Network Type页中选择[虚拟机](https://baike.baidu.com/item/虚拟机)[网卡](https://baike.baidu.com/item/网卡)的“联网类型”

   选择第一项，使用[桥接](https://baike.baidu.com/item/桥接)网卡（VMnet0[虚拟网卡](https://baike.baidu.com/item/虚拟网卡)），表示当前[虚拟机](https://baike.baidu.com/item/虚拟机)与[主机](https://baike.baidu.com/item/主机)（指运行VMware Workstation软件的计算机）在同一个网络中。

   选择第二项，使用NAT[网卡](https://baike.baidu.com/item/网卡)（VMnet8[虚拟网卡](https://baike.baidu.com/item/虚拟网卡)），表示虚拟机通过[主机](https://baike.baidu.com/item/主机)单向访问主机及主机之外的网络，主机之外的网络中的计算机，不能访问该虚拟机。

   选择第三项，只使用本地网络（VMnet1[虚拟网卡](https://baike.baidu.com/item/虚拟网卡)），表示[虚拟机](https://baike.baidu.com/item/虚拟机)只能访问[主机](https://baike.baidu.com/item/主机)及所有使用VMnet1虚拟网卡的虚拟机。主机之外的网络中的计算机不能访问该[虚拟机](https://baike.baidu.com/item/虚拟机)，也不能被该虚拟机所访问。

   选择第四项，没有网络连接，表明该虚拟机与[主机](https://baike.baidu.com/item/主机)没有网络连接。

   ⒑在Select I/O Adapter Type页中，选择[虚拟机](https://baike.baidu.com/item/虚拟机)的SCSI卡的型号，通常选择默认值即可。

   ⒒在Select a Disk页中，选择Create a new virtual disk（创建一个新的[虚拟硬盘](https://baike.baidu.com/item/虚拟硬盘)）。

   ⒓在Select a Disk Type页中，选择创建的[虚拟硬盘](https://baike.baidu.com/item/虚拟硬盘)的[接口方式](https://baike.baidu.com/item/接口方式)，通常选择默认值即可。

   ⒔在Specify Disk Capacity页中设置[虚拟磁盘](https://baike.baidu.com/item/虚拟磁盘)大小，对于一般的使用来说，选择默认值即可。

   ⒕在Specify Disk File页的Disk file选项区域内设置[虚拟磁盘](https://baike.baidu.com/item/虚拟磁盘)文件名称，通常选择默认值即可，然后单击完成按钮。

   #### 操作系统

   在[虚拟机](https://baike.baidu.com/item/虚拟机)中安装[操作系统](https://baike.baidu.com/item/操作系统)，和在真实的计算机中安装没有什么区别，但在[虚拟机](https://baike.baidu.com/item/虚拟机)中安装[操作系统](https://baike.baidu.com/item/操作系统)，可以直接使用保存在[主机](https://baike.baidu.com/item/主机)上的安装[光盘](https://baike.baidu.com/item/光盘)镜像（或者[软盘](https://baike.baidu.com/item/软盘)镜像）作为虚拟机的光驱（或者软驱）。

   [![VMware](https://bkimg.cdn.bcebos.com/pic/241f95cad1c8a786ce6fcc186709c93d70cf505a?x-bce-process=image/resize,m_lfit,w_220,h_220,limit_1)](https://baike.baidu.com/pic/VMware/5461553/0/9304c888d34734b2a4c272bb?fr=lemma&ct=single)VMware

   可以用打开前文创建的Windows 2000[虚拟机](https://baike.baidu.com/item/虚拟机)配置文件，在Virtual Machine Settings页中的Hardware选项卡中，选择CD-ROM项，在Connection选项区域内选中Use ISO image[单选按钮](https://baike.baidu.com/item/单选按钮)，然后浏览选择Windows 2000安装[光盘镜像](https://baike.baidu.com/item/光盘镜像)文件（ISO格式）。如果使用安装[光盘](https://baike.baidu.com/item/光盘)，则选择Use physical drive并选择安装光盘所在光驱。

   选择光驱完成后，然后单击[工具栏](https://baike.baidu.com/item/工具栏)上的播放按钮，打开[虚拟机](https://baike.baidu.com/item/虚拟机)的电源，用鼠标在[虚拟机](https://baike.baidu.com/item/虚拟机)工作窗口中单击一下，进入虚拟机。

   以后在虚拟机中安装[操作系统](https://baike.baidu.com/item/操作系统)，就和在[主机](https://baike.baidu.com/item/主机)中安装一样了，在此不再介绍。

   【说明】如果想从[虚拟机](https://baike.baidu.com/item/虚拟机)窗口中切换回主机，需要按下Ctrl+Alt[热键](https://baike.baidu.com/item/热键)。

   安装VMware Tools

   在[虚拟机](https://baike.baidu.com/item/虚拟机)中安装完[操作系统](https://baike.baidu.com/item/操作系统)之后，接下来需要安装VMware Tools。VMware Tools相当于VMware[虚拟机](https://baike.baidu.com/item/虚拟机)的主板芯片组驱动和[显卡驱动](https://baike.baidu.com/item/显卡驱动)、[鼠标驱动](https://baike.baidu.com/item/鼠标驱动)，在安装VMware Tools后，可以极大提高虚拟机的性能，并且可以让虚拟机分辨率以任意大小进行设置，还可以使用鼠标直接从虚拟机窗口中切换到主机中，不需要Ctrl+Alt。

   VMware Tools的安装很简单：

   ⒈从VM菜单下选择安装VMware Tools。

   ⒉按照提示安装，最后重新启动[虚拟机](https://baike.baidu.com/item/虚拟机)即可。

   #### 工作模式

   VMWare提供了三种工作模式，它们是bridged（[桥接](https://baike.baidu.com/item/桥接)模式）、NAT（[网络地址转换](https://baike.baidu.com/item/网络地址转换)模式）和host-only（主机模式）。要想在[网络管理](https://baike.baidu.com/item/网络管理)和维护中合理应用它们，就应该先了解一下这三种工作模式。

   **bridged（桥接模式）**

   在这种模式下，VMWare虚拟出来的[操作系统](https://baike.baidu.com/item/操作系统)就像是局域网中的一台独立的主机，它可以访问网内任何一台机器。在[桥接](https://baike.baidu.com/item/桥接)模式下，你需要手工为[虚拟系统](https://baike.baidu.com/item/虚拟系统)配置IP地址、[子网掩码](https://baike.baidu.com/item/子网掩码)，而且还要和宿主机器处于[同一网段](https://baike.baidu.com/item/同一网段)，这样[虚拟系统](https://baike.baidu.com/item/虚拟系统)才能和宿主机器进行通信。同时，由于这个[虚拟系统](https://baike.baidu.com/item/虚拟系统)是局域网中的一个独立的[主机系统](https://baike.baidu.com/item/主机系统)，那么就可以手工配置它的TCP/IP配置信息，以实现通过局域网的[网关](https://baike.baidu.com/item/网关)或[路由器](https://baike.baidu.com/item/路由器)访问互联网。使用[桥接](https://baike.baidu.com/item/桥接)模式的[虚拟系统](https://baike.baidu.com/item/虚拟系统)和宿主机器的关系，就像连接在同一个Hub上的两台电脑。想让它们相互通讯，你就需要为[虚拟系统](https://baike.baidu.com/item/虚拟系统)配置IP地址和[子网掩码](https://baike.baidu.com/item/子网掩码)，否则就无法通信。如果你想利用VMWare在局域网内新建一个[虚拟服务器](https://baike.baidu.com/item/虚拟服务器)，为局域网用户提供网络服务，就应该选择[桥接](https://baike.baidu.com/item/桥接)模式。

   **host-only（主机模式）**

   在某些特殊的网络调试环境中，要求将真实环境和[虚拟环境](https://baike.baidu.com/item/虚拟环境)隔离开，这时你就可采用host-only模式。在host-only模式中，所有的[虚拟系统](https://baike.baidu.com/item/虚拟系统)是可以相互通信的，但虚拟系统和真实的网络是被隔离开的。提示：在host-only模式下，虚拟系统和宿主机器系统是可以相互通信的，相当于这两台机器通过双绞线互连。在host-only模式下，虚拟系统的TCP/IP配置信息（如IP地址、[网关](https://baike.baidu.com/item/网关)地址、DNS[服务器](https://baike.baidu.com/item/服务器)等），都是由VMnet1(host-only)[虚拟网络](https://baike.baidu.com/item/虚拟网络)的DHCP服务器来动态分配的。如果你想利用VMWare创建一个与网内其他机器相隔离的[虚拟系统](https://baike.baidu.com/item/虚拟系统)，进行某些特殊的网络调试工作，可以选择host-only模式。

   ⒈在[虚拟机](https://baike.baidu.com/item/虚拟机)上安装[操作系统](https://baike.baidu.com/item/操作系统)的时候，系统的IP设置为192.168.0.99，DNS：192.168.0.1

   ⒉修改[虚拟机](https://baike.baidu.com/item/虚拟机)的VMnet1的ip为：192.168.0.1

   ⒊在你可访问网络的那块网卡上设置Internet连接共享，具体设置方式为：属性-->；；高级-->；；连接共享，然后选择VMnet1，将网络共享给它

   ⒋在本机上ping一下192.168.0.99，如果能ping通，就说明你设置正确了。

   ⒌进入你虚拟机中的[linux操作系统](https://baike.baidu.com/item/linux操作系统)，尽情的网上冲浪吧

   **NAT（网络地址转换模式）**

   使用NAT模式，就是让[虚拟系统](https://baike.baidu.com/item/虚拟系统)借助NAT（[网络地址转换](https://baike.baidu.com/item/网络地址转换)）功能，通过宿主机器所在的网络来访问公网。也就是说，使用NAT模式可以实现在[虚拟系统](https://baike.baidu.com/item/虚拟系统)里访问互联网。NAT模式下的[虚拟系统](https://baike.baidu.com/item/虚拟系统)的TCP/IP配置信息是由VMnet8(NAT)[虚拟网络](https://baike.baidu.com/item/虚拟网络)的DHCP[服务器](https://baike.baidu.com/item/服务器)提供的，无法进行手工修改，因此虚拟系统也就无法和本局域网中的其他真实[主机](https://baike.baidu.com/item/主机)进行通讯。采用NAT模式最大的优势是[虚拟系统](https://baike.baidu.com/item/虚拟系统)接入互联网非常简单，你不需要进行任何其他的配置，只需要宿主机器能访问互联网即可。如果你想利用VMWare安装一个新的[虚拟系统](https://baike.baidu.com/item/虚拟系统)，在虚拟系统中不用进行任何手工配置就能直接访问互联网，建议你采用NAT模式。

   #### 发展历程

   2014年，VMware与[清华大学](https://baike.baidu.com/item/清华大学) [36] 、[浙江大学](https://baike.baidu.com/item/浙江大学) [37] 等高校进行合作研发项目等 [38] 。

   2016年4月，与中科曙光在重庆渝北区合资成立[中科睿光软件技术有限公司](https://baike.baidu.com/item/中科睿光软件技术有限公司) [39-40] 。

   2017年12月5日，与[华云](https://baike.baidu.com/item/华云/16741548)合作完成华云自有T4级数据中心VCPP节点部署 [41] 。

   2018年4月19日**，**VMware（NYSE: VMW）推出最新版本[VMware vSphere](https://baike.baidu.com/item/VMware vSphere)和VMware vSAN。 [29] 

   2019年，VMware宣布推出应用程序迁移平台VMware HCX的最新版本。作为云迁移战略的主要实施平台，VMware HCX现可加速VMware vSphere和非vSphere环境中工作负载的大规模实时迁移，助力客户实现多云和混合云转型 [42-43] 。

   2019年，在合作伙伴领导人峰会上，VMware发布了VMware Partner Connect。这是一项全新、显著简化且灵活的计划，将于明年初上线。该全新合作伙伴计划将支持合作伙伴以符合其商业模式的方式与VMware开展业务 [44-45] 。

   2019年，VMware宣布计划收购多云应用交付服务领导者Avi Networks [46] 。

   2019年2月25日，VMware与爱立信签署一项全球合作协议，助力通信服务供应商简化部署、运行爱立信应用程序与VMware vCloud NFV平台。该合作协议巩固了两家公司自2012年以来的密切合作，并将帮助通信服务供应商加速新电信级服务创收 [47] 。

   2019年2月26日，VMware为AT&T用SD-WAN by VeloCloud在其软件定义的广域网（SD-WAN）中部署5G功能，为企业提供网络控制。在高速、低延迟的5G网络下使用SD-WAN，将其作为主要或次要广域网连接类型解决方案 [48] 。

   2019年2月28日，VMware发布了云经济系列创新，同时宣布与AT&T、沃达丰（Vodafone）扩大合作关系，与爱立信拓展合作，并与T-Systems建立新的合作伙伴关系 [49-50] 。

   2019年3月5日，VMware宣布推出VMware NSX Data Center的新进展，扩展自动化、可编程和软件定义网络的价值到每个人身处其中的应用程序优先的新世界。借助VMware NSX-T Data Center 2.4与NSX Cloud，VMware帮助架构师、网络与安全运营者及开发人员摆脱僵化、刻板且不安全的硬件定义网络方法，连接和保护应用程序。NSX Data Center同时满足大型和小型企业的虚拟云网络需求，通信服务供应商利用NSX-T Data Center的云规模与性能，加速网络功能虚拟化（NFV）的采用 [51] 。

   2019年3月6日，VMware宣布拓展其软件定义广域网（SD-WAN）相关集成，与ADVA Optical Networking、Telco Systems、RingCentral、SevOne及Plixer达成合作或进一步拓展合作关系 [52] 。

   2019年3月6日，VMware宣布沃达丰已扩展VMware云基础架构业务以进一步为其网络提供动力，并大规模实现运营灵活性和成本效益。VMware是沃达丰电信云基础架构服务的首要战略合作伙伴，为沃达丰在全球15个国家、超过50个站点的运营市场提供服务，并承载着分布于300多个核心网络功能上越来越多的用户流量 [53-54] 。

   2019年3月7日，VMware在RSA信息安全大会上介绍了公司战略，通过一种安全方法帮助企业转攻为守，这种安全方法侧重于应用程序而非基础架构，并缩小攻击面而。凭借基于软件的解决方案组合从云扩展到终端用户，VMware使基础架构具有固有安全性，客户锁定已知应用程序的行为，降低关键应用程序、敏感数据和用户风险 [55] 。

   2019年3月11日，VMware发布服务定义防火墙（Service-defined Firewall），这种内部防火墙缩小本地与云环境的攻击面。凭借VMware NSX Data Center及VMware AppDefense功能，VMware服务定义防火墙保护应用程序可见性、对应用程序的良好行为识别与智能、自动化和自适应防火墙功能相结合，保护应用程序、数据和用户 [56] 。

   2019年3月20日，VMware宣布 [57] VMware Cloud升级拓展公司愿景，即提供不可或缺且无处不在的数字基础，支持客户与合作伙伴的数字化转型。这些改进包括对VMware Cloud Foundation [58] 、VMware vCloud Director与CloudHealth by VMware的更新，并通过VMware Cloud on AWS在加拿大、巴黎和新加坡的新区域及全球增长的VMware Cloud Verified合作伙伴，增加对基于Cloud Foundation服务的访问 [59] 。

   2019年3月27日，VMware通过部署VMware vSphere、NSX Data Center、vSAN及vRealize Automation等产品，助力江西师范大学搭建私有云平台，从储存、计算、网络应用到安全实现软件定义数据中心，支持学校信息化建设与创新 [60] 。

   2019年，VMware推出VMware Cloud on Dell EMC [61] ，为客户的本地数据中心及边缘提供简单、更安全且可扩展的基础架构即服务 [62-63] 。

   2019年8月，NVIDIA和VMware宣布将为VMware Cloud on AWS推出基于NVIDIA GPU的加速服务 [64] ，为AI、机器学习和数据分析工作流等现代化企业应用提供支持。通过这些服务，客户将基于VMware vSphere的应用程序和容器原封不动地无缝迁至云端，实现应用程序和容器现代化，从而充分发挥高性能计算（HPC）、机器学习、数据分析和视频处理应用的优势 [65-66] 。

   2019年8月，VMware在VMworld 2019大会上宣布推出全新的产品和服务组合VMware Tanzu，转变企业在Kubernetes上构建、运行及管理软件的方式。其中包括：Project Pacific的技术预览，该项目专注于将VMware vSphere转换为Kubernetes原生平台；VMware Tanzu Mission Control作为一种单点控制方式，管理任意地点运行的全部Kubernetes集群。通过近期宣布收购Pivotal [67] ，VMware将为现代化应用提供基于Kubernetes的企业级产品组合 [68] 。

   2019年8月，企业软件创新者VMware宣布扩展电信和边缘云计算产品组合，实时获取电信网络的状态信息，提升电信、边缘环境和物联网应用程序的自动化程度和安全性。VMware作为全球范围内大多数通信服务供应商和企业客户的主要基础架构供应商，聚焦于借助面向企业客户的扩展应用场景，有效部署4G和5G网络投资并实现营收。同时，VMware宣布完成对无线接入网（RANs）人工智能优化解决方案Uhana的收购，并推出OpenStack解决方案VMware Integrated OpenStack（VIO）6.0及Pulse IoT Center的本地版本 [69] 。

   2019年8月，企业软件创新者VMware宣布推出数字化工作空间平台VMware Workspace ONE，帮助企业从入职开始释放员工生产力，以促进业务增长、拓展和转型。现代化管理、安全和多云虚拟桌面基础架构（VDI）助力IT团队利用自动化能力，通过任意云端智能化管理与保护任意设备上的任意应用访问 [70] 。

   2019年8月23日，虚拟机软件龙头威睿VMware（VMW.US）Q2营收同比增长12%略超预期，对外收购耗资近50亿美元。 [71] 

   2019年8月，企业软件创新者VMware在VMworld 2019大会上宣布推出一系列网络和安全创新技术，进一步诠释了VMware的虚拟云网络愿景。目前全球13,000家客户、88家财富100强企业以及全球十大电信运营商中的8家均部署了VMware虚拟云网络。通过VMware SD-WAN by VeloCloud，VMware虚拟云网络覆盖全球150,000间办公室。客户通过VMware虚拟云网络平均可以将资本支出减少59%，运营支出减少55% [72] 。

   2019年8月，企业软件创新者VMware在VMworld 2019大会上展示其软件架构愿景，即利用全新技术产品、客户案例和战略合作伙伴关系，赋能企业位于任意云端任意设备上的任意应用 [73-75] 。

   2019年9月，VMware和甲骨文公司（NYSE: ORCL）宣布进一步扩展合作关系，利用两家公司的企业级软件和云解决方案向云端迁移。这一合作使客户能够在甲骨文云基础设施（Oracle Cloud Infrastructure）上运行VMware Cloud Foundation，从而为其混合云战略提供支持。借助全新解决方案，客户可以将VMware vSphere工作负载迁移到甲骨文公司的第二代云基础设施中，并且充分发挥一致基础架构和运营带来的优势。作为此次合作的一部分，甲骨文公司在VMware环境中运行的甲骨文软件提供技术支持，包括位于客户本地数据中心和甲骨文公司认证的云环境 [76] 。

   2020年4月3日，VMware宣布VMware vSphere 7已正式可用。作为十年来vSphere的最大演进，VMware vSphere 7被重构为采用Kubernetes API的开放平台，为开发人员和运维人员提供类似云的体验 [77-78] 。

   2020年4月17日，VMware 宣布自动驾驶式运维解决方案VMware vRealize Operations Cloud正式面市，现以软件即服务（SaaS）形式提供。VMware混合云正帮助客户提升运维敏捷性、快速扩展、加速创新并提高灵活性，这项全新服务让VMware混合云能够实现一致运维 [79] 。

   2020年4月29日，阿里巴巴集团旗下阿里云和 VMware 宣布，阿里云VMware解决方案在中国大陆和香港地区正式发布 

### **参考文献**

1. Goldberg, R. P. (1974). Survey of virtual machine research. *Computer*, *7*(6), 34-45.
2. Levis, P., & Culler, D. (2002). Maté: A tiny virtual machine for sensor networks. *ACM Sigplan Notices*, *37*(10), 85-95.
3. Bugnion, E., Devine, S. W., & Rosenblum, M. (2000). *U.S. Patent No. 6,075,938*. Washington, DC: U.S. Patent and Trademark Office.
4. Garfinkel, T., & Rosenblum, M. (2003, February). A virtual machine introspection based architecture for intrusion detection. In *Ndss* (Vol. 3, No. 2003, pp. 191-206).
5. Sugerman, J., Venkitachalam, G., & Lim, B. H. (2001, June). Virtualizing I/O Devices on VMware Workstation's Hosted Virtual Machine Monitor. In *USENIX Annual Technical Conference, General Track* (pp. 1-14).
6. Menon, A., Santos, J. R., Turner, Y., Janakiraman, G., & Zwaenepoel, W. (2005, June). Diagnosing performance overheads in the xen virtual machine environment. In *Proceedings of the 1st ACM/USENIX international conference on Virtual execution environments* (pp. 13-23).
7. Kansal, A., Zhao, F., Liu, J., Kothari, N., & Bhattacharya, A. A. (2010, June). Virtual machine power metering and provisioning. In *Proceedings of the 1st ACM symposium on Cloud computing* (pp. 39-50).
8. Liang, S., & Bracha, G. (1998). Dynamic class loading in the Java virtual machine. *Acm sigplan notices*, *33*(10), 36-44.
9. 叶可江,吴朝晖,姜晓红,何钦铭.(2012)虚拟化云计算平台的能耗管理,*计算机学报*,*6*,1262-1285.
10. 董耀祖,周正伟.(2006)基于X86架构的系统虚拟机技术与应用,*计算机工程*,*13*,(71-73).
11. 怀进鹏,李沁,胡春明.(2007)基于虚拟机的虚拟计算环境研究与设计,*软件学报*,*8*,(2016-2026).
12. 李亚琼,宋莹,黄永兵.(2011)一种面向虚拟化云计算平台的内存优化技术,*计算机学报*,*4*,(684-693).
13. 钱琼芬,李春林,张小庆,李腊元.(2012)云数据中心虚拟资源管理研究综述,*计算机应用研究*,*7*,(2411-2415)
14. 武志学.(2017)云计算虚拟化技术的发展与趋势.*计算机应用*,*4*,(915-923).
15. 王峰,江峰,李朝阳.(2011)虚拟桌面及关键技术分析,*电信技术*,*1*,(24-26).

### **作者列表及分工情况**

| 姓名   | github账号  | 负责内容            |
| ------ | ----------- | ------------------- |
| 叶振虎 | hashhashu   | 正文一二三部分      |
| 王庆旭 | QQ506382835 | 正文四五六部分及ppt |
| 余新洲 | Rick1kk     | 资料收集            |
| 沈秋芳 | sssqfaa     | 资料收集            |
| 朱水丽 | zishuilli   | 资料收集            |
| 宣志豪 | Xuanzhihao  | 资料收集            |

### **演讲PPT**

