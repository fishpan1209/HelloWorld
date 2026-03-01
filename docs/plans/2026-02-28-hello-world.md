# Hello World Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Create a single `index.html` that displays a styled "Hello, World!" centered on the page.

**Architecture:** One self-contained HTML file with inline CSS. No build step, no dependencies — open directly in a browser.

**Tech Stack:** HTML5, CSS3 (flexbox, CSS gradient)

---

### Task 1: Create index.html

**Files:**
- Create: `index.html`

**Step 1: Create the file with HTML5 boilerplate**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Hello World</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background-color: #1a1a2e;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      font-family: sans-serif;
    }

    h1 {
      font-size: 4rem;
      background: linear-gradient(135deg, #a78bfa, #60a5fa);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }
  </style>
</head>
<body>
  <h1>Hello, World!</h1>
</body>
</html>
```

**Step 2: Verify it works**

Open `index.html` in a browser.
Expected: Dark background, "Hello, World!" centered with a purple-to-blue gradient.

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add styled hello world page"
```
