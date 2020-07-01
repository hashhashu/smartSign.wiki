## **虚拟机技术**

**Abstract**: Since the birth of virtual machine technology, it has brought a huge impact on people's lives from various aspects such as social life, business, technology and so on. As a hot technology today, virtual machine technology has received wide attention from all walks of life. In the process of computer technology development, software engineering, as an important product, plays an important role in various application fields. The knowledge covered includes system platform knowledge, programming language, software development technology, etc., making software engineering technology play a role Due value. As the application field puts forward higher requirements for the technology, it is very necessary to apply the virtual machine technology reasonably, which not only meets the needs of the application field, but also plays a certain role in promoting the development of software engineering. This paper studies the application of software engineering technology in the context of virtual machine technology from the development process of virtual machine technology.

**Key words:** virtual machine;Software engineering technology;virtual machine application

**摘要**: 虚拟机技术从诞生至今，从社会生活、商业、科技等各个方面给人们的生活带来了巨大的影响。虚拟机技术作为当今的热点技术，受到了各行各业的广泛关注。计算机技术开发的过程中， 软件工程作为重要的产物， 在各个应用领域中发挥着重要的作用， 其中所涵盖的知识包括系统平台知识、程序语言、软件开发技术等等， 使得软件工程技术发挥着应有的价值。随着应用领域对该技术提出了更高的要求，将虚拟机技术合理应用是非常必要的， 不仅满足了应用领域的需求， 对软件工程发发展也可以起到一定的促进作用。本文从虚拟机技术的发展历程中研究了在虚拟机技术背景下软件工程技术的应用。

**关键词**: 虚拟机技术;软件工程技术;虚拟机技术应用

### **简介**

本文主要从虚拟机技术概述，虚拟机技术在工业和学术界的先进代表，虚拟机技术如何推进软件工程，虚拟机技术在中国的发展和成长，虚拟机技术如何应用到软件产品以及软件产品范例，虚拟机技术的应用开发框架概述六个方面来讲．

### **正文**

1. #### **虚拟机技术概述；（起源、发展、成熟、现状等）**

   1. (虚拟机技术)虚拟机技术是虚拟化技术的一种，所谓虚拟化技术就是将事物从一种形式转变成另一种形式，最常用的虚拟化技术有操作系统化技术，用户可以将一部分硬盘虚拟化为内存，而这对用户是透明的。又如，可以利用虚拟专用网技术（VPN）在公共网络中虚拟化一条安全，稳定的“隧道”，用户感觉像是使用私有网络一样

   2. (虚拟系统)虚拟系统通过生成现有操作系统这个全新的独立的虚拟系统里面进行，可以独立安装运行软件与虚拟镜像之间灵活切换的一类操作系统。 [3] 流行的虚拟机软件系统上虚拟出多个计算机。 [4] 虚拟系统和传统的虚拟机不同在于：虚拟系统不会降低电脑的性能，启动虚拟系统不需要像启动windows以模拟出其他种类的操作系统；而且虚拟机需要模拟底层的硬件指令，所以在应用程序虚拟机（也称为完整虚拟化 VM）可替代真实计算机。它们提供了执行整个操作系统所需的功能。系统管理程序使用本机执行来共享和管理硬件，从而允许彼此隔离但存在于同一物理机器上的多个环境。现代虚拟机管理程序主要使用主机CPU使用硬件辅助的虚拟化，即特定于虚拟化的硬件。

   3. - **流程虚拟机**旨在在与平台无关的环境中执行计算机程序。

