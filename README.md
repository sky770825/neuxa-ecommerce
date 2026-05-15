# 小型電商模板 (Small E-Commerce Template)

> 單檔案電商模板，內嵌 CSS/JS，可直接部署使用。適合小型品牌官網、一頁式銷售頁、或作為後台 CMS 的前端基礎。

## 📁 檔案結構

```
small-ecommerce/
├── index.html    # 主程式（HTML + CSS + JS 全部內嵌）
└── README.md     # 本說明文件
```

## 🎨 設計系統

| 用途 | 色碼 | 說明 |
|------|------|------|
| 主色（深藍） | `#1A1A2E` | Header、Footer、按鈕、分類 active 狀態 |
| 背景灰 | `#EAEAEA` | 邊框、分隔線、次要背景 |
| CTA 紅色 | `#E94560` | 主要行動呼籲按鈕、價格、標籤 |
| 字體 | Noto Sans TC | Google Fonts CDN 載入 |

## 📦 商品資料結構

商品資料定義在 `index.html` 內 `<script>` 區塊的 `products` 陣列中：

```js
const products = [
  {
    id: 1,                       // 唯一識別碼（數字）
    name: '經典素面短Tee',         // 商品名稱
    category: '服飾',             // 分類名稱（會自動產生分類篩選）
    price: 590,                  // 售價（數字，單位：新台幣）
    originalPrice: 790,          // 原價（可選，設為 null 則不顯示）
    description: '100% 純棉...',  // 商品敘述（顯示於詳情彈窗）
    image: null,                 // 圖片 URL（可選，null 則顯示文字佔位）
    tag: '熱賣',                  // 標籤（可選，顯示於卡片左上角）
  },
  // ... 更多商品
];
```

### 如何新增/修改商品

1. 打開 `index.html`，搜尋 `const products = [`
2. 依照上方格式新增或修改物件
3. 重新整理頁面即可看到變更
4. **分類按鈕會自動根據 `category` 欄位產生**，不需手動維護分類列表

### 圖片處理

- `image: null` → 顯示漸層背景 + 商品名稱文字的佔位圖
- `image: "https://example.com/photo.jpg"` → 顯示實際圖片（使用 `object-fit: cover`）

## 🛒 購物車邏輯

### 狀態管理

- 購物車資料儲存在瀏覽器的 **localStorage**（key: `neuxa_cart`）
- 頁面載入時自動從 localStorage 讀取，購物車內容在關閉瀏覽器後仍會保留
- 每當購物車變更（新增/移除/修改數量），自動寫入 localStorage

### 購物車資料格式

```js
// localStorage 中的 cart 陣列
[
  {
    id: 1,            // 對應 products 中的 id
    name: '經典素面短Tee',
    price: 590,
    image: null,
    qty: 2,           // 購買數量
  },
  // ...
]
```

### 核心函式

| 函式 | 說明 |
|------|------|
| `loadCart()` | 從 localStorage 載入購物車 |
| `saveCart()` | 寫入 localStorage 並更新 badge |
| `addToCart(id, qty)` | 加入商品（已存在則增加數量） |
| `removeFromCart(id)` | 移除商品 |
| `updateQty(id, newQty)` | 更新數量（≤0 則移除） |
| `clearCart()` | 清空購物車 |
| `getCartTotal()` | 計算購物車總金額 |
| `getCartCount()` | 計算購物車商品總數量 |

## 💳 結帳流程

```
購物車 → 點擊「前往結帳」→ 填寫表單 → 驗證 → POST /api/order → 訂單確認畫面
```

### 表單欄位

| 欄位 | 驗證規則 |
|------|----------|
| 姓名 | 必填，至少 2 個字 |
| 電話 | 必填，6-20 位數字/符號 |
| Email | 必填，格式驗證 |
| 地址 | 必填，至少 5 個字 |
| 運送方式 | 宅配到府（NT$60）/ 超商取貨（NT$40） |

### API 端點規格

訂單提交時會 POST 到 `/api/order`，Request body 格式：

```json
{
  "name": "王小明",
  "phone": "0912-345-678",
  "email": "user@example.com",
  "address": "台北市信義區...",
  "delivery": {
    "method": "home",
    "price": 60,
    "name": "宅配到府"
  },
  "items": [
    { "id": 1, "name": "經典素面短Tee", "price": 590, "qty": 2 }
  ],
  "subtotal": 1180,
  "deliveryFee": 60,
  "total": 1240
}
```

預期 Response：

```json
{
  "success": true,
  "orderId": "NX-XXXX-XXXX"
}
```

