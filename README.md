# 🎓 EduGuide — Find the Best Educational Institutions

A clean, responsive landing site that helps students in Uzbekistan **find and compare schools, training centers and universities.** 🔍 Search by name, filter by type and city, open a card for full details, and switch between light and dark mode 🌙.

Plain **HTML, CSS and JavaScript**. No build step, no frameworks, no dependencies. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Dark%20mode-supported-6C5CE7.svg?style=for-the-badge" alt="Dark mode">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 How to Use](#-how-to-use)
- [🚀 Getting Started](#-getting-started)
- [➕ Adding an Institution](#-adding-an-institution)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 🔍 **Live search** by institution name or description: results update while you type.
- 🏫 **Filters** by type (school, training center, university) and by city (Tashkent, Samarkand, Bukhara, Andijan, Namangan, Karshi).
- 🧱 **Grid or list view** for the institution cards.
- ⭐ **Rating cards** with stars, review count, founding year, student count and graduation rate.
- 🪟 **Details modal** with address, phone, website and key numbers. Closes with ✕, a click outside or `Esc`.
- ➕ **Load More** button that shows six more institutions at a time.
- 📊 **Animated counters** in the hero section.
- 💬 **Testimonials** and a **Why choose us** feature grid.
- 🌙 **Light and dark theme**, remembered in `localStorage`.
- 📱 **Mobile-friendly** layout with a burger menu, down to 360 px.
- 🔒 **No tracking:** everything runs in the browser, nothing is sent anywhere.

## 📸 Screenshots

### 🏠 Home

| Light | Dark |
| :---: | :---: |
| ![Home](./screenshots/home.png) | ![Home, dark mode](./screenshots/home-dark.png) |

### 🔍 Search and filters

| Search form | Filtered: universities in Tashkent |
| :---: | :---: |
| ![Search](./screenshots/search.png) | ![Filtered search](./screenshots/search-filtered.png) |

| Filtered results | Nothing found |
| :---: | :---: |
| ![Search results](./screenshots/search-results.png) | ![Empty search](./screenshots/search-empty.png) |

### 🏫 Institutions

| Grid | Dark mode |
| :---: | :---: |
| ![Institutions](./screenshots/institutions.png) | ![Institutions, dark mode](./screenshots/institutions-dark.png) |

**List view**

![List view](./screenshots/list-view.png)

| After "Load More" | Details modal |
| :---: | :---: |
| ![Load more](./screenshots/load-more.png) | ![Details modal](./screenshots/modal.png) |

| Details modal, dark | About |
| :---: | :---: |
| ![Details modal, dark mode](./screenshots/modal-dark.png) | ![About](./screenshots/about.png) |

### 💬 Testimonials, call to action and footer

| Testimonials | Call to action |
| :---: | :---: |
| ![Testimonials](./screenshots/testimonials.png) | ![Call to action](./screenshots/cta.png) |

![Footer](./screenshots/footer.png)

### 📱 Mobile

| Home | Menu | Search |
| :---: | :---: | :---: |
| ![Mobile home](./screenshots/mobile-home.png) | ![Mobile menu](./screenshots/mobile-menu.png) | ![Mobile search](./screenshots/mobile-search.png) |

| Institutions | Details | Dark mode |
| :---: | :---: | :---: |
| ![Mobile institutions](./screenshots/mobile-institutions.png) | ![Mobile details](./screenshots/mobile-modal.png) | ![Mobile dark mode](./screenshots/mobile-home-dark.png) |

## 🧭 How to Use

1. 🔍 Press **Find Institution** or scroll to the search card.
2. ⌨️ Type a name or a field (for example `IT`, `English`, `math`).
3. 🏫 Pick a type and a city. The list below updates at once.
4. 🪟 Click any card to open its details.
5. ➕ Press **Load More** to see the rest of the list.
6. 🌙 Use the moon/sun button in the navbar to switch the theme.

## 🚀 Getting Started

No installation is needed.

```bash
git clone https://github.com/Iqbolshoh/html-education-guide.git
cd html-education-guide
```

Then either open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## ➕ Adding an Institution

All data lives at the top of `assets/script.js`. Add an object to the `institutions` array:

```js
{
    id: 13,
    name: "New Academy",
    type: "center",            // school | center | university
    typeLabel: "Training Center",
    city: "tashkent",          // must match a value in the city filter
    cityLabel: "Tashkent",
    rating: 4.7,
    reviews: 120,
    description: "Short description shown on the card.",
    address: "Tashkent, Example street",
    phone: "+998 71 000 00 00",
    website: "example.uz",
    founded: 2020,
    students: 500,
    graduates: 90
}
```

## 🗂 Structure

```
html-education-guide/
├── index.html          # Page markup: navbar, hero, search, institutions, about, testimonials, CTA, footer, modal
├── assets/
│   ├── style.css       # Design tokens, light/dark themes, layout and responsive rules
│   └── script.js       # Data, rendering, search/filters, modal, theme toggle, counters
├── screenshots/        # Images used in this README
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🧱 **HTML5** — semantic sections and inline SVG icons
- 🎨 **CSS3** — custom properties for themes, grid/flex layouts, keyframe animations
- ⚙️ **Vanilla JavaScript** — no libraries
- 🔤 **Inter** font from Google Fonts

## 🤝 Contributing

Ideas and pull requests are welcome:

1. 🍴 Fork the repository
2. 🌿 Create a branch: `git checkout -b feature/my-idea`
3. 💾 Commit your changes: `git commit -m "feat: add my idea"`
4. 🚀 Push and open a pull request

Some ideas: sorting by rating, a compare view for two institutions, more cities, real institution data from an API.

## 📄 License

This project is licensed under the [MIT License](./LICENSE).

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
