# Day 4：领域模型与数据边界

> 状态：Day 4 设计初稿，待评审
>
> 依据：[Mall-Slice MVP 产品需求文档](../prd/Mall-Slice-MVP-PRD.md)、[用户故事](../prd/Story.md)
>
> 范围：本文定义业务对象、状态、归属、一致性边界和数据生命周期；不定义最终数据库类型、索引、迁移脚本、API URL 或部署方案。

## 1. 领域术语表

| 术语 | 定义 | 不能混同为 |
| --- | --- | --- |
| 用户（User） | 系统账号主体；同一账号可同时拥有买家与店家能力。 | 买家、店家或平台管理员这一单一角色。 |
| 买家能力 / 店家能力 | 用户在授权后可执行的一组业务操作。 | 需要两个独立账号的身份。 |
| 店铺（Store） | 店家的经营主体，拥有商品，状态由平台管理员治理。 | 店家账号本身。 |
| 商品（Product） | 面向买家展示的商品信息，归属一个店铺并包含一个或多个 SKU。 | 价格和库存的权威来源。 |
| SKU | 可购买的具体规格组合；售价和库存的唯一权威来源。 | 商品主表中的价格或库存字段。 |
| 可售性 | 由店铺状态、商品状态、SKU 上架意图和可用库存共同决定的结果。 | 可由店家随意设置的独立状态。 |
| 购物车项（CartItem） | 买家暂存的一种 SKU 和数量，可因状态或库存变化而失效。 | 订单项或库存预占。 |
| 订单组（OrderGroup） | 一次结算请求生成的聚合容器，可包含多个店铺订单；展示状态由子订单聚合得出。 | 单一店铺订单。 |
| 店铺订单（StoreOrder） | 仅包含一个店铺商品的订单，负责待支付、已支付、取消或过期等履约前状态。 | 跨店合单。 |
| 订单项（OrderItem） | 店铺订单内购买的 SKU 及其成交快照。 | 实时商品或 SKU 数据。 |
| 地址快照（OrderAddressSnapshot） | 创建订单时复制的收货地址，后续地址簿变更不得影响它。 | 买家地址簿中的实时地址。 |
| 库存预占（InventoryReservation） | 待支付店铺订单创建成功后锁定的 SKU 数量；支付成功时消耗，取消或过期时释放。 | 支付失败时立即释放的库存。 |
| 支付尝试（PaymentAttempt） | 对订单组的一次模拟支付结果记录，状态为成功、失败或取消。 | 店铺订单的业务状态。 |
| 幂等键（IdempotencyKey） | 买家创建订单时提交的唯一请求标识，用于阻止重复创建订单。 | 支付尝试标识。 |

## 2. 领域对象清单

> 本节是逻辑领域模型，不要求“一对象一张表”。表中关键属性用于明确数据责任，具体物理字段、类型、索引在 Day 5 决定。

