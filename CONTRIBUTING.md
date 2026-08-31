# Contributing to the Portfolio

Thank you for your interest in contributing! This document provides guidelines and instructions for contributing.

## Code of Conduct

Be respectful, inclusive, and constructive in all interactions.

## How to Contribute

### Reporting Bugs

1. Check if the bug already exists in [Issues](https://github.com/zaharaddinmhadi-ship-it/portfolio/issues)
2. If not, create a new issue with:
   - Clear title describing the bug
   - Steps to reproduce
   - Expected behavior
   - Actual behavior
   - Browser/device information
   - Screenshots if applicable

### Suggesting Features

1. Open a new [Issue](https://github.com/zaharaddinmhadi-ship-it/portfolio/issues)
2. Title: "Feature: [Description]"
3. Provide:
   - Feature description
   - Why it's useful
   - Potential implementation approach
   - Any related issues

### Submitting Changes

1. Fork the repository
2. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. Make your changes
4. Test thoroughly on multiple devices/browsers
5. Commit with clear messages:
   ```bash
   git commit -m "Add feature: description"
   ```
6. Push to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```
7. Open a Pull Request with:
   - Clear description of changes
   - Reference to related issues
   - Screenshots if UI changes
   - Testing notes

## Development Guidelines

### HTML
- Use semantic HTML5 elements
- Maintain proper heading hierarchy (h1-h6)
- Include alt text for images
- Use descriptive class names

### CSS
- Follow BEM naming convention (Block, Element, Modifier)
- Keep CSS organized and commented
- Use CSS variables for colors and sizes
- Test responsive design at all breakpoints
- Maintain performance (avoid excessive animations)

### JavaScript
- Use vanilla JavaScript (no frameworks required)
- Add comments for complex logic
- Keep functions small and focused
- Test on multiple browsers
- Avoid global scope pollution

### Testing Checklist

- [ ] Desktop (Chrome, Firefox, Safari, Edge)
- [ ] Mobile (iOS Safari, Chrome Mobile)
- [ ] Tablet
- [ ] Navigation links work
- [ ] Forms validate correctly
- [ ] No console errors
- [ ] Images load properly
- [ ] Print styles work
- [ ] Accessibility features work

## Project Structure

```
portfolio/
├── index.html           # Main portfolio file
├── README.md            # Project documentation
├── CHANGELOG.md         # Version history
├── DEPLOYMENT.md        # Deployment instructions
├── CONTRIBUTING.md      # This file
├── LICENSE              # MIT License
├── .gitignore           # Git ignore rules
└── _config.yml          # GitHub Pages config
```

## Commit Message Guidelines

Use clear, descriptive commit messages:

```
[Type]: Description

Optional extended description if needed.
```

Types:
- `feat:` New feature
- `fix:` Bug fix
- `style:` CSS/styling changes
- `docs:` Documentation
- `refactor:` Code refactoring
- `perf:` Performance improvements
- `test:` Testing changes

Example:
```
feat: Add dark mode toggle

Implements a dark mode toggle in the navigation bar.
Stores user preference in localStorage.
```

## Pull Request Process

1. Update CHANGELOG.md with your changes
2. Update README.md if needed
3. Ensure all tests pass
4. Request review from maintainer
5. Address feedback promptly
6. Once approved, PR will be merged

## Performance Considerations

- Keep bundle size small
- Minimize external dependencies
- Optimize images
- Avoid render-blocking resources
- Test Core Web Vitals

## Accessibility Requirements

- WCAG 2.1 AA compliance
- Proper color contrast
- Keyboard navigation support
- Screen reader friendly
- Semantic HTML
- ARIA labels where needed

## Browser Support

Maintain support for:
- Chrome/Edge (latest 2 versions)
- Firefox (latest 2 versions)
- Safari (latest 2 versions)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Questions?

- Open an issue with the question tag
- Reach out via email: zaharaddinmhadi@gmail.com
- Check existing documentation

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing to the portfolio! 🙌
