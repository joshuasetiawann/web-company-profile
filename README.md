<div align="center">

# 🏢 Naeyon Tech — Company Profile

**A responsive company website built with HTML, CSS, and JavaScript.**

![HTML 5](https://img.shields.io/badge/HTML-5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-C99500?style=flat&logo=javascript&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white)

</div>

---

This project presents a company through a landing page with services, portfolio imagery, team information, and contact sections. It is based on the Flexor Bootstrap template and is useful as a front-end customization and layout study.

## What's included

- A single-page company profile in `index.html`.
- Bootstrap layouts, local images, and shared styles.
- Animation, lightbox, and carousel assets.
- PHP contact and newsletter handlers requiring additional server setup.

## Preview locally

Open `index.html` in a browser, or serve the folder with Python 3:

```bash
git clone https://github.com/joshuasetiawann/web-company-profile.git
cd web-company-profile
python -m http.server 8000 --bind 127.0.0.1
```

Visit **http://127.0.0.1:8000**. There is no npm install or build step.

## Customize

| Location | Content |
| --- | --- |
| [index.html](index.html) | Navigation, page sections, copy, and links |
| `assets/css/` | Shared styling |
| `assets/js/` | Interface interactions |
| `assets/img/` | Brand, team, and portfolio images |
| `forms/` | PHP form endpoints |

Replace template copy, contact details, image assets, and page metadata with your own content before publishing.

## Form setup and attribution

The Python server previews static pages only; it does not execute PHP. The form handlers reference the **PHP Email Form** library and a placeholder recipient. Sending messages needs a PHP-capable server, the required library, and mail configuration.

The page retains Flexor / BootstrapMade template references. Preserve the original credits and check the template and asset terms before reuse. This repository does not establish a new license for third-party images or libraries.
