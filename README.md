# React Native 移动端支付方案调研

- 生成日期：2026-12-18（所有外部数据核对日期见文末「参考来源」，费率与平台政策以签约/发布时官方页面为准）
- 适用场景：React Native / Expo 移动端 App 收款（中国大陆为主，兼顾出海）
- 结论用途：技术选型 + 落地排期 + 面试/简历可引用的知识点

---

## 0. 一句话结论

**中国大陆 App：iOS 卖数字内容走 IAP，Android 走微信支付 + 支付宝；卖实体商品/真实服务的 iOS 端必须用 IAP 之外的方式（Apple 3.1.3(e) 是「必须」，不是「可以」）。**

---

## 1. 决定一切的第一个分叉：卖什么

| 你卖的东西 | iOS 允许用什么 | Android（国内） | Android（出海，有 Play） |
| --- | --- | --- | --- |
| 数字内容 / 订阅 / 会员 / 课程 / 虚拟货币 | 必须 IAP（Guideline 3.1.1） | 无 Google Play 结算 → 实际用微信/支付宝 | 必须 Play Billing（或按新计费选择计划走替代计费） |
| 实体商品、线下服务、打车/外卖/预订 | 必须用 IAP 之外的方式（3.1.3(e)：「must use purchase methods other than in-app purchase」，如 Apple Pay、传统卡输入、微信/支付宝） | 微信/支付宝 | 自有支付或 Play Billing 均可 |
| 一对一实时服务（家教、问诊、看房、健身私教） | 可用 IAP 之外（3.1.3(d)） | 微信/支付宝 | 视场景 |

关键陷阱：**「一対多」的实时服务（直播打赏、在线大班课）必须走 IAP**。3.1.3(d) 只放行 person-to-person（一对一）。这条边界是 iOS 被拒的高发区。

---

## 2. 方案对比（按国内落地优先级排序）

| # | 方案 | 适用 | 抽成 / 费率 | RN 侧接入方式 | 主要风险 |
| --- | --- | --- | --- | --- | --- |
| 1 | 微信 App 支付 | 国内 Android + iOS 实体商品/服务 | 0.6%（常规类目）～1%（虚拟类目）；0.2% 优惠费率明确**不适用** APP 支付与 H5 | `react-native-wechat-lib`（1.1.27）或自写 NativeModule 包 OpenSDK 6.8.x | 商户资质审核 7 个工作日；开放平台「应用签名」不一致导致静默失败 |
| 2 | 支付宝 App 支付 | 国内 Android + iOS | 0.6%（一般行业）～1.0%（游戏等特殊行业）；退款不退服务费；提现 0.1% | 官方 SDK + 自写 NativeModule（Android `PayTask.payV2`，iOS AlipaySDK 15.8.42） | **App 支付没有沙箱**；社区封装包陈旧 |
| 3 | IAP（RevenueCat） | iOS/Android 数字内容与订阅 | Apple/Play 抽成（见 §8） | `react-native-purchases@12.3.1` | 多一层供应商费用与依赖；国内 Android 用不上 Play 结算 |
| 4 | IAP（直连） | 同上，但要省成本/掌控收据 | 同上 | `react-native-iap@17.6.3`（Nitro Modules，需 RN 0.79+）/ `expo-iap@6.7.4` | 订阅生命周期、退款、跨端权益同步全自己实现 |
| 5 | Stripe / Apple Pay / Google Pay | 出海、卡支付 | Stripe 卡费率（约 2.9%+固定费，按地区） | `@stripe/stripe-react-native@0.88.0` | 国内收款主体与结算账户复杂；不适用于国内 iOS 数字内容 |
| 6 | 聚合支付 / 服务商代接入 | 想一次接多渠道、要发票与对账工具 | 0.6% + 服务商溢价/技术服务费 | 通常走 H5/收银台跳转或服务商 SDK | 资金链路经过第三方，密钥与数据不自主；需核验服务商资质 |

补充：国内 Android 也常见 **银联云闪付、运营商计费、花呗分期（支付宝口径 0.8% 每期起，商户承担）** 作为补充渠道，一般作为二期接入，不作为 MVP 主路径。

---

## 3. 标准架构（两端通用，唯一正确形态）

