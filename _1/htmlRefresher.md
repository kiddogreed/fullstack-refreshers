---
---
# 🚀 1-Day HTML Refresher

Welcome! This crash course is designed to sharpen your HTML skills in just one day. Whether you’re prepping for an interview, teaching, or building your own site, you’ll leave with practical know-how and a portfolio wireframe.

> **Schedule:**
>
> - 🌅 **Morning:** The Foundation (09:00 – 12:00)
> - 🥗 **Mid-Day:** Media & Connectivity (13:00 – 14:30)
> - ☕ **Afternoon:** Interactivity & Logic (14:45 – 17:00)
> - 🛠️ **Capstone Project:** Final Hour

---

## 🌅 Morning: The Foundation

**Learning Objectives:**
- Understand HTML document structure
- Use semantic tags for accessibility and SEO

### 1. The Anatomy of a Document
✔️ Start every page with a proper boilerplate to avoid "Quirks Mode."

**Essentials:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>
	...
</body>
</html>
```
- `<head>` vs `<body>`: Metadata vs content

### 2. Semantic HTML5 (The "Why" Matters)
✔️ Semantic tags help browsers, screen readers, and search engines understand your content.

**Structural Elements:**
`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`

**Text Level:**
- `<strong>` (importance) vs `<b>` (bold only)
- `<em>` (emphasis) vs `<i>` (italic only)

**Tip:** Use semantic tags instead of `<div>` for structure.

---

## 🥗 Mid-Day: Media & Connectivity

**Learning Objectives:**
- Add links and images with proper attributes
- Build lists and tables for organized content

### 3. Links and Images
✔️ Make your pages interactive and accessible.

**Attributes:**
- `href` (destination)
- `target="_blank"` (open in new tab)
- `alt` (describe images for accessibility)

**Pathing:**
- Absolute vs Relative paths (avoid broken images!)

### 4. Lists and Tables
✔️ Structure information for clarity.

**Lists:**
- `<ul>` (unordered)
- `<ol>` (ordered)
- `<dl>` (description list)

**Tables:**
```html
<table>
	<thead>
		<tr><th>Skill</th><th>Level</th></tr>
	</thead>
	<tbody>
		<tr><td>HTML</td><td>Expert</td></tr>
	</tbody>
</table>
```

---

## ☕ Afternoon: Interactivity & Logic

**Learning Objectives:**
- Build forms for user input
- Apply accessibility and SEO best practices

### 5. The Power of Forms
✔️ Forms let users interact with your site.

**Inputs:**
- `text`, `email`, `password`, `checkbox`, `radio`, `range`

**Validation:**
- Use `required`, `pattern`, and `type` for built-in checks

**Labels:**
- Always use the `for` attribute for accessibility

### 6. Best Practices & SEO
✔️ Make your site accessible and discoverable.

**Accessibility (A11y):**
- Use ARIA roles where needed
- Ensure logical tab order

**SEO Basics:**
- Use headings `<h1>`–`<h6>` correctly (only one `<h1>` per page)

---

## 🛠️ The "Capstone" Project (Final Hour)

**Challenge:** Wireframe a Personal Portfolio Page using zero CSS.

### Requirements

- Navigation bar
- "About Me" section with an image
- Table of your skills
- Functional "Contact Me" form

**Tips:**
- Focus on semantic structure
- Use placeholder text/images if needed
- Validate your form fields

---

## 🎯 Reflection & Next Steps

Congrats! You’ve refreshed your HTML skills and built a wireframe. Review your code, check accessibility, and plan your next steps—maybe add CSS or JavaScript tomorrow!