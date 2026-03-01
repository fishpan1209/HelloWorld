# Hello World — Design Doc

**Date:** 2026-02-28

## Overview

A single `index.html` file that displays a styled "Hello, World!" page. No dependencies, no build step — open directly in any browser.

## Approach

Inline CSS (option A): all styles in a `<style>` block inside `<head>`.

## Design

- **File:** `index.html`
- **Structure:** HTML5 boilerplate with inline `<style>` and a centered `<h1>`
- **Styling:**
  - Dark background (`#1a1a2e`)
  - Text centered vertically and horizontally via flexbox
  - Soft blue/purple gradient on the heading text
- **Success criteria:** Open `index.html` in any browser and see a styled "Hello, World!" centered on the page