```mermaid
sequenceDiagram
    participant U as 用户
    participant RN as RN 客户端
    participant BE as 自有后端
    participant CH as 渠道(微信/支付宝/Apple/Play)

    U->>RN: 点击下单
    RN->>BE: POST /orders (商品、金额、幂等键)
    BE->>CH: 统一下单 / alipay.trade.app.pay / 创建 IAP 订单
    CH-->>BE: prepay_id / orderInfo / 订单号
    BE-->>RN: 支付参数(签名后的) + 自有订单号
    RN->>CH: 调起收银台/SDK
    CH-->>RN: 客户端结果回调(仅用于 UI)
    CH->>BE: 异步通知 / Server Notification
    BE->>BE: 验签 → 核对金额与主体 → 幂等落库 → 发货
    BE-->>RN: 客户端轮询或推送最终状态
    Note over RN,BE: 客户端回调永不等于支付成功
```

五条不变式：

1. 私钥与签名算法只存在于服务端。
2. 客户端回调只用于跳转与 UI 提示，不写「已支付」。
3. 定案依据只有：渠道异步通知验签通过，或服务端主动查单成功。
4. 每个订单一个状态机（`pending → paid → shipped → refunded/closed`），状态迁移只由服务端事件驱动。
5. 所有金额用最小货币单位（分）或十进制定点数存储，禁止浮点。

---

## 4. 后端实现要点

### 4.1 微信 App 支付（V3）

1. 服务端调 `POST /v3/pay/transactions/app`，落库 `out_trade_no`，拿 `prepay_id`
2. 生成客户端调起参数并二次签名：签名串为 `appId\ntimeStamp\nnonceStr\nprepay_id\n`，算法 `RSA-SHA256`（商户私钥），输出 Base64
3. 返回给客户端的字段名必须**全小写**：`appid`、`partnerid`、`prepayid`、`package`（固定 `Sign=WXPay`）、`noncestr`、`timestamp`、`sign`。大小写错位报「支付签名验证失败」
4. 通知处理：`POST /v3/pay/transactions/notify` 回调，`AES-256-GCM` 解密资源，用微信平台证书/微信支付公钥验签 `Wechatpay-Signature`，核对 `mchid`、`appid`、`amount.total`、`trade_state=SUCCESS`
5. 幂等：以 `transaction_id` 建唯一索引；重复通知直接返回 200 且不重复发货
6. 补偿：定时任务对 `pending` 超过 N 分钟的订单调用「查询订单」接口，用查询结果定案（微信通知本身可能丢）

### 4.2 支付宝 App 支付

1. 服务端 `alipay.trade.app.pay`，`biz_content` 含 `out_trade_no`、`total_amount`、`subject`、`product_code=QUANTIFY`（视签约）、`timeout_express`
2. 用应用私钥 `RSA2` 签名，生成完整 `orderInfo` 字符串交给客户端（**签名必须在服务端生成**）
3. 通知 `alipay.trade.notify`：剔除 `sign`、`sign_type` 与空值后按字典序拼接，用**支付宝公钥**验签；再核对 `app_id`、`seller_id`、`total_amount`、`trade_status ∈ {TRADE_SUCCESS, TRADE_FINISHED}`
4. 通知必须返回纯文本 `success`，否则渠道会重发（重发有间隔与次数，处理逻辑必须可重入）
5. 补偿：`alipay.trade.query` 主动查单；`10000` + `sub_code=isv` 类错误要区分「业务错误」与「等待支付」

### 4.3 IAP 服务端校验

| 平台 | 校验方式 | 关键事件流 |
| --- | --- | --- |
| App Store | App Store Server API（`/inApp/purchase/{transactionId}`，返回 JWS 签名交易）+ 通知 V2 的 `signedPayload` 验 JWS（Apple 根证书链） | `SUBSCRIBED`、`DID_RENEW`、`DID_FAIL_TO_RENEW`、`EXPIRED`、`REFUND`、`REVOKE` |
| Google Play | Play Developer API `products.get` / `subscriptionsv2.get`，`purchaseState=1(PURCHASED)`、`acknowledged=true` | Real-Time Developer Notifications（Pub/Sub pull 通知） |

必做：把 `transactionId` / `purchaseToken` 存唯一键；**不 ack 等于可被再次领取**；退款/撤销事件必须回收权益。

---

## 5. Android 端配置清单

### 5.1 微信支付（缺一个就静默失败）

1. 回调 Activity 路径固定：`<applicationId>.wxapi.WXPayEntryActivity`（登录/分享用 `WXEntryActivity`），`android:exported="true"`，`launchMode="singleTask"`。包名差一层 → 微信能拉起但回不来
2. AndroidManifest 包可见性（targetSdk ≥ 30 必须）：

