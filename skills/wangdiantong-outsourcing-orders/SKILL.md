---
name: 旺店通委外出入库与订单
description: >-
  Use on Aliyun ECS Windows 旺店通企业版 for 委外入库单/委外出库单/委外出入库开单、订单客审、售后补发（复制补发订单与地址自动解析手工建单）；includes
  WMS SKU upload recovery and force-audit notes.
---
# 旺店通委外出入库与订单

## Where
Aliyun ECS Workbench RDP → Windows → **旺店通ERP企业版** (assumes already signed in). Prefer reconnect with saved credentials if Workbench drops (`网络连接断开…` → **重新连接**).

Instance: `{ecs_instance}` (your own Windows host).

If the agent's own browser cannot reach Aliyun, run Workbench from the operator's local Chrome instead.

## A. 委外入库单（create → 保存 → 审核）
1. Top menu **委外出入库 → 委外入库单** (or open existing list then **新建**).
2. Set **入库仓库** to `{warehouse}` (demo: **示例仓库**).
3. Set **入库类别** to `{inbound_category}` (demo: **加工入库**).
4. **添加货品** → in dialog, 商家编码 search `{merchant_code_prefix}` (demo: `DEMO`) → **搜索**.
5. Enter **数量** per selected SKU line (`{qty}` per line; demo pattern 10/20/30 on DEMO01…DEMO05), then **确定选中货品**.
6. **保存** → **审核** → confirm **是** → in audit dialog set **入库日期** `{audit_date}` if prompted → **确定**.
7. Report 单号 / status to the user when they asked for numbers.

## A2. 委外出入库开单（alternate path, 2026-11-06 demo）
1. **库存 → 委外管理 → 委外出入库开单** (or open **委外出入库单管理** then create).
2. **单据类型** = **委外入库**.
3. **仓库** = `{warehouse_alt}` (demo: **示例店铺**).
4. **运输模式** = `{ship_mode}` (demo: **到仓自提**).
5. Open **单品选择** → search by 商家编码 `{sku_code}` (demo codes: `DEMO-SKU-01`, `DEMO-SKU-02`) → set qty → **保存** selection into the form.
6. Check total quantity → click **递交** to submit. Switch to **委外出入库单管理** → refresh/search for new 单号 (format: `WK` + date + sequence, status `待审核`).
7. Select the `WK` row → click **审核** → confirm **是** (status becomes `待推送`).
8. Push to external WMS: right-click the `WK` row → **委外操作 → 递交委外单** (do not click top-right toolbar **提交**, which is for draft/editing orders). Verify status becomes `待入库` / `处理成功` and record external/warehouse IDs (`OQT...` / `OSI...`).
9. If push fails with `商品{code}未上传wms`:
   - Switch to **库存管理** (select the target warehouse `{warehouse_alt}`).
   - Search by 商家编码 `{code}` and select the matching row.
   - Click **货品推送到wms** → confirm **是** → wait for `上传成功`.
   - Switch back to **委外出入库单管理**, right-click the `WK` row → **委外操作 → 递交委外单** to retry push and verify `推送成功`.

## B. 委外出库单（create → 保存 → 审核）
1. Top menu **委外出入库 → 委外出库单** → **新建**.
2. Set **出库仓库** to `{warehouse}` (demo: **示例仓库**).
3. Set **出库类别** to `{outbound_category}` (demo: **加工发料**).
4. **添加货品** same as A with `{merchant_code_prefix}` and `{qty}` lines → **确定选中货品**.
5. **保存** → **审核** → **是** → set **出库日期** `{audit_date}` if prompted → **确定**.

## C. 订单客审
1. **订单 → 订单审核 F2** (or top **订单管理 → 订单审核**). Confirm filters are cleared (店铺 = `全部`).
2. Right-click the table header → **分页大小 → 2000** if not already 2000 rows/page.
3. For single/selected rows: select row(s) → **审核** / **快速审核** / right-click **客审通过** → 确定.
4. For batch release: click the dropdown triangle next to **快速审核** → **快速审核全部订单**. In the dialog, **verify 下单时间 至 is set to today's date** (a long-running client may stay on yesterday's date and skip today's orders) → click **确定**.
5. If dialog **订单快速审核失败原因** appears:
   - Platform already shipped → UI says right-click **强制审核**. Only do 强制审核 when the user already gave the force-audit password for this run; never invent the password.
   - 可审核库存不足 → skip that order; report SKU and stock to the user.
6. If risk dialog appears: only **忽略风险，强制通过** when the user already approved that for this run.

## D. 售后补发与手工建单
### D1. 有原订单号补发（复制补发订单，免填地址）
1. **订单 → 订单管理 F6** → enter platform order number `{orig_order_no}` into **原始单号** → **搜索** (confirm no extra filters are set).
2. Select the matching original order → right-click → **复制补发订单** (do not pick plain **复制订单**).
3. The **手工建单** window opens pre-filled with the original 店铺, 仓库, masked recipient/phone/address, and original items, with **订单类型** auto-set to **订单补发** and receivable amount offset to `0`.
4. Adjust SKU lines or quantities if only part of the order is being replaced; verify **货品总数量**.
5. Keep **保存后立即打开订单审核** checked → click **保存为订单** → confirm `保存成功`.
6. In **订单审核**, click **搜索** to locate the new replacement order (platform shows `线下`) → audit/release it for warehouse shipping (or right-click **取消订单** if created only as a test).

### D2. 无原单号 / 查不到原单：有地址手工补发（手工建单 F11）
1. **订单 → 手工建单 F11**.
2. Header fields: **店铺** = `{shop}`, **仓库** = `{warehouse_alt}`, **订单类型** = **订单补发**, **发货条件** = `款到发货`, **业务员** = `{salesperson}` (when needed).
3. Paste the full single-line address `{recipient_line}` (`省市区详细地址 姓名 手机号`) into **收件人信息** → click **自动解析** → verify parsed 姓名, 手机, 省, 市, 区, 大头笔, and 详细地址 (省市区 must be filled or save fails).
4. Click **添加单品** → search by 商家编码 `{sku_code}`, double-click to add, set quantity → click **确定** / **保存**.
5. Verify **货品总数量** → click **保存为订单**. If prompted `该客户不存在会员客户，是否新建？`, click **是(Y)**.
6. In **订单审核**, click **搜索** to locate the new order → audit that row or run **快速审核全部订单** to release for fulfillment.

## E. 库存管理截图（待发货）
1. Open **库存管理** / **库存查询**.
2. Set warehouse if needed (`{warehouse}` or `{warehouse_alt}`).
3. Sort or filter by **待发货** (column 待发货 / 待发货量).
4. Screenshot and deliver the image to the user.

## Inputs
`{warehouse}`, `{warehouse_alt}`, `{shop}`, `{salesperson}`, `{inbound_category}`, `{outbound_category}`, `{merchant_code_prefix}`, `{sku_code}`, `{qty}` per line, `{audit_date}`, `{ship_mode}`, `{orig_order_no}`, `{recipient_line}` (or buyer/recipient/phone/省市区), force-audit password (user-provided only).

## Consequential
审核 / 客审 / 强制审核 / 强制通过 change live ERP data — confirm with the user before production runs. Demo quantities and dates are examples; do not reuse unless asked.

## Related
Product master: [旺店通货品档案](../wangdiantong-product-archive/SKILL.md)。
