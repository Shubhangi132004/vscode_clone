# 🖥️ VS Code UI Clone

A pixel-perfect dark-theme clone of the Visual Studio Code interface — built from scratch using only **HTML** and **CSS**, no frameworks or JavaScript.

Live Demo → [Deploy link here after Netlify deploy]

---

## 📸 Preview

## ![the vscode image](<Screenshot 2026-06-22 235556-1.png>)

## 🛠️ Built With

- HTML5 — semantic layout with `nav`, `main`, `aside`, `section`, `footer`
- CSS3 — Flexbox layout, CSS variables, hover transitions, fixed positioning
- [Font Awesome 6.5](https://fontawesome.com/) — activity bar icons, file type icons, status bar icons

---

## 🏗️ Layout Breakdown

| Section       | Tag Used                        | Description                                           |
| ------------- | ------------------------------- | ----------------------------------------------------- |
| Top Navbar    | `<nav>`                         | Logo, menu items, search bar, window controls         |
| Activity Bar  | `<aside>`                       | Icon strip — Explorer, Search, Git, Debug, Extensions |
| File Explorer | `<section class="sidebar">`     | Folder tree with file type icons                      |
| Tab Bar       | `<div class="tabBar">`          | Open file tabs with active blue indicator             |
| Breadcrumb    | `<div class="breadcrumb">`      | File path display below tabs                          |
| Editor Area   | `<section class="mainSecLeft">` | Embedded CodePen as mock editor                       |
| Status Bar    | `<footer class="statusBar">`    | Branch, errors, encoding info — fixed at bottom       |

---

## ✨ Features

- Faithful dark theme using VS Code's exact color values (`#1e1e1e`, `#252526`, `#007acc`)
- Active icon highlight with blue left-border on activity bar
- File type color-coded icons (HTML orange, CSS blue, JS yellow)
- Hover effects on every interactive element
- Spinning sync icon in status bar using pure CSS `@keyframes`
- Fully responsive height using `calc(100vh - 35px - 22px)`

---

## 📁 File Structure

```
vscode-clone/
├── index.html
├── vscode.css
└── README.md
```

---

## 🚀 How to Run Locally

```bash
git clone https://github.com/Shubhangi132004/vscode-clone.git
cd vscode-clone
# Open index.html directly in your browser — no build step needed
```

---

## 🎯 What I Learned

- Structuring a complex multi-panel UI using **Flexbox** without any grid framework
- Using `calc()` for precise height management across nested sections
- Replicating real product UI with only vanilla HTML/CSS
- Embedding third-party content via `<iframe>` with transparency support
- Working with icon libraries via CDN for scalable vector icons

---

## 🔗 Connect

Built by **Shubhangi** — B.Tech AI & Data Science, MIT Chhatrapati Sambhajinagar  
GitHub: [@Shubhangi132004](https://github.com/Shubhangi132004)
