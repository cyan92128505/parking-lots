# Park Tool - 停車場查詢系統

一個簡單的停車場查詢 API 和前端介面，提供即時停車場資訊查詢服務。

## 功能特色

- 查詢附近停車場資訊
- 即時顯示停車場剩餘車位
- 地圖顯示停車場位置
- 停車場詳細資訊（收費標準、營業時間等）

## 技術架構

### 前端
- React + TypeScript
- Tailwind CSS
- React Query（資料狀態管理）

### 後端
- Node.js / Express
- RESTful API 設計

### 資料庫
- PostgreSQL

## 安裝與執行

### 前置需求

- Node.js 22+
- npm 或 yarn

### 安裝步驟

```bash
# 複製專案
git clone <repository-url>
cd park-tool

# 安裝依賴
npm install

# 啟動開發伺服器
npm run dev
```

### 環境變數

建立 `.env` 檔案並設定以下變數：

```env
# API 設定
API_BASE_URL=http://localhost:3001
PORT=3000

# 資料庫連線
DATABASE_URL=your_database_url

# JWT 設定（如有需要）
JWT_SECRET=your_jwt_secret
```

## API 文件

### 停車場查詢

#### 取得所有停車場
```
GET /api/parking-lots
```

#### 依位置搜尋停車場
```
GET /api/parking-lots/search?lat={緯度}&lng={經度}&radius={半徑}
```

#### 取得單一停車場詳細資訊
```
GET /api/parking-lots/:id
```

### 回應格式

```json
{
  "success": true,
  "data": {
    "id": "string",
    "name": "停車場名稱",
    "address": "地址",
    "totalSpaces": 100,
    "availableSpaces": 45,
    "hourlyRate": 30,
    "latitude": 25.0330,
    "longitude": 121.5654
  }
}
```

## 專案結構

```
park-tool/
├── src/
│   ├── components/     # React 元件
│   ├── pages/          # 頁面元件
│   ├── services/       # API 服務
│   ├── hooks/          # 自訂 Hooks
│   ├── types/          # TypeScript 型別定義
│   └── utils/          # 工具函式
├── server/
│   ├── routes/         # API 路由
│   ├── controllers/    # 控制器
│   ├── models/         # 資料模型
│   └── middleware/     # 中介軟體
├── public/             # 靜態檔案
└── tests/              # 測試檔案
```

## 開發指令

```bash
# 開發模式
npm run dev

# 建置專案
npm run build

# 執行測試
npm test

# 程式碼檢查
npm run lint
```

## 授權條款

MIT License
