# Vasupalli Durga Prasad — My Profile

**25SC2008 – Full Stack Web Development – Lab Workbook**
**Experiment 3: Personal Portfolio Using Semantic HTML5**

## Project Structure

```
website/
├── css/
│   └── style.css
├── js/
│   └── main.js
├── images/
├── pages/
│   ├── about.html
│   └── contact.html
├── index.html
└── samsung.md
```

## Task 1: Website Structure

Three linked pages built with semantic HTML5 elements:

- **Home** (`index.html`) – header, nav, hero section, features grid, blog article
- **About** (`pages/about.html`) – header, nav, About Me / Skills & Interests cards
- **Contact** (`pages/contact.html`) – header, nav, contact form, contact info

Semantic elements used: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`.

## Task 2: Responsive Layout

- **Flexbox** – used for the navigation menu (`.header-inner`, `nav ul`)
- **CSS Grid** – used for content sections (`.grid-2`, `.grid-3`, `.post`, `.contact-wrap`)
- **CSS Variables** – color theme defined in `:root` (`--color-primary`, `--color-bg`, etc.) in `css/style.css`
- **Media Queries** – breakpoints for mobile, tablet, and desktop in `css/style.css`

## Task 3: Validate Responsiveness

| Device Type | Screen Width     |
|-------------|-------------------|
| Mobile      | ≤ 768px           |
| Tablet      | 769px – 1024px    |
| Desktop     | > 1024px          |

## Task 4: Observe and Record

| Item                 | Observation                                                        |
|----------------------|---------------------------------------------------------------------|
| Semantic Tags Used   | header, nav, main, section, article, aside, footer                  |
| Flexbox Applied To   | Navigation bar (`.header-inner`, `nav ul`)                          |
| Grid Applied To      | Feature cards, skills grid, blog post layout, contact section         |
| CSS Variables Defined| Colors (primary, secondary, accent, background, text), radius, shadow |
| Media Query Breakpoints | max-width: 768px (mobile), 769px–1024px (tablet), default (desktop) |

## Expected Output

- Three linked webpages
- Responsive navigation bar
- Responsive content layout
- Mobile-friendly design
- Proper semantic structure

## How to Use

Open `index.html` in any browser. Navigate between Home, About, and Contact using the top navigation bar. Resize the browser window (or use dev tools device toolbar) to see the layout adapt across mobile, tablet, and desktop breakpoints.
