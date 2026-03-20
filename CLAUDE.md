# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个纯前端单文件待办事项（Todo）应用，无需构建工具、无依赖、无后端。

## 开发与运行

直接用浏览器打开 `index.html` 即可：

```bash
# Windows
start index.html

# 或者用任意 HTTP 服务器（避免某些浏览器的本地文件限制）
python -m http.server 8080
```

## 架构

整个应用只有一个文件 `index.html`，包含三部分：

- **HTML 结构**：输入区、筛选栏、任务列表、清除按钮
- **CSS 样式**（`<style>`）：内嵌，使用 Flexbox 布局，含 `slideIn` 入场动画
- **JavaScript 逻辑**（`<script>`）：无框架，原生 DOM 操作

### 数据模型

任务存储在 `localStorage`（key: `todos_v1`），每条记录结构：

```js
{ id: Number, text: String, priority: 'high'|'medium'|'low', done: Boolean, createdAt: String }
```

### 核心函数

| 函数 | 作用 |
|------|------|
| `addTodo()` | 添加任务，写入 `todos` 数组并保存 |
| `toggleDone(id)` | 切换完成状态 |
| `deleteTodo(id)` | 删除单条任务 |
| `clearDone()` | 批量删除已完成任务 |
| `render()` | 根据当前 `filter` 重新渲染列表 |
| `save()` | 将 `todos` 持久化到 `localStorage` |
| `escapeHtml(str)` | XSS 防护，渲染用户输入前必须调用 |

### 渲染模式

`render()` 每次全量重建 `todoList.innerHTML`，不使用虚拟 DOM 或增量更新。筛选状态保存在模块级变量 `filter`（`'all'|'active'|'done'`）。

## 开发原则

先规划结构再写代码；按职责拆解模块；保持代码简约直观；如无必要不增加新代码；每次重构前确保逻辑闭环。