# cosmicSentry

![License](https://img.shields.io/github/license/Scarbousme/cosmicSentry?color=blue) ![HTML](https://img.shields.io/badge/html-5-E34F26) ![No Build](https://img.shields.io/badge/no%20build-required-success)

A lightweight static website with semantic HTML, SEO-optimized meta tags, and a clean responsive layout using CSS Grid and Flexbox. cosmicSentry features a hero section, feature cards with scroll-triggered animations, smooth-scroll navigation, and CSS custom properties for easy theme customization. Under 10KB gzipped with no JavaScript framework.

## Table of Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Running Tests](#running-tests)
- [Contributing](#contributing)
- [Changelog](#changelog)
- [License](#license)

## Features

- Under 10KB gzipped -- no frameworks, no dependencies
- Smooth-scroll navigation with IntersectionObserver
- Fully responsive design with CSS Grid and Flexbox
- Hand-crafted SVG favicon
- SEO-optimized meta tags (description, viewport, charset)

## Prerequisites

- Any modern web browser (Chrome, Firefox, Safari, Edge)
- Optional: Python 3 for local serving

## Installation

```bash
git clone https://github.com/Scarbousme/cosmicSentry.git
cd cosmicSentry
# open index.html in your browser
# or serve locally
python3 -m http.server 8000
```

## Usage

```bash
# Just open index.html in a browser
open index.html

# Or serve locally with Python
python3 -m http.server 8000
# Visit http://localhost:8000

# The site includes:
# - A hero section with a call-to-action button
# - A responsive feature grid with 3 cards
# - Smooth-scroll navigation
# - Scroll-triggered fade-in animations on feature cards
```

## Project Structure

```
cosmicSentry/
├── index.html
├── styles.css  script.js  favicon.svg
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

No automated test suite. To verify manually:

1. Open `index.html` in a browser
2. Check that the hero section renders
3. Click navigation links -- they should smooth-scroll
4. Scroll down -- feature cards should fade in
5. Resize the window -- layout should be responsive

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the Apache-2.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 chen smith.

## Acknowledgements

- Built with vanilla HTML, CSS, and JavaScript
- CI/CD powered by [GitHub Actions](https://github.com/features/actions)
- Badges by [shields.io](https://shields.io)
- Inspired by best practices from the open-source community
