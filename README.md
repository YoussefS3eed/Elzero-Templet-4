# Dashboard Template - HTML & CSS

This is a practice project built following **Elzero Web School**'s tutorial series:  
[HTML And CSS Template 4](https://www.youtube.com/playlist?list=PLDoPjvoNmBAyGaRGzPVZCkYx5L7Mo9Tbh)

A modern, fully responsive admin dashboard template with multiple pages and a clean, professional design.

## 📌 About The Project

A complete dashboard interface suitable for admin panels, analytics, and management systems. It includes:

- **8 HTML pages**:
  - `index.html` – Main dashboard with widgets (welcome, quick draft, yearly targets, tickets, news, tasks, etc.)
  - `settings.html` – Site control, general info, security, social links, widgets control, backup manager
  - `profile.html` – User profile overview, skills, latest activities
  - `projects.html` – Project cards with progress bars and team members
  - `courses.html` – Course cards with instructor, stats, and price
  - `friends.html` – Friend cards with contact info, stats, and VIP badges
  - `files.html` – File manager with statistics and file cards
  - `plans.html` – Pricing plans comparison

- **Key components**:
  - Sidebar navigation with icons and active states
  - Top header with search and notifications
  - Responsive cards, tables, progress bars, toggles, radio buttons, checkboxes
  - Custom scrollbar styling
  - Utility-first CSS framework (`framework.css`) for spacing, colors, flexbox, grid
  - Master CSS (`master.css`) with all component styles

The design uses a clean color palette with blue, orange, green, red accents and a light grey background.

## 🛠️ Built With

- HTML5
- CSS3 (Flexbox, Grid, CSS Variables, Media Queries, Keyframes)
- [Font Awesome 6](https://fontawesome.com/) (icons)
- [Google Fonts](https://fonts.google.com/) (Open Sans)
- [Normalize.css](https://necolas.github.io/normalize.css/) (included via `normalize.css`)

## 📁 File Structure

/ ├── index.html ├── settings.html ├── profile.html ├── projects.html ├── courses.html ├── friends.html ├── files.html ├── plans.html ├── css/ │ ├── master.css (main component styles) │ ├── framework.css (utility classes for spacing, colors, etc.) │ ├── normalize.css (CSS reset) │ └── all.min.css (Font Awesome icons) ├── images/ (all images and icons) │ ├── avatar.png │ ├── welcome.png │ ├── activity-01.png ... │ ├── course-01.jpg ... │ ├── friend-01.jpg ... │ ├── team-01.png ... │ ├── pdf.svg, avi.svg ... (file type icons) │ └── more... ├── webfonts/ (Font Awesome font files) └── README.md

> **Note:** The `all.min.css` file expects a `webfonts` folder in the root containing the icon fonts. Make sure to include it.

## 🚀 Getting Started

1. Clone or download the repository.
2. Preserve the folder structure exactly as shown above.
3. Open any `.html` file in your browser (start with `index.html`).

No build process or server required – it's pure static HTML/CSS.

## ✨ Key Features

- **Fully responsive** – adapts to mobile, tablet, and desktop.
- **Custom utility classes** – `framework.css` provides reusable classes for margin, padding, colors, flex, grid, etc.
- **Interactive elements** – hover effects on cards, buttons, and icons; custom toggles and radio buttons.
- **Modular design** – each page is self-contained but shares common styles.
- **Accessibility** – semantic HTML and focus states.

## 📝 Credits

- Tutorial by [Elzero Web School](https://elzero.org/)
- Icons by [Font Awesome](https://fontawesome.com/)
- Fonts by [Google Fonts](https://fonts.google.com/)

## 📄 License

This project is for educational purposes only. All rights belong to their respective owners.