| 对象 | 职责与关键属性 | 数据归属 / 生命周期 |
| --- | --- | --- |
| User | 账号主体；`userId`、账号标识、密码凭据、已拥有能力。 | 用户创建后长期存在；同一用户可拥有买家与店家能力。 |
| AuthSession / RefreshToken | 当前认证会话与长期刷新凭据。 | 归属 User；退出后当前会话立即失效。具体生命周期受 OQ-03 约束。 |
| PasswordResetToken | 开发环境可查看的密码重置凭据。 | 归属 User；有效期、单次使用和重置后会话处理待确认。 |
| Store | 店铺名称、简介、Logo、状态、`sellerUserId`。 | 归属店家；新建默认“营业”；状态仅管理员可切换。 |
| Category | 平台预置一级分类：食品、服装、酒水、电器、电子设备、日用品。 | 平台拥有；店家只读选择，不能创建。 |
| Product | 名称、描述、主图、分类、所属店铺、店家上架意图及派生可售状态。 | 归属 Store；商品状态由店家意图与 SKU 可售性共同决定。 |
| SKU | SKU 编码、规格组合、售价、库存、上架意图及派生状态。 | 归属 Product；是价格和库存唯一权威。 |
| MediaAsset | 商品主图或店铺 Logo 的文件引用、格式、大小、访问地址。 | 归属 Product 或 Store；存储、替换和删除策略受 OQ-01 约束。 |
| Cart | 买家的持久化购物车。 | 归属 User（买家）；可包含多个店铺的商品。 |
| CartItem | `skuId`、数量、失效原因或失效标记。 | 归属 Cart；失效项保留，禁止结算。 |
| Address | 收件人、手机号、省市区、详细地址、默认标识。 | 归属 User（买家）；可新增、编辑、删除。 |
| OrderGroup | `buyerUserId`、聚合展示状态、创建时间、幂等结果关联。 | 归属买家；由一次结算创建；状态从 StoreOrder 聚合。 |
| StoreOrder | `orderGroupId`、`storeId`、状态、金额、过期时间。 | 归属一个 OrderGroup 且仅对应一个 Store。 |
| OrderItem | 商品、SKU、规格、成交单价、图片和数量快照。 | 归属 StoreOrder；创建后不从实时商品数据回填。 |
| OrderAddressSnapshot | 收货人、手机号、省市区、详细地址快照。 | 每个 StoreOrder 保存独立快照；独立于 Address。 |
| InventoryReservation | `storeOrderId`、`skuId`、预占数量、状态。 | 归属待支付 StoreOrder；支付成功消耗，取消或过期释放。 |
| IdempotencyRecord | `buyerUserId`、幂等键、请求指纹、订单结果引用。 | 归属创建订单请求；保证同键同请求返回相同结果，同键异请求被拒绝。 |
| PaymentAttempt | `orderGroupId`、尝试结果、发生时间。 | 归属 OrderGroup；失败或取消不改变待支付订单状态。 |
| RefundApplication | 买家对单个已支付店铺订单提交的整单退款申请，记录处理结果和幂等关联。 | 归属 StoreOrder；独立流程处理，同一订单不允许多个并行有效申请。 |

### 库存表示约定

为满足“SKU 是库存唯一权威”和“待支付订单需要预占库存”，逻辑模型采用：

```text
SKU.onHandQuantity（店家维护的库存总量）
- 活跃 InventoryReservation 的预占数量
= 可用于新订单的库存数量
```

`SKU` 仍是库存权威；`InventoryReservation` 是其预占明细而不是第二套库存来源。Day 5 可决定可用库存是否作为查询优化字段物化存储，但不能允许其与预占明细长期不一致。

## 3. 领域关系图

```mermaid
erDiagram
    USER ||--o{ STORE : owns_as_seller
    USER ||--|| CART : owns_as_buyer
    USER ||--o{ ADDRESS : maintains
    USER ||--o{ ORDER_GROUP : creates
    USER ||--o{ AUTH_SESSION : authenticates_with
    USER ||--o{ PASSWORD_RESET_TOKEN : resets_with

    STORE ||--o{ PRODUCT : contains
    STORE ||--o{ STORE_ORDER : receives
    CATEGORY ||--o{ PRODUCT : classifies
    PRODUCT ||--o{ SKU : has
    PRODUCT ||--o| MEDIA_ASSET : main_image
    STORE ||--o| MEDIA_ASSET : logo

    CART ||--o{ CART_ITEM : contains
    SKU ||--o{ CART_ITEM : selected_as

    ORDER_GROUP ||--o{ STORE_ORDER : splits_into
    ORDER_GROUP ||--o{ PAYMENT_ATTEMPT : has
    STORE_ORDER ||--|| ORDER_ADDRESS_SNAPSHOT : snapshots
    STORE_ORDER ||--|| ORDER_ITEM : contains
    STORE_ORDER ||--o{ REFUND_APPLICATION : has
    STORE_ORDER ||--o{ INVENTORY_RESERVATION : reserves
    SKU ||--o{ ORDER_ITEM : sold_as_snapshot
    SKU ||--o{ INVENTORY_RESERVATION : reserved_from

    USER ||--o{ IDEMPOTENCY_RECORD : submits
    IDEMPOTENCY_RECORD ||--o| ORDER_GROUP : returns
```

### 关键关系约束

- 一个店家可拥有多个 Store；每个 Store 仅归属一个店家。
- 一个 Product 仅归属一个 Store；一个 Product 可拥有多个 SKU。
- 一个 Cart 仅归属一个买家，但 CartItem 可引用不同店铺商品的 SKU。
- 一个 OrderGroup 可拆分为多个 StoreOrder；每个购物车项生成一个 StoreOrder，同一店铺可有多个 StoreOrder，每个订单包含一个 OrderItem。
- 一个 StoreOrder 的库存预占只能引用该订单项对应的 SKU。
- OrderItem 和 OrderAddressSnapshot 是历史快照，不能通过实时 Product、SKU、Address 更新而改变。