```xml
<queries>
    <package android:name="com.tencent.mm" />
    <package android:name="com.eg.android.AlipayGphone" />
</queries>
```
缺失症状：`isWXAppInstalled()` 返回 `false`、`sendReq` 返回 `true` 但微信不启动、无任何报错。

3. 开放平台「应用签名」= 打包 APK 签名证书的 MD5（去冒号、转小写），必须与 `applicationId` 同步一致；debug 与 release keystore 不同 → `errcode=-6` 签名验证失败。改配置后需卸载重装或清除微信数据
4. Gradle：`api 'com.tencent.mm.opensdk:wechat-sdk-android:6.8.x'`
5. 混淆：不要混淆微信 SDK，按实际包名加 keep 规则（OpenSDK 6.x 包名为 `com.tencent.mm.opensdk.**`）
6. 多 flavor / `applicationIdSuffix` 时，`wxapi` 包与开放平台登记必须逐个对应

取签名 MD5 的命令（首次 `assembleDebug` 才会生成 `~/.android/debug.keystore`）：

```bash
cd android && ./gradlew assembleDebug && ./gradlew signingReport
# 或直接从证书算 MD5
keytool -exportcert -keystore ~/.android/debug.keystore -alias androiddebugkey \
  -storepass android -rfc > /tmp/debug.pem
openssl x509 -in /tmp/debug.pem -noout -fingerprint -md5
```

### 5.2 支付宝

1. Gradle：`api 'com.alipay.sdk:alipaysdk-android:+@aar'`
2. `new PayTask(activity).payV2(orderInfo, true)` **必须在子线程**调用（否则 ANR 或抛错）
3. 返回状态码：`9000` 成功、`8000` 支付中/结果未知、`6001` 用户取消、`4000` 失败、`5004` 需主动查询、`6002` 网络错误。**`9000` 不作为最终成功依据**
4. 未装支付宝时的降级：走 H5 支付或提示安装（需要 `<queries>` 才能检测）

### 5.3 RN 工程侧

1. New Architecture（RN 0.79+ 默认开启）下，老的 `ReactContextBaseJavaModule` 走兼容层；微信这类深耦合原生 SDK 建议自写模块或使用 Nitro Modules，减少兼容层不确定性
2. Expo：`npx expo prebuild` + Development Build；Expo Go 无法调起微信/支付宝
3. 低内存国产 ROM：支付返回后进程可能被杀，App 冷启动 → 不能依赖本地状态判断支付结果，必须由服务端查单给出状态

---

## 6. iOS 端配置清单

1. 微信：`Info.plist` 配 `CFBundleURLTypes` 里的 `wx<AppID>`；`LSApplicationQueriesSchemes` 加 `weixin`、`weixinULAPI`；开放平台必须填 **Universal Link**（否则支付完成跳不回 App，这是 iOS 侧头号问题）
2. 支付宝：AlipaySDK 当前 15.8.42；`CFBundleURLTypes` 配 `alipay` scheme；`-ObjC`、`-all_load` 链接标志；SDK 的 `.framework` 不能拷进静态库工程
3. 支付宝 App 支付**无沙箱**：需先签约上线，用一分钱真实商品调试（审核约 1 天）
4. IAP：StoreKit 2（`Product.purchase()`）；**必须调用 `finishTransaction`**，否则收银台反复弹或掉单；沙盒账号用于订阅测试（订阅续订周期被压缩）
5. 上架区域规则（见 §8）决定能否在 App 内展示外部支付入口

---

## 7. RN 库版本现状与选型（2026-12-18 实测 `npm view`）

| 包 | 最新版 | 判断 |
| --- | --- | --- |
| `react-native-wechat-lib` | 1.1.27 | 稳定分支，封装的 Android OpenSDK 较旧（1.1.x 路线 5.5.6）；生产首选 |
| `react-native-wechat` | 1.9.12 | 长期停滞，不建议新项目使用 |
| `react-native-wechat-lib` 3.0.x | 3.0.x | README 自标开发阶段（RN 70 + Android SDK 6.8.20 路线），issue #258 反映 RN 0.72+ Android 构建不顺；仅在有原生能力兜底时尝试 |
| `expo-react-native-wechat-v2` | 2.0.1 | Expo 专用分支，需 prebuild |
| `@stripe/stripe-react-native` | 0.88.0 | 出海卡支付主流 |
| `react-native-iap` | 17.6.3 | v15+ 基于 Nitro Modules，要求 RN 0.79+ |
| `expo-iap` | 6.7.4 | Expo 托管项目直接可用 |
| `react-native-purchases` | 12.3.1 | RevenueCat 官方 SDK，替你处理收据校验与权益同步 |
| `react-native-yunpeng-alipay` | 陈旧 | 不建议；支付宝侧更常见的做法是自写 NativeModule 包官方 SDK |

