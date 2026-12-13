# 搬瓦工VPS：搬瓦工服务器套餐、机房、线路怎么选（附实测数据）

**搬瓦工VPS 按最看重的一点选：线路优先选 CN2 GIA-E，延迟优先选香港或东京，价格优先选 KVM PROMO。** 访客在大陆、晚上用得多，线路最要紧。 CN2 GIA-E 的 [40G 档 $89.99/季](https://www.bwg-cn88.com/9.html?f=gh-vps)，每月 2000 GB 流量；香港、东京云服务器实测约 40 毫秒；KVM PROMO 的 40G 档 $52.99/半年。下面有在售套餐表、10 个机房的实测延迟，和一份每周核对的套餐库存数据。

**目录**：[**在售套餐和价格**](#搬瓦工vps-在售套餐和价格) · [搬瓦工是什么](#搬瓦工是什么) · [套餐数据](#套餐和库存数据怎么查) · [有哪些系列](#搬瓦工服务器有哪些系列) · [机房实测](#机房怎么选10-个机房的实测延迟) · [线路](#线路怎么选普通线路和-cn2-gia) · [配置](#配置怎么选) · [购买和付款](#怎么购买和付款) · [常见问题](#常见问题)

## 搬瓦工VPS 在售套餐和价格

> [!TIP]
> **拿不准就选线路优先的 40G CN2 GIA-E：CN2 GIA 线路，晚高峰也稳，多个机房能免费换。** 价格优先选 40G KVM PROMO（年付 $99.99）；延迟优先选 40G 香港 CN2 GIA（离大陆最近）。

<!-- 推荐套餐三张卡：由 businesses/bwg/github/cards.py 生成，改内容改 cards.json -->
<table>
<thead>
<tr><th width="400" align="center">价格优先</th><th width="400" align="center">⭐ 线路优先 · 推荐</th><th width="400" align="center">延迟优先</th></tr>
</thead>
<tbody>
<tr><td align="center">40G KVM PROMO</td><td align="center"><b>40G CN2 GIA-E</b></td><td align="center">40G 香港 CN2 GIA</td></tr>
<tr><td align="center">$52.99&nbsp;/&nbsp;半年</td><td align="center"><b>$89.99&nbsp;/&nbsp;季</b></td><td align="center">$89.99&nbsp;/&nbsp;月</td></tr>
<tr><td align="center">2 GB 内存 · 40 GB 硬盘</td><td align="center"><b>2 GB 内存 · 40 GB 硬盘</b></td><td align="center">2 GB 内存 · 40 GB 硬盘</td></tr>
<tr><td align="center">普通线路 · 2 TB/月</td><td align="center"><b>CN2 GIA 线路 · 2000 GB/月</b></td><td align="center">CN2 GIA 线路 · 500 GB/月</td></tr>
<tr><td align="center">年付 $99.99，月均 8.3 美元</td><td align="center"><b>晚高峰也稳，可免费换机房</b></td><td align="center">香港机房，离大陆最近</td></tr>
<tr><td align="center"><a href="https://www.bwg-cn88.com/24.html?f=gh-vps">查看购买页</a></td><td align="center"><b><a href="https://www.bwg-cn88.com/9.html?f=gh-vps">👉 查看购买页</a></b></td><td align="center"><a href="https://www.bwg-cn88.com/19.html?f=gh-vps">查看购买页</a></td></tr>
</tbody>
</table>

价格和库存以购买页为准。买小了不用重买，后台能自己升级，只补差价。三款都不合适，看[全部在售方案](https://www.bwg-cn88.com/all.html?f=gh-vps)。

## 搬瓦工是什么

**搬瓦工是 BandwagonHost 的中文叫法，加拿大 IT7 Networks 公司旗下的 VPS 品牌，卖的是 KVM 架构、有 root 权限的 Linux 服务器。** 买之前知道这四点就够了：

- **在售 8 个系列、51 个档位**，从 2 GB 内存到 64 GB 内存都有。
- **每台都带 KiwiVM 面板**：重装系统、快照备份、换机房，都在网页上点，不用敲命令。
- **能用支付宝付款**，也支持银联、PayPal 和信用卡。
- **新订单 30 天内可以申请退款**，条件见[常见问题](#搬瓦工服务器能退款吗)。

<img src="images/pick-in-3-steps.svg" alt="选搬瓦工VPS的三步：先定线路，再定机房，最后定配置" width="100%">

*图：选搬瓦工VPS 的三步。先看访客在哪、什么时候用，定线路；再看延迟，定机房；最后看要跑什么，定配置。*

## 套餐和库存数据怎么查

**每个套餐的配置、四种付款周期的价格和库存，都整理在仓库的表格里，每周核对一次。** 搬瓦工的套餐多、库存常变，直接筛表比一页页翻购买页快：

**[bandwagonhost-plans-data](https://github.com/bandwagonhost-vps-guide/bandwagonhost-plans-data)**：`plans.csv` 和 `plans.json` 两种格式，67 个套餐，可以直接筛选、排序。

比如看所有在售的 40G 档，按年付价格从低到高排：

```bash
git clone https://github.com/bandwagonhost-vps-guide/bandwagonhost-plans-data.git
cd bandwagonhost-plans-data
awk -F, '$5=="在售" && $2 ~ /^40G/ {print $14, $2, $9}' OFS='  ' plans.csv | sort -t'$' -k2 -n
```

```text
$99.99  40G KVM PROMO  2 TB
$299.99  40G CN2 GIA-E  2000 GB
$299.99  40G 迪拜  1000 GB
$399.99  40G ECOMMERCE SLA  2000 GB
$499.99  40G 大阪 CN2 GIA  500 GB
$499.99  40G 新加坡 CN2 GIA  500 GB
$899.99  40G 东京 CN2 GIA  500 GB
$899.99  40G 香港 CN2 GIA  500 GB
```

三列是年付价格、套餐名、每月流量。同样是 2 GB 内存、40 GB 硬盘，年付从 $99.99 到 $899.99，差的就是线路和机房。

## 搬瓦工服务器有哪些系列

**搬瓦工服务器分 8 个系列，区别在机房和线路；先定系列，再按硬盘大小挑档位（40G、80G、160G……）。**

<table>
<thead>
<tr><th width="130" align="left">系列</th><th width="190" align="center">机房</th><th width="126" align="center">入门档价格</th><th width="500" align="left">特点</th></tr>
</thead>
<tbody>
<tr><td align="left">KVM PROMO</td><td align="center">洛杉矶等多个机房</td><td align="center">$52.99 / 半年</td><td align="left">普通线路，价格最低，流量 2 TB 起</td></tr>
<tr><td align="left">CN2 GIA-E</td><td align="center">洛杉矶 DC6、DC9 等</td><td align="center">$89.99 / 季</td><td align="left">CN2 GIA 线路，流量 2000 GB 起，可免费换机房</td></tr>
<tr><td align="left">香港 CN2 GIA</td><td align="center">香港</td><td align="center">$89.99 / 月</td><td align="left">CN2 GIA 线路，离大陆最近</td></tr>
<tr><td align="left">东京 CN2 GIA</td><td align="center">东京</td><td align="center">$89.99 / 月</td><td align="left">CN2 GIA 线路，日本方向</td></tr>
<tr><td align="left">大阪 CN2 GIA</td><td align="center">大阪</td><td align="center">$49.99 / 月</td><td align="left">CN2 GIA 线路，亚洲机房里价格低的一档</td></tr>
<tr><td align="left">新加坡 CN2 GIA</td><td align="center">新加坡</td><td align="center">$49.99 / 月</td><td align="left">CN2 GIA 线路，东南亚方向</td></tr>
<tr><td align="left">ECOMMERCE SLA</td><td align="center">洛杉矶</td><td align="center">$116.99 / 季</td><td align="left">独享 AMD 核心、NVMe 硬盘，每两周可免费换一次 IP</td></tr>
<tr><td align="left">迪拜</td><td align="center">迪拜</td><td align="center">$32.99 / 月</td><td align="left">机房在阿联酋，中东方向</td></tr>
</tbody>
</table>

以前卖过的 CN2 GT 系列已经下架。

## 机房怎么选：10 个机房的实测延迟

**香港、东京到大陆约 40 毫秒，洛杉矶约 140 毫秒；除弗里蒙特丢包 15% 外都没有丢包。** 这是 2026 年在云服务器上对每个机房的公开测试地址各 ping 6 次（有丢包的加测 20 次）的结果：

<img src="images/latency-10dc.svg" alt="云服务器实测到搬瓦工 10 个机房的平均延迟，香港、东京 37 毫秒最低，温哥华 CABC1 186 毫秒最高" width="100%">

*图：云服务器实测到 10 个机房的平均延迟（毫秒）。数字和下面的表一样。*

<table>
<thead>
<tr><th width="191" align="center">机房</th><th width="328" align="center">位置</th><th width="269" align="center">平均延迟</th><th width="162" align="center">丢包</th></tr>
</thead>
<tbody>
<tr><td align="center">HK3</td><td align="center">香港</td><td align="center">37 ms</td><td align="center">0%</td></tr>
<tr><td align="center">JPTY1</td><td align="center">东京</td><td align="center">37 ms</td><td align="center">0%</td></tr>
<tr><td align="center">DC39</td><td align="center">东京</td><td align="center">40 ms</td><td align="center">0%</td></tr>
<tr><td align="center">DC6</td><td align="center">洛杉矶</td><td align="center">138 ms</td><td align="center">0%</td></tr>
<tr><td align="center">DC1</td><td align="center">洛杉矶</td><td align="center">138 ms</td><td align="center">0%</td></tr>
<tr><td align="center">DC5</td><td align="center">洛杉矶</td><td align="center">141 ms</td><td align="center">0%</td></tr>
<tr><td align="center">FMT</td><td align="center">弗里蒙特</td><td align="center">144 ms</td><td align="center">15%</td></tr>
<tr><td align="center">EUNL1</td><td align="center">阿姆斯特丹</td><td align="center">146 ms</td><td align="center">0%</td></tr>
<tr><td align="center">CABC6</td><td align="center">温哥华</td><td align="center">158 ms</td><td align="center">0%</td></tr>
<tr><td align="center">CABC1</td><td align="center">温哥华</td><td align="center">186 ms</td><td align="center">0%</td></tr>
</tbody>
</table>

怎么用这张表：

- **远程操作要跟手**（打字不想有迟滞感），选香港、东京。
- **建站、跑程序**，洛杉矶的 140 毫秒够用，价格比香港、东京低得多。
- **想看自己网络的数字**：测试地址在数据仓库的 `latency.csv` 里，在自己电脑上运行 `ping -c 20 测试地址`，晚上 8 点到 11 点再测一次。

买了以后不满意，可以在 KiwiVM 面板里免费换到同一套餐支持的其他机房，换完 IP 会变。

## 线路怎么选：普通线路和 CN2 GIA

**线路决定晚高峰卡不卡：访客在大陆、晚上用得多选 CN2 GIA，只在白天用或访客不在大陆，普通线路就够。** 搬瓦工的线路主要分三类：

<table>
<thead>
<tr><th width="199" align="left">线路</th><th width="302" align="center">对应系列</th><th width="491" align="left">适合谁</th></tr>
</thead>
<tbody>
<tr><td align="left">普通线路</td><td align="center">KVM PROMO</td><td align="left">预算有限、练手、对晚高峰不敏感</td></tr>
<tr><td align="left">CN2 GIA（美国）</td><td align="center">CN2 GIA-E</td><td align="left">访客在大陆、要晚高峰稳定，又想要大流量</td></tr>
<tr><td align="left">CN2 GIA（亚洲）</td><td align="center">香港、东京、大阪、新加坡</td><td align="left">要最低延迟，能接受流量少、价格高</td></tr>
</tbody>
</table>

CN2 GIA 是中国电信的精品线路，白天和普通线路差别不大，差别在晚上 8 点到 11 点：普通线路这时候容易丢包、延迟忽高忽低，CN2 GIA 稳得多。所以只在白天用、或者访客不在大陆，普通线路就够了。

## 配置怎么选

**先买够用的最小档，不够再升，升级只补差价。** 同一个系列里档位越大，内存、硬盘、流量一起加：

<table>
<thead>
<tr><th width="158" align="center">档位</th><th width="239" align="center">内存 / 硬盘</th><th width="586" align="left">适合</th></tr>
</thead>
<tbody>
<tr><td align="center">40G</td><td align="center">2 GB / 40 GB</td><td align="left">练 Linux，放一个访问量不大的网站</td></tr>
<tr><td align="center">80G</td><td align="center">4 GB / 80 GB</td><td align="left">几个网站加数据库，或者用 Docker 跑几个服务</td></tr>
<tr><td align="center">160G 及以上</td><td align="center">8 GB / 160 GB 起</td><td align="left">内存占用大的程序，访问量大的网站</td></tr>
</tbody>
</table>

流量差得比较多：40G 这一档，亚洲四个机房每月 500 GB，洛杉矶 CN2 GIA-E 是 2000 GB，KVM PROMO 是 2 TB。要放下载、视频这类大流量内容，选洛杉矶的两个系列。

## 怎么购买和付款

**下单四步，支付宝、银联、PayPal、信用卡都能付。**

1. 在[在售套餐表](#搬瓦工vps-在售套餐和价格)里点“查看购买页”，选付款周期；有的套餐还能选机房。
2. 点 Add to Cart，再点 Checkout，填邮箱和账单信息注册账户。
3. 付款方式选支付宝、银联、PayPal 或信用卡。
4. 付款后进客户区的 Services，打开 KiwiVM 面板，设好 root 密码，就能用 SSH 登录了。

每一步的截图见 [搬瓦工购买教程](https://www.bwhguide.com/buy/)。

## 常见问题

### 搬瓦工VPS 选哪个套餐？

**看最看重哪一点：线路优先选 40G CN2 GIA-E，延迟优先选香港或东京，价格优先选 40G KVM PROMO。** 访客在大陆、晚上用得多，线路最要紧；预算有限又想要亚洲机房，选大阪。8 个系列的入门价见[系列表](#搬瓦工服务器有哪些系列)。

### 搬瓦工服务器能退款吗？

**能，新订单下单 30 天内可以申请退款。** 要同时满足官方服务条款里的几个条件，比如账户没有欠费、没有发起过支付争议；续费的订单不能退。

> [!WARNING]
> 退款会取消账户下的全部服务，不只是想退的那一台。账户里还有别的服务器在用，先想清楚再申请。

### 买了以后能换机房、升级套餐吗？

**都能，都是自己在后台操作。** 换机房在 KiwiVM 面板里操作，免费，换完 IP 会变。升级套餐在客户区自己操作，不用发工单，没用完的时间会折成钱抵掉，只补差价。

### 20G 的入门套餐还能买到吗？

**现在买不到。** KVM PROMO、CN2 GIA-E、ECOMMERCE SLA、迪拜四个系列的 20G 档都是缺货状态。数据仓库每周核对库存，补货了 `plans.csv` 里的状态会变成“在售”。

### 搬瓦工VPS 能用来建站吗？

**能。** 每台都有独立 IP 和 root 权限，可以装宝塔面板、Docker，或者直接配 Nginx。从登录到建站的步骤见 [搬瓦工教程目录](https://www.bwhguide.com/tutorials/)。

[回到在售套餐和价格](#搬瓦工vps-在售套餐和价格)
