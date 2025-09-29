# Contributing to Nike Landing Page

Thank you for considering contributing to the Nike Landing Page project! We welcome contributions from developers of all skill levels.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Development Workflow](#development-workflow)
- [Coding Standards](#coding-standards)
- [Commit Guidelines](#commit-guidelines)
- [Pull Request Process](#pull-request-process)
- [Issue Guidelines](#issue-guidelines)
- [Community](#community)

## Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## Getting Started

### Prerequisites

- Node.js (version 16.0 or higher)
- npm, pnpm, or yarn
- Git
- A code editor (VS Code recommended)

### Fork and Clone

1. Fork the repository on GitHub
2. Clone your fork locally:
   ```bash
   git clone https://github.com/your-username/nike_landing_page.git
   cd nike_landing_page
   ```

3. Add the original repository as upstream:
   ```bash
   git remote add upstream https://github.com/original-owner/nike_landing_page.git
   ```

4. Install dependencies:
   ```bash
   npm install
   ```

5. Start the development server:
   ```bash
   npm run dev
   ```

## How to Contribute

### Types of Contributions

We welcome several types of contributions:

- 🐛 **Bug fixes**
- ✨ **New features**
- 📚 **Documentation improvements**
- 🎨 **UI/UX enhancements**
- ⚡ **Performance optimizations**
- 🧪 **Test coverage improvements**
- 🔧 **Code refactoring**

### Before You Start

1. Check existing [issues](../../issues) and [pull requests](../../pulls)
2. For new features, open an issue first to discuss the idea
3. For bug fixes, check if an issue already exists

## Development Workflow

### Setting Up Your Development Environment

1. **Create a new branch** for your feature/fix:
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/issue-description
   ```

2. **Make your changes** following our coding standards

3. **Test your changes**:
   ```bash
   npm run lint          # Check for linting errors
   npm run build         # Ensure build works
   npm run preview       # Test production build
   ```

4. **Commit your changes** using our commit guidelines

5. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create a Pull Request**

### Keeping Your Fork Updated

```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

## Coding Standards

### JavaScript/React Guidelines

- Use functional components with hooks
- Follow React best practices
- Use meaningful variable and function names
- Add comments for complex logic
- Prefer arrow functions for simple functions

### CSS/Styling Guidelines

- Use Tailwind CSS utility classes
- Follow mobile-first responsive design
- Use semantic class names when creating custom utilities
- Maintain consistency with existing design patterns

### File Organization

- Components in `src/components/`
- Page sections in `src/sections/`
- Constants and data in `src/constants/`
- Assets organized by type in `src/assets/`

### Code Quality

- **ESLint**: All code must pass ESLint checks
- **Prettier**: Use consistent code formatting
- **TypeScript**: Consider adding TypeScript for new features
- **Accessibility**: Ensure components are accessible

## Commit Guidelines

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

### Commit Message Format

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Types

- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation only changes
- `style`: Changes that do not affect the meaning of the code
- `refactor`: A code change that neither fixes a bug nor adds a feature
- `perf`: A code change that improves performance
- `test`: Adding missing tests or correcting existing tests
- `chore`: Changes to the build process or auxiliary tools

### Examples

```bash
feat: add product filter functionality
fix: resolve mobile navigation menu overlap
docs: update installation instructions
style: improve hero section spacing
refactor: extract product card logic into hooks
```

## Pull Request Process

### Before Submitting

- [ ] Code follows the style guidelines
- [ ] Self-review of the code
- [ ] Comments added to hard-to-understand areas
- [ ] Documentation updated if needed
- [ ] Changes tested locally
- [ ] No console.log statements left in code

### PR Template

When creating a pull request, please include:

1. **Description**: What does this PR do?
2. **Motivation**: Why is this change needed?
3. **Testing**: How was this tested?
4. **Screenshots**: For UI changes, include before/after images
5. **Breaking Changes**: List any breaking changes
6. **Related Issues**: Link to related issues

### Review Process

1. At least one maintainer must review your PR
2. All discussions must be resolved
3. CI checks must pass
4. Branch must be up to date with main

## Issue Guidelines

### Bug Reports

When reporting bugs, please include:

- **Description**: Clear description of the bug
- **Steps to Reproduce**: Detailed steps to reproduce the issue
- **Expected Behavior**: What should happen
- **Actual Behavior**: What actually happens
- **Environment**: Browser, OS, Node.js version
- **Screenshots**: If applicable

### Feature Requests

For feature requests, please include:

- **Description**: Clear description of the feature
- **Motivation**: Why is this feature needed?
- **Proposed Solution**: How should it work?
- **Alternatives**: Any alternative solutions considered

### Issue Labels

- `bug`: Something isn't working
- `enhancement`: New feature or request
- `documentation`: Improvements or additions to documentation
- `good first issue`: Good for newcomers
- `help wanted`: Extra attention is needed
- `priority: high/medium/low`: Issue priority

## Community

### Getting Help

- 📧 **Email**: [your-email@example.com]
- 💬 **Discussions**: Use GitHub Discussions for questions
- 🐛 **Issues**: Use GitHub Issues for bugs and feature requests

### Recognition

Contributors will be recognized in:
- README.md contributor section
- Release notes for significant contributions
- Special thanks in documentation

## Development Tips

### Recommended VS Code Extensions

- ES7+ React/Redux/React-Native snippets
- Tailwind CSS IntelliSense
- ESLint
- Prettier
- Auto Rename Tag
- Bracket Pair Colorizer

### Useful Commands

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Run ESLint
npm run lint:fix     # Fix ESLint issues automatically
```

### Testing Your Changes

1. Test on multiple screen sizes
2. Test in different browsers
3. Check accessibility with screen readers
4. Verify performance with Chrome DevTools

---

Thank you for contributing to the Nike Landing Page project! 🚀

For questions about contributing, please open a discussion or contact the maintainers.