## 4. 聚合与数据边界说明

| 边界 / 聚合根 | 包含对象 | 一致性职责 | 跨边界交互 |
| --- | --- | --- | --- |
| 身份与认证（User） | User、AuthSession、RefreshToken、PasswordResetToken | 用户身份、角色能力、当前会话失效。 | 向其他模块提供当前用户和授权结果，不暴露密码凭据。 |
| 店铺与目录（Store / Product） | Store、Product、SKU、Category、MediaAsset | 资源归属、分类限制、上架意图、商品与 SKU 可售状态。 | 下单与购物车仅读取可售性、当前 SKU 价格和库存。 |
| 买家资产（Cart / Address） | Cart、CartItem、Address | 只允许买家管理自己的购物车与地址；失效项保留。 | 创建订单时提供选择项和地址，订单侧复制快照而非持有实时对象。 |
| 订单与库存（OrderGroup） | OrderGroup、StoreOrder、OrderItem、OrderAddressSnapshot、InventoryReservation、IdempotencyRecord | 按购物车项拆单、金额重算、快照、幂等、库存预占与释放。 | 读取目录当前状态；向支付模块提供仍待支付的 StoreOrder。 |
| 支付（PaymentAttempt） | PaymentAttempt | 记录每次模拟支付结果；失败或取消可重试。 | 成功时驱动待支付 StoreOrder 变为 Paid；不负责资金分账。 |
| 平台治理（Store 状态） | Store 的治理状态 | 仅管理员可将店铺切换为营业或整改。 | 目录、购物车结算和订单创建读取该状态；不直接改写订单或库存。 |

### 边界规则

1. Product 与 SKU 不拥有订单历史。订单创建后，OrderItem 自己持有成交快照。
2. Cart 不拥有库存。加入购物车不预占库存，库存仅在创建 `PendingPayment` StoreOrder 时预占。
3. PaymentAttempt 不直接拥有订单状态；它的处理结果通过受控状态转换影响 StoreOrder。
4. Store 的“整改”阻止后续结算、新订单创建及该店铺待支付订单的支付；其他符合条件的订单可选择支付。
5. `OrderGroup` 是一次结算的业务容器；`StoreOrder` 是库存释放、取消和状态转换的最小订单边界。

## 5. 状态机与状态来源

### 5.1 状态表

| 对象 | 状态 / 来源 | 允许转换 | 明确禁止 |
| --- | --- | --- | --- |
| Store | `营业`、`整改`；管理员治理状态。 | 平台管理员可在营业与整改间切换。 | 店家、买家修改店铺状态。 |
| SKU | `正常`、`售罄`、`下架`；下架是店家意图，售罄由库存派生。 | 店家下架或恢复上架意图；库存为 0 自动售罄；补货且未下架自动正常。 | 店家直接手动设为售罄。 |
| Product | `正常`、`售罄`、`下架`；由商品上架意图和 SKU 状态派生。 | 店家下架或恢复上架意图；至少一个正常且库存大于 0 的 SKU 时正常。 | 脱离 SKU 可售性手工设置售罄。 |
| StoreOrder | `PendingPayment`、`Paid`、`Cancelled`、`Expired`。 | `PendingPayment -> Paid / Cancelled / Expired`。 | Paid 后再次取消、支付或过期；店家修改订单状态。 |
| OrderGroup | `PendingPayment`、`Paid`、`PartiallyPaid`、`Cancelled`、`Expired`；由 StoreOrder 聚合。 | 随子订单状态变化自动重新聚合。 | 人工独立修改订单组状态。 |
| PaymentAttempt | `Succeeded`、`Failed`、`Cancelled`。 | 每次模拟操作创建一条结果记录。 | 将失败或取消直接等同于订单取消。 |
| InventoryReservation | 逻辑状态为预占中、已消耗、已释放。 | 创建待支付订单时预占；支付成功消耗；取消或过期释放。 | 支付失败或支付尝试取消时释放。 |
| RefundStatus | 店铺订单独立退款字段：0 未申请、1 处理中、2 失败、3 撤销、99 完成。 | 创建申请后处理；失败或拒绝后可重新申请。 | 不因退款改变原订单状态；拒绝映射与撤销规则待确认。 |