2. #### **虚拟机技术在工业和学术界的先进代表；（研究机构和人员、研究成果、承启关系等）**

   1. 在1960年代中期，IBM的剑桥科学中心在S / 360-40上自定义硬件和微码，以提供必要的地址转换和其他虚拟化功能。

   2. IBM 于1970年发布了System / 370令CP / CMS用户失望的是-与System / 360声明一样-该系列不包括虚拟内存。1972年，IBM改变了方向，宣布该选项将在所有S / 370型号上都可用，并且还宣布了多个虚拟存储操作系统，包括VM / 370。到1970年代中期，CP / CMS，VM和特立独行的VP / CSS在许多大型IBM大型机上运行。据报道，到80年代后期，VM许可证已超过MVS许可证。

   3. 在1999年2月8日，VMware推出了第一个x86虚拟化产品*VMware Virtual Platform*，该产品是基于斯坦福大学创始人的早期研究而得出的。

      #### VMware Workstation

      VMware是EMC公司旗下独立的软件公司，1998年1月，Stanford大学的Mendel Rosenblum教授带领他的学生Edouard Bugnion和Scott Devine及对虚拟机技术多年的研究成果创立了VMware公司，主要研究在工业领域应用的大型主机级的虚拟技术计算机，并于1999年发布了它的第一款产品:基于主机模型的虚拟机VMware Workstation。尔后于2001年推出了面向服务器市场的VMware GSX Server和VMware ESX Server。今天VMware是虚拟机市场上的领航者，其首先提出并采用的气球驱动程序(balloon driver)，影子页表(shadow page table)，虚拟设备驱动程序(Virtual Driver)等均已被后来的其它虚拟机如Xen采用。 

      使用Vmware，可以同时运行Linux各种发行版、Dos、Windows各种版本，Unix等，甚至可以在同一台计算机上安装多个Linux发行版、 多个Windows版本.

      **优点**

      1. 可同时在同一台PC上运行多个操作系统，每个OS都有自己独立的一个虚拟机， 就如同网络上一个独立的PC。 

      2. 在Windows NT/2000上同时运行两个VM，相互之间可以进行对话，也可以在全屏方式下进行虚拟机之间对话，不过此时另一个虚拟机在后台运行。  
      3. 在VM上安装同一种操作系统的另一发行版，不需要重新对硬盘进行分区。 
      4. 虚拟机之间共享文件、应用、网络资源等。 
      5. 可以运行C/S方式的应用，也可以在同一台计算机上，使用另一台虚拟机的所有资源。

      #### Parallels Desktop

      Parallels Desktop是适用于Mac OS平台上的虚拟机解决方案。无需重启即可在同时一台Mac电脑上随时访问Windows和Mac两个系统上的众多应用程序。与VMware最大的区别在于Parallels Desktop无需重启，两个系 统同时运行。两系统间可以实现文件互传，素材共用。

      [![Parallels Desktop](https://bkimg.cdn.bcebos.com/pic/4e4a20a4462309f7bd5c943b710e0cf3d7cad6e3?x-bce-process=image/resize,m_lfit,w_220,h_220,limit_1)](https://baike.baidu.com/pic/虚拟机/104440/0/4e4a20a4462309f7bd5c943b710e0cf3d7cad6e3?fr=lemma&ct=single)Parallels Desktop

      融合模式Coherence支持不显示Windows但是仍使用其应用程序，或者在Mac上保 留熟悉的Windows背景与开始菜单。两种同时运行Windows与Mac应用程序的方式都不会对 性能产生任何影响. 

      **多虚拟机支持:**Windows、Linux、Chrome OS、Mac OS、Android OS等。 

      **优点**

      ● 无缝集成。在Mac设备上也能使用Siri®与Cortana，它还支持Dropbox与Google DriveTM。 

      ● 性能好。比如暂停虚拟机与重启操作系统的速度较VMware Fusion8.5快了3倍，可以实时优化虚拟磁盘，只有在实际需要 时才会占用空间。 

      ● 开发神器。免费为Docker、Jenkins和Chef等常用开发工具提供支持。  

      #### Virtual PC

       Virtual PC是微软公司Microsoft收购过来的，最早不是微软开发的。Virtual PC可以允许你在一个工作站上同时运行多个PC操作系统，当你转向一个新OS时，可以为你运行传统应用提供一个安全的环境以保持兼容性，它可以保存重新配置的时间，使得你的支持，开发，培训工作可以更加有效。 

      Virtual PC在使用PowerPC处理器的Mac OS X版本上，其模拟机“使用”Intel Pentium 4处理器及440BX系列的主板;而 在Windows版本上，会使用电脑本身的处理器。模拟电脑上使用一块标准的SVGA VESA图卡，并与S3 Trio 64 PCI 8 MByte Video RAM版本的兼容。主板使用American Megatrends (AMI)的BIOS。并有“内置”的Creative Labs Sound Blaster 16 PnP声卡(Vista上或运行模拟Vista环境时，则使用Vista本身的音效系统，因为Vista并不支援Creative Labs Sound Blaster)及DEC 21041或DEC 21140的Ethernet网卡。

      Virtual PC可以在你的电脑上能同时模拟多台电脑，虚拟的电脑使用起来与一台真实的电脑一样，可以进行bios设定，可以给它的硬盘进行分区，格式化，操作系统可以安装DOS，Windows 95，Windows 98，Windows ME等等

      **优点:**  

      ●兼容性好。和xp及其他微软的系统的兼容性是最好的。

      ●占用内存小，使用方便。

      ●对网络的支持好，安装完成系统后配置一下ip即可上网。 

      #### Oracle VM VirtualBox

       Oracle VM是由Sun Microsystems公司出品的软件Sun Microsystems于2010年被Oracle收购)，原由德国innotek公司开发。2008年2月12日，Sun Microsystems宣布将以购买股票的方式收购德国Innotek软件公司，新版不再叫做Innotek VirtualBox，而改叫Sun xVM VirtualBox。2010年1月21日，欧盟终于同意Oracle收购Sun，VirtualBox再次改名变成Oracle VM VirtualBox。

      VirtualBox 3.2.0支持的操作系统包括:Debian，Fedora，Mandriva，OpenSolaris，PCLiunxOS，SUSE Linux，Solaris 10，Ubuntu，Windows，Xandros，openSUSE等。  

      Oracle VM VirtualBox支持的客户端操作系统包括:从3.1到Vista的所有版本的Windows、Linux 2.2、2.4和2.6内核、OS/2、FreeBSD和DOS。在2007年1月，InnoTek以GNU General Public License (GPL)释出VirtualBox，并提供二进位版本及开放源码版本的代码。最新版本是VirtualBox 4.3.12-93733。  

      **优点:**   

      1.它小巧精悍，安装文件下载方便，安装起来占用的硬盘空间也小。 

      2.它支持的操作系统类型，更新的要比VMware WorkStation快。 

      3.它是免费的。 

      ### VMLite

      VMLite是全球首款中国人自己设计的高速虚拟机，VMLite]发布的短短几周内已经吸引了全球上万名虚拟机玩家注册下载并使 用VMLite软件。 

      VMLite是一个虚拟机软件，其附带的VMLite XP模式与微软推出的Windows XP模式几乎一模一样，但是却不要求你的CPU非得支持虚拟化才能运行。VMLite允许你直接使用从微软网站上下载下来的Windows XP模式安装文件，来建立Windows XP虚 拟机。VMLiteXP模式配置完成后，在Windows 7的开始菜单中也会出现虚拟机中安装的软件的快捷方式;在虚拟机中运行的程 序，可以无缝的在Windows 7桌面上显示，看起来就跟在本机中运行一样。 

       VMLite已经包括VMLite XP Mode、VMLite Workstation、MyOldPCs、VMLite VirtualApps Studio、VMLite VirtualApps Player、VBoot六大产品，非常全面。   

      **优点: **

      1)VMLite是世界上运行速度最快的虚拟机

      2)VMLite对硬件安装没有任何要求，就是对你的计算机配置没有任何要求，比如不需要兼容VT-x或者AMD-V

      3)VMLite不运行远程程序所以速度非常快

      4)VMLite文件共享快

      5)VMLite拥有超大磁盘容量:2TB

      6)VMLite支持32位和64位系统

      7)VMLite支持多个虚拟CPU同时运行

      8)VMLite支持3D动画效果拥有32位高清晰显卡，可以高清晰度的欣赏google earth以及让玩家玩遍对画质要求高的最时尚的网游 [18]

