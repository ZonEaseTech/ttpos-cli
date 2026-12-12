---
name: ttpos-printer
description: Sets up and changes TTPOS printers through the ttpos CLI - adds a new LAN printer and in one go assigns it to kitchen stations (档口) and sets it as the cashier receipt printer, changes a printer's IP or name, moves stations to another printer or replaces a broken one, with preview, confirmation, read-back verification and undo; also lists printers, stations, receipt printers and print templates. Use when told 客户加了一台打印机, 帮他配好打印机, 新打印机, 打印机 IP 变了, 换了路由器不出单, 档口换打印机, 坏了一台打印机换新的, 小票打到哪台, 有哪些打印机, 有哪些档口, 打印模板. Not for assigning dishes to stations (ttpos-product, product change printer) or print copy settings (ttpos-setting).
metadata:
  requires:
    bins: ["ttpos"]
---

# ttpos-printer

先读 `ttpos-shared`。

## 能回答的问题

| 用户说 | 命令 |
|---|---|
| 客户加了一台打印机，帮他配好 | 按下面「新打印机配好」的步骤 |
| 打印机 IP 变了（换了路由器）、改个名字 | `ttpos printer change edit <打印机> --ip <新 IP>` |
| 某个档口改用另一台打印机 | `ttpos printer change bind <新打印机> --station <档口> --replace <旧打印机>` |
| 某个档口再加一台打印机（两台都出单） | `ttpos printer change bind <打印机> --station <档口>` |
| 一台打印机坏了，换成新的 | 新的还没加：`printer change add ... --replace <旧打印机>`；已经加了：`printer change bind <新打印机> --replace <旧打印机>` |
| 有哪些打印机、档口、小票打到哪台 | `ttpos printer device list`、`ttpos printer station list`、`ttpos printer receipt list` |
| 有哪些打印模板 | `ttpos printer template list` |

**所有修改都分两轮对话：这一轮只生成改动单、把预览给用户看，然后停下等他回复；他明确说「可以」「执行」之后，下一轮才运行 `ttpos change apply <编号> --yes`。** 用户一开始的话再明确（「改用吧台」「帮他配好」）也不算同意执行，因为他还没看到预览里会改哪几个档口、哪台收银机。

打印机、档口、收银小票打印机只有老后台能改，这些命令要先登录老后台：`ttpos auth login --legacy`（同一个商户账号，10 小时有效）。报 `AUTH_REQUIRED` 或 `AUTH_EXPIRED` 并提示 `--legacy` 时，按 `ttpos-shared` 的「代办登录」把这条命令放到后台运行，把链接和核对码转给用户。**老后台的账号只对应它自己那家门店**：要用这家店自己的账号登录，连锁总部账号进不了下级门店的老后台。`ttpos printer device list` 输出的 `resolved_shop.uuid` 就是登录的门店，和用户说的店对不上就让他换账号。

## 新打印机配好（客户加了一台打印机）

1. **问清三件事**（用户没说的才问，一次问完）：
   - 打印机的 IP。不知道就运行 `ttpos printer device options`，看 `lan_printers` 里收银机扫到的 IP（打印机要先通电接网，和收银机在同一个网络）。扫到一个就是它；扫到多个，排除 `ttpos printer device list` 里已有打印机的 IP。
   - 用来打什么：哪些档口（`ttpos printer station list` 看现有档口名），要不要做收银小票（`--receipt <收银机名>`），还是顶替一台坏掉的旧打印机（`--replace <旧打印机名>`）。
   - 品牌：缺省芯烨有线（`XPRINTER_LAN`），也支持芯烨 WIFI、Codesoft、商米局域网（要序列号 `--sn`）。**云打印机（飞鹅、商米云、佳博云）要填密钥，CLI 不做**，请用户在老后台添加，加好后可以用 `printer change bind` 把它配到档口。
2. **生成改动单**（只预览，不修改）：
   ```bash
   ttpos printer change add --name 厨房2 --ip 192.168.1.50 --station 热菜,凉菜 --receipt 前台
   ```
   名称没给就按用途起一个（例如「厨房2」「吧台」），和现有打印机不重名。
3. **给用户看预览，然后停下等回复**：每一步（新增打印机、哪个档口从哪台改成哪台、哪台收银机的小票改到哪台）和 `warnings`。警告要原样转述，尤其是「收银机没扫到这个 IP」「和某台打印机 IP 相同」「档口是关闭的」。
4. **用户同意后执行**：`ttpos change apply <编号> --yes`。执行时会先核对档口和收银机的现值，和预览时不一样就停下（有人在后台改过），这时重新生成改动单。保存后会读回核对，`result` 不是 `ok` 的步骤原样告诉用户。
5. **收尾**：
   - 请用户在收银机上下一单或用收银机的测试打印，确认这台打印机出单。CLI 不能触发打印。
   - 运行 `ttpos product audit`，有「没配打印档口」的菜就告诉用户，要配的话按 `ttpos-product` 的「配打印档口」做。
   - 告诉用户撤回办法：`ttpos change undo <编号> --yes`（档口和收银机改回原来的打印机；新加的打印机会保留，删除要在老后台做）。

## 改打印机、换档口的打印机

```bash
ttpos printer change edit 厨房1 --ip 192.168.1.60      # IP 变了；也可以 --name --port --copies
ttpos printer change bind 吧台 --station 饮品          # 饮品档口加上吧台打印机（原来的打印机保留，两台都出单）
ttpos printer change bind 吧台 --station 饮品 --replace 厨房1   # 饮品档口改用吧台，换下厨房1
ttpos printer change bind 厨房2 --replace 厨房1        # 所有用厨房1的档口都改用厨房2
ttpos printer change bind 前台2 --receipt 前台         # 前台收银机的小票改用前台2
```

同样先给用户看预览、停下等他回复同意，下一轮再 `ttpos change apply <编号> --yes`。`--station` 是**加上**这台打印机，档口原有的打印机保留；要**换掉**旧打印机，一定加 `--replace <旧打印机>`。用户说「改用」「换成」时就是要换掉，别只给 `--station`，否则两台都会出单。

## 读输出

- `printer device list`：`data.list[]` 有 `name`、`type_text`、`config.ip`、`in_use`（是否被档口或收银机用着）。云打印机的密钥显示为 `***`，不要尝试取得。
- `printer station list`：`data.list[]` 有 `name`、`is_open`、`printers[]`。
- `printer receipt list`：`data.list[]` 是每台收银机 `cashier_name` 和它的小票打印机编号 `printer_id`，编号对照 `device list` 的 `printer_id`。

## 打印模板

## 打印模板



```bash
ttpos printer template list
```

查询上限：这条命令没有分页，全量返回。

```json
{"list":[{"locale_name":{"zh":"..."},"group_type":1,"list":[{"id":3,"locale_name":{"zh":"..."}}]}]}
```

- 两层嵌套：外层是分组，内层 `list` 才是模板。
- `count` 是所有分组累计的模板总数，不是分组数。
- `id` 是小整数模板号（如 `3` 预结账单、`2` 结账单、`7` 简易税票），不是 uuid。
- `locale_name` 的 key 是 `zh` `en` `th` `ja` `ko` `my` `tr` `sv` `zhtw`（`de` 可能为空串），没有 `zh_CN`。
- 顺序是固定业务顺序，不是创建时间。

退出码见 `ttpos help exit-codes`。