### 5.2 订单组状态聚合规则

| StoreOrder 组合 | OrderGroup 展示状态 |
| --- | --- |
| 存在任意 `PendingPayment` | `PendingPayment` |
| 全部 `Paid` | `Paid` |
| 存在 `Paid`，并混合 `Cancelled` 或 `Expired` | `PartiallyPaid` |
| 全部 `Cancelled` | `Cancelled` |
| 无 `Paid` 且至少一个 `Expired` | `Expired` |

## 6. 关键业务不变量

| 编号 | 不变量 | 验证位置 |
| --- | --- | --- |
| INV-01 | 价格和库存的唯一权威是 SKU，Product 不存可被下单直接使用的价格或库存。 | 商品管理、订单创建。 |
| INV-02 | 一个可售 Product 至少存在一个正常且库存大于 0 的 SKU。 | 商品 / SKU 状态计算、商品详情。 |
| INV-03 | 只有营业 Store 的可售 Product 与 SKU 才能参与结算和创建订单。 | 购物车结算、直接购买、订单创建。 |
| INV-04 | Cart、Address、OrderGroup 只能被其买家所有者读取或修改。 | 所有买家资源接口。 |
| INV-05 | 店家只能管理自己 Store 下的 Product、SKU、图片，且只能只读查看本店 StoreOrder。 | 所有店家资源接口。 |
| INV-06 | 一次结算创建一个 OrderGroup；每个选中的 CartItem 创建一个 StoreOrder；直接购买一个 SKU 创建一个 StoreOrder。 | 创建订单事务。 |
| INV-07 | StoreOrder 的 OrderItem 只能属于该 Store；不得跨店混入。 | 创建订单事务。 |
| INV-08 | 同一买家、同一幂等键、同一请求内容必须返回同一订单结果；同键不同内容必须被拒绝。 | 创建订单事务。 |
| INV-09 | 创建待支付订单时，价格由服务端按当前 SKU 重新计算；前端金额不可信。 | 创建订单事务。 |
| INV-10 | 待支付订单的库存预占、订单创建和幂等结果必须一致；不得出现订单已创建但无对应预占，或预占无对应订单。 | 创建订单事务。 |
| INV-11 | 支付失败或支付尝试取消仅记录 PaymentAttempt，待支付订单与预占库存保持不变。 | 支付处理。 |
| INV-12 | 取消或过期仅释放对应 StoreOrder 的 SKU 预占，不影响同组其他 StoreOrder。 | 取消、过期处理。 |
| INV-13 | OrderItem 和 OrderAddressSnapshot 创建后不得被商品或地址簿的后续变更覆盖。 | 订单查询、地址/商品管理。 |
| INV-14 | 图片仅允许 JPG、PNG、WebP，且单文件不超过 5 MB。 | 商品主图、店铺 Logo 上传。 |

## 7. 一致性、事务与并发边界

### 7.1 关键操作

| 操作 | 必须原子保持一致的数据 | 成功结果 | 失败结果 |
| --- | --- | --- | --- |
| 创建订单 | 幂等记录、SKU 当前价格与可售性、库存预占、OrderGroup、StoreOrder、OrderItem、地址快照。 | 创建一个订单组和按店铺拆分的待支付订单，并预占库存。 | 不创建可见订单，不留下孤儿预占或不完整幂等结果。 |
| 模拟支付成功 | PaymentAttempt、支付范围内符合条件的 PendingPayment StoreOrder、对应库存预占。 | 记录 Succeeded；成功支付的子订单变 Paid；对应预占正式消耗。整改店铺不得支付。 | 不得部分写入且无法恢复；跨店混合场景的支付范围与金额待确认。 |
| 模拟支付失败 / 取消支付 | PaymentAttempt。 | 记录 Failed / Cancelled；订单及库存预占保持。 | 不得把订单改为 Cancelled 或释放库存。 |
| 买家取消店铺订单 | StoreOrder、其 InventoryReservation、OrderGroup 聚合状态。 | 仅目标订单 Cancelled 并释放其预占。 | 无权限或状态不符时不改变任何数据。 |
| 15 分钟超时 | 目标 StoreOrder、其 InventoryReservation、OrderGroup 聚合状态。 | 目标订单 Expired 并释放其预占。 | 已 Paid / Cancelled 的订单不得被改为 Expired。 |
| 店铺整改 | Store 状态及支付时的店铺状态校验。 | 阻止后续结算、新订单及该店铺待支付订单支付。 | 已有订单、库存处理与跨店支付策略待确认。 |