3. #### **虚拟机技术如何推进软件工程；（在软件工程各个环节的推动发展情况）**

   虚拟机虚拟化技术所能提供的优势取决于客户的目标、所选择的特殊虚拟技术以及现有的IT基础架构。并非所有的客户都能够从实现某一特殊虚拟化解决方案中获得同样的利益。现在，即使是使用虚拟化进行简单的服务器整合，客户们也经常可以在某种程度上获得以下很多利益：更高的资源利用率——虚拟可支持实现物理资源和资源池的动态共享，提高资源利用率，特别是针对那些平均需求远低于需要为其提供专用资源的不同负载。

   #### 降低管理成本

   虚拟可通过以下途径提高工作人员的效率：减少必须进行管理的物理资源的数量;隐藏物理资源的部分复杂性;通过实现自动化、获得更好的信息和实现中央管理来简化公共管理任务;实现负载管理自动化。另外，虚拟还可以支持在多个平台上使用公共的工具。

   #### 提高使用灵活性

   通过虚拟可实现动态的资源部署和重配置，满足不断变化的业务需求。

   #### 提高安全性

   虚拟可实现较简单的共享机制无法实现的隔离和划分，这些特性可实现对数据和服务进行可控和安全的访问。

   #### 更高的可用性

   虚拟可在不影响用户的情况下对物理资源进行删除、

   [![计算机虚拟化技术](https://bkimg.cdn.bcebos.com/pic/83025aafa40f4bfb284bb44a034f78f0f7361810?x-bce-process=image/resize,m_lfit,w_220,h_220,limit_1)](https://baike.baidu.com/pic/计算机虚拟化技术/2480791/0/f7426d8d7ad1263cb21bba72?fr=lemma&ct=single)计算机虚拟化技术

   升级或改变。

   #### 更高的可扩展性

   根据不同的产品，资源分区和汇聚可支持实现比个体物理资源小得多或大得多的虚拟资源，这意味着您可以在不改变物理资源配置的情况下进行规模调整。

   #### 互操作性和投资保护

   虚拟资源可提供底层物理资源无法提供的与各种接口和协议的兼容性。

   #### 改进资源供应

   与个体物理资源单位相比，虚拟能够以更小的单位进行资源分配。与物理资源相比，虚拟资源因其不存在硬件和操作系统方面的问题而能够在出现崩溃后更快地恢复。

4. #### **虚拟机技术在中国的发展和成长；（研究机构、研究成果、典型产品等）**

   1. #### 华为FusionSphere

      FusionSphere是华为自主知识产权的云操作系统，集虚拟化平台和云管理特性于一身，让云计算平台建设和使用更加简捷，专门满足企业和运营商客户云计算的需求。华为云操作系统专门为云设计和优化，提供强大的虚拟化功能和资源池管理、丰富的云基础服务组件和工具、开放的API接口等，全面支撑传统和新型的企业服务，极大地提升IT资产价值和提高IT运营维护效率，降低运维成本。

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

6. #### **虚拟机技术的应用开发框架概述；**

   从虚拟化的实现方式来看，虚拟化架构主要有两种形式：宿主架构和裸金属架构。在宿主架构中的虚拟机作为主机操作系统的一个进程来调度和管理，裸金属架构下则不存在主机操作系统，它是以Hypervisor直接运行在物理硬件之上，即使是有类似主机操作系统的父分区或Domain 0，也是作为裸金属架构下的虚拟机存在的。宿主架构通常用于个人PC上的虚拟化，如WindowsVirtual PC，VMware Workstation，VirtualBox，Qemu等，而裸金属架构通常用于服务器的虚拟化，如文中提及的4种虚拟化技术。

![img](http://www.ctiforum.com/forum/2012/02/forum12_0228t-1.jpg) **Esx虚拟化架构示意图**

ESX是VMware的企业级虚拟化产品，2001年开始发布ESX 1.0，到2011年2月发布ESX 4.1 Update 1。

　　ESX服务器启动时，首先启动Linux Kernel，通过这个操作系统加载虚拟化组件，最重要的是ESX的Hypervisor组件，称之为VMkernel，VMkernel会从LinuxKernel完全接管对硬件的控制权，而该Linux Kernel作为VMkernel的首个虚拟机，用于承载ESX的serviceConsole，实现本地的一些管理功能。

　　VMkernel负责为所承载的虚拟机调度所有的硬件资源，但不同类型的硬件会有些区别。

　　虚拟机对于CPU和内存资源是通过VMkernel直接访问，最大程度地减少了开销，CPU的直接访问得益于CPU硬件辅助虚拟化(Intel VT-x和AMD AMD-V，第一代虚拟化技术)，内存的直接访问得益于MMU(内存管理单元，属于CPU中的一项特征)硬件辅助虚拟化(Intel EPT和AMD RVI/NPT，第二代虚拟化技术)。

　　虚拟机对于I/O设备的访问则有多种方式，以网卡为例，有两种方式可供选择：一是利用I/O MMU硬件辅助虚拟化(Intel VT-d和AMD-Vi)的VMDirectPath I/O，使得虚拟机可以直接访问硬件设备，从而减少对CPU的开销；二是利用半虚拟化的设备VMXNETx，网卡的物理驱动在VMkernel中，在虚拟机中装载网卡的虚拟驱动，通过这二者的配对来访问网卡，与仿真式网卡(IntelE1000)相比有着较高的效率。半虚拟化设备的安装是由虚拟机中VMware tool来实现的，可以在Windows虚拟机的右下角找到它。网卡的这两种方式，前者有着显著的先进性，但后者用得更为普遍，因为VMDirectPath I/O与VMware虚拟化的一些核心功能不兼容，如：热迁移、快照、容错、内存过量使用等。

　　ESX的物理驱动是内置在Hypervisor中，所有设备驱动均是由VMware预植入的。因此，ESX对硬件有严格的兼容性列表，不在列表中的硬件，ESX将拒绝在其上面安装。

(2) Hyper-V的虚拟化架构(如图)
![img](http://www.ctiforum.com/forum/2012/02/forum12_0228t-2.jpg) **Hyper-V虚拟化架构示意图**

Hyper-V是微软新一代的服务器虚拟化技术，首个版本于2008年7月发布，目前最新版本是2011年4月发布R2 SP1版，Hyper-V有两种发布版本：一是独立版，如Hyper-V Server 2008，以命令行界面实现操作控制，是一个免费的版本；二是内嵌版，如Windows Server 2008，Hyper-V作为一个可选开启的角色。

　　对于一台没有开启Hyper-V角色的Windows Server 2008来说，这个操作系统将直接操作硬件设备，一旦在其中开启了Hyper-V角色，系统会要求重新启动服务器。虽然重启后的系统在表面看来没什么区别，但从体系架构上看则与之前的完全不同了。在这次重启动过程中，Hyper-V的Hypervisor接管了硬件设备的控制权，先前的Windows Server 2008则成为Hyper-V的首个虚拟机，称之为父分区，负责其他虚拟机(称为子分区)以及I/O设备的管理。Hyper-V要求CPU必须具备硬件辅助虚拟化，但对MMU硬件辅助虚拟化则是一个增强选项。

　　其实Hypervisor仅实现了CPU的调度和内存的分配，而父分区控制着I/O设备，它通过物理驱动直接访问网卡、存储等。子分区要访问I/O设备需要通过子分区操作系统内的VSC(虚拟化服务客户端)，对VSC的请求由VMBUS(虚拟机总线)传递到父分区操作系统内的VSP(虚拟化服务提供者)，再由VSP重定向到父分区内的物理驱动，每种I/O设备均有各自的VSC和VSP配对，如存储、网络、视频和输入设备等，整个I/O设备访问过程对于子分区的操作系统是透明的。其实在子分区操作系统内，VSC和VMBUS就是作为I/O设备的虚拟驱动，它是子分区操作系统首次启动时由Hyper-V提供的集成 服务包安装，这也算是一种半虚拟化的设备，使得虚拟机与物理I/O设备无关。如果子分区的操作系统没有安装Hyper-V集成服务包或者不支持Hyper-V集成服务包(对于这种操作系统，微软称之为Unenlightened OS，如未经认证支持的Linux版本和旧的Windows版本)，则这个子分区只能运行在仿真状态。其实微软所宣称的启蒙式(Enlightenment)操作系统，就是支持半虚拟化驱动的操作系统。

　　Hyper-V的Hypervisor是一个非常精简的软件层，不包含任何物理驱动，物理服务器的设备驱动均是驻留在父分区的Windows Server 2008中，驱动程序的安装和加载方式与传统Windows系统没有任何区别。因此，只要是Windows支持的硬件，也都能被Hyper-V所兼容。

(3) XEN的虚拟化架构(如图)
![img](http://www.ctiforum.com/forum/2012/02/forum12_0228t-3.jpg) **XEN的虚拟化架构示意图**

XEN最初是剑桥大学Xensource的一个开源研究项目，2003年9月发布了首个版本XEN 1.0，2007年Xensource被Citrix公司收购，开源XEN转由www.xen.org继续推进，该组织成员包括个人和公司(如Citrix、Oracle等)。目前该组织在2011年3月发布了最新版本XEN 4.1。

　　相对于ESX和Hyper-V来说，XEN支持更广泛的CPU架构，前两者只支持CISC的X86/X86_64 CPU架构，XEN除此之外还支持RISC CPU架构，如IA64、ARM等。

　　XEN的Hypervisor是服务器经过BIOS启动之后载入的首个程序，然后启动一个具有特定权限的虚拟机，称之为Domain 0(简称Dom 0)。Dom 0的操作系统可以是Linux或Unix，它实现对Hypervisor控制和管理功能。在所承载的虚拟机中，Dom 0是唯一可以直接访问物理硬件(如存储和网卡)的虚拟机，它通过本身加载的物理驱动，为其它虚拟机(Domain U，简称DomU)提供访问存储和网卡的桥梁。

　　XEN支持两种类型的虚拟机，一类是半虚拟化(PV，Paravirtualization)，另一类是全虚拟化(XEN称其为HVM，Hardware Virtual Machine)。半虚拟化需要特定内核的操作系统，如基于Linux paravirt_ops(Linux内核的一套编译选项)框架的Linux内核，而Windows操作系统由于其封闭性则不能被XEN的半虚拟化所支持，XEN的半虚拟化有个特别之处就是不要求CPU具备硬件辅助虚拟化，这非常适用于2007年之前的旧服务器虚拟化改造。全虚拟化支持原生的操作系统，特别是针对Windows这类操作系统，XEN的全虚拟化要求CPU具备硬件辅助虚拟化，它修改的Qemu仿真所有硬件，包括：BIOS、IDE控制器、VGA显示卡、USB控制器和网卡等。为了提升I/O性能，全虚拟化特别针对磁盘和网卡采用半虚拟化设备来代替仿真设备，这些设备驱动称之为PV on HVM，为了使PV on HVM有最佳性能。CPU应具备MMU硬件辅助虚拟化。

　　XEN的Hypervisor层非常薄，少于15万行的代码量，不包含任何物理设备驱动，这一点与Hyper-V是非常类似的，物理设备的驱动均是驻留在Dom 0中，可以重用现有的Linux设备驱动程序。因此，XEN对硬件兼容性也是非常广泛的，Linux支持的，它就支持。


(4) KVM的虚拟化架构(如图4)
KVM的全称是Kernel-based Virtual Machine，字面意思是基于内核虚拟机。其最初是由Qumranet公司开发的一个开源项目，2007年1月首次被整合到Linux 2.6.20核心中；2008年，Qumranet被RedHat所收购，但KVM本身仍是一个开源项目，由RedHat、IBM等厂商支持。KVM作为Linux内核中的一个模块，与Linux内核一起发布，至2011年1月的最新版本是kvm-kmod 2.6.37。

　　与XEN类似，KVM支持广泛的CPU架构，除了X86/X86_64 CPU架构之外，还将会支持大型机(S/390)、小型机(PowerPC、IA64)及ARM等。

　　KVM充分利用了CPU的硬件辅助虚拟化能力，并重用了Linux内核的诸多功能，使得KVM本身是非常瘦小的，KVM的创始者Avi Kivity声称KVM模块仅有约10000行代码，但我们不能认为KVM的Hypervisor就是这个代码量，因为从严格意义来说，KVM本身并不是Hypervisor，它仅是Linux内核中的一个可装载模块，其功能是将Linux内核转换成一个裸金属的Hypervisor。这相对于其它裸金属架构来说，它是非常特别的，有些类似于宿主架构，业界甚至有人称其是半裸金属架构。

　　通过KVM模块的加载将Linux内核转变成Hypervisor，KVM在Linux内核的用户(User)模式和内核(Kernel)模式基础上增加了客户(Guest)模式。Linux本身运行于内核模式，主机进程运行于用户模式，虚拟机则运行于客户模式，使得转变后的Linux内核可以将主机进程和虚拟机进行统一的管理和调度，这也是KVM名称的由来。

　　KVM利用修改的QEMU提供BIOS、显卡、网络、磁盘控制器等的仿真，但对于I/O设备(主要指网卡和磁盘控制器)来说，则必然带来性能低下的问题。因此，KVM也引入了半虚拟化的设备驱动，通过虚拟机操作系统中的虚拟驱动与主机Linux内核中的物理驱动相配合，提供近似原生设备的性能。从此可以看出，KVM支持的物理设备也即是Linux所支持的物理设备。

　　本文所讨论的4种虚拟化技术都用到了半虚拟化驱动，若要在不同虚拟化架构之间迁移虚拟机，这些半虚拟化驱动将必然带来兼容性问题。因此，RedHat和IBM联合Linux社区推出VirtIO半虚拟化驱动开发标准，基于VirtIO的半虚拟化驱动独立于Hypervisor，跨平台迁移时半虚拟化驱动仍可重用，使得不同虚拟化架构之间更容易实现互操作。

结束语

　　目前，传统概念下的半虚拟化和全虚拟化的界线越来越模糊了，而且半虚拟化和全虚拟化得到了有机的整合，如半虚拟化的设备驱动和全虚拟化的虚拟机在上述四种虚拟化架构中得到了统一，很多虚拟化厂商也不再明确自己的虚拟化产品归类(如VMware和微软)。

　　随着CPU硬件辅助虚拟化技术发展到了二代，而且新版的操作系统对虚拟化技术的原生支持(如Windows7的Natively Enlightened，Linux的paravirt_ops内核选项)，以及Hypervisor对虚拟机的CPU调度和内存管理越来越少的干预。则软件做得越少而硬件做得越多，如虚拟机之间内存管理所需用到的地址翻译由软件的影式分页(Shadow Paging)转变为由CPU硬件加速的嵌套分页(Nested Paging)，各种虚拟化技术既有全虚拟化技术对操作系统的兼容性，又有半虚拟化技术所带来的性能优势。

　　从架构上来看，各种虚拟化技术没有明显的性能差距，稳定性也在逐渐逼近中，各自有着自身的优势场景和市场群体。因此，我们在进行虚拟化技术选型时，不应局限于某一种虚拟化技术，而应该有一套综合管理平台实现对各种虚拟化技术的兼容并蓄，实现不同技术架构的统一管理及跨技术架构的资源调度，最终达到云计算可运营的目标。
   

### **参考文献**



### **作者列表及分工情况**

| 姓名   | github账号  | 负责内容            |
| ------ | ----------- | ------------------- |
| 叶振虎 | hashhashu   | 正文第一部分      |
| 王庆旭 | QQ506382835 | 正文第二部分 |
| 余新洲 | Rick1kk     | 正文第三部分      |
| 沈秋芳 | sssqfaa     | 正文第四部分      |
| 朱水丽 | zishuilli   | 正文第五部分      |
| 宣志豪 | Xuanzhihao  | 正文第六部分      |

### **演讲PPT**

