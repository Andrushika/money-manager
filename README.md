<p align="center">
  <img src="docs/images/icon.png" width="84" alt="Money Manager icon">
</p>

<h1 align="center">Money Manager<br><sub>記帳小幫手</sub></h1>

<p align="center">
  A simple Android app for keeping track of what you spend and earn, month by month!<br>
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

- **Log spending or income** by picking a category and typing the amount. There are 30 spending categories and 11 income categories, each with its own icon.
- **See each month at a glance**: income, spending and what's left, with every entry listed below.
- **Find out where the money went** with a pie chart of the month's spending by category.
- **Jump to any month** of any year, and delete an entry if you made a mistake.

Your records are saved on your phone, and there is no account to sign up for. The interface is in Traditional Chinese.

## Built with

| Part | Used |
|---|---|
| Language | Kotlin |
| Charts | [MPAndroidChart](https://github.com/PhilJay/MPAndroidChart) |
| Storage | `SharedPreferences` with [Gson](https://github.com/google/gson) |
| Analytics | Firebase Analytics |

## About this repository

This is the app's source code: the Kotlin classes in `java/` and the layouts, icons and strings in `res/`, as they sit in an Android Studio project's `app/src/main`. The Gradle build files are not included.

The app is on Google Play; its last update there was in June 2020.
