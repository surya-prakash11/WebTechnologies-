# Web Technologies — CSE4004

Lab programs and coursework for **CSE4004 – Web Technologies**, completed during the
Winter Semester 2026–27 at VIT-AP University.

[![Pages](https://img.shields.io/badge/live%20demo-GitHub%20Pages-0969da)](https://surya-prakash11.github.io/WebTechnologies-/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

---

## Overview

This repository tracks my progression through the Web Technologies lab, beginning with
static markup and advancing through styling, client-side scripting and server-side
integration. Each lab is self-contained: any file can be opened independently without
build steps, dependencies or a local server.

**Live site —** https://surya-prakash11.github.io/WebTechnologies-/

---

## Repository Structure

```
WebTechnologies-/
├── index.html                      Navigation page for all programs
├── README.md
└── Lab01-HTML-Basics/
    ├── Lab1-SimpleHTML.html        Paragraphs, images and buttons
    ├── Lab1-ItemDescription.html   Ordered, unordered and description lists
    ├── Lab1-LoginPage.html         Form controls with submit and reset
    └── images/
```

Each lab folder holds its own assets, so a folder can be copied or submitted on its own
and will still render correctly.

---

## Lab Index

| Lab | Topic | Programs | Status |
|-----|-------|----------|--------|
| 01 | HTML Fundamentals | [Simple page](Lab01-HTML-Basics/Lab1-SimpleHTML.html) · [Lists](Lab01-HTML-Basics/Lab1-ItemDescription.html) · [Login form](Lab01-HTML-Basics/Lab1-LoginPage.html) | Complete |
| 02 | CSS and Layout | — | Planned |
| 03 | JavaScript and DOM | — | Planned |
| 04 | Forms and Validation | — | Planned |

---

## Running Locally

```bash
git clone https://github.com/surya-prakash11/WebTechnologies-.git
cd WebTechnologies-
```

Open `index.html` in any browser, or open an individual program directly.

For live reload during development, install the **Live Server** extension in VS Code
or Antigravity, then right-click any `.html` file and select *Open with Live Server*.

---

## Conventions

- Filenames are lowercase and hyphenated; no spaces, for case-sensitive hosting
- Assets are referenced by relative path so files remain portable
- One commit per program, prefixed with the lab number
- Semantic HTML throughout, with presentation handled in CSS from Lab 02 onward

---

## Author

**Surya Prakash**
B.Tech Computer Science and Engineering, 2024–28
VIT-AP University

---

## License

Released under the MIT License. Shared for reference and learning; please follow your
institution's academic integrity policy when consulting this work.