# 📚 Bookstore

A small book catalogue built with **vanilla HTML, CSS and JavaScript**. Browse books, like them, add comments and mark your favorites – all changes are saved in the browser with `localStorage`.

Built as a project for the [Developer Akademie](https://developerakademie.com/).

**🔗 Live demo:** https://cristianjaraba.github.io/Bookstore/

<p align="center">
  <img src="assets/screenshots/bookstore.jpg" alt="Bookstore with book cards, likes and comments" width="85%" />
</p>

## ✨ Features

- **Book cards** rendered dynamically from a JSON-like data file (`scripts/books.js`) with title, author, year, genre and price
- **Likes:** click the heart to like or unlike a book; the counter updates instantly
- **Comments:** write a comment and add it to the book's comment list
- **Favorites:** mark books with the star and switch between "Alle Bücher" and "Nur Favorite"
- **Persistent data:** likes, comments and favorites are stored in `localStorage` and survive a page reload
- **Responsive layout** with self-hosted fonts (Figtree, WOFF2)

## 🛠 Tech stack

HTML5 · CSS3 · Vanilla JavaScript · localStorage · GitHub Pages

## 📁 Project structure

```
Bookstore/
├── index.html
├── script.js           # rendering, likes, comments, favorites, localStorage
├── scripts/
│   ├── books.js        # book data
│   └── templates.js    # HTML templates
├── styles/             # CSS split by topic
└── assets/             # fonts, icons, images
```

## 🚀 Run locally

No build step needed. Clone the repo and open `index.html` in your browser:

```bash
git clone https://github.com/cristianjaraba/Bookstore.git
```

## 👤 Author

**Cristian Jaraba Castilla** · [LinkedIn](https://www.linkedin.com/in/cristian-jaraba-castilla/) · [GitHub](https://github.com/cristianjaraba)
