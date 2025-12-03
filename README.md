# 🚴 MyBiKE — Modern Bicycle Landing Page

**MyBiKE** is a single-page marketing website (landing page) designed for a fictional bicycle sales and rental service. This project was developed to demonstrate strong proficiency in clean, adaptive front-end architecture using foundational web technologies.

The application features a modern, multi-section layout with a focus on presenting product details and interactive contact forms.

🔗 **Live Demo:** https://julia-hertseva.github.io/my-bike/
📂 **Repository:** https://github.com/Julia-Hertseva/my-bike

---

✨ Architectural Highlights

This project emphasizes modern and scalable CSS architecture:

Modular SCSS Structure:

Styles are imported and organized using a modular file system (main.scss).

Separation of concerns is maintained with dedicated files for utilities (variables.scss, mixins.scss) and specific blocks.

BEM Methodology:

All CSS class names follow the Block-Element-Modifier (BEM) convention, ensuring style isolation, readability, and predictability.

Custom Adaptive Grid System:

The layout is driven by a custom, robust CSS Grid approach defined within the SCSS mixins.

The grid system utilizes multi-breakpoint definitions to manage column layout dynamically:

Mobile: 2 columns
Tablet: 6 columns
Desktop: 12 columns

---

## ✨ Features

- Fully responsive layout (mobile-first)
- Modern, clean UI based on real product landing pages
- Smooth navigation with anchor links
- Product section with featured bikes
- Detailed section describing key features
- Contact form with accessibility in mind
- Mobile menu / burger navigation
- Semantic HTML & BEM methodology used
- Pixel-perfect design implementation (Based on [Figma Design File](https://www.figma.com/design/NZQAIydtHo5QkINyGLHNcq/BIKE-New-Version?node-id=0-1&p=f&t=vqEC9FDV57N89PMW-0))

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| **HTML5** | Semantic page structure and accessibility foundation |
| **SCSS (Sass)** | Modular and maintainable styles using a pre-processor |
| **JavaScript (Vanilla)** | Interactive elements, mobile menu toggles, and form interaction logic |
| **BEM naming** | Scalable CSS architecture for component-based styling |
| **Gulp** | Used as the build tool for compiling SCSS, minification, and managing assets |
| **GitHub Pages** | Deployment and hosting of the static site |

---

## ▶️ Installation & Usage

```bash
# Clone the repository
git clone https://github.com/Julia-Hertseva/my-bike

# Navigate to the project folder
cd my-bike

# Install dependencies:
npm install

# Run the project locally:
npm start