### 7.2 并发与幂等要求

1. **并发下单**：库存校验与预占必须在同一一致性边界内完成。多个买家争抢最后库存时，最多允许库存数量对应的订单创建成功。
2. **创建订单重试**：先按“买家 + 幂等键”查找记录；同一请求指纹返回已有订单结果，不同指纹明确拒绝。
3. **支付与取消竞争**：支付成功、买家取消和超时任务都只能作用于仍为 `PendingPayment` 的 StoreOrder；状态更新必须带条件校验，避免重复释放或重复消耗库存。
4. **可售性二次校验**：购物车和商品详情提供的是展示状态；订单创建时必须重新校验 Store、Product、SKU、数量、价格和地址归属。
5. **库存计算**：可用库存不能小于 0；库存预占释放或消耗必须可追溯到唯一 StoreOrder。

## 8. 数据快照与保留规则

| 数据 | 实时数据还是快照 | 创建 / 变更规则 | 保留要求 |
| --- | --- | --- | --- |
| 商品详情、SKU 展示价与可售性 | 实时数据。 | 商品详情和购物车展示使用当前数据。 | 不应用于重写历史订单。 |
| CartItem | 实时引用 SKU，附带数量和失效原因。 | 商品下架、售罄、SKU 不可售、库存不足或店铺整改后保留为失效项。 | 由买家删除；失效项禁止结算。 |
| OrderItem | 商品、SKU、规格、成交单价、图片等成交快照。 | 创建 StoreOrder 时复制。 | 后续商品修改、下架或图片替换不得影响。 |
| OrderAddressSnapshot | 收货地址快照。 | 创建订单时复制。 | Address 后续编辑或删除不得影响。 |
| InventoryReservation | 预占数量及其关联订单。 | PendingPayment 创建时生成；支付成功消耗，取消或过期释放。 | 应保留可审计的状态结果；物理清理策略待确认。 |
| PaymentAttempt | 每次模拟支付结果。 | 每次支付按钮操作产生一条记录。 | 应保留用于订单结果解释；物理删除策略待确认。 |
| Store / Product / SKU | 当前经营数据。 | 可被治理、下架或补货改变。 | PRD 未定义物理删除策略；不得影响订单快照。 |

### 保留边界

- PRD 已确认“历史订单展示依赖快照”，但未明确订单、支付尝试和库存预占的物理删除 / 归档策略。
- 因此 Day 4 不定义物理删除行为；任何删除策略必须先补充为 PRD 规则，再进入数据库迁移和清理任务。
- 图片文件的替换、删除和历史文件回收受 OQ-01 约束，不在本文自行假设。

## 9. 资源归属与权限边界

| 资源 | 所有者 | 匿名用户 | 买家 | 店家 | 平台管理员 |
| --- | --- | --- | --- | --- | --- |
| 营业店铺中的可售商品详情 | 平台展示资源 | 可读 | 可读 | 仅管理自己的商品 | 仅治理所属 Store 状态 |
| Cart / CartItem | 买家 | 不可访问 | 仅管理自己的 | 不可访问 | 不可访问 |
| Address | 买家 | 不可访问 | 仅管理自己的 | 不可访问 | 不可访问 |
| OrderGroup | 买家 | 不可访问 | 仅查询和支付自己的 | 不可访问 | 不可访问 |
| StoreOrder | OrderGroup + Store | 不可访问 | 仅查询 / 取消自己的待支付订单 | 仅只读本店关联订单 | 不可访问 |
| Store | 店家 | 仅浏览营业店铺可售商品 | 不管理 | 创建和管理自己的店铺 | 仅切换营业 / 整改 |
| Product / SKU / MediaAsset | Store | 仅浏览可售内容 | 不管理 | 仅管理自己 Store 下资源 | 不管理 |
| Store 状态 | 平台治理 | 不可改 | 不可改 | 不可改 | 可切换营业 / 整改 |
| PaymentAttempt | OrderGroup | 不可访问 | 仅操作 / 查看自己的订单支付结果 | 不可访问 | 不可访问 |

