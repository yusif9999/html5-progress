# 📦 html5-progress: FastCargo Tracking Page

A cargo tracking page built with **HTML5 and CSS only**, no JavaScript. It recreates the kind of screen you see after clicking "Track your package" in an online store's shipping email.

🔗 **Live Demo:** [yusif9999.github.io/html5-progress](https://yusif9999.github.io/html5-progress/)

> FastCargo is a fictional company. All names, numbers and addresses on the page are sample data.

---

## ✨ Features

- **Delivery progress bar:** `<progress>` shows how far along the shipment is.
- **Shipment history:** every step is numbered automatically with a **CSS counter** ("STEP 1", "STEP 2", ...).
- **Status styling:**
  - the current step is highlighted with an orange left border
  - the pending step is faded with `opacity` and shows a `wait` cursor
- **Package details table:** zebra-striped rows using `:nth-child(even)`.
- **Delivery satisfaction meter:** `<meter>` with `low`, `high` and `optimum` values, so its color depends on the score.
- **Machine-readable dates:** shipment times use `<time datetime="...">`.
- **Hover effects:** smooth `transition` on the navigation links and the "Copy" button.
- **Responsive layout:** on screens narrower than `768px` the two columns stack vertically.

---

## 🛠️ Built With

| Technology | Used for |
|---|---|
| **HTML5** | Semantic structure: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer` |
| **HTML5 elements** | `progress`, `meter`, `time` |
| **CSS3** | Float layout, counters, pseudo-classes and pseudo-elements, transitions, media queries, CSS nesting |
| **Font Awesome 7** | Icons (truck, route, box, phone, envelope, ...) |

---

## 📁 Project Structure

```
html5-progress/
├── index.html   # Page markup
├── style.css    # All styles
└── README.md
```

---

## 🚀 Getting Started

No installation or build step needed.

**1. Clone the repository**

```bash
git clone https://github.com/yusif9999/html5-progress.git
```

**2. Go into the folder**

```bash
cd html5-progress
```

**3. Open `index.html` in any modern browser.**

> An internet connection is needed for the icons, because Font Awesome loads from a CDN.

---

## 🧱 Page Layout

```
┌──────────────────────────────────────────────┐
│ header: logo + nav (Home, Find a Branch, ...) │
├──────────────────────────────────────────────┤
│ section: Tracking No, progress, status, date  │
├───────────────────────────────┬──────────────┤
│ article: Shipment History     │ aside:       │
│   STEP 1 → STEP 4             │ Package      │
│                               │ Details +    │
│                               │ meter        │
├───────────────────────────────┴──────────────┤
│ footer: contact info + copyright              │
└──────────────────────────────────────────────┘
```

---

## 📚 What I Practiced

- Using HTML5 semantic elements in the right place
- The `progress`, `meter` and `time` elements
- Automatic numbering with `counter-reset`, `counter-increment` and `content`
- Building a two-column layout with `float` and clearing it
- Pseudo-classes (`:hover`, `:nth-child`, `:last-child`) and pseudo-elements (`::before`)
- Transitioning more than one property: `transition: background-color .4s, color .4s;`
- A basic mobile layout with `@media`

---

## 🔮 Possible Improvements

- [ ] Use `<ol>` for the shipment steps, since their order matters
- [ ] Mark the current and pending steps with classes such as `.active` and `.pending` instead of `:nth-child(3)` and `:last-child`
- [ ] Wrap the estimated delivery date in a `<time>` element
- [ ] Use `<th>` for the labels in the package details table
- [ ] Center the header on small screens
- [ ] Make the "Copy" button work with JavaScript

---

## 👤 Author

**yusif9999**

- GitHub: [@yusif9999](https://github.com/yusif9999)

Built as a practice project while learning HTML5 and CSS. If you like it, feel free to give the repo a ⭐!
