<!--ignore:start-->
> ⚠️ 本文适用于 iOS 17、macOS 14、watchOS 10 及以下版本  
> Siri 区分「询问 Siri」和「Siri 建议」两部分  
> 注意鉴别需求与说明  
<!--ignore:end-->

## 询问 Siri (Ask Siri)
> ⚠️「询问 Siri」所使用的`guzzoni.apple.com`，不可以通过 MitM 改写请求。

## Siri 建议 (Siri Suggestions)
> ⚠️  以通过推送安全响应更新  
> 禁止 MitM iOS 15 至 iOS 18「Siri 建议」激活所使用的`api.smoot.apple.com`的网络请求   
> 此模块已停止更新  
> R.I.P🪦(2021.10.16~2024.05.21)  

> ~~从 iOS 17.6 开始~~  
> ~~「Siri 建议」激活所使用的`api.smoot.apple.com`~~  
> ~~不再可以通过 MitM 改写请求~~  
> ~~低于 iOS 17.6 仍可正常使用。~~  

> ~~⚠️最高支持~~  
> * ~~iOS 17.5.1 (21F90)~~
> * ~~iPadOS 17.5.1 (21F90)~~
> * ~~macOS 14.5 RC (23F79)~~
> * ~~watchOS 10.5 RC 2 (21T576)~~

### 简介
  * 保持模块启用,即可强制激活启用「Siri建议/来自APPLE的内容/来自APPLE的建议」

### 使用说明
#### 标准（首次）激活流程
* 如启用本模块后未立刻生效，可按照下列步骤激活「来自APPLE的内容\来自APPLE的建议\Siri建议」:
  1. 启用[`📍定位`](../../GeoServices/wiki/📍-定位)模块（地区不可以设置为`🇨🇳CN`，可辅以`全局代理`确保稳定）
  2. 开启`✈️飞行模式`的同时，保持`Wi-Fi`或`有线网络`连接
    * 未装有SIM卡的iOS/iPadOS/macOS设备，可略过此步骤
  4. 重新冷启动一次`地图`app
    * 后台无`地图`应用时重开`地图`app
  5. 此时应在`Loon`的`仪表`-`最近请求`或`Surge`的`工具`-`最近请求`或`Quantumult X`的`网络活动`中观察到:
     1. `基于网络的地区检测`的`https://gspe1-ssl.ls.apple.com/pep/gcc`链接
     2. 获取`Siri建议`配置下发的`https://api.smoot.apple.com/bag`或`https://api.smoot.apple.cn/bag`链接
  6. 执行一次Spotlight搜索，测试「来自APPLE的内容\来自APPLE的建议\Siri建议」是否正常工作
  7. 关闭`✈️飞行模式`
    * 未装有SIM卡的iOS/iPadOS/macOS设备，可略过此步骤
  8. 关闭[`📍定位`](../../GeoServices/wiki/📍-定位)模块
    * 非必需步骤，取决于是否还需要激活 [📰 News](./%F0%9F%93%B0-%EF%A3%BFNews) 等功能
  9. 正常使用
  * 注:
    * 功能开启和变更，需要等待Siri搜索下一次获取下发配置文件时生效，等待时间1-12小时不等
    * 重启设备必定触发一次Siri配置文件下发检测
      * 注意开启VPN的“开机自启”等相关功能，以便第一时间截取到下发的配置文件链接，如错过链接只能重试
    * 切换国家地区设置、飞行模式全局触发定位监测有概率触发Siri配置下发检测
#### 其他激活/刷新配置文件方式
* 不同地区的服务器提供的功能、搜索结果、建议有所不同，可通过下列手段触发配置文件下发从而刷新分配的服务器
  * macOS上关闭再开启`系统偏好设置`-`聚焦`-`Siri建议`
  * iOS上关闭再开启`设置`-`Siri与搜索`-`来自APPLE的内容`和`来自APPLE的建议`
  * 更改`设置`-`通用`-`语言与地区`-`地区`  
  * 等待约半小时，「Siri建议」会根据`基于网络的地区检测`结果向服务器`*.smoot.apple.com/bag`请求刷新区域设置与功能可用状态
  * 激活过程中修改[`📍定位`](../../GeoServices/wiki/📍-定位)来模拟不同地区的`基于网络的地区检测`结果