### 授权原则

1. 角色能力不是资源归属的替代品：即使用户拥有店家能力，也必须通过 `sellerUserId -> Store -> Product / SKU` 校验。
2. 同一账号同时拥有买家和店家能力时，两个能力共享 User，但 Cart、Address、OrderGroup 与 Store、Product、SKU 仍属于不同资源边界。
3. 平台管理员是最小治理角色，只能修改 Store 状态，不能进入商品、库存、订单、支付或结算业务。

## 10. 用户故事追踪矩阵

| 用户故事 | 主要领域对象 | 关键规则 / 状态变化 |
| --- | --- | --- |
| US-ANON-001 | Store、Product、SKU | 仅营业店铺的可售商品可浏览。 |
| US-ANON-02 | AuthSession、Product、SKU、购买上下文 | 登录后恢复 `BuyNow` 意图；不创建订单、不预占库存。 |
| US-AUTH-001 | User、AuthSession / RefreshToken | 登录建立认证会话并按角色授权。 |
| US-AUTH-002 | User | 注册买家账号；同一 User 可后续拥有店家能力。 |
| US-AUTH-003 | AuthSession / RefreshToken | 退出后当前会话立即失效。 |
| US-AUTH-004 | AuthSession / RefreshToken | 令牌刷新遵守 OQ-03。 |
| US-AUTH-005 | PasswordResetToken、User | 开发环境可查看重置 Token；不发送真实邮件。 |
| US-BUYER-001 | Cart、CartItem、SKU | 购物车持久化且归属买家；可保存多店铺商品。 |
| US-BUYER-002 | CartItem、SKU | 买家仅修改 / 删除自己的购物车项；失效项保留。 |
| US-BUYER-003 | Product、SKU、购买上下文 | 直接购买不经过购物车，进入共同结算规则。 |
| US-BUYER-004 | Address | 买家维护自己的地址与默认标识。 |
| US-BUYER-005 | Address、OrderAddressSnapshot | 只能选择自己的地址；创建订单时复制快照。 |
| US-BUYER-006 | CartItem、Store、SKU | 仅有效项可从多店购物车进入一次结算。 |
| US-BUYER-007 | IdempotencyRecord、OrderGroup、StoreOrder、OrderItem、InventoryReservation | 幂等、按购物车项拆单、服务端重算、快照与预占。 |
| US-BUYER-008 | PaymentAttempt、StoreOrder、InventoryReservation | 支付成功：Succeeded、符合条件的子订单 Paid、对应预占消耗；整改店铺不得支付。 |
| US-BUYER-009 | PaymentAttempt、StoreOrder、InventoryReservation | 失败 / 取消支付尝试：记录结果，订单仍 PendingPayment，可重试。 |
| US-BUYER-010 | StoreOrder、InventoryReservation、OrderGroup | 取消一个 PendingPayment 子订单，仅释放自身预占。 |
| US-BUYER-011 | OrderGroup、StoreOrder、OrderItem、OrderAddressSnapshot | 查询自己的订单与聚合展示状态。 |
| US-BUYER-012 | CartItem、Store、Product、SKU | 失效购物车项保留、提示原因、禁止结算。 |
| US-BUYER-013 | StoreOrder、RefundApplication、RefundStatus | 已支付订单整单申请退款；防重复，退款不直接修改库存。 |
| US-SELLER-001 | User、店家能力 | 店家注册不自动创建 Store。 |
| US-SELLER-002 | Store | 一个店家可创建多个 Store；新建默认营业。 |
| US-SELLER-003 | Store、Product、Category | 商品归属自己的 Store；只能选择预置分类。 |
| US-SELLER-004 | Product、SKU、InventoryReservation | SKU 是价格库存权威；库存变化派生可售状态。 |
| US-SELLER-005 | Product、MediaAsset | 商品主图仅 JPG / PNG / WebP 且不超过 5 MB。 |
| US-SELLER-006 | Product、SKU | 商品下架由店家控制；售罄由系统派生。 |
| US-SELLER-007 | SKU、InventoryReservation | SKU 下架由店家控制；库存为 0 时售罄。 |
| US-SELLER-008 | Store、StoreOrder | 店家只读查看本店订单，不改订单状态。 |
| US-SELLER-009 | Store、MediaAsset | 店铺 Logo 受相同图片格式和大小限制。 |
| US-ADMIN-001 | User、AuthSession | 仅管理员可进入最小治理入口。 |
| US-ADMIN-002 | Store | 管理员查看店铺及当前状态。 |
| US-ADMIN-003 | Store、OrderGroup、StoreOrder | 管理员切换营业 / 整改；整改阻止后续结算和新订单。 |

