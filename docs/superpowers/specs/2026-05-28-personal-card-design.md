# Personal Card Page Design

**Date:** 2026-05-28  
**Status:** Approved

## Overview

A single-page personal business card website for Jack. Minimal, static, no dependencies.

## Goals

- Display personal identity (name, title, bio) in a clean card layout
- Work on all screen sizes without JavaScript
- Zero external dependencies — one self-contained `index.html`

## Content

| Field | Value |
|-------|-------|
| Name | Jack |
| Title | Software Engineer |
| Bio | 大家好 |

## Layout

Vertically and horizontally centered card on a white full-screen background.

```
┌─────────────────────────┐
│                         │
│          Jack           │
│  ───────────────────    │
│    Software Engineer    │
│                         │
│         大家好           │
│                         │
└─────────────────────────┘
```

Card width: 400px (max), responsive on mobile.

## Visual Specification

- **Background:** `#ffffff`
- **Card:** no border, no shadow — blends into background
- **Name:** `font-size: 2.5rem`, `font-weight: 700`, `color: #111`
- **Divider:** `1px solid #e5e5e5`, width `60px`, centered
- **Title:** `font-size: 1rem`, `color: #666`, `letter-spacing: 0.05em`
- **Bio:** `font-size: 1rem`, `color: #444`
- **Font stack:** `-apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`

## Technical

- Single file: `index.html`
- Pure HTML + inline `<style>` block
- No JavaScript
- No external fonts or libraries
- Responsive via `max-width` + `padding`
