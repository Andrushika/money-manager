<p align="center">
  <img src="docs/images/icon.png" width="84" alt="Money Manager icon">
</p>

<h1 align="center">Money Manager<br><sub>記帳小幫手</sub></h1>

<p align="center">
  A simple Android app for tracking income and spending, month by month!<br>
  <a href="https://play.google.com/store/apps/details?id=com.andrewchang.moneymanager"><b>Get it on Google Play</b></a>
</p>

<p align="center"><b>English</b> · <a href="README.zh-TW.md">繁體中文</a></p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-app-3ddc84?logo=android&logoColor=white" alt="Android app">
  <img src="https://img.shields.io/badge/Kotlin-7f52ff?logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Google%20Play-1K%2B%20downloads-414141?logo=googleplay&logoColor=white" alt="Google Play: 1K+ downloads">
</p>

<p align="center">
  <img src="docs/images/overview.png" width="23%" alt="Monthly overview: income, spending and balance">
  <img src="docs/images/categories.png" width="23%" alt="Pick a category">
  <img src="docs/images/add.png" width="23%" alt="Add an entry">
  <img src="docs/images/chart.png" width="23%" alt="Pie chart of spending by category">
</p>

## What it does

- **Log entries**: pick a category and type the amount. There are 30 spending and 11 income categories, each with an icon.
- **Monthly overview**: income, spending, balance and every entry.
- **Spending breakdown**: a pie chart of the month's spending by category.
- **Any month**: switch to any month of any year, and delete entries made by mistake.

Data stays on the phone; no account needed. The interface is in Traditional Chinese.

## Built with

| Part | Used |
|---|---|
| Language | Kotlin |
| Charts | [MPAndroidChart](https://github.com/PhilJay/MPAndroidChart) |
| Storage | `SharedPreferences` with [Gson](https://github.com/google/gson) |
| Analytics | Firebase Analytics |

## About this repository

The app's source, as in an Android Studio project's `app/src/main`: Kotlin code in `java/`, layouts, icons and strings in `res/`. The Gradle build files are not included.

The app is still on Google Play; its last update was in June 2020.
