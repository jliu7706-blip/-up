# JJS Cult Inc. 赦就教

現代心靈寄託工具。透過「贖罪券」緩解您的焦慮。

## 部署到 Vercel

這是一個純前端展示網站，可以直接部署到 Vercel。

### 方法一：使用 Vercel CLI（最簡單）

1. 在 Replit Shell 中執行：
```bash
npx vercel
```

2. 按照提示操作：
   - 登入 Vercel 帳號
   - 選擇專案設定
   - 等待部署完成

### 方法二：透過 GitHub + Vercel

1. 將程式碼推送到 GitHub
2. 在 Vercel 匯入專案
3. 設定 Output Directory 為 `dist/public`
4. 點擊 Deploy

## 本地開發

```bash
npm install
npm run dev:client
```

## 建置

```bash
npm run build
```

建置後的檔案會在 `dist/public` 目錄。