## 11. 未确认事项与设计决策

### 11.1 PRD 已登记的未确认事项

| 编号 | 问题 | 对模型的影响 | 进入实现前是否必须确认 |
| --- | --- | --- | --- |
| OQ-01 | 图片存储位置、访问 URL、替换和删除策略。 | MediaAsset 的引用、生命周期和清理任务。 | 是，图片上传实现前。 |
| OQ-02 | 先本地开发测试，完成后再部署服务器；平台、域名和环境配置隔离待确认。 | 影响文件 URL、Token 配置和运行环境。 | 是，部署前。 |
| OQ-03 | access token 时长、refresh token 轮换、最长会话、密码重置后的会话吊销。 | AuthSession、RefreshToken、PasswordResetToken 的状态和失效策略。 | 是，认证实现前。 |

### 11.2 Day 4 新识别、需要业务确认的问题

| 编号 | 问题 | 当前文档处理方式 | 建议确认时点 |
| --- | --- | --- | --- |
| DQ-01 | 注册字段、账号唯一性、密码规则、登录失败限制和管理员账号预置方式。 | 仅建模 User 与会话，不假设具体字段或安全策略。 | 开始认证 API 前。 |
| DQ-02 | 同一 SKU 重复加入合并数量；上限暂定 100。 | 上限按 SKU 种类、单项数量还是总件数计算，以及超限处理待确认。 | 购物车实现前。 |
| DQ-03 | AddressSnapshot 归属。 | 已确认每个 StoreOrder 保存独立地址快照。 | 已确认。 |
| DQ-04 | SKU 编码唯一性范围、店家补货入口、库存调整校验和审计需求。 | 使用 SKU + InventoryReservation 逻辑模型；不定义库存调整动作。 | 商品 / 库存管理实现前。 |
| DQ-05 | 整改店铺的待支付 StoreOrder 不允许支付。 | 已确认可支付其他店铺订单，系统默认选中并允许买家调整；金额或范围变化需重新确认；并发按生效先后裁决。交互与并发实现待设计。 | 支付与店铺治理联调前。 |
| DQ-06 | Product、SKU、订单、支付尝试和库存预占的物理删除 / 归档规则。 | 已确认本阶段不定义物理删除，保证历史快照不受影响。 | 后续需要时再确定。 |
| DQ-07 | 支付成功、买家取消和超时任务同时发生时的最终裁决与用户提示规则。 | 采用仅允许作用于 PendingPayment 的条件状态转换；具体冲突提示未定义。 | 支付状态机和并发测试设计前。 |

### 11.3 本文已作出的设计决策

1. `OrderGroup` 是跨店一次结算的聚合容器；库存预占、取消和过期按 `StoreOrder` 作为最小处理单位。
2. 库存逻辑采用“SKU 库存总量 + 活跃预占明细”，避免购物车或支付失败错误占用库存。
3. Product 与 SKU 的“售罄”是派生结果，不作为店家任意可写的字段。
4. 订单创建以服务端重新校验和创建时快照为准；客户端展示信息只用于交互，不是成交事实来源。
5. 未确认项保持为待确认，不得在 Day 5 API 或数据库实现中被默认为既定规则。
6. 每个购物车项对应一个店铺订单；退款申请按店铺订单整单提交，退款状态独立于原订单状态，退款不直接改变库存。

### 11.4 退款申请待确认

- 拒绝如何映射至 `RefundStatus`、撤销条件与操作人、失败或拒绝后重新申请的流程。
- 退款独立处理流程、申请可见范围、资金处理或模拟边界、幂等键作用域和结果保留策略。
- 退款后库存由独立模块处理，回补时机与方式待确认；创建申请不等于退款成功。
