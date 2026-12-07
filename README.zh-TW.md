<p align="center">
  <img src="docs/images/icon.png" width="84" alt="記帳小幫手圖示">
</p>

<h1 align="center">記帳小幫手<br><sub>Money Manager</sub></h1>

<p align="center">
  簡單的 Android 記帳 App，按月記錄收入和支出！<br>
  <a href="https://play.google.com/store/apps/details?id=com.andrewchang.moneymanager"><b>到 Google Play 下載</b></a>
</p>

<p align="center"><a href="README.md">English</a> · <b>繁體中文</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-app-3ddc84?logo=android&logoColor=white" alt="Android App">
  <img src="https://img.shields.io/badge/Kotlin-7f52ff?logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Google%20Play-1K%2B%20downloads-414141?logo=googleplay&logoColor=white" alt="Google Play 下載 1,000 次以上">
</p>

<p align="center">
  <img src="docs/images/overview.png" width="23%" alt="每月總覽：收入、支出和結餘">
  <img src="docs/images/categories.png" width="23%" alt="選擇分類">
  <img src="docs/images/add.png" width="23%" alt="新增一筆">
  <img src="docs/images/chart.png" width="23%" alt="依分類畫出的支出圓餅圖">
</p>

## 功能

- **記帳**：選分類、輸入金額即可。支出有 30 種分類、收入有 11 種，各有圖示。
- **每月總覽**：收入、支出、結餘，以及每一筆明細。
- **支出分析**：依分類顯示當月支出的圓餅圖。
- **切換月份**：可查看任一年月，也能刪除記錯的項目。

資料存在手機中，不需註冊帳號。介面為繁體中文。

## 使用技術

| 項目 | 技術 |
|---|---|
| 語言 | Kotlin |
| 圖表 | [MPAndroidChart](https://github.com/PhilJay/MPAndroidChart) |
| 儲存 | `SharedPreferences` 搭配 [Gson](https://github.com/google/gson) |
| 分析 | Firebase Analytics |

## 關於此 repo

此 repo 是 App 的原始碼，對應 Android Studio 專案的 `app/src/main`：`java/` 為 Kotlin 程式，`res/` 為版面、圖示和字串。不含 Gradle 建置檔。

App 仍在 Google Play 上架，最後更新於 2020 年 6 月。
