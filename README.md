# 🍸 Sip-Worthy: Premium Cocktail Landing Page

![Status](https://img.shields.io/badge/Status-Production%20Ready-success?style=for-the-badge)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-%2388CE02.svg?style=for-the-badge&logo=greensock&logoColor=white)

A high-end, cinematic landing page designed for a premium cocktail brand or craft bar. This project focuses on delivering an immersive user experience through buttery-smooth scroll animations, glassmorphic UI elements, and a sleek, dark-themed aesthetic. 

---

## 🚀 Features

* **Cinematic Scroll Animations:** Utilizes GSAP ScrollTrigger to pin sections, scale images, and fade in elements sequentially as the user scrolls.
  
* **Interactive Drink Carousel:** A custom-built slider allowing users to navigate through the cocktail menu seamlessly
  
* **Premium Aesthetic UI:** Implements modern web design trends including glassmorphism (frosted glass effects), custom typography, and high-contrast color palettes (Dark/Yellow).
  
* **Flawless Responsiveness:** Layouts and animations adapt perfectly from ultra-wide desktop monitors down to mobile devices.

---

## 🛠️ Tech Stack

* **Frontend Framework:** React.js
  
* **Styling:** Tailwind CSS v4
  
* **Animation Engine:** GSAP (GreenSock Animation Platform) + `@gsap/react`
  
* **Responsive Utilities:** `react-responsive` (for JS-level breakpoints)
  
* **Build Tool:** Vite 

---

## 🧠 Engineering Highlights

* **Dynamic GSAP Calculations:** Unlike basic CSS animations, this project dynamically adjusts animation start and end points based on the user's device. Using JS media queries, the GSAP timelines calculate exact scroll depths to prevent layout shifts on mobile browsers.
  
* **Clean Tailwind Architecture:** Complex visual styles (like frosted glass navigation tabs and multi-layered gradient backgrounds) are abstracted into CSS files using Tailwind's `@apply` directive. This keeps the React component files clean, readable, and highly maintainable.
  
* **Smart Component Rendering:** The UI is largely data-driven, utilizing `constants` files to map over feature lists and cocktail data, adhering to DRY (Don't Repeat Yourself) principles.

---

## 📁 Folder Structure

```text
├── public/
│   └── images/            # Static image assets (cocktails, arrows, icons)
├── src/
│   ├── components/        # Reusable React components (Art, Hero, Carousel)
│   ├── constants/         # Static data arrays (featureLists, cocktail data)
│   ├── index.css          # Global styles and Tailwind @apply directives
│   ├── App.jsx            # Main application layout
│   └── main.jsx           # React entry point
├── package.json
├── tailwind.config.js     # Custom Tailwind configuration (fonts, colors)
└── README.md
```

---

## Getting Started

### 1. Clone the repository
git clone [https://github.com/K01J10W19/CocktailsLandingPage.git]
cd CocktailsLandingPage

### 2. Install dependencies
npm install

### 3. Start development server (Laboratory Mode)
npm run dev

### 4. Build for production (Factory Check)
npm run build

---

## Responsive Strategy

### Achieving a flawless look across devices requires a two-pronged approach in this project:

* **CSS-Level (Tailwind)**: Mobile-first utility classes dictate the layout geometry. We use Tailwind's `md:`, `lg:`, and `xl:` prefixes to handle structural shifts, such as moving from vertical stacks on mobile to horizontal flexbox layouts on desktop.

* **JS-Level (React-Responsive & GSAP)**: Because physical scroll distance dictates animation timing, CSS alone isn't enough. We utilize the `useMediaQuery` hook to detect the user's device and pass specific string values (`top top` vs `top 20%`) directly into our GSAP ScrollTrigger configuration, ensuring animations never finish too early or start too late on smaller screens.