选型建议（按你现有 React + TypeScript + Node/NestJS 背景排序）：

1. 国内实体商品：**自写一个薄原生层（Android PayTask / iOS AlipaySDK + OpenSDK）+ NestJS 后端下单与验签**，可控性最高，且不依赖陈旧社区包
2. 数字内容/订阅出海：**RevenueCat 起步**，把收据校验和订阅状态机外包，验证商业模型后再评估直连以省成本
3. 出海卡支付：Stripe +（Apple Pay / Google Pay 走 Stripe 集成），不要自己拼表单

---

## 8. 平台抽成与合规（2026 年口径）

### 8.1 Apple

| 场景 | 佣金 |
| --- | --- |
| 付费 App 与 IAP（标准） | 30% |
| 符合 Small Business Program / Mini Apps Partner / Video Partner / News Partner（年收入 ≤ 100 万美元） | 15% |
| 自动续订订阅 | 第一年 30%，用户续费满一年后 15%；Small Business 成员全程 15% |
| EU / 日本 / 巴西：外部购买链接（out-of-app offer） | 15%，符合上述计划或续费满一年的订阅降至 10%；只对点击链接后 **7 天内**成交计费 |
| EU：App 内替代支付处理 | 20%（减费率 10%） |
| 日本：数字商品含替代支付 | 21%（减费率 10%），另有仅在 Apple IAP 处理时收取的 5% 支付处理费 |
| 美国商店：App 内外部链接 | 不需要 entitlement（自 2025-05-01，因美国法院裁定）；Apple 页面未公布佣金，2026-08-13 有报道 Apple 请求法院批准 15%/10%/5% 费率，最高法院听证报道为 2027-01-11 |

外部链接技术要求：`StoreKit External Purchases or Offers Entitlement`，entitlement key `com.apple.developer.storekit.custom-purchase-link.allowed-regions`（数组，填 ISO 3166-1 alpha-2 国家码），最低系统 iOS 26.2 / iPadOS 26.2（EU、日本）、iOS 26.5（巴西）；EU、日本还要求**同屏同时展示 Apple IAP**，EU 侧选定组合后须跨所有 EU 商店保持 12 个月，并通过 External Purchase Server API 每月 15 日内上报交易。

### 8.2 Google Play（2026-06-30 起美国/英国/EEA 生效的新结构）

| 类型 | 服务费 | 用 Play 结算额外计费费 | 合计 |
| --- | --- | --- | --- |
| 自动续订订阅 | 10%（所有收入档） | +5% | 15% |
| 年收入前 100 万美元（其他交易） | 10% | +5% | 15% |
| 新安装用户，非周期性交易 | 20% | +5% | 25% |
| 现有安装用户，非周期性交易 | 25%（参与计划 20%） | +5% | 30%（计划 25%） |
| 走替代计费或外部网页链接 | 同上服务费，不收 5% 计费费 | 0% | 服务费 + 你自己的收单成本 |

时间表：2026-06-30 EEA/英国/美国；2026-09-30 澳大利亚、日本；2026-12-31 韩国、土耳其、南非；2027-09-30 其他地区。

结论：订阅类「迁出 Play 结算」省的只是 5%，还要跟自家收单成本对比；低价月订阅通常不划算，高价年订阅才可能划算。

### 8.3 国内 Android 上架资质（比写代码更慢）

1. **APP 备案（工信部）：所有上架必备**，华为、小米均校验包名/应用名/主体一致性；备案走服务器接入商（阿里云、腾讯云、华为云等），实测周期常为 1～2 周
2. **软著**：小米要求《计算机软件著作权登记证书》/《APP 电子版权证书》/《软件著作权认证证书》三选一，**上架必备**；华为对普通 App 标注为「非必选」，游戏必须
3. 名称一致性：应用名、软著名、备案名三者必须一致，改任一需同步变更
4. 行业资质按需：金融（金融许可证）、视听/短剧（信息网络传播视听节目许可证）、音乐/有声书（网络文化经营许可证）、新闻（互联网新闻信息服务许可证）、招聘（人力资源服务许可证）、AI 生成合成（互联网信息服务算法备案 + 生成合成内容标识说明）、社区/直播/交友（安全评估报告 + 平台审批截图）
5. 隐私合规：需在隐私政策中列明第三方 SDK（微信、支付宝 SDK 均在列），部分国产 ROM 额外限制「读取应用列表」