### 功能列表
* 在以下位置及功能中可用:
  - [x] 聚焦搜索(Spotlight)
  - [x] 查询(Look Up)
  - [x] Safari浏览器(Safari)
    - [x] 视觉搜索(Visual Look Up)
    - [x] 智能历史记录
  - [x] 地图(Apple Maps)
  - [x] 新闻(Apple News)
  - [ ] 询问Siri(Ask Siri)
    - [x] 无SIM卡设备可被[`📍定位`](../../GeoServices/wiki/📍-定位)模块修改切换至海外版(维基百科)
    - [ ] SIM卡设备会因「MCC / MNC」检测回退至国内版(百度百科)
  - [x] 照片
    - [x] 视觉搜索(Visual Look Up)
  - [x] 电话
  - [x] 家庭
  - [x] 日历
  - [x] 提醒事项
  - [x] 通讯录
  - [x] 信息
  - [x] 邮件
* 启用的功能:
  - [x] 来自APPLE的内容(CONTENT FROM APPLE)
  - [x] 来自APPLE的建议(SUGGESTIONS FROM APPLE)
  - [x] Siri建议(Siri Suggestions)
* 已知可用的信息卡片:
  - [x] 天气 (搜索关键词`城市名 天气`或`天气 城市名`，例如`天气 上海`，不是所有城市都有天气搜索结果)
  - [x] Siri资料(Siri Knowledge)  截图:[macOS](../blob/main/images/screenshot/Siri%20Knowledge%20-%20Spotlight%20-%20macOS.png?raw=true "Siri Knowledge - Spotlight - macOS")
  - [x] Siri建议的网站(Siri Suggested Websites)
  - [x] 维基百科 (macOS端需要Surge启用“增强模式”)
  - [ ] 地图 (当地图为中国区时不显示内容，有知道解决方法或成因的请联系我)
  - [x] 体育  截图:[macOS](../blob/main/images/screenshot/Sports%20-%20Spotlight%20-%20macOS.png?raw=true "Sports - Spotlight - macOS") / [iOS](./ScreenShots/Sports%20-%20Spotlight%20-%20iOS.jpeg?raw=true "Sports - Spotlight - iOS")
  - [x] 股票  截图:[macOS](../blob/main/images/screenshot/Stock%20-%20Spotlight%20-%20macOS.png?raw=true "Stock - Spotlight - macOS")
  - [x] 航班  截图:[macOS](../blob/main/images/screenshot/Flights%20-%20Spotlight%20-%20macOS.png?raw=true "Flights - Spotlight - macOS")
  - [x] App Store\Mac App Store  截图:[macOS](../blob/main/images/screenshot/Mac%20App%20Store%20-%20Spotlight%20-%20macOS.png?raw=true "Mac App Store - Spotlight - macOS") / [iOS](../blob/main/images/screenshot/App%20Store%20-%20Spotlight%20-%20iOS.jpeg?raw=true "App Store - Spotlight - iOS")
  - [x] 电影 & 电视节目
    - [x] tv  截图:[macOS](../blob/main/images/screenshot/tv%20-%20Spotlight%20-%20macOS.png?raw=true "tv - Spotlight - macOS")
    - [x] iTunes
  - [x] 音乐
    - [x] Apple Music  截图:[macOS](../blob/main/images/screenshot/Apple%20Music%20-%20Spotlight%20-%20macOS.png?raw=true "Apple Music - Spotlight - macOS") / [iOS](../blob/main/images/screenshot/Apple%20Music%20-%20Spotlight%20-%20iOS.jpeg?raw=true "Apple Music - Spotlight - iOS")
    - [x] iTunes
  - [x] 新闻
  - [ ] Twitter集成 (官方功能列表中有此功能，有知道解决方法或成因的请联系我)