- 若 `res.ok === false`，會顯示 `data.message` 或預設錯誤訊息
- 成功後顯示訂單確認畫面，購物車自動清空

## 🔌 串接金流（綠界 / NewebPay）

模板目前 POST 到 `/api/order`，以下說明如何介接台灣常用的金流服務。

### 綠界科技 (ECPay)

#### 1. 後端建立訂單 API

在你的後端 `/api/order` 收到前端資料後：

```js
// Node.js 範例（使用綠界 SDK）
const ecpay_payment = require('ecpay_aio_nodejs');

// 1. 儲存訂單到資料庫，取得你的內部 order_id
const orderId = await saveOrderToDB(formData);

// 2. 建立綠界訂單參數
const params = {
  MerchantTradeNo: `NX${Date.now()}`,  // 20字內，不可重複
  MerchantTradeDate: new Date().toISOString().replace(/[^\d]/g, '').slice(0, 16),
  TotalAmount: formData.total,
  TradeDesc: 'NEUXA 商店訂單',
  ItemName: formData.items.map(i => `${i.name} x${i.qty}`).join('#'),  // # 分隔
  ReturnURL: 'https://your-domain.com/api/ecpay/return',
  OrderResultURL: 'https://your-domain.com/order/result',
  // 選擇付款方式
  ChoosePayment: 'ALL',  // ALL / Credit / ATM / CVS / BARCODE
  // 消費者資訊
  ClientBackURL: 'https://your-domain.com/order/' + orderId,
};

// 3. 產生綠界表單 HTML
const html = ecpay_payment.payment_client.aio_check_out_all(params);

// 4. 回傳給前端（不含實際金鑰的 HTML form）
res.json({ success: true, paymentHtml: html, orderId });
```

#### 2. 前端修改

在 `handleSubmitOrder` 的 `.then(data => { ... })` 中：

```js
.then(data => {
  if (data.paymentHtml) {
    // 將綠界表單插入頁面並自動提交，導向綠界付款頁
    const div = document.createElement('div');
    div.innerHTML = data.paymentHtml;
    document.body.appendChild(div);
    div.querySelector('form').submit();
  } else {
    showConfirmation(data.orderId);
    clearCart();
  }
})
```

#### 3. 綠界後端通知

綠界會在付款完成後 POST 到 `ReturnURL`：

```js
// /api/ecpay/return
app.post('/api/ecpay/return', (req, res) => {
  const { RtnCode, MerchantTradeNo, TradeAmt } = req.body;
  if (RtnCode === '1') {
    // 付款成功，更新訂單狀態
    await updateOrderStatus(MerchantTradeNo, 'paid');
  }
  res.send('1|OK');
});
```

### NewebPay 藍新金流

流程類似，主要差異在 API 參數名稱：

```js
// NewebPay 範例參數
const params = {
  MerchantOrderNo: orderNo,
  Amt: formData.total,
  ItemDesc: 'NEUXA 商店訂單',
  Email: formData.email,
  ReturnURL: 'https://your-domain.com/api/newebpay/return',
  NotifyURL: 'https://your-domain.com/api/newebpay/notify',
  ClientBackURL: 'https://your-domain.com/order/result',
};

// 使用 AES 加密後產生 POST form
const form = createMpgAesEncrypt(params, HashKey, HashIV);
```

> **重要**：金流 Key/IV 務必放在後端環境變數，不可寫在前端程式碼中。

### 非金流替代方案

如果暫時不需要線上金流，可以：
- **貨到付款**：訂單直接成立，後台人工確認後出貨
- **Line Pay / 街口** 手動轉帳：在確認頁面顯示轉帳資訊
- 修改 Confirmation 畫面顯示轉帳指示

## 📱 響應式設計

| 螢幕寬度 | 商品欄數 | 說明 |
|----------|----------|------|
| ≥ 1024px | 4 欄 | 桌面版 |
| 768px – 1023px | 3 欄 | 平板橫向 |
| < 768px | 2 欄 | 手機 / 平板直向 |
| < 400px | 2 欄（緊湊） | 小型手機 |

購物車側欄在 768px 以下自動變為全螢幕寬度。

## 🚀 部署

1. 將 `index.html` 放到任何靜態伺服器（Nginx、Apache、Netlify、Vercel、GitHub Pages）
2. 不需要建置步驟，不需要 npm install
3. 確保 `/api/order` 端點在後端正確設定（或用 mock server）

### 本地測試

```bash
# 使用 Python 簡易伺服器
cd small-ecommerce
python3 -m http.server 8080

# 或使用 Node.js
npx serve .
```

---

© 2025 NEUXA Store Template — MIT License
