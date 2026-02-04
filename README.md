# 程式碼庫總覽

這個程式碼庫目前是一個空的骨架，預留給之後的專案原始碼與相關檔案。

## 目前結構

```
.
├── .gitkeep
└── README.md
```

## 開始使用

1. 加入你的應用程式或函式庫程式碼（例如放在 `src/` 目錄）。
2. 加入測試（例如放在 `tests/` 目錄）。
3. 補上你的技術棧所需的建置或執行設定檔。
4. 本專案資料庫建議使用 Supabase（Postgres），並先建立專案與連線設定。
5. 開發介面採用 Python GUI（請選擇熟悉的 GUI 框架並規劃介面流程）。

## 元件化開發建議

如果要從「客戶＋產品主檔」開始，建議先完成以下最小範圍：

### A. 主資料（Master Data）

- 客戶（含 LINE 綁定）。
- 商品：設備（主機/濾心/耗材）、服務（安裝費/到府費）。
- 套組/方案（設備＋安裝＋保固耗材）。
- 倉庫/庫位（至少 1 個）。
- 員工/技師、車趟/區域（可先簡化）。

#### 客戶與 LINE 綁定（資料表建議）

customers

- id
- name
- phone
- address
- tax_id（選填）
- note

customer_channels

- id
- customer_id
- channel_type（'LINE'）
- channel_user_id
- display_name
- linked_at

重點：LINE userId 必須能對應到客戶主檔，避免後續訂單與客服紀錄混亂。

#### 商品與套組（設備＋安裝＋保固耗材）

items

- id
- sku
- name
- item_type（'PRODUCT'、'SERVICE'、'CONSUMABLE'）
- unit
- is_stock_tracked（bool）
- sale_price

bundles

- id
- name
- base_price

bundle_lines

- bundle_id
- item_id
- qty
- line_type（'EQUIP'、'INSTALL'、'WARRANTY_CONSUMABLE'）

補充：如需「一定含安裝」，可將安裝服務建為 items.item_type='SERVICE'，並強制每張訂單必有一筆安裝線。

### 客戶主檔（Customers）

- 必填欄位：客戶名稱、聯絡人、電話、地址。
- 選填欄位：統一編號、付款條件、備註。
- 基本功能：新增、查詢、修改、停用。
- 補充建議：客戶編號（唯一值）、是否黑名單、送貨時段。

### 產品主檔（Products）

- 必填欄位：產品名稱、規格、單位、單價。
- 選填欄位：產品分類、條碼、供應商。
- 基本功能：新增、查詢、修改、停用。
- 補充建議：產品編號（唯一值）、庫存安全量、是否停售。

### 接著可以補上的內容

- 使用者權限（誰能新增/修改）。
- 匯入/匯出（CSV）。
- 與後續訂單、庫存串接的欄位預留（例如產品編號）。
- 設定資料狀態（啟用/停用）避免直接刪除。

### B. 交易核心（最早上線產生價值）

- 報價 → 訂單（含安裝排程） → 出庫 → 安裝完工 → 開立發票/收款。
- 售後：保固耗材（出庫 / 領用 / 更換紀錄）。

#### 報價 / 訂單 / 安裝排程（最重要）

quotes

- id
- customer_id
- quote_no
- status（'DRAFT'、'SENT'、'ACCEPTED'、'REJECTED'、'EXPIRED'）
- valid_until

quote_lines

- quote_id
- item_id
- qty
- unit_price
- tax_type
- note

orders

- id
- order_no
- customer_id
- source（'LINE'、'BACKOFFICE'）
- status（見下方狀態機）
- order_date
- install_required（固定 true）
- install_address
- preferred_time_window
- assigned_technician_id（選填）
- min_confirm_amount（達到此金額才進 CONFIRMED，可為 0 或訂金）
- total_amount
- paid_amount

order_lines

- order_id
- item_id
- qty
- unit_price
- cost_estimate（選填）
- line_role（'EQUIP'、'INSTALL'、'CONSUMABLE'）

