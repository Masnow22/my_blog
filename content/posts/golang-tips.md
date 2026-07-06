---
title: 'Go 语言实用技巧'
date: 2026-07-04
description: '日常开发中总结的几个 Go 小技巧'
tags: ['Go', '编程']
---

分享几个日常开发中常用的 Go 语言技巧。

## 1. 空结构体

使用 `struct{}` 可以节省内存，适合作为信号传递。

## 2. defer 的陷阱

`defer` 在函数返回时执行，注意参数求值时机。

## 3. interface nil 判断

`interface` 的 nil 判断需要同时检查类型和值。
