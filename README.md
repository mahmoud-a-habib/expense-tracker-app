# Expense Tracker App

A mobile and web system for tracking finishing-item expenses across 6 administrative buildings.

## What it does

- Tracks materials and labour expenses per building
- Attaches invoice photos to expense records
- Supports admin approval before expenses are finalized
- Shows per-building and overall dashboards
- Tracks received payments and exports reports to Excel

## Tech

Expo · React Native · TypeScript · Google Sheets · Google Apps Script · Google Drive

> Production code, credentials, and company data are private. This repository is a project showcase.

## Architecture

An Expo / React Native app for Android and a web version for iPhone share one backend: a Google Apps Script API that stores expense records in Google Sheets and invoice photos in Google Drive. Expenses go through admin PIN approval before they are finalized, and per-building and overall dashboards plus Excel export read from the same data.

```mermaid
flowchart TD
    A[Android app<br/>Expo and React Native] --> C[Google Apps Script API]
    B[Web version for iPhone] --> C
    C --> D[Google Sheets<br/>expense records]
    C --> E[Google Drive<br/>invoice photos]
    D --> F[Admin PIN approval]
    F --> G[Per-building and overall dashboards]
    D --> H[Excel export]
```

## Screenshots

![New expense — category](screenshots/01-new-expense-category.png)
![New expense — dark mode](screenshots/02-new-expense-dark.png)
![Expense values and invoice attachment](screenshots/03-expense-values.png)