訂金/尾款不一定 → 建議用付款里程碑處理，避免狀態爆炸：以 paid_amount vs total_amount 判定付款狀態。

##### 訂單狀態（Order Status）

主要狀態：

- NEW（新訂單：LINE 或後台建立）
- PAYMENT_PENDING（等待付款：可含訂金/全額）
- CONFIRMED（已確認：付款達到最低門檻或人工審核通過）
- SCHEDULED（已排安裝）
- PICKING（備料中）
- DISPATCHED（已出庫/出貨或技師已領料）
- INSTALLED（安裝完工）
- CLOSED（結案：發票/收款完成、資料齊）

例外狀態：

- CANCELLED（取消）
- ON_HOLD（暫停：缺料/客戶改期）

#### 安裝排程（可先簡化）

install_jobs

- id
- order_id
- scheduled_start
- scheduled_end
- technician_id
- status（'UNSCHEDULED'、'SCHEDULED'、'ON_ROUTE'、'DONE'、'CANCELLED'）
- completion_note

install_checklists（可後補）

- 施工照片
- 簽收
- 用水檢測數值

#### 保固耗材（售後）資料結構

保固耗材通常有兩種模式：

- 保固期內免費更換（公司成本吸收）。
- 保固含「定期耗材包」（預先賣出的服務，按次履約）。

##### 權益模型建議（最穩、最好對帳）

核心概念：

- 每筆安裝完工後建立一筆客戶保固（customer_warranties）。
- 同時建立 2 期權益（第 6 個月、第 12 個月）或「可用次數 = 2」都可以。
- 建議用「權益明細表」方式，未來若改成 3 個月一次或不同方案次數不同，不用改邏輯。

以下提供可擴充且最小可用的資料表設計，先滿足一年保固/半年一次耗材：

**warranty_plans（保固方案）**

- id
- name（例如「一年保固_半年耗材一次」）
- duration_months（12）
- service_interval_months（6）
- included_visits（2）
- notes
- 說明：此表可支援「延長保固」或「三年方案」等不同期限與次數的方案銷售。

**customer_warranties（客戶保固）**

- id
- customer_id
- order_id
- plan_id
- start_date（建議 = 安裝完工日，對應 install_jobs.status = 'DONE' 的日期）
- end_date（start_date + 12 個月）
- status（'ACTIVE'、'EXPIRED'、'VOID'）

**warranty_entitlements（權益明細）**

- id
- customer_warranty_id
- sequence_no（1 / 2）
- due_date（start_date + 6 個月、start_date + 12 個月）
- status（'AVAILABLE'、'USED'、'SKIPPED'、'EXPIRED'）
- used_visit_id（可為空）

說明：如果尚未規範「可提前/可延後窗口」，先用 due_date + status 做最小可行；日後可再加窗口規則（例如前後 30 天）。

##### 安裝完工時自動建立保固 + 權益

觸發點：install_jobs.status 變為 'DONE' 時。

建立 customer_warranties（start_date = 完工日），並建立兩筆 warranty_entitlements：

- seq1：due_date = start_date + 6 個月
- seq2：due_date = start_date + 12 個月

推播 LINE：保固起迄 + 第一次耗材可預約日期（或到期日）。

防呆：

- 一張訂單只能建立一筆有效保固（避免重覆完工造成重覆權益）。
- 若訂單被取消/作廢（VOID），保固也應 VOID。

##### 客戶要換耗材時（LINE 或客服建單）

流程建議：

- 建立 service_visit（先不扣庫存）。
- 檢查是否有 ACTIVE 保固，且有 AVAILABLE entitlement。
- 把最早到期且可用的那筆 entitlement 預先綁定（或讓客服選擇）。

到府完成更換時：

- service_visit 標記完成（可加狀態欄位）。
- 寫入 service_visit_consumables。
- 產生庫存異動 CONSUMABLE_USE。
- entitlement → USED，並寫入 used_visit_id。

防呆：

