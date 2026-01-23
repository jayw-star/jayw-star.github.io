# Multilingual Setup Guide

This blog supports both **English** and **Chinese (Simplified)** with a **Language Switcher**!

## How It Works

The blog now has a **language switcher** in the sidebar with two buttons:
- 🇬🇧 **EN** - Shows only English posts
- 🇨🇳 **中文** - Shows only Chinese posts

### Technical Implementation

1. **Separate Index Pages:**
   - `index.html` - Default page (English)
   - `index-en.html` - English posts only
   - `index-zh.html` - Chinese posts only

2. **Language Filtering:**
   - Each index page has a `lang` field in its front matter
   - The home layout filters posts to match the page's language
   - Only posts with matching `lang` field are displayed

3. **UI Localization:**
   - Chirpy theme uses locale files in `_data/locales/`
   - Includes `en.yml` and `zh-CN.yml` for UI elements
   - Per-post language specification using front matter

## Creating Posts in Different Languages

### English Post

Create a file: `_posts/YYYY-MM-DD-title-en.md`

```yaml
---
title: Your English Title
date: 2026-01-23 00:00:00 +0000
categories: [Category]
tags: [tag1, tag2]
lang: en
---

Your English content here...
```

### Chinese Post

Create a file: `_posts/YYYY-MM-DD-title-zh.md`

```yaml
---
title: 你的中文标题
date: 2026-01-23 00:00:00 +0000
categories: [分类]
tags: [标签1, 标签2]
lang: zh-CN
---

你的中文内容...
```

## Default Site Language

The default language is set in `_config.yml`:

```yaml
lang: en  # Change to 'zh-CN' for Chinese as default
```

This affects:
- Site-wide UI elements (sidebar, buttons, labels)
- Posts without a `lang` field will inherit this

## Language-Specific Features

When you set `lang: zh-CN` in a post, it automatically:
- ✅ Changes UI labels to Chinese (首页, 分类, 标签, etc.)
- ✅ Formats dates in Chinese style
- ✅ Shows "文章" instead of "Post"
- ✅ Updates all buttons and navigation text

## Organizing Posts

### Option 1: Mixed Posts (Current Setup)
- English and Chinese posts appear together
- Readers can identify language by title or filename

### Option 2: Category-Based Organization
Create categories for each language:

**English posts:**
```yaml
categories: [English, Technology]
```

**Chinese posts:**
```yaml
categories: [中文, 技术]
```

## Static Pages (About, Archives, etc.)

For static pages like "About":
- Create **bilingual content** in one file (as shown in `_tabs/about.md`)
- Or keep them in the default language

## Switching Default Language

To make Chinese the default:

```yaml
# _config.yml
lang: zh-CN
```

Then restart Jekyll server.

## Examples

Check these example posts:
- `_posts/2026-01-23-welcome-en.md` - English post
- `_posts/2026-01-23-welcome-zh.md` - Chinese post

## Tips

1. **Filename convention**: Use `-en` or `-zh` suffix for clarity
2. **Consistent dates**: Use same date for translated posts
3. **Categories**: Can be in English or Chinese
4. **Tags**: Can be mixed or language-specific
5. **URL structure**: Posts will have language-specific URLs based on title

## Available Locales

Chirpy supports these languages out of the box:
- `en` - English
- `zh-CN` - Chinese (Simplified)
- `zh-TW` - Chinese (Traditional)
- And 30+ more languages!

Check `_data/locales/` for all available options.

---

Happy blogging in multiple languages! 🌏
