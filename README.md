# 🚴 MyBiKE — Modern Bicycle Landing Page

**MyBiKE** is a single-page marketing website (landing page) designed for a fictional bicycle sales and rental service. This project was developed to demonstrate strong proficiency in clean, adaptive front-end architecture using foundational web technologies.

The application features a modern, multi-section layout with a focus on presenting product details and interactive contact forms.

👉 **[Live Demo](https://Julia-Hertseva.github.io/my-bike/)**

---

## ✨ Architectural Highlights

This project emphasizes a **modern and scalable CSS architecture** using clean structure and best practices.

### 📂 Modular SCSS Structure

- Organized in a **modular file system** (`main.scss`)
- Clear separation of concerns via:
  - `variables.scss`
  - `mixins.scss`
  - component-specific styles
- Easier maintenance, flexibility, and scalability

### 🧩 BEM Methodology

- Class naming follows **BEM convention**
- Provides:
  - Isolation of styles
  - Improved readability
  - Predictable component behavior

### 🧮 Custom Adaptive Grid System

The layout is powered by a **custom CSS grid** logic based on SCSS mixins.

Responsive column structure:

| Device     | Columns |
|------------|---------|
| Mobile     | 2       |
| Tablet     | 6       |
| Desktop    | 12      |

- Multi-breakpoint approach ensures dynamic adaptation of components
- Designed for **consistency** and **pixel-perfect layout control**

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