- 同一 entitlement 不可重覆 USED。
- 耗材庫存不足不可完成（除非允許負庫存，但不建議）。

##### 超出保固或超次（自費）

兩種情境：

- customer_warranty 已 EXPIRED。
- entitlement 都 USED 但客戶又要換。

做法：

- service_visit.visit_type = 'PAID'。
- 仍然 CONSUMABLE_USE 扣庫存。
- 需產生應收（AR）：建立「自費耗材服務單」或直接開立銷貨/請款。

##### 最小會計影響（先可追溯，後續再自動分錄）

**保固內免費耗材**

- 營收：通常不再收錢（已包含在方案售價內）。
- Stage 1（最簡做法）：只記錄庫存成本歸屬，使用 CONSUMABLE_USE 的 unit_cost。
- 報表先用「售後成本/保固成本」分類（可用 inventory_txns.txn_type 或加 cost_center）。
- Stage 2（做總帳）再自動入帳：借 保固費用 / 貸 存貨（或借銷貨成本視會計政策）。

**自費耗材**

- 產生 PAID 服務 → 應收 + 收款（Stage 2 再自動分錄）。

service_visits

- id
- customer_id
- order_id（選填）
- customer_warranty_id（選填）
- entitlement_id（選填）
- visit_date
- technician_id
- visit_type（'WARRANTY'、'PAID'）
- note

service_visit_consumables

- service_visit_id
- item_id
- qty（會觸發庫存 CONSUMABLE_USE）

庫存異動（耗材領用）

沿用前面的庫存設計：

- inventory_txns / inventory_txn_lines
- txn_type = 'CONSUMABLE_USE'
- ref_type = 'service_visit'，ref_id = service_visits.id

### C. 庫存（Inventory）

- 進貨、出庫、盤點、耗材領用、退換貨。
- 成本法：建議先用「移動加權平均」（Moving Average），實作簡單且報表容易。

#### 庫存異動（以異動為中心）

inventory_txns

- id
- txn_no
- txn_type（'PURCHASE_IN'、'SALE_OUT'、'CONSUMABLE_USE'、'RETURN_IN'、'ADJUST'）
- ref_type
- ref_id
- txn_date

inventory_txn_lines

- inventory_txn_id
- item_id
- warehouse_id
- qty_in
- qty_out
- unit_cost

重點：所有庫存變動都走這張表，不要讓訂單直接改庫存欄位。

### D. 會計（Accounting）

- 建議分兩階段，先能營運再補強總帳。

#### Stage 1（MVP：先能營運 + 對帳）

- 應收帳款（AR）：收款、沖帳、未收清單。
- 應付帳款（AP）：付款、未付清單。
- 不強制自動生成完整總帳分錄，但每筆交易保留可追溯資料。

MVP 會計表：

ar_invoices（可先用「銷貨發票/請款單」概念）

- id
- customer_id
- order_id
- invoice_no
- status
- issue_date
- due_date
- total_amount

ar_receipts

- id
- ar_invoice_id
- received_amount
- received_date
- payment_method

ap_bills

- id
- vendor_id
- bill_no
- status
- issue_date
- due_date
- total_amount

ap_payments

- id
- ap_bill_id
- paid_amount
- paid_date
- payment_method

#### Stage 2（上線後補強，才做總帳）

gl_accounts（科目表）

- id
- account_no
- name
- type

gl_vouchers（傳票主檔）

- id
- voucher_no
- voucher_date
- memo

gl_entries（借貸分錄）

- id
- gl_voucher_id
- account_id
- debit
- credit
- memo

posting_periods（關帳）

- id
- period_start
- period_end
- status

常見自動分錄事件（Stage 2 再做）：

- 收到訂金：借 銀行 / 貸 合約負債（或預收款）。
- 安裝完工/交付：合約負債轉營收；同時認列銷貨成本（若已出庫）。
- 尾款收款：借 銀行 / 貸 應收帳款。
- 保固耗材免費更換：借 保固費用 / 貸 存貨（或銷貨成本的售後項）。

