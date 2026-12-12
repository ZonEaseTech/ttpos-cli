# 变更日志

TTPOS CLI（`@ttpos/cli`）每个版本的变更都记在这里，最新的在最上面。

格式遵循 [Keep a Changelog 1.1.0](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循[语义化版本](https://semver.org/lang/zh-CN/)：

| 分类 | 含义 |
| --- | --- |
| Added | 新增的功能 |
| Changed | 已有功能的变化 |
| Deprecated | 即将移除的功能（会提前至少一个版本标出） |
| Removed | 已移除的功能 |
| Fixed | 修复的问题 |
| Security | 安全相关的修复 |

破坏性变更（升级后原来的用法会失效）在条目开头标 **BREAKING**，并说明怎么迁移。1.0 之前，破坏性变更升中间一位（例如 0.3 → 0.4）；1.0 之后升第一位。

## [Unreleased]

## [0.25.0] - 2026-12-12

### Added

- 打印机配置（老后台）：客户加了一台打印机，一句话配好。`ttpos printer change add --name 厨房2 --ip 192.168.1.50 --station 热菜 --receipt 前台` 生成改动单，一次完成新增打印机、配到档口、设为收银小票打印机；`ttpos printer change edit` 改 IP、名称、端口、联数（例如换了路由器）；`ttpos printer change bind` 把已有打印机配到档口或收银机、顶替坏掉的旧打印机。和改价、上下架一样：先预览，`ttpos change apply <编号> --yes` 执行，执行前核对现值、保存后读回核对，`ttpos change undo` 撤回（新增的打印机保留）。支持局域网打印机（芯烨、Codesoft、商米局域网）；云打印机要填密钥，仍在老后台添加。
- 查看打印机、档口和收银小票打印机：`ttpos printer device list`、`ttpos printer device options`（收银机扫到的局域网打印机 IP）、`ttpos printer station list`、`ttpos printer receipt list`。云打印机的密钥显示为 `***`。
- 老后台登录：`ttpos auth login --legacy`。用同一个商户账号单独登录（有验证码），10 小时有效；一个账号只对应它自己那家门店。`ttpos auth status` 显示老后台登录的门店和到期时间，`ttpos auth logout --legacy` 登出。

### Security

- Go 升到 1.27.5、网络库升到 x/net v0.64.0，修复标准库网络和 JSON 解析的已知漏洞（GO-2026-7038、GO-2026-7049）。

### Fixed

- 没有桌面会话的 Linux（服务器、远程开发机）上，每条命令不再留下一个不退出的 dbus-daemon 后台进程：这类机器不再尝试系统钥匙串，登录凭证直接存本地 0600 文件。`TTPOS_NO_KEYRING=1` 现在对登录凭证也生效。少数以前在这类机器上把凭证存进钥匙串的，升级后要重新 `ttpos auth login`。

## [0.24.0] - 2026-11-20

### Added

- `ttpos product add`：上新菜。一次建好商品、配好打印档口、上架。可以只加一道菜（`--name zh=… --name th=… --price --category --printer`），也可以用 `--file items.json`（或 `--file -` 从标准输入读）一次加最多 50 道（可带多规格和属性分组）。和改价、上下架一样先出预览：逐道列出名称、价格、分类、档口、是否上架，并提醒价格和同分类差 5 倍以上、没配档口、店里已有同名商品；分类、档口、规格、属性对不上时不生成改动单，并列出这家店现有的名称。确认后 `ttpos change apply <编号> --yes` 执行，每道新建后读回核对；`ttpos change undo <编号> --yes` 撤回是把这次新建的菜下架，不删除。显示端、折扣、库存扣减方式、单位、税类照同分类里已有的菜。需要后台「新增商品」权限。套餐和带加料的商品暂不支持。

## [0.23.3] - 2026-11-20

### Fixed

- 发往云平台的请求带上 `ttpos-cli/<版本>` 标识，和发往商户后台的请求一致。以前云平台操作日志里显示为 `Go-http-client/2.0`，看不出哪些是经 CLI 查的。

## [0.23.2] - 2026-11-18

### Changed

- 使用统计的结果摘要多记三项：登录的是商户账号还是云平台账号（`account=merchant|cloud`）、这次只是看了帮助（`help`）、读的是哪份技能（`skill=<名>`）。仍不含参数、门店、金额和账号本身。公开 README 的统计说明同步补上结果摘要。

## [0.23.1] - 2026-11-17

### Changed

- TTPOS 后台没有在时限内响应时，错误里的 `hint` 会写明「后台临时繁忙，与登录和参数无关，等 1–2 分钟原样重试」。以前只有一句 `context deadline exceeded`，AI 助手容易去重新登录或改参数。`ttpos-shared` 技能同步加了这条。

## [0.23.0] - 2026-11-16

### Added

- `ttpos order export --shop` 可以一次给多家门店（逗号分隔或重复传），作为同一个导出：一个压缩包、一张汇总表。账号下没有的门店报 `SHOP_NOT_IN_SCOPE` 并写出是哪一家，不再静默导出 0 家。`ttpos-order` 技能改为「只要其中几家时一条命令给齐」：以前逐家分开导，同一个月份的压缩包和汇总表只会留下最后导的那一家。

### Fixed

- 一个导出刚结束就开下一个时，会被误判为「本机已经有一个导出在进行」，或在同一个目录里直接拿回上一次的结果。现在后台进程先让出占用和名额，再报告结束。

## [0.22.0] - 2026-11-16

### Changed

- 使用统计增加一个结果摘要：命令失败时记错误代码（例如 `SHOP_NOT_IN_SCOPE`），订单导出记状态和门店数（导出了几家、进不去几家、最慢一家用时）。不含门店名、金额、账号；服务端只收字母、数字、`=`、`_` 和空格。首次运行的提示同步说明。关闭方法不变：`TTPOS_NO_TELEMETRY=1`。
- `ttpos-order` 技能：查导出进度时一次只运行一条命令，不并行。

## [0.21.0] - 2026-11-13

### Added

- `ttpos order export` 遇到账号进不去的门店时，自己用总部身份核对它当期有没有订单：没有订单的直接算完成（`status` 为 `no_orders`，汇总表里写「当期没有订单」），整体状态仍是 `done`；有订单却进不去的才列为 `no_access`，并写明缺多少张账单。使用的人不需要逐店切换，也不需要为没营业的门店换账号。输出新增 `data.no_orders`。

## [0.20.0] - 2026-11-13

### Fixed

- 用连锁总部账号 `ttpos order export --all` 时，账号进不去的下级门店不再被当成故障：以前连续 3 家进不去就整体停止并冷却 10 分钟，结果一家也导不出来。现在能导的照常导完，进不去的门店单独列出（`status` 为 `no_access`，`data.state` 为 `partial`），压缩包和汇总表照常生成，汇总表里标「未导出」和原因。
- 用 `--shop` 查一家账号进不去的门店时，错误从笼统的 `UPSTREAM_ERROR` 改为 `SHOP_NOT_IN_SCOPE`，并说明原因和办法（账号在该门店没有员工身份，换账号或请客户把账号加到门店）。

### Changed

- `ttpos order export` 的输出新增 `data.no_access`（进不去的门店数）和状态 `partial`。

## [0.19.0] - 2026-11-13

### Added

- 订单导出的硬限制，由程序自己执行，不依赖使用的人或 AI 助手记得：
  - 全公司同时进行的导出不超过 2 个（名额由 cli.ttpos.org 发放，进程退出或断网 3 分钟后自动让出）；
  - 后台响应很慢（单次请求超过 30 秒）或连续 3 家门店失败时立刻停止，10 分钟内不能再开始；
  - 一台电脑 24 小时内最多导出 6000 页。
  被拒绝时输出会写明原因和可以再试的时间。

### Changed

- `ttpos order export` 缺省把文件放到「下载」文件夹（没有时放当前目录）。
- 导出结果里写明按开台时间筛选。

## [0.18.0] - 2026-11-13

### Changed

- **BREAKING** `ttpos order export` 改为后台导出：命令最多等 1 分钟（`--wait`）就返回进度，输出的 `data.state` 为 `running`、`done` 或 `failed`；再运行同一条命令就是查看进度，不会重复导出。几十家门店不会再因为等待超时而中断。迁移：原来读 `data.list[].status` 为 `skipped` 的地方改读 `data.state`。
- `ttpos order export` 的表格改成和商户后台「用餐订单 › 导出」相同的 17 列（增加桌号/序号、服务费、会员折扣、会员、用餐方式、收银员；商品信息的写法也一致）。「会员」一列的姓名和手机号打码。
- 默认导出目录改名为 `订单明细_起_止`。

### Added

- 全部门店导完后，生成 `汇总.xlsx`（每家门店一行：账单数、订单金额、实付、退款，末行合计）并打成一个压缩包，位置在输出的 `data.zip`。
- 导出时自动控制对后台的压力：门店一家接一家导，每页之间停顿，后台响应慢时自动放慢并减小每页条数；连续 3 家失败就停下；同一台电脑同一时间只能跑一个导出。输出里带每家门店的用时。

### Fixed

- `ttpos order export`：门店当期有拆单的账单且订单超过 500 张时，0.17.0 可能少导后面的订单且不报错；现在按账单数翻页。输出里 `orders` 是账单数，新增 `rows` 是表格行数（拆单的账单占多行）。
- `ttpos order export` 的汇总金额不再带浮点尾数（例如 1715.5900000000001）。

## [0.17.0] - 2026-11-13

### Added

- `ttpos order export`：把一段时间的订单导出成 Excel，一家门店一个文件。`--all` 一次导出当前账号能访问的全部门店，`--shop` 只导一家；时间用 `--month 2026-10` 或 `--from/--to`（一次最多 31 天）。每张订单一行：订单ID、订单类型、商品信息、订单号、状态、支付时间、订单金额、优惠折扣、实付金额、退款金额、支付方式。中断或有门店失败时，重新运行同一条命令只补没导完的门店。内容默认中文，`--lang en|th` 可换。表里不含会员联系方式。

## [0.16.0] - 2026-11-12

### Added

- `ttpos product change printer`：把选中的商品分配到指定的打印档口，同样走改动单：预览、`ttpos change apply <编号> --yes` 执行、可撤回。保存后逐个核对商品的其他字段没有变化。套餐和带加料的商品暂不支持，会在预览里说明。

### Changed

- `ttpos product audit` 的说明里列出门店的打印档口名称，并提示没配打印的菜怎么配上。

## [0.15.0] - 2026-11-12

### Added

- 更新提醒：每 24 小时检查一次有没有新版本。落后时，终端里显示一行提示；AI 助手调用时，输出里带 `update` 字段（当前版本、最新版本、更新命令），内置技能会让 AI 先更新 CLI 和技能再继续。CI 环境不检查；设置 `NO_UPDATE_NOTIFIER=1` 或 `TTPOS_NO_UPDATE_CHECK=1` 关闭。

## [0.14.0] - 2026-11-12

### Added

- `ttpos product change price`、`ttpos product change status`：批量改价、上下架。先生成改动单预览，列出每个商品「现在 → 改成」和可能输错的提醒（前后相差 3 倍以上、和同分类常见价格差 5 倍以上、一次下架 10 个以上）。可按商品、分类、名称关键词或整店选择，一张改动单最多 50 个商品。
- `ttpos change apply`、`ttpos change undo`、`ttpos change list`、`ttpos change show`：执行、撤回、查看改动单。执行前重新核对现值，有人改过就中止。上下架加 `--yes` 执行；改价必须由人在终端输入确认码，AI 不能代为确认。改动单存在本机，同时是操作记录。
- `ttpos product audit`：菜单检查（只读），列出上架中价格为 0、价格和同分类差 5 倍以上、没有分配打印档口的商品。

### Changed

- ttpos 不再是纯只读：可以修改商品价格和上下架，其余命令仍然只读。修改前会核对账号是否有后台的「商品编辑」权限。

## [0.13.1] - 2026-11-12

### Security

- 升级到 Go 1.27.4，修复标准库 net/http 的已知漏洞（GO-2026-6859）。

## [0.13.0] - 2026-11-10

### Added

- `ttpos cloud shop list`：用云平台账号按名称或 ID 搜全部商户，显示状态、到期日、时区和设备限额（收银机、厨房、平板、桌台）。
- `ttpos cloud shop get`：一个商户的详情，包括语言、各类设备上限、短信余额、联系电话、超管账号、总部，以及已开通和未开通的功能。
- 两个账号同时登录时，云平台的搜索结果和详情会标出当前商户账号能否继续查这个商户（`merchant_access`），能查的直接用 `--shop <company_uuid>` 查订单等数据。

## [0.12.0] - 2026-11-10

### Added

- `ttpos shop devices`：叫号屏、取餐屏设备。
- `ttpos desk map`、`ttpos desk layout`：桌台平面图的区域与每个区域的桌位布局。
- `ttpos product batch-tags`：分批上菜类型。
- `ttpos tax documents`：一张税票的留底图片、XML 是否可取（只看状态，不下载文件）。
- `ttpos takeout scheduled-push`（菜单定时推送任务）、`ttpos takeout dine-out-mapping`（Dine Out 券对应的商品）、`ttpos takeout store-hour-log`（Grab 营业时间的修改与同步记录，不含发给 Grab 的原始内容）。
- `ttpos member duplicates`：连锁里手机号重复的会员（仅连锁总部可查，结果打码）。

### Changed

- 表格里以 `Time`、`At` 结尾的时间字段也显示为日期时间。

## [0.11.0] - 2026-11-10

### Changed

- **BREAKING** `ttpos auth status` 同时报告商户账号和云平台账号，只登录了云平台也返回成功（退出码 0）；两个都没登录才是退出码 3。迁移：要判断商户账号是否登录，看输出里有没有 `data.username`（云平台账号是 `data.cloud_username`），不要只看退出码。
- `ttpos doctor` 在只登录了云平台账号时给出提示，不再报登录失败。
- 安装说明改为先问用哪种账号登录；内置技能写明两种账号各管哪些命令，只问门店到期时不再要求登录商户账号。

### Fixed

- 只登录了云平台账号时运行查门店数据的命令，错误提示会说明这条命令要用商户账号、云平台账号只能查门店到期，不再只显示「未登录」。

## [0.10.0] - 2026-11-10

### Added

- `ttpos member-order delivery-fees`：会员外送单的配送费、平台费、结算金额汇总（默认今天，可按下单或支付时间、配送方式筛选）。
- `ttpos member summary`：单个会员的余额、积分、等级与最近消费门店；`ttpos member setting`：积分规则。
- `ttpos payment-method fees`：各支付方式的手续费配置。
- `ttpos bom log`：配方修改记录；`ttpos product period-log`：时段菜单修改记录；`ttpos takeout campaign-log`、`ttpos takeout campaign`：外卖促销活动的操作记录与详情。
- `ttpos setting sync-tasks`、`ttpos setting sync-task`：总部同步到门店的任务及每项结果。

## [0.9.0] - 2026-11-10

### Added

- `ttpos takeout promotion`：Grab 促销里商家出资的金额，按活动汇总；`ttpos takeout dine-out`：Grab Dine Out 券的核销记录；`ttpos takeout menu`：推到外卖平台的菜单（商品、价格、推送结果）。
- `ttpos product labels`（商品标签及关联商品数）、`ttpos product periods`（时段菜单里各商品的可售时段）。
- `ttpos order sources`：订单来源及是否启用。
- `ttpos staff group list/get`：销售组、组员与提成比例。
- `ttpos setting get` 新增 6 类：`scan-order`（扫码点餐、外送与自取、配送费）、`template-style`（小票模板样式）、`free-reason`、`return-reason`（免单、退菜原因）、`order-remark`、`item-remark`（整单、单品备注预设）。

## [0.8.0] - 2026-11-10

### Added

- `ttpos shop info`：门店基本信息（地址、电话、税号、门店编号、时区、营业状态）。
- `ttpos notice`：当前账号的系统通知列表与未读数（只读，不会标为已读）。
- `ttpos tax`：销售税票明细（`report`，含作废与红冲）与 PP.30 销项税汇总（`pp30`），时间按门店时区，默认今天。

## [0.7.0] - 2026-11-10

### Added

- `ttpos member` 新增全体会员的统计与流水：`overview`（储值余额合计）、`recharge-rank`、`consume-rank`、`points`、`balances`（积分与余额变动）、`card-types`、`cards`（会员卡与持卡记录）。
- `ttpos marketing`：营销活动与领券记录（`activities`、`claims`）、优惠券与发放核销记录（`coupons`、`coupon-records`）、满减活动（`full-reductions`）。

### Changed

- 使用统计在命令不存在时记下尝试的命令名（只记像命令名的单词，不记参数），用来发现大家以为有、实际没有的命令。

## [0.6.0] - 2026-11-10

### Added

- `ttpos stats daily`：逐日营业明细（订单金额、实付金额、单数、人数、桌数、外卖金额）。
- `ttpos stats channels`：堂食、外带、外送、Grab、LINE MAN 等各渠道的单数与单均金额。
- `ttpos stats areas`：各桌台区域的销售额、实收、商品数。
- `ttpos stats categories`：各商品分类的销量和销售额。
- 反馈闭环：`ttpos feedback` 收到的内容每天处理一次，判断后进入下一轮迭代或转给后台排期，处理记录在维护仓库的反馈记录里。

### Changed

- `ttpos feedback` 发送成功后说明处理节奏，以及去哪里看结果。

## [0.5.1] - 2026-11-10

### Fixed

- CI 等自动化环境（设置了 `CI` 环境变量）里运行时不再上报使用统计，发版验收不会被计入使用量。

## [0.5.0] - 2026-11-10

### Added

- `ttpos takeout`：Grab、LINE MAN 的外卖订单（`orders` 已结束、`active` 进行中）、订单详情（`get`），以及平台是否开启、是否绑定、菜单最近一次推送（`status`）。
- `ttpos staff log`：员工操作日志，查谁在什么时候改了什么，可按操作人、操作名、对象、结果筛选。
- `ttpos feedback`：给维护者提建议，或用 `--unsupported` 反馈 CLI 做不到的需求。AI 助手只在用户同意后发送。
- 匿名使用统计：命令结束后上报命令名、版本、是否成功、用时，以及是人还是 AI 在调用；不上报参数、门店、金额、账号。首次在终端运行时提示一次，设置 `TTPOS_NO_TELEMETRY=1` 或 `DO_NOT_TRACK=1` 关闭。
- `CHANGELOG.md`：每个版本的变更记录，GitHub Release 说明取自这里。

### Changed

- 表格里以 `_at` 结尾的时间字段也显示为日期时间，值为 0 时显示为空。

## [0.4.6] - 2026-11-10

### Fixed

- 公开 README 的能力表在 GitHub 页面上，业务域名称不再被挤成两行。

## [0.4.5] - 2026-11-10

### Fixed

- 公开 README 的能力表改为两列，命令不再在连字符处折行；去掉加载失败的徽章。

## [0.4.4] - 2026-11-10

### Changed

- 公开 README 按业务域重写：能查什么、计划支持、不会支持，以及两种安装方式（让 AI 装、自己装）、常见问题对照、技能表、数据安全说明。
- npm 页面改为同一口径的精简版。

## [0.4.3] - 2026-11-10

### Changed

- `stats business` 和 `stats shops` 的金额字段改用 TTPOS 后台首页的名字：总销售额、实收金额，并新增「营业收入」。原来叫「营业额」的就是总销售额。
- 营业概况显示服务端实际统计的营业日和时段，和后台对数时先核对这两项。

## [0.4.2] - 2026-11-10

### Changed

- npm 页面直接给出可以复制给 AI 助手的安装和登录指令。

### Fixed

- 公开 README 的防钓鱼说明与新登录页一致（改为核对终端里的核对码）。

## [0.4.1] - 2026-11-10

### Changed

- 重做登录页：左侧表单、右侧餐饮场景图，图上的终端演示跟随登录状态变化；手机上改为图片顶栏加表单面板。
- 登录页交互：密码框内显示或隐藏密码、大写锁定提示、验证码点击换图、错误显示在对应输入框旁、回车跳到下一个空项、提交中锁定、链接失效时可复制登录命令。

### Removed

- 登录页不再显示终端所在机器的用户名和主机名。

## [0.4.0] - 2026-11-10

### Added

- `ttpos stats`：营业概况、多店对比、热销商品、支付方式收入、员工提成。统计必须带时间范围：默认今天，最长 31 天，按门店营业日计算。
- `ttpos member`：搜会员、会员详情（余额、积分、等级）、消费和充值流水、会员等级。
- `ttpos shop expiry` 和 `ttpos auth login --cloud`：用云平台账号查哪些门店快到期或已过期。
- 每个业务域的 `--help` 开头列出它能回答的问题；内置技能按业务域组织。

### Changed

- 打码规则改为：列表和搜索结果打码，按 ID 查单条时完整显示，密码和密钥任何情况下都遮蔽。
- 状态码显示成文字，商品显示分类名。

## [0.3.4] - 2026-11-07

### Removed

- **BREAKING** 删除 `gateway serve`、`--gateway`、`TTPOS_GATEWAY_URL`、`--upstream`、`--no-wait`、`--device-code`。CLI 不再连接 TTPOS 以外的地址。迁移：去掉这些参数直接运行；远程机器登录改用 `ttpos auth login --port <端口>` 加端口转发。

### Security

- 修复 `staff get` 可读到其他商户员工、`--reveal` 可被绕过、符号链接覆盖文件、不可见字符注入、跳转后重发密码等问题。
- 升级到 Go 1.27.3，并在每次构建时检查已知漏洞。

## [0.3.3] - 2026-11-07

### Changed

- 安装脚本先确认新下载的程序能运行，再替换旧版本。

## [0.3.2] - 2026-11-06

### Changed

- 内置技能整改，并补充真实场景的评测。
- 查询时不再锁住本机会话库，多个命令可以同时运行。

### Security

- `--reveal`（显示完整联系方式）只能由人在终端运行并输入确认码，AI 和脚本调用会被拒绝。

### Fixed

- 补全门店名称的内部读取不再被记成一次 `--reveal` 使用。

## [0.3.1] - 2026-11-05

### Changed

- 帮助系统重做：按用途分组、每个命令带示例、命令写错时提示最接近的写法、新增 `ttpos help <主题>`。

## [0.3.0] - 2026-11-05

### Added

- `ttpos payment-method`（支付方式）和 `ttpos printer template list`（打印模板）。
- `ttpos skills list` 和 `ttpos skills read`：内置的 AI 使用说明，和当前版本一致。
- 通过 npm 安装：`npm install -g @ttpos/cli`。

### Changed

- 登录页只在本机回环地址提供，并重做安全设置；`auth login` 支持 `--port` 和 `--no-browser`。
- 列表每页最多 100 条，订单类查询的时间范围最长 31 天。
- 默认时间范围按门店时区计算。

### Removed

- **BREAKING** 停用采购、物料、员工搜索、订单退款信息、能否关单、会员外送单退款信息这几个查询，因为它们在 TTPOS 服务端会写入数据或加锁。上游修复后恢复。

### Security

- 本机登录信息加密保存，优先使用系统钥匙串；登录最长 30 天有效，重新登录会作废同一账号的旧登录。
- 输出默认遮蔽敏感字段，并去掉终端控制字符。

## [0.2.0] - 2026-08-20

### Changed

- 查询、登录状态、登出默认在本进程内完成，不再需要另开一个常驻服务。
- `auth login` 默认拉起一个只在登录期间存在的本机授权页。

### Fixed

- 本机会话库被占用时，`doctor` 给出正确的提示。

## [0.1.0] - 2026-08-19

### Added

- 首次公开发布：订单、会员外送单、充值、商品（含单位、加料、属性、规格、税类）、配方与成本卡、桌台、门店配置、员工与角色、采购、物料的只读查询。
- 浏览器登录（核对码确认），`doctor` 环境自查，安装脚本，以及 macOS 和 Linux 四个平台的程序。
- 用法错误统一返回退出码 2 和 JSON 格式的错误信息。

[Unreleased]: https://github.com/ZonEaseTech/ttpos-cli/compare/v0.16.0...HEAD
[0.16.0]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.16.0
[0.15.0]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.15.0
[0.14.0]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.14.0
[0.13.1]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.13.1
[0.13.0]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.13.0
[0.12.0]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.12.0
[0.11.0]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.11.0
[0.10.0]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.10.0
[0.9.0]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.9.0
[0.8.0]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.8.0
[0.7.0]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.7.0
[0.6.0]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.6.0
[0.5.1]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.5.1
[0.5.0]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.5.0
[0.4.6]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.4.6
[0.4.5]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.4.5
[0.4.4]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.4.4
[0.4.3]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.4.3
[0.4.2]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.4.2
[0.4.1]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.4.1
[0.4.0]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.4.0
[0.3.4]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.3.4
[0.3.3]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.3.3
[0.3.2]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.3.2
[0.3.1]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.3.1
[0.3.0]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.3.0
[0.2.0]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.2.0
[0.1.0]: https://github.com/ZonEaseTech/ttpos-cli/releases/tag/v0.1.0
