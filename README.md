# Nike Landing Page

<div align="center">
  <img src="https://img.shields.io/badge/-React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
</div>

<div>
  <h3>A modern, responsive Nike landing page built with React, Vite, and Tailwind CSS</h3>
  <p>Showcasing beautiful UI design, smooth animations, and best practices in modern web development</p>
</div>

---
## 📋 Table of Contents

1. [🎯 Overview](#overview)
2. [✨ Features](#features)
3. [🛠️ Tech Stack](#tech-stack)
4. [🚀 Quick Start](#quick-start)
5. [📁 Project Structure](#project-structure)
6. [🎨 Customization](#customization)
7. [📜 Available Scripts](#available-scripts)
8. [🤝 Contributing](#contributing)
9. [📄 License](#license)

## 🎯 Overview

This project is a modern, fully responsive Nike landing page that demonstrates advanced web development techniques using React, Vite, and Tailwind CSS. The application showcases:

- **Responsive Design**: Optimized for all device sizes from mobile to desktop
- **Modern UI/UX**: Clean, professional design following current web design trends
- **Performance Optimized**: Built with Vite for fast development and optimized production builds
- **Component Architecture**: Modular, reusable React components for maintainability
- **Accessibility**: Following web accessibility standards for inclusive design

## ✨ Features

### 🎨 **Design & UI**
- **Hero Section**: Eye-catching hero area with dynamic shoe showcase
- **Popular Products**: Interactive product grid with hover effects
- **About Section**: Compelling brand story presentation
- **Special Offers**: Promotional sections with call-to-action elements
- **Customer Reviews**: Social proof through testimonials
- **Newsletter Signup**: Email collection with beautiful styling
- **Footer**: Comprehensive site navigation and contact information

### 🔧 **Technical Features**
- **Mobile-First Design**: Responsive across all screen sizes
- **Component Reusability**: Modular component architecture
- **Fast Loading**: Optimized images and code splitting
- **Clean Code**: Well-structured, documented, and maintainable codebase
- **Modern JavaScript**: ES6+ features and React hooks
- **CSS Utilities**: Tailwind CSS for rapid styling

## 🛠️ Tech Stack

| Technology | Purpose | Version |
|------------|---------|:-------:|
| **React** | Frontend Framework | ^18.2.0 |
| **Vite** | Build Tool & Dev Server | ^4.4.5 |
| **Tailwind CSS** | CSS Framework | ^3.3.3 |
| **ESLint** | Code Linting | ^8.45.0 |
| **PostCSS** | CSS Processing | ^8.4.27 |
| **Autoprefixer** | CSS Vendor Prefixes | ^10.4.14 |

### Additional Tools
- **Prettier**: Code formatting
- **ESLint Plugins**: React, React Hooks, Tailwind CSS
- **Google Fonts**: Montserrat & Palanquin typography 

## 🚀 Quick Start

### Prerequisites

Ensure you have the following installed on your machine:

- **Node.js** (version 16.0 or higher) - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js) or **pnpm** (recommended)
- **Git** - [Download here](https://git-scm.com/)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/nike_landing_page.git
   cd nike_landing_page
   ```

2. **Install dependencies**
   ```bash
   # Using npm
   npm install
   
   # Or using pnpm (recommended)
   pnpm install
   
   # Or using yarn
   yarn install
   ```

3. **Start the development server**
   ```bash
   # Using npm
   npm run dev
   
   # Or using pnpm
   pnpm dev
   
   # Or using yarn
   yarn dev
   ```

4. **Open your browser**
   
   Navigate to [http://localhost:5173](http://localhost:5173) to view the application.

### Build for Production

```bash
# Create production build
npm run build

# Preview production build
npm run preview
```

## 📁 Project Structure

```
nike_landing_page/
├── public/                 # Static assets
├── src/
│   ├── assets/             # Images and icons
│   │   ├── icons/          # SVG icons
│   │   └── images/         # Product images and backgrounds
│   ├── components/         # Reusable UI components
│   │   ├── Button.jsx      # Custom button component
│   │   ├── Nav.jsx         # Navigation component
│   │   ├── PopularProductCard.jsx
│   │   ├── ReviewCard.jsx   # Customer review cards
│   │   ├── ServiceCard.jsx  # Service feature cards
│   │   ├── ShoeCard.jsx     # Product showcase cards
│   │   └── index.js        # Component exports
│   ├── constants/          # App constants and data
│   │   └── index.js        # Navigation links, products, etc.
│   ├── sections/           # Page sections
│   │   ├── Hero.jsx        # Landing hero section
│   │   ├── PopularProducts.jsx
│   │   ├── SuperQuality.jsx
│   │   ├── Services.jsx     # Services section
│   │   ├── SpecialOffer.jsx
│   │   ├── CustomerReviews.jsx
│   │   ├── Subscribe.jsx    # Newsletter section
│   │   ├── Footer.jsx       # Site footer
│   │   └── index.js        # Section exports
│   ├── App.jsx             # Main app component
│   ├── index.css           # Global styles + Tailwind
│   └── main.jsx            # App entry point
├── index.html              # HTML template
├── package.json            # Dependencies and scripts
├── tailwind.config.js      # Tailwind configuration
├── postcss.config.js       # PostCSS configuration
└── vite.config.js          # Vite configuration
```

## 🎨 Customization

### Tailwind Configuration

The project uses a custom Tailwind configuration with:
- **Custom Colors**: Primary branding colors defined in `tailwind.config.js`
- **Typography**: Montserrat and Palanquin font families
- **Responsive Breakpoints**: Custom breakpoints for different screen sizes
- **Custom Utilities**: Padding, margin, and text utilities

### Adding New Sections

1. Create a new component in `src/sections/`
2. Export it from `src/sections/index.js`
3. Import and use it in `App.jsx`

### Modifying Styles

- **Global styles**: Edit `src/index.css`
- **Component styles**: Use Tailwind classes directly in JSX
- **Custom utilities**: Add to `tailwind.config.js`

## 📜 Available Scripts

| Script | Command | Description |
|--------|---------|-------------|
| **Development** | `npm run dev` | Start development server with hot reload |
| **Build** | `npm run build` | Create optimized production build |
| **Preview** | `npm run preview` | Preview production build locally |
| **Lint** | `npm run lint` | Check code for linting errors |

### Script Details

- **`dev`**: Starts Vite development server on `http://localhost:5173`
- **`build`**: Creates optimized production files in `dist/` folder
- **`preview`**: Serves the production build for local testing
- **`lint`**: Runs ESLint with zero warnings tolerance

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

### Getting Started
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Make your changes
4. Run tests: `npm run lint`
5. Commit changes: `git commit -m 'Add amazing feature'`
6. Push to branch: `git push origin feature/amazing-feature`
7. Open a Pull Request

### Code Standards
- Follow existing code style
- Use meaningful commit messages
- Add comments for complex logic
- Ensure responsive design
- Test on multiple browsers

### Development Guidelines
- **Components**: Keep components small and focused
- **Styling**: Use Tailwind CSS utilities
- **Naming**: Use descriptive component and function names
- **Files**: Organize files logically in appropriate directories

## 🛠️ Troubleshooting

### Common Issues

**Development server won't start**
- Ensure Node.js version 16+ is installed
- Delete `node_modules` and run `npm install` again
- Check if port 5173 is already in use

**Styles not loading**
- Verify `src/index.css` imports Tailwind directives
- Check `main.jsx` imports `index.css`
- Ensure Tailwind config is properly set up

**Build fails**
- Run `npm run lint` to check for code issues
- Verify all imports are correct
- Check for missing dependencies

**Images not displaying**
- Verify image paths in `src/assets/images/`
- Check import statements in components
- Ensure images are properly exported from index files

### Performance Tips
- Use `import()` for code splitting large components
- Optimize images before adding to assets
- Remove unused Tailwind classes
- Use React.memo() for expensive components

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Nike** - For design inspiration
- **Tailwind CSS** - For the amazing utility-first CSS framework
- **React** - For the powerful component-based architecture
- **Vite** - For the lightning-fast build tool
- **JavaScript Mastery** - For the educational content and tutorials

---
<p>If you found this project helpful, please consider giving it a ⭐!</p>
<div align="center">

---

  <p>Built with ❤️ by <strong>Siddhartha</strong></p>
  <p><a href="https://github.com/siddharthachoudhary">GitHub</a> | <a href="https://www.linkedin.com/in/siddharthachoudhary/">LinkedIn</a> | <a href="https://twitter.com/siddharthachoudh">Twitter</a></p>
</div>
 
