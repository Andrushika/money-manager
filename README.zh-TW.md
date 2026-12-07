<p align="center">
  <img src="docs/images/icon.png" width="84" alt="記帳小幫手圖示">
</p>

<h1 align="center">記帳小幫手<br><sub>Money Manager</sub></h1>

<p align="center">
  一個簡單的 Android 記帳 App，一個月一個月地記下花了多少、賺了多少！<br>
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

## 可以做什麼

- **記一筆支出或收入**：選好分類、輸入金額就完成了。支出有 30 種分類、收入有 11 種，每一種都有自己的小圖示。
- **一眼看完這個月**：收入、支出和結餘放在最上面，下面列出每一筆。
- **看看錢都花去哪了**：圓餅圖會把這個月的支出依分類切好。
- **跳到任何一個月**，記錯的也可以直接刪掉。

紀錄都存在手機裡，不用註冊帳號。介面是繁體中文。

## 用到的東西

| 部分 | 使用 |
|---|---|
| 語言 | Kotlin |
| 圖表 | [MPAndroidChart](https://github.com/PhilJay/MPAndroidChart) |
| 儲存 | `SharedPreferences` 搭配 [Gson](https://github.com/google/gson) |
| 分析 | Firebase Analytics |

## 關於這個 repo

這裡放的是 App 的原始碼：`java/` 裡的 Kotlin 類別，以及 `res/` 裡的版面、圖示和字串，也就是 Android Studio 專案中 `app/src/main` 的內容。Gradle 的建置檔沒有放進來。

App 目前還在 Google Play 上，最後一次更新是 2020 年 6 月。
