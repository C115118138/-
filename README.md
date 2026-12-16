# 個人簡易記帳本

以 JavaFX 製作的桌面記帳工具，可作為 Java 課程專案或 GitHub 作品集。

## 功能
- 新增收入與支出紀錄
- 刪除紀錄（在明細列上按右鍵）
- 記錄日期、類型、分類、項目說明及金額
- 即時統計總收入、總支出及目前餘額
- 依分類篩選明細
- 使用 SQLite 儲存資料，重新開啟程式仍保留紀錄

## 使用技術
Java 17、JavaFX 21、Maven、SQLite

## 執行需求
先安裝 JDK 17（或更新版本）及 Maven 3.8（或更新版本）。在終端機確認：
```bash
java -version
mvn -version
```

## 執行程式
在 `pom.xml` 所在的專案根目錄執行：
```bash
mvn clean javafx:run
```
第一次執行會由 Maven 下載 JavaFX 與 SQLite 套件，請保持網路連線。資料庫 `bookkeeping.db` 會自動建立於執行目錄；不要刪除它，以免遺失資料。

## 上傳 GitHub
1. 登入 GitHub，建立新的 Repository，例如 `PersonalFinanceBookkeeping`。
2. 解壓縮專案，在專案根目錄開啟終端機。
3. 執行以下指令（請將網址中的帳號換成自己的 GitHub 使用者名稱）：
```bash
git init
git add .
git commit -m "Initial commit: JavaFX personal bookkeeping app"
git branch -M main
git remote add origin https://github.com/你的GitHub帳號/PersonalFinanceBookkeeping.git
git push -u origin main
```

## 專案結構
```text
PersonalFinanceBookkeeping/
├── pom.xml
├── README.md
├── .gitignore
└── src/main/
    ├── java/com/example/bookkeeping/
    │   ├── BookkeepingApp.java
    │   ├── Database.java
    │   └── Transaction.java
    └── resources/com/example/bookkeeping/style.css
```
