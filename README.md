# Jenish Immanuel Raj J. | Portfolio
 
Personal portfolio for **Jenish Immanuel Raj J.**, AI Engineer specializing in Agentic AI, Python backend development, and Forward Deployed Engineering.
 
**Live site:** https://jenish-raj.netlify.app
 
## Highlights
 
- Single-file static site (HTML, CSS, and JavaScript in `index.html`), with no build step
- Dark gold theme with liquid glass cards, animated section backgrounds, and motion design
- Sections for About, Experience, Projects, Skills, Resume, and Contact
- Downloadable CV button, with a configurable link
- Responsive layout for phones and desktops
- Respects the "reduce motion" accessibility setting
## Sections
 
| Section | What it shows |
|---|---|
| Hero | Name, role, short introduction, and call-to-action buttons |
| About | Professional summary and focus areas |
| Experience | Role history at Relevantz Technologies |
| Projects | CArbitraX, Intent Driven System (IDS), Virtual Onboarding Agent, Cloud Email Security Appliance (CES), Corporate Communication Platform (CCP), and E-Library Management System |
| Skills | Agentic AI, backend and data, frontend and cloud, and working practices |
| Resume | Education, languages, and the CV download |
| Contact | Phone, email, and LinkedIn |
 
## Project structure
 
```
jenish-raj-portfolio/
├── index.html                    # The entire site (markup, styles, and scripts)
├── Jenish_Immanuel_Raj_CV.pdf    # Downloadable CV used by the "Download CV" buttons
└── README.md                     # This file
```
 
## Run locally
 
No installation is needed. Open `index.html` in any modern browser.
 
## Updating the CV
 
The CV link is set near the top of the script in `index.html`:
 
```js
var CV_URL = "Jenish_Immanuel_Raj_CV.pdf";
```
 
To replace the CV, overwrite `Jenish_Immanuel_Raj_CV.pdf` with a new file of the same name. To link to a hosted file instead, change the value to the full URL.
 
## Updating content
 
All text is in `index.html`. Search for the section ID (for example `id="projects"`) to find the matching block, edit the text, and save.
 
## Deployment
 
The site is hosted on [Netlify](https://www.netlify.com/), connected to this repository. Each push to the `main` branch triggers an automatic redeploy.
 
- **Build command:** none
- **Publish directory:** `.`
## Tech used
 
- HTML5, CSS3, and vanilla JavaScript
- Google Fonts (Cormorant Garamond and Inter)
- IntersectionObserver for scroll reveals
- Netlify for hosting
## Contact
 
- Email: jjenish.immanuel18@gmail.com
- LinkedIn: https://www.linkedin.com/in/jenish-immanuel-raj
- Phone: +91 70925 14391
---
 
© Jenish Immanuel Raj J. All rights reserved.
 