重點：先不急著完全自動化分錄，但訂單、出庫、安裝完工、保固耗材領用都需可追溯。

### E. LINE 網路銷售（MVP）

- LINE 商品/方案 → 下單 → 通知 → 付款指引/付款連結 → 訂單查詢。
- Webhook 收訊、推播通知、客服對話導流到後台。

#### LINE 銷售 MVP（最少元件）

LINE 端流程：

- 顧客選方案（套組）。
- 填寫：地址 / 聯絡電話 / 希望安裝時段。
- 系統建立 orders（source=LINE，status=NEW）。
- 回覆：訂單編號＋付款方式（轉帳/線上支付）。
- 收到付款（自動或人工）→ CONFIRMED → 安裝排程。
- 推播：排程時間 / 技師資訊 / 注意事項。
- 完工後推播：保固起迄、耗材更換週期與預約方式。

技術整合元件：

- line_webhook_handler：接收事件（follow、message、postback）。
- line_user_linking：把 LINE userId 綁到 customer（手機驗證碼或訂單號）。
- catalog_service：查套組/價格（供 LINE 顯示）。
- order_create_api：LINE 下單建立訂單。
- notification_service：訂單狀態推播（排程、提醒、完工、回訪）。
- admin_console：後台人工介入（改期、缺料、手動確認付款）。

## 常見流程與資料檢核

- 客戶建立後才能建立銷售訂單（避免孤兒訂單）。
- 產品價格變動要保留歷史（避免舊訂單被改價）。
- 欄位基本檢核：電話格式、單價不可為負、必填欄位不得空白。

## 推進節奏（落地時的最低完成項目）

- DB migration：新增表/欄位要可追蹤與回滾。
- API：CRUD + 狀態轉移（含權限與審核邏輯）。
- 權限：角色至少含業務/倉管/技師/會計/主管。
- 測試：狀態機、金額計算、庫存不為負。
- UI：後台頁面或基本表單可操作。
- 日誌與審計：誰改了什麼、何時、從哪個角色進行。

## 開工順序（建議實作步驟）

1. 主資料：items / bundles / customers + LINE 綁定。
2. LINE 下單 → orders / order_lines。
3. 安裝排程：install_jobs。
4. 出庫：inventory_txns（SALE_OUT / CONSUMABLE_USE）。
5. 完工：order → INSTALLED。
6. 收款（AR MVP）。
7. 保固耗材（customer_warranties / service_visits）。

## 後續串接 LINE 的資料準備

- 建議先規劃「產品展示用名稱」與「內部產品編號」分開。
- 訂單來源欄位（例如：門市、電話、LINE）方便日後統計。

## 尚需補充或確認的事項（建議列入備註）

- [ ] 角色與權限：管理者、業務、客服、技師、倉管的權限範圍，需有不同使用者帳號登入並控管權限。
- [ ] 資料備份與稽核：備份頻率、操作紀錄（修改/刪除/沖銷）。
- [ ] 發票與稅務規則：稅率設定、折讓/作廢流程。
- [ ] 付款方式與對帳：現金/轉帳/刷卡/分期，對帳與沖帳規則。
- [ ] 安裝/派工：排程規則、車趟路線、師傅行程可視化。
- [ ] 保固與設備序號：主機序號、保固起迄、耗材更換週期。
- [ ] 多地址/聯絡人：同一客戶多收件地址或多聯絡人需求。
- [ ] 報表清單：銷售、庫存、損益、技師績效、客戶續約率。
- [ ] 部署與環境：開發/測試/正式環境分離、連線金鑰管理。
- [ ] 資料匯入：舊系統或 Excel 資料清理與匯入規格。

## 新手下一步

- 先確定資料欄位與流程是否符合實際作業。
- 建立最小可執行範例（例如 `main` 或 `app` 入口）。
- 在 README 裡說明如何執行、測試與檢查程式碼品質。

## 備註

- `.gitkeep` 只是用來讓 Git 保留空資料夾，等有實際檔案後可以移除。
