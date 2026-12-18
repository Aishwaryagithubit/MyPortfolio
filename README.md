# Aishwarya Sah | Portfolio

[![Live Site](https://img.shields.io/badge/Live-sahaishwarya.com.np-c41e3a?style=flat-square)](https://sahaishwarya.com.np)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](#tech-stack)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](#tech-stack)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](#tech-stack)
[![GitHub Pages](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-222222?style=flat-square&logo=github)](https://pages.github.com/)

Source code for the personal portfolio of **Aishwarya Sah**, a Computing student at The British College (affiliated with Leeds Beckett University), Nepal, specialising in Data Science, Machine Learning and Analytics.

**Live site:** https://sahaishwarya.com.np

---

## Overview

A fast, dependency-free single-page portfolio built with plain HTML, CSS and JavaScript. It presents professional experience, technical skills, education, projects, competitions and awards, and includes a client-side assistant that answers common recruiter questions.

## Features

- Responsive layout for desktop, tablet and mobile
- Category filtering for projects (ML & AI, Data, Web, Other)
- Tabbed experience and volunteering sections
- Auto-rotating awards carousel with manual controls
- Rule-based portfolio assistant (client-side, no external API)
- Contact form that opens a pre-filled email
- SEO: meta description, canonical URL, Open Graph and Twitter cards, JSON-LD `Person` schema, `robots.txt` and `sitemap.xml`
- Custom domain over HTTPS (GitHub Pages with Cloudflare DNS)

## Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 (custom properties, Grid, Flexbox, media queries) |
| Scripting | Vanilla JavaScript (ES6+) |
| Fonts | Google Fonts: Inter, Playfair Display |
| Hosting | GitHub Pages |
| DNS | Cloudflare |

No frameworks, package manager or build step.

## Project Structure

```
.
├── index.html      # Markup, content and SEO metadata
├── style.css       # Styles and responsive breakpoints
├── script.js       # Navigation, filters, carousel, chatbot, contact form
├── assets/         # Images and CV (PDF)
├── robots.txt      # Crawler rules
├── sitemap.xml     # Sitemap for search engines
├── CNAME           # Custom domain for GitHub Pages
└── README.md
```

## Getting Started

Clone the repository and open `index.html` in a browser:

```bash
git clone https://github.com/Aishwaryagithubit/MyPortfolio.git
cd MyPortfolio
```

For a local server (recommended so relative paths behave as in production):

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

The site deploys automatically through GitHub Pages from the `main` branch (root folder). Every push to `main` publishes within a few minutes. The custom domain is defined in `CNAME`, and DNS is managed in Cloudflare with A, AAAA and CNAME records pointing to GitHub Pages.

## Selected Projects

| Project | Domain | Stack |
|---|---|---|
| [Healthcare Provider Fraud Detection](https://github.com/Aishwaryagithubit/Healthcare-Provider-Fraud-Detection) | Machine Learning | Python, scikit-learn, SMOTE, Streamlit |
| [Churn Retention Intelligence Engine](https://github.com/Aishwaryagithubit/Churn-Retention-Intelligence-Engine) | Predictive Analytics | Python, scikit-learn |
| [Demand Forecasting](https://github.com/Aishwaryagithubit/Demand-Forcasting-Using-Machine-Learning-) | Forecasting | Python, Pandas, scikit-learn |
| [Vendor Invoice Intelligence Platform](https://github.com/Aishwaryagithubit/Vendor-Invoice-Intelligence-Platform) | AI / Automation | Python |
| [Autism Traits Screening Assistant](https://github.com/Aishwaryagithubit/Autism-Traits-Screening-Assistant) | Machine Learning | Python, scikit-learn, Streamlit |
| [WhatsApp Conversation Analyzer](https://whatsapp-conversation-analyzer.onrender.com/) | NLP | Python, Pandas, Streamlit |
| [Drought Prediction System](https://aishwaryagithubit.github.io/DroughtModel/) | Environmental ML | Python |
| [Promptly: AI Caption Generator](https://aishwaryagithubit.github.io/Post-Pilot/) | Generative AI | JavaScript, Gemini API |

The full list is on the [live site](https://sahaishwarya.com.np/#projects).

## Contact

- Email: [aishwaryasah25@gmail.com](mailto:aishwaryasah25@gmail.com)
- LinkedIn: [linkedin.com/in/aishwarya-sah-16580b28b](https://www.linkedin.com/in/aishwarya-sah-16580b28b/)
- GitHub: [github.com/Aishwaryagithubit](https://github.com/Aishwaryagithubit)

## License

© 2026 Aishwarya Sah. All rights reserved. The source code may be viewed for reference; the content, images and CV may not be reused without permission.
