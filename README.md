# racknerd 支付宝购买全流程：怎么扫码付款？一年多少钱？续费会不会涨？（附全部套餐价格与退款、换 IP 规则）

RackNerd 支持支付宝，VPS、独立服务器、虚拟主机全线都能在结账页选 Alipay，跳转后手机扫码，按付款当时的实时汇率折成人民币，商家不加收通道费。当期年付特价从 $21.99 起，续费同价，不存在首年低价次年翻倍的情况。

这篇按真实下单顺序写：先给套餐和价格，再走一遍付款流程，然后把只写在条款里、平时没人提醒的几条限制摊开，最后给按用途的选法。

> **选购速览**：挂代理、跑脚本、放一个小博客，1 GB 年付 $21.99 够用；要装 Docker、跑数据库或几个小服务混跑，2 GB 年付 $35.99 是多数人的平衡点；想玩 Ollama、AnythingLLM 这类吃内存的一键应用，得从 4 GB 起。所有特价套餐续费同价。👉 [查看 RackNerd 年付特价套餐当前价格](https://my.racknerd.com/aff.php?aff=22782)

## RackNerd 套餐与价格：先看这一张表

RackNerd 的 VPS 分两条线，价格差得很远。年付特价线是主推款，KVM 虚拟化、1 Gbps 端口、1 个独立 IPv4、完整 root 权限；常规线在洛杉矶机房，按月计费。同样 1 GB 内存，年付 $21.99，常规月付 $17.99，一年下来 $215.88，差了近十倍。所以下单前先确认自己点进的是特价页。

**当期年付特价（KVM VPS Specials）**

| 套餐 | 配置 | 年付价 | 购买 |
| --- | --- | --- | --- |
| 1 GB | 1 核 / 20 GB SSD / 3 TB 月流量 | $21.99 | [开通 1 GB 年付](https://my.racknerd.com/cart.php?a=add&pid=952&aff=22782) |
| 2 GB | 2 核 / 35 GB SSD / 5 TB 月流量 | $35.99 | [开通 2 GB 年付](https://my.racknerd.com/cart.php?a=add&pid=953&aff=22782) |
| 4 GB | 3 核 / 60 GB SSD / 7 TB 月流量 | $59.99 | [开通 4 GB 年付](https://my.racknerd.com/cart.php?a=add&pid=954&aff=22782) |
| 6 GB | 6 核 / 100 GB SSD / 12 TB 月流量 | $89.99 | [开通 6 GB 年付](https://my.racknerd.com/cart.php?a=add&pid=955&aff=22782) |
| 8 GB | 7 核 / 150 GB SSD / 20 TB 月流量 | $119.99 | [开通 8 GB 年付](https://my.racknerd.com/cart.php?a=add&pid=956&aff=22782) |

2 GB 那档是官方标注的最受欢迎款，35 GB 系统盘加 5 TB 月流量，跑一个 WordPress 加两三个容器不会捉襟见肘。

**洛杉矶常规 KVM（按月计费，续费同价）**

| 套餐 | 配置 | 价格 | 购买 |
| --- | --- | --- | --- |
| 512 MB | 1 核 / 30 GB SSD / 500 GB 月流量 | $26.99/年 | [查看 512 MB 方案](https://my.racknerd.com/cart.php?a=add&pid=1&aff=22782) |
| 1 GB | 2 核 / 50 GB SSD / 1 TB 月流量 | $17.99/月 | [查看 1 GB 月付方案](https://my.racknerd.com/cart.php?a=add&pid=20&aff=22782) |
| 2 GB | 3 核 / 75 GB SSD / 2 TB 月流量 | $20.59/月 | [查看 2 GB 月付方案](https://my.racknerd.com/cart.php?a=add&pid=21&aff=22782) |
| 4 GB | 4 核 / 130 GB SSD / 3 TB 月流量 | $24.59/月 | [查看 4 GB 月付方案](https://my.racknerd.com/cart.php?a=add&pid=22&aff=22782) |
| 6 GB | 5 核 / 170 GB SSD / 4 TB 月流量 | $27.59/月 | [查看 6 GB 月付方案](https://my.racknerd.com/cart.php?a=add&pid=23&aff=22782) |
| 8 GB | 6 核 / 220 GB SSD / 5 TB 月流量 | $36.59/月 | [查看 8 GB 月付方案](https://my.racknerd.com/cart.php?a=add&pid=24&aff=22782) |
| 12 GB | 7 核 / 300 GB SSD / 6 TB 月流量 | $55.99/月 | [查看 12 GB 月付方案](https://my.racknerd.com/cart.php?a=add&pid=25&aff=22782) |

月付线存在的意义是短期试水。设备一旦确定要用满一年，转年付特价省下的钱够再买好几台。

**精选年付促销（库存驱动，卖完不补）**

这组是长期流传的低价库存款，价格比当期特价更低，代价是库存极少，能不能买到要看当时有没有货。以下都是年付、续费同价，价格会随库存变动，下单页显示多少就是多少。

| 套餐 | 配置 | 年付价 | 购买 |
| --- | --- | --- | --- |
| 768 MB | 1 核 / 10 GB SSD / 1 TB | $10.28 | [查看 768 MB 精选款](https://my.racknerd.com/cart.php?a=add&pid=695&aff=22782) |
| 1 GB | 1 核 / 20 GB SSD / 3 TB | $10.76 | [查看 1 GB 精选款](https://my.racknerd.com/cart.php?a=add&pid=917&aff=22782) |
| 1 GB | 1 核 / 17 GB SSD / 3 TB | $10.98 | [查看 17G 盘 1 GB 款](https://my.racknerd.com/cart.php?a=add&pid=358&aff=22782) |
| 1.5 GB | 1 核 / 30 GB SSD / 3 TB | $16.88 | [查看 1.5 GB 精选款](https://my.racknerd.com/cart.php?a=add&pid=696&aff=22782) |
| 2 GB | 2 核 / 35 GB SSD / 5 TB | $17.66 | [查看 2 GB 精选款](https://my.racknerd.com/cart.php?a=add&pid=918&aff=22782) |
| 2 GB | 2 核 / 25 GB SSD / 4 TB | $20.98 | [查看 25G 盘 2 GB 款](https://my.racknerd.com/cart.php?a=add&pid=681&aff=22782) |
| 2.5 GB | 3 核 / 50 GB SSD / 6.5 TB | $26.25 | [查看 2.5 GB 精选款](https://my.racknerd.com/cart.php?a=add&pid=157&aff=22782) |
| 3 GB | 3 核 / 55 GB SSD / 6 TB | $26.99 | [查看 3 GB 精选款](https://my.racknerd.com/cart.php?a=add&pid=919&aff=22782) |
| 2 GB | 2 核 / 50 GB SSD / 4 TB | $36 | [查看 50G 盘 2 GB 款](https://my.racknerd.com/cart.php?a=add&pid=61&aff=22782) |
| 4 GB | 4 核 / 80 GB SSD / 8 TB | $39.99 | [查看 4 GB 精选款](https://my.racknerd.com/cart.php?a=add&pid=920&aff=22782) |
| 5 GB | 4 核 / 100 GB SSD / 10 TB | $54.99 | [查看 5 GB 精选款](https://my.racknerd.com/cart.php?a=add&pid=915&aff=22782) |
| 4 GB | 3 核 / 80 GB SSD / 5 TB | $59 | [查看 4 GB 5T 流量款](https://my.racknerd.com/cart.php?a=add&pid=62&aff=22782) |
| 6 GB | 4 核 / 140 GB SSD / 12 TB | $59.99 | [查看 6 GB 12T 流量款](https://my.racknerd.com/cart.php?a=add&pid=907&aff=22782) |
| 8 GB | 4 核 / 100 GB SSD / 5 TB | $89 | [查看 8 GB 5T 流量款](https://my.racknerd.com/cart.php?a=add&pid=312&aff=22782) |
| 6 GB | 4 核 / 140 GB SSD / 6 TB | $95 | [查看 6 GB 6T 流量款](https://my.racknerd.com/cart.php?a=add&pid=63&aff=22782) |
| 8 GB | 4 核 / 200 GB SSD / 8 TB | $135 | [查看 8 GB 200G 盘款](https://my.racknerd.com/cart.php?a=add&pid=64&aff=22782) |

**AMD Ryzen 高性能系列（NVMe，年付）**

对 CPU 敏感的场景看这组，硬盘换成 NVMe，机房位置也更多。Ryzen 3900X 系列在纽约、西雅图、达拉斯，1 GB $18.88、2 GB $31.88、3 GB $48.79，三个配置共用一个入口：👉 [查看 Ryzen 3900X 系列当前配置](https://my.racknerd.com/cart.php?a=add&pid=523&aff=22782)。

Ryzen 7950X 系列用 DDR5 内存加 NVMe Gen4，机房在圣何塞和纽约，1.2 GB $18.88、1.5 GB $19、2 GB $29、3 GB $45、4 GB $55.88：👉 [查看 Ryzen 7950X 系列当前配置](https://my.racknerd.com/cart.php?a=add&pid=830&aff=22782)。

**Windows Server VPS**

需要远程桌面跑 Windows 软件的看这里，Ryzen 3900X 加 NVMe，系统可选 Windows Server 2012 或 2016，有中英文版本，机房在纽约、达拉斯、亚特兰大、阿什本。支付宝同样能用在这条产品线上。

| 套餐 | 配置 | 年付价 | 购买 |
| --- | --- | --- | --- |
| 2 GB | 1 核 / 35 GB NVMe / 2 TB | $60 | [开通 Windows 2 GB](https://my.racknerd.com/cart.php?a=add&pid=340&aff=22782) |
| 2.5 GB | 1 核 / 40 GB NVMe / 3.5 TB | $69 | [开通 Windows 2.5 GB](https://my.racknerd.com/cart.php?a=add&pid=435&aff=22782) |
| 4 GB | 3 核 / 60 GB NVMe / 6 TB | $115 | [开通 Windows 4 GB](https://my.racknerd.com/cart.php?a=add&pid=436&aff=22782) |
| 12 GB | 4 核 / 160 GB NVMe / 12 TB | $289 | [开通 Windows 12 GB](https://my.racknerd.com/cart.php?a=add&pid=437&aff=22782) |

独立服务器线从 Hybrid 双路 Xeon 的 $39/月起，Ryzen 5 7600 独服 $219/月，支付宝同样覆盖。独服是物理机上架，开通时间按小时算，不像 VPS 那样即时。

## 用支付宝付款：五步走完，全程不碰外币卡

流程本身没什么门槛，跟国内电商下单差不多。真正容易出问题的不是付款这一步，而是付款之前的几个填写细节。

1. 注册账号。右上角 MY ACCOUNT 进登录页，点 Register。必填的只有邮箱和密码，其余资料照实填，服务条款要求注册人年满 18 岁。
2. 选套餐和机房。购物车里确认三样：Location 下拉菜单里的机房、操作系统、计费周期。操作系统没有偏好就选 Ubuntu 或 Debian，社区教程最多。下拉菜单里没出现的机房，就是该配置在那个位置缺货。
3. 核对订单，勾选同意服务条款，点 Complete Order。
4. 进入发票页点 Pay now，支付方式列表里选 Alipay。
5. 跳转到支付宝页面，手机扫码付款。KVM VPS 通常几分钟内自动开通，开通邮件里有 IP、root 密码和 ctrl 面板入口，`ssh root@IP` 就能登进去。

**三个容易出岔子的地方**

邮箱必须填真实常用的。开通邮件、续费提醒、工单回复全发这个地址，填错了服务器信息就收不到。另外建议用本地网络直连下单，下单 IP 和账单地址所在地区对不上，可能触发欺诈审核，订单卡在开通环节。

结账页如果没看到 Alipay 选项，先换浏览器或清缓存再试，个别套餐页面会出现支付方式显示不全。仍然不行就开工单问销售，中文写得通。

用支付宝的话，把自动续费关掉。扫码付这种方式没法自动扣款，到期前系统会提前生成续费账单，到期前一周还有提醒邮件，看到邮件手动去账单页选 Alipay 付掉就行。取消续费要提前至少五天书面提交，年付套餐不会自己消失，忘了取消会扣下一年。

付款这一步确认没问题，可以直接动手：👉 [用支付宝开通一台 1 GB 年付 VPS](https://my.racknerd.com/cart.php?a=add&pid=952&aff=22782)

## 年付和月付差多少：算一遍总成本

按已核验的价格算，差距比想象中大。

1 GB 这一档，年付特价 $21.99，洛杉矶常规月付 $17.99/月，一年 $215.88，接近十倍。

4 GB 这一档，年付特价 $59.99，月付 $24.59/月，一年 $295.08。

年付特价便宜的原因不复杂：一次性锁定一年现金流，商家愿意让价。这里最容易被误伤的地方是续费，市面上不少低价 VPS 是首年优惠、次年恢复原价。RackNerd 的特价套餐标注的是 lifetime recurring，也就是终身循环价，第二年、第三年续费还是 $21.99。第三方价格数据库在 11 月核验的 49 个套餐里，续费价全部与首购价一致。

所以真正要算的是三年总支出：1 GB 年付三年 $65.97，4 GB 年付三年 $179.97，不会在后面某一年突然翻倍。

价格体系有过变动，1 GB 特惠档曾经卖到 $10.99 一年，现在常规特惠线是 $21.99，涨了近一倍。精选促销里还留着老价位，但那是库存驱动，卖完不补。看到 $10 出头的 1 GB 款还在架上，不用怀疑，直接下单；没有的话，$21.99 就是当前的实际门槛。

年付能用满一年的话，从特价页进：👉 [以 $21.99/年 开通 1 GB 特价套餐](https://my.racknerd.com/cart.php?a=add&pid=952&aff=22782)

## 只写在条款里的六条限制

这几条很少出现在测评文章里，但直接影响你用不用得下去。

**默认非托管。** 服务器环境配置、软件安装、故障排查都得自己来。官方提供 7×24 客服，但没有代管服务。完全没有 Linux 基础的话，买之前得想清楚这一点，或者先拿月付档练手。

**不含备份。** 官方明确声明不对数据完整性负责，建议自行做异地备份。有数据的用途，自己配定时备份任务。

**禁止嵌套虚拟化。** 在 KVM VPS 里再开虚拟机、转卖 VPS、跑需要硬件虚拟化的模拟器，未经书面批准不允许，官方也不保证暴露 VT-x/AMD-V 标志。Docker、LXC/LXD、Kubernetes 这类容器方案不受限制，正常跑容器没问题。

**禁止的活动。** CPU 挖矿、垃圾邮件、暴力破解、外发 DDoS、Traffic Exchange 都在禁止之列，违规会面临警告、暂停或终止。

**拒付有罚金。** 对已经因违规被处罚的服务发起付款争议，会被收取 $125–250 的管理费。这条和退款政策是一套的。

**资源公平使用。** 磁盘 I/O 和 CPU 不能长期满载，需要独占资源持续跑满的场景，官方建议直接上独立服务器。

**退款和换 IP**

官方不提供无理由退款。知识库的原话是：

> 我们不提供退款。但是，我们会保证为您解决所有的问题，直到您 100% 满意我们的服务。

第三方价格数据库核验的 49 个套餐也全部标注无退款保证。每一单都当最终购买来对待，机房和配置在下单前就确认好。

政策不退款，实操里有一条救济路径：新购 72 小时内，可以在后台用 Change IP 按钮免费自助换一次 IP，超过这个窗口每次收 $3。买完发现 IP 不合适，抓紧在这三天内处理。机房故障、机器有实际质量问题时，通过 Billing 或 Support 工单沟通，有机会争取换机房或迁移节点，这属于非承诺性的协商结果。

## 快不快取决于你开到哪台机器

RackNerd 定位是廉价实用型服务器，线路是常规中国大陆 BGP 直连，不是 CN2 GIA 那类高端回国线路。拿它跟线路型高端 VPS 比延迟，本身就不在一个比较维度上。

更值得注意的是节点之间的差异。第三方测评样本显示，Buffalo 节点（Xeon E5-2690 v4）Geekbench 6 单核 910 分，Dallas 节点（Xeon E5-2690 v2）只有 414 分，差了一倍多。同一个套餐，分配到不同宿主机，实际性能可以差出这个量级。

所以付款后的第一件事是跑一遍 YABS，看 CPU 型号和 steal 值。结果不理想，趁 72 小时窗口换 IP 或开工单沟通。这比在购买前反复看别人的跑分有用。

机房选择上，国内访问优先看美西的洛杉矶、圣何塞、西雅图。官方提供 Looking Glass 测试页，下单前自己 ping 和 traceroute，比看评测可靠。另外洛杉矶 DC-02、DC-03，法国斯特拉斯堡，爱尔兰都柏林可以开工单免费申请 IPv6，最多 100 个。

## 按用途选，以及下单前的两件事

用途清楚了，选起来不复杂。

只需要一台试水机、挂代理、跑脚本：1 GB 年付 $21.99。这台机器跑一个轻量代理或一个静态站绰绰有余，装 Docker 也够，但同时开几个容器就会吃紧。

要建站、跑数据库、几个小服务混跑：2 GB 年付 $35.99。2 核加 35 GB SSD 加 5 TB 流量，是这个价位段配置和价格的平衡点。

想用 ctrl 面板的一键应用：先看内存门槛。n8n、Coolify 从 2 GB 起跑得舒服，Ollama、AnythingLLM、LibreChat 要 4 GB 以上，OpenClaw 至少 8 GB。1 GB 档装这些会直接卡在启动阶段。

对 CPU 敏感：Ryzen 7950X 系列 $18.88 起，DDR5 加 NVMe Gen4，是这个价位里少见的配置。

需要 Windows 远程桌面：Windows VPS 2 GB 年付 $60 是入门线。

只想先试几个月：洛杉矶月付 1 GB $17.99/月，按月续，不想要了就停。别在这个模式下长期用，一年下来够买十台年付特价。

关于优惠码，这里要澄清一个流传很广的说法：VPS 特价套餐不需要优惠码。走特价链接下单，价格本身就是优惠后的年付价，多份独立教程的说法一致。看到有文章让你在 VPS 订单里填某个“30% off”的码，基本可以确定是在引导你点他的推广链接，填了也不会再打折。只有独立服务器线存在长期优惠码，省 15%，VPS 订单用不上。

下单前最后确认两件事：结账页的 Location 里你要的机房有货，以及记下付款时间，72 小时是免费换 IP 的窗口期。付款几分钟后开通邮件到手，就能 SSH 进自己的服务器了。

套餐入口在这里：👉 [查看 RackNerd 全部年付特价套餐并下单](https://my.racknerd.com/cart.php?a=add&pid=952&aff=22782)