### 配置方法
  * 方法1: 直接使用
    * 默认开启所有功能，地区设置为`🇸🇬新加坡`，语言自动跟随系统语言。
  * 方法2: 配合`BoxJs`及订阅使用
    * 安装方法及下载链接详见: [🧰 BoxJs](../../BoxJs/wiki)
  * 方法3: 配合`argument`字段使用:
    * 此方法可以将相关脚本及配置固化到Loon、Surge或Stash的配置文件中
    * Loon与Surge可以使用[@baranwang](https://github.com/baranwang)的[Surge模块Argument代理](https://sgmodule-argument-proxy.vercel.app/)直接生成带配置的专属模块
      * [Surge模块Argument代理](https://sgmodule-argument-proxy.vercel.app/)的[使用说明](https://github.com/baranwang/sgmodule-argument-proxy#readme)
    * `argument`内容如下:
```
Switch=true&CountryCode=TW&Domains="web,itunes,app_store,movies,restaurants,maps"&Functions="flightutilities,lookup,mail,messages,news,safari,siri,spotlight,visualintelligence"&Safari_Smart_History=true
```

<!--ignore:start-->
### 安装链接
* Loon:
  * 需要2.1.18(377)及以上版本
  * `插件`内置代理规则
  * iOS 专用：
    * 🆕点击一键安装: [Siri.plugin](https://api.boxjs.app/loon/import?plugin=https://github.com/NSRingo/Siri/releases/latest/download/Siri.plugin " iRingo: ⭕ Siri & Search") 
    * `插件`链接: [Siri.plugin](../releases/latest/download/Siri.plugin " iRingo: ⭕ Siri & Search")
  * macOS 专用：
    * 🆕点击一键安装: [Siri.macOS.plugin](https://api.boxjs.app/loon/import?plugin=https://github.com/NSRingo/Siri/releases/latest/download/Siri.macOS.plugin " iRingo: ⭕ Siri & Spotlight") 
    * `插件`链接: [Siri.macOS.plugin](../releases/latest/download/Siri.macOS.plugin " iRingo: ⭕ Siri & Spotlight")
* Quantumult X:
  * 需要1.0.29(656)及以上版本
  * 不含`规则集`，需要自行添加`规则集`至`设置`-`分流`-`引用`并设置`策略偏好`
  * 🆕点击一键安装: [Siri.snippet](https://api.boxjs.app/quanx/add-resource?remote-resource=%7B%22rewrite%5Fremote%22%3A%5B%22https%3A%2F%2Fgithub%2Ecom%2FNSRingo%2FSiri%2Freleases%2Flatest%2Fdownload%2FSiri%2Esnippet%2Ctag%3D%EF%A3%BF%20iRingo%3A%20%E2%AD%95%20Siri%20%26%20Search%22%5D%7D " iRingo: ⭕ Siri & Search")
  * `重写`链接: [Siri.snippet](../releases/latest/download/Siri.snippet " iRingo: ⭕ Siri & Search")
    * macOS用`规则集`:[LookUp.Wikipedia.list](../releases/latest/download/LookUp.Wikipedia.list "Look Up - Wikipedia")
    * 此域名集只作用于macOS的`词典`和维基百科搜索集成，iOS/iPadOS不需要此域名集。
* Surge:
  * iOS 专用：
      * 需要5.9.0及以上版本
      * 🆕点击一键安装: [Siri.sgmodule](https://api.boxjs.app/surge/install-module?url=https://github.com/NSRingo/Siri/releases/latest/download/Siri.sgmodule " iRingo: ⭕ Siri & Search")
      * `模块`链接: [Siri.sgmodule](../releases/latest/download/Siri.sgmodule " iRingo: ⭕ Siri & Search")
  * macOS 专用：
      * 需要5.5.0(2589)及以上版本
      * 可通过`模块`的`编辑参数…`功能自定义内置`策略组`名称
      * 默认`策略组`名为`🌑Proxy`
      * 内置 macOS 用`域名集`:[LookUp.Wikipedia.list](../releases/latest/download/LookUp.Wikipedia.list "Look Up - Wikipedia")
        * 此`域名集`只作用于macOS的`词典`的维基百科与`查询`的维基百科搜索集成
      * 需要开启Surge的`增强模式`
      * 🆕点击一键安装: [Siri.macOS.sgmodule](https://api.boxjs.app/surge/install-module?url=https://github.com/NSRingo/Siri/releases/latest/download/Siri.macOS.sgmodule " iRingo: ⭕ Siri & Spotlight")
      * `模块`链接:[Siri.macOS.sgmodule](../releases/latest/download/Siri.macOS.sgmodule " iRingo: ⭕ Siri & Spotlight")
* Stash:
  * iOS 专用：
    * 需要1.6.2(309)及以上版本
    * 🆕点击一键安装: [Siri.stoverride](https://link.stash.ws/install-override/github.com/NSRingo/Siri/releases/latest/download/Siri.stoverride " iRingo: ⭕ Siri & Search")
    * `覆写`链接: [Siri.stoverride](../releases/latest/download/Siri.stoverride " iRingo: ⭕ Siri & Search")
  * macOS 专用：
    * `覆写`内置代理规则
    * 🆕点击一键安装: [Siri.macOS.stoverride](https://link.stash.ws/install-override/github.com/NSRingo/Siri/releases/latest/download/Siri.macOS.stoverride " iRingo: ⭕ Siri & Spotlight")
    * `覆写`链接: [Siri.macOS.stoverride](../releases/latest/download/Siri.macOS.stoverride " iRingo: ⭕ Siri & Spotlight")
* Shadowrocket:
  * 🆕点击一键安装(Shadowrocket): [Siri.srmodule](https://api.boxjs.app/shadowrocket/install?module=https://github.com/NSRingo/Siri/releases/latest/download/Siri.srmodule " iRingo: ⭕ Siri & Search")
  * `模块`链接: [Siri.srmodule](../releases/latest/download/Siri.srmodule " iRingo: ⭕ Siri & Search")
<!--ignore:end-->

### 更新日志
* v3.1.0
  * 优化与修复
    1. 移除 NanoCat-Me 的 URL polyfill, 改为 Web API 的 URL 
* v3.0.0
  * 优化与修复
    1. 重构代码
    2. 修复bug
* v2.1.5
  * 优化与修复
    1. 更新环境设置(setENV)功能，增加配置文件和缓存读取方法
    2. 修复argument配置方法
    3. 更新数据库(DataBase)格式
    4. 更新脚本结束($done)方式
* v2.1.2
  * 优化与修复
    1. 修复「国家或地区代码」的“自动”选项在某些地区设置下不生效的问题
* v2.1.1
  * 优化与修复
    1. 增加兼容方案，Quantumult X商店版现在可以使用
* v2.1.0
  * 优化与修复
    1. 更新环境设置(setENV)功能
    2. 修复Surge的argument配置方法
* v2.0.0
  * 更新功能
    1. 新增BoxJs面板支持，可以精确控制Siri功能
    2. 增加开启Safari智能历史记录功能
    3. 增加开启 [视觉搜索](https://support.apple.com/zh-cn/guide/iphone/iph37fdd714b/ios)(看图查询) 功能([效果预览1](https://t.me/GetSomeFriesChannel/65), [效果预览2](https://t.me/GetSomeFriesChannel/96))
    4. 其他新增设置项，详见BoxJs设置面板
    5. 兼容系统设置中的自定义地区设置(自定义货币，计量单位等）
  * 优化与修复
    1. 同步来自🍿️ [DualSubs](https://t.me/GetSomeFriesChannel/61) 的代码结构和逻辑