---

## 9. Top 8 风险清单（按发生概率 × 影响排序）

| # | 风险 | 症状 | 预防 |
| --- | --- | --- | --- |
| 1 | 把客户端回调当成功 | 用户显示「支付成功」但服务端无单，或反过来投诉未到账 | 状态只由服务端事件驱动；UI 显示「支付结果确认中」 |
| 2 | 签名/包名不一致 | 微信 `errcode=-6`、提示签名不对 | 每次换 keystore/flavor 都重新核对开放平台签名与包名 |
| 3 | 缺 `<queries>` | 拉不起微信/支付宝，无报错 | targetSdk≥30 一律声明包名，并在 Android 11+ 真机验证 |
| 4 | 掉单（通知丢失/进程被杀） | 已扣款未发货 | 定时查单补偿任务 + 客户端「恢复购买」入口 + 人工对账 |
| 5 | 通知重发导致重复发货 | 同一订单发两份 | `transaction_id` 唯一索引 + 状态机幂等迁移 |
| 6 | 金额用浮点 | 分账误差、对账不平 | 以「分」为整数单位存储与传输 |
| 7 | iOS 忘 `finishTransaction` | 收银台反复弹、订阅权益不生效 | 购买流程 finally 里强制 finish |
| 8 | 资质阻塞（商户号/APP 备案/软著） | 代码写完但上不了线 | 把资质申请放进关键路径，编码与申请并行启动 |

---

## 10. 时间估算（单人，已有 RN 工程与后端骨架）

| 工作项 | 纯编码 | 含外部审批 |
| --- | --- | --- |
| 后端下单 + 验签 + 幂等 + 查单补偿（微信或支付宝任一） | 2～3 天 | — |
| Android 微信调通（含真机验证） | 1～2 天 | 商户号审核 7 个工作日 |
| iOS 微信调通（Universal Link） | 1 天（+0.5 天配域名与 assetlinks） | — |
| 支付宝两端调通 | 2 天 | 签约 + 审核约 1 天；无沙箱，需一分钱真实商品 |
| IAP 走 RevenueCat 跑通订阅 | 1 天 | 苹果开发者账号审核 1～3 天 |
| IAP 自建服务端校验 + 订阅状态机 | 5～10 天 | — |
| 国内 Android 上架资质（APP 备案 + 软著） | — | 1～4 周（最长阻塞） |
| **国内实体商品最小可上线版本合计** | 约 1 周编码 | **日历时间 3～5 周** |

关键路径：`微信商户号申请` 与 `APP 备案 / 软著` 并行启动，编码在中间，真机联调放最后。

---

## 11. 落地路线（3 步）

1. **MVP（1 周）**：单一渠道（微信 App 支付）+ 后端下单/验签/查单补偿 + 订单状态机 + 一分钱真实商品回归测试
2. **加固（1 周）**：加支付宝、幂等与唯一索引、对账脚本（渠道账单 vs 自有订单表）、告警（下单成功率、回调失败率、查单补偿命中数）
3. **扩展（按需）**：订阅/IAP（优先 RevenueCat）、退款与客服流程、优惠券与分账、多商户/服务商模式

可执行起步命令：

```bash
npx create-expo-app pay-demo && cd pay-demo
npx expo prebuild
npm i react-native-wechat-lib
cd android && ./gradlew assembleDebug && ./gradlew signingReport
```

---

## 12. 可作为简历/面试素材的表述（可验证、不含虚构项目）

1. 「iOS 数字内容必须 IAP、实体商品必须走 IAP 之外（3.1.1 / 3.1.3(e) / 3.1.3(d) 一对一例外）」——能说出条款编号与边界，属于支付类岗位面试的区分点
2. 「客户端回调不作为支付成功依据，定案靠异步通知验签 + 主动查单补偿」——服务端支付的核心常识
3. 「Android 11 包可见性导致 `isWXAppInstalled()` 假阴性，需要 `<queries>` 声明」——踩过坑的人才知道
4. 「开放平台应用签名是 APK 签名证书 MD5（去冒号小写），debug/release 不一致导致 errcode=-6」——具体错误码
5. 「2026-06-30 起 Play 把服务费与计费费拆开，订阅 10% + 5%」——说明你在跟踪平台政策变化

