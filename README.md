# Nike Landing Page

<div align="center">
  <img src="https://img.shields.io/badge/-React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge" alt="License" />
</div>

<div align="center">
  <h3>A modern, responsive Nike landing page showcasing beautiful UI design and best practices</h3>
  <p>Built with React, Vite, and Tailwind CSS - demonstrating modern web development techniques</p>
</div>

<div align="center">
  
  [![GitHub issues](https://img.shields.io/github/issues/your-username/nike_landing_page)](https://github.com/your-username/nike_landing_page/issues)
  [![GitHub forks](https://img.shields.io/github/forks/your-username/nike_landing_page)](https://github.com/your-username/nike_landing_page/network)
  [![GitHub stars](https://img.shields.io/github/stars/your-username/nike_landing_page)](https://github.com/your-username/nike_landing_page/stargazers)
  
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
8. [🧪 Testing](#testing)
9. [🚢 Deployment](#deployment)
10. [🤝 Contributing](#contributing)
11. [🛡️ Security](#security)
12. [📄 License](#license)
13. [🙏 Acknowledgments](#acknowledgments)

## 🎯 Overview

This Nike Landing Page is a modern, fully responsive web application that showcases advanced front-end development techniques using React, Vite, and Tailwind CSS. The project demonstrates:

- **Modern Design**: Clean, professional UI following current design trends
- **Responsive Layout**: Optimized for all device sizes (mobile, tablet, desktop)
- **Performance**: Fast loading times with optimized assets and code splitting
- **Developer Experience**: Hot reload, fast builds, and excellent tooling
- **Best Practices**: Clean code architecture, accessibility, and SEO optimization

### 🎥 Demo

> **Live Demo**: [View the live application](https://your-demo-link.netlify.app) *(Update with your actual demo link)*

### 📸 Screenshots

<div align="center">
  <img src="https://via.placeholder.com/800x400/000000/FFFFFF?text=Desktop+View" alt="Desktop View" width="45%" />
  <img src="https://via.placeholder.com/400x600/000000/FFFFFF?text=Mobile+View" alt="Mobile View" width="25%" />
</div>

*Add your actual screenshots here*

## ✨ Features

### 🎨 **Design & User Experience**
- **Hero Section**: Dynamic shoe showcase with interactive elements
- **Product Gallery**: Beautiful product grid with hover effects and smooth transitions
- **Brand Storytelling**: Compelling "About Us" section highlighting Nike's quality and innovation
- **Special Promotions**: Eye-catching offer sections with clear call-to-action buttons
- **Customer Reviews**: Social proof through testimonials with rating system
- **Newsletter Signup**: Email collection with elegant form design
- **Comprehensive Footer**: Well-organized links and contact information

### 🔧 **Technical Features**
- **Responsive Design**: Mobile-first approach ensuring perfect display on all devices
- **Performance Optimized**: Fast loading with optimized images and efficient code
- **Accessibility**: WCAG compliant with proper ARIA labels and keyboard navigation
- **SEO Ready**: Semantic HTML structure and meta tags for search engine optimization
- **Modern JavaScript**: ES6+ features with React hooks and functional components
- **CSS Architecture**: Utility-first approach with Tailwind CSS for maintainable styles
- **Development Tools**: Hot reload, ESLint, Prettier for excellent developer experience

### 📱 **Responsive Breakpoints**
- **Mobile**: 320px - 768px (Optimized for touch interaction)
- **Tablet**: 768px - 1024px (Balanced layout for medium screens)
- **Desktop**: 1024px+ (Full-featured experience with wide layouts)
- **Wide Screen**: 1440px+ (Enhanced spacing for large displays)

## 🛠️ Tech Stack

| Technology | Purpose | Version | Documentation |
|------------|---------|:-------:|:-------------:|
| **React** | Frontend Framework | ^18.2.0 | [Docs](https://react.dev/) |
| **Vite** | Build Tool & Dev Server | ^4.4.5 | [Docs](https://vitejs.dev/) |
| **Tailwind CSS** | CSS Framework | ^3.3.3 | [Docs](https://tailwindcss.com/) |
| **ESLint** | Code Linting | ^8.45.0 | [Docs](https://eslint.org/) |
| **PostCSS** | CSS Processing | ^8.4.27 | [Docs](https://postcss.org/) |
| **Autoprefixer** | CSS Vendor Prefixes | ^10.4.14 | [Docs](https://autoprefixer.github.io/) |

### 📚 **Additional Tools & Libraries**
- **Prettier**: Code formatting for consistent style
- **Google Fonts**: Montserrat & Palanquin typography
- **ESLint Plugins**: React, React Hooks, Tailwind CSS specific rules
- **Vite Plugins**: React integration and optimization

### 🎨 **Design System**
- **Colors**: Custom Nike-inspired color palette
- **Typography**: Responsive text sizing with custom font families
- **Spacing**: Consistent padding and margin utilities
- **Shadows**: Custom shadow system for depth and elevation
- **Breakpoints**: Mobile-first responsive design approach

## 🚀 Quick Start

### Prerequisites

Ensure you have the following installed on your machine:

- **Node.js** (version 16.0 or higher) - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js) or **pnpm** (recommended)
- **Git** - [Download here](https://git-scm.com/)

### 📎 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/nike_landing_page.git
   cd nike_landing_page
   ```

2. **Install dependencies**
   ```bash
   # Using npm
   npm install
   
   # Or using pnpm (recommended for faster installs)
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

### 📺 Build for Production

```bash
# Create production build
npm run build

# Preview production build locally
npm run preview
```

The production files will be generated in the `dist/` directory.

## 📁 Project Structure

```
nike_landing_page/
├── .github/                    # GitHub specific files
│   ├── ISSUE_TEMPLATE/         # Issue templates
│   ├── workflows/              # GitHub Actions
│   └── PULL_REQUEST_TEMPLATE.md
├── public/                     # Static assets
├── src/
│   ├── assets/                 # Images and icons
│   │   ├── icons/              # SVG icons
│   │   └── images/             # Product images and backgrounds
│   ├── components/             # Reusable UI components
│   │   ├── Button.jsx          # Custom button component
│   │   ├── Nav.jsx             # Navigation component
│   │   ├── PopularProductCard.jsx
│   │   ├── ReviewCard.jsx       # Customer review cards
│   │   ├── ServiceCard.jsx      # Service feature cards
│   │   ├── ShoeCard.jsx         # Product showcase cards
│   │   └── index.js            # Component exports
│   ├── constants/              # App constants and data
│   │   └── index.js            # Navigation links, products, etc.
│   ├── sections/               # Page sections
│   │   ├── Hero.jsx            # Landing hero section
│   │   ├── PopularProducts.jsx
│   │   ├── SuperQuality.jsx
│   │   ├── Services.jsx         # Services section
│   │   ├── SpecialOffer.jsx
│   │   ├── CustomerReviews.jsx
│   │   ├── Subscribe.jsx        # Newsletter section
│   │   ├── Footer.jsx           # Site footer
│   │   └── index.js            # Section exports
│   ├── App.jsx                 # Main app component
│   ├── index.css               # Global styles + Tailwind
│   └── main.jsx                # App entry point
├── index.html                  # HTML template
├── package.json                # Dependencies and scripts
├── tailwind.config.js          # Tailwind configuration
├── postcss.config.js           # PostCSS configuration
├── vite.config.js              # Vite configuration
├── CONTRIBUTING.md             # Contribution guidelines
├── CODE_OF_CONDUCT.md          # Community guidelines
├── LICENSE                     # MIT License
└── SECURITY.md                 # Security policy
```

### 📂 Key Directories

- **`src/components/`**: Reusable UI components following atomic design principles
- **`src/sections/`**: Page-specific sections that compose the main layout
- **`src/assets/`**: Static assets organized by type (images, icons)
- **`src/constants/`**: Application constants, configuration, and mock data
- **`.github/`**: GitHub-specific files for automation and templates

## 🎨 Customization

### 🎨 Design Customization

**Colors**: Modify the color palette in `tailwind.config.js`
```javascript
colors: {
  'primary': "#ECEEFF",
  "coral-red": "#FF6452",
  "slate-gray": "#6D6D6D",
  "pale-blue": "#F5F6FF",
  "white-400": "rgba(255, 255, 255, 0.80)"
}
```

**Typography**: Update font families and sizes
```javascript
fontFamily: {
  palanquin: ['Palanquin', 'sans-serif'],
  montserrat: ['Montserrat', 'sans-serif'],
}
```

**Breakpoints**: Customize responsive breakpoints
```javascript
screens: {
  "wide": "1440px"
}
```

### 🔧 Adding New Components

1. Create component in `src/components/`
2. Export from `src/components/index.js`
3. Import and use in sections or main app

```javascript
// src/components/NewComponent.jsx
import React from 'react';

const NewComponent = ({ prop1, prop2 }) => {
  return (
    <div className="custom-styling">
      {/* Component content */}
    </div>
  );
};

export default NewComponent;
```

### 📄 Content Management

Update content in `src/constants/index.js`:
- **Navigation links**
- **Product data**
- **Service information**
- **Customer reviews**
- **Footer links**

## 📜 Available Scripts

| Script | Command | Description |
|--------|---------|-------------|
| **Development** | `npm run dev` | Start development server with hot reload at `localhost:5173` |
| **Build** | `npm run build` | Create optimized production build in `dist/` folder |
| **Preview** | `npm run preview` | Preview production build locally |
| **Lint** | `npm run lint` | Check code for linting errors (zero warnings policy) |

### 🔍 Script Details

- **`dev`**: Starts Vite development server with:
  - Hot Module Replacement (HMR)
  - Fast refresh for React components
  - Source maps for debugging
  - Automatic browser opening

- **`build`**: Creates production-ready files with:
  - Code minification and compression
  - Asset optimization
  - CSS purging for smaller file sizes
  - Tree shaking for unused code removal

- **`preview`**: Serves the production build locally for testing

- **`lint`**: Runs ESLint with strict rules:
  - React best practices
  - Modern JavaScript standards
  - Accessibility checks
  - Import/export validation

## 🧪 Testing

### 🔍 Quality Assurance

This project maintains high quality through:

**Automated Checks**:
- ✅ ESLint for code quality and consistency
- ✅ Build verification for production readiness
- ✅ GitHub Actions CI/CD pipeline

**Manual Testing Checklist**:
- [ ] Responsive design across all breakpoints
- [ ] Cross-browser compatibility (Chrome, Firefox, Safari, Edge)
- [ ] Accessibility compliance (keyboard navigation, screen readers)
- [ ] Performance optimization (Lighthouse scores)
- [ ] Image loading and optimization
- [ ] Form functionality and validation

### 🔭 Adding Tests

To add comprehensive testing to this project, consider:

```bash
# Install testing dependencies
npm install --save-dev @testing-library/react @testing-library/jest-dom vitest
```

**Recommended testing strategy**:
- Unit tests for components
- Integration tests for user workflows
- Visual regression tests for UI consistency
- Performance tests for loading times

## 🚢 Deployment

### 🚀 Quick Deploy Options

#### Netlify (Recommended)
1. Fork this repository
2. Connect to Netlify
3. Set build command: `npm run build`
4. Set publish directory: `dist`
5. Deploy automatically on push

#### Vercel
1. Import project to Vercel
2. Framework preset: Vite
3. Build command: `npm run build`
4. Output directory: `dist`

#### GitHub Pages
```bash
# Install gh-pages
npm install --save-dev gh-pages

# Add to package.json scripts
"deploy": "gh-pages -d dist"

# Build and deploy
npm run build
npm run deploy
```

### 🔧 Environment Variables

For production deployment, consider adding:
```env
VITE_API_URL=your_api_url
VITE_ANALYTICS_ID=your_analytics_id
```

## 🤝 Contributing

We welcome contributions from developers of all skill levels! This project follows standard open source practices.

### 🚀 Quick Contribution Guide

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make your changes** following our coding standards
4. **Test your changes**: `npm run lint && npm run build`
5. **Commit**: `git commit -m 'feat: add amazing feature'`
6. **Push**: `git push origin feature/amazing-feature`
7. **Open a Pull Request**

### 📜 Documentation

For detailed contribution guidelines, please read:
- [CONTRIBUTING.md](CONTRIBUTING.md) - Comprehensive contribution guide
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) - Community guidelines

### 🐛 Issue Reporting

Found a bug? Have a feature request? 
- Use our [issue templates](.github/ISSUE_TEMPLATE/) for structured reporting
- Check existing issues before creating new ones
- Provide detailed information and reproduction steps

### 🏆 Recognition

Contributors are recognized in:
- GitHub contributors section
- Release notes for significant contributions
- Documentation acknowledgments

## 🛡️ Security

Security is important to us. If you discover a security vulnerability:

- **Do NOT** create a public issue
- Review our [Security Policy](SECURITY.md)
- Report privately following the guidelines
- We'll acknowledge and address issues promptly

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

### 📝 License Summary

- ✅ Commercial use
- ✅ Modification
- ✅ Distribution
- ✅ Private use
- ⚠️ License and copyright notice required
## 🙏 Acknowledgments

### 🏆 Inspiration & Resources

- **Nike** - For the iconic brand and design inspiration
- **Tailwind CSS Team** - For the amazing utility-first CSS framework
- **React Team** - For the powerful component-based architecture
- **Vite Team** - For the lightning-fast build tool and development experience
- **Open Source Community** - For the tools and libraries that make this project possible

### 📚 Learning Resources

- [React Documentation](https://react.dev/)
- [Tailwind CSS Documentation](https://tailwindcss.com/)
- [Vite Documentation](https://vitejs.dev/)
- [Modern JavaScript Features](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

### 🔗 Useful Links

- [Tailwind Play](https://play.tailwindcss.com/) - Online Tailwind CSS playground
- [React DevTools](https://react.dev/learn/react-developer-tools) - Browser extension for React debugging
- [Figma Community](https://www.figma.com/community) - Design inspiration and resources

---

<div align="center">
  
  ### 🌟 If you found this project helpful, please consider giving it a star! 🌟
  
  <p>Built with ❤️ by <strong>Siddhartha</strong></p>
  
  <div>
    <a href="#nike-landing-page">
      <img src="https://img.shields.io/badge/Back_to_Top-↑-blue?style=for-the-badge" alt="Back to Top" />
    </a>
  </div>
  
</div>
