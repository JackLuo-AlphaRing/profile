# Personal Card Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a single self-contained `index.html` personal business card page for Jack.

**Architecture:** One HTML file with an inline `<style>` block. No JavaScript, no external dependencies. Full-viewport centered layout using CSS flexbox.

**Tech Stack:** HTML5, CSS3 (flexbox, custom properties)

---

### Task 1: Create index.html

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create the file with full content**

Create `/Users/jack/projects/profile/index.html` with the following content:

```html
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Jack</title>
  <style>
    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #ffffff;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      padding: 2rem;
    }

    .card {
      text-align: center;
      width: 100%;
      max-width: 400px;
    }

    .name {
      font-size: 2.5rem;
      font-weight: 700;
      color: #111;
      letter-spacing: -0.02em;
    }

    .divider {
      width: 60px;
      height: 1px;
      background: #e5e5e5;
      margin: 1.25rem auto;
    }

    .title {
      font-size: 1rem;
      color: #666;
      letter-spacing: 0.05em;
      text-transform: uppercase;
    }

    .bio {
      margin-top: 1.25rem;
      font-size: 1rem;
      color: #444;
    }
  </style>
</head>
<body>
  <div class="card">
    <h1 class="name">Jack</h1>
    <div class="divider"></div>
    <p class="title">Software Engineer</p>
    <p class="bio">大家好</p>
  </div>
</body>
</html>
```

- [ ] **Step 2: Open in browser to verify**

```bash
open index.html
```

確認：
- 姓名 "Jack" 置中顯示，粗體大字
- 細線分隔
- 職稱 "SOFTWARE ENGINEER" 灰色小字
- "大家好" 在下方
- 手機寬度也正常顯示（可用 DevTools 縮小視窗測試）

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add personal card page"
```