---

## 13. 参考来源

1. 微信 APP 支付接入商户服务中心（申请流程、7 个工作日审核、仅接受公司主体）— https://developers.weixin.qq.com/doc/oplatform/Mobile_App/WeChat_Pay/Vendor_Service_Center.html （最后编辑 2026-06-25）
2. 微信开放文档 Android 接入指南（OpenSDK 6.8.0、`<queries>` 包可见性、`errcode=-6`、签名工具）— https://developers.weixin.qq.com/doc/oplatform/Mobile_App/Access_Guide/Android.html
3. 微信支付合作伙伴文档：特约商户进件 / 平台收付通（App 场景对应 App 支付权限）— https://pay.wechatpay.cn/doc/v3/partner/4012062375 、 https://pay.weixin.qq.com/doc/v3/partner/4012086921 （2026-10）
4. 支付宝「App 支付」产品介绍（费率 0.6%–1.0%、退款不退服务费、未满 90 日或连续交易未满 30 日次日结算、未上架需 Demo、材料不全时单笔 ≤2000 元/单日 ≤20000 元限额）— 实际读取的是官方文档镜像 https://s.apifox.cn/apidoc/docs-site/3618910/doc-3271216 （页面修改 2026-06-08）；正式条款需在支付宝开放平台签约页二次核对
5. Android Developers：声明软件包可见性需求 — https://developer.android.com/training/package-visibility/declaring （更新 2026-12-17）
6. `react-native-wechat-lib` 文档与 README（Android SDK 版本路线、`WXPayEntryActivity`、3.0.x 状态、issue #258）— https://github.com/little-snow-fox/react-native-wechat-lib/blob/HEAD/docs/build-setup-android.md
7. Apple App Review Guidelines 3.1.1 / 3.1.1(a) / 3.1.3(a)–(g) — https://developer.apple.com/app-store/review/guidelines/ （Last Updated: October 16, 2026）
8. Apple App Store Small Business Program（15%）— https://developer.apple.com/app-store/small-business-program/
9. Apple 欧盟支付选项（2026-10-01 生效，Attachment 14）— https://developer.apple.com/support/payment-options-on-the-app-store-in-the-eu/ 与 https://www.apple.com/newsroom/2026/08/apple-announces-changes-for-apps-in-the-european-union/ （2026-08-18）
10. Google Play 较低层级服务费（新费率表与时间表）— https://support.google.com/googleplay/android-developer/answer/16954621 与 https://developer.android.com/blog/posts/expanded-billing-choice-and-lower-fees-on-google-play （2026-06-24）
11. 小米澎湃OS 开发者平台 应用资质 FAQ（软著三选一必备、APP 备案必备、行业资质）— https://dev.mi.com/xiaomihyperos/documentation/detail?pId=2251 （2026-01-30）
12. 华为 HarmonyOS 开发者：APP 核准（APP 备案）指引 / 应用资质审核要求 — https://developer.huawei.com/consumer/cn/doc/doccenter-submission/50130 （2026-10-15）；https://developer.huawei.com/consumer/cn/doc/80301 （2026-11-27）
13. npm 版本实测（2026-12-18，`npm view <pkg> version`）：见 §7 表格

---

## 14. 待验证 / 已知不确定（不要在文档里假装确定）

1. 微信支付 0.6%/1%、0.2% 优惠费率不适用 App 支付：来源为服务商与聚合类二手文章，官方接入页只给区间。**以商户平台实际签约页为准**
2. 美国商店外部链接的 Apple 佣金：Apple 未公布费率，报道口径为诉讼中（最高法院听证 2027-01-11）。**每次发版前重查**
3. 各国内商店对 `targetSdk` 的最低要求与跟进节奏：Google Play 有明确公开要求，国内商店口径分散，需在提审时以商店当期公告为准
4. 聚合支付服务商的附加费用与分润：因服务商而异，必须核验服务商身份并要求合同分别列明费率、服务费与分润
5. 支付宝 SDK 与微信 OpenSDK 在 New Architecture（RN 0.79+）下的兼容层实测：需在目标 RN 版本上真机验证，不能仅凭文档结论
