## Ududala Neela — Portfolio

A modern, responsive personal portfolio built with plain HTML, CSS, and JavaScript. Includes dark mode, smooth scrolling, mobile navigation, reveal-on-scroll animations, a Projects section, and a downloadable resume link.

### Features
- **Responsive layout** with mobile menu
- **Dark mode** with preference saved to localStorage
- **Smooth scrolling** and **back-to-top** button
- **Hero section** with CTAs
- **Projects grid** with cards and action buttons
- **Skills chips**, **Education**, **Certifications**, and **Contact** sections
- **Reveal-on-scroll** animations

### Project Structure
```
portfolio/
  index.html      # Main page with all sections
  style.css       # Styles: CSS variables, dark mode, layout, components
  script.js       # Smooth scroll, mobile menu, theme toggle, animations
  README.md       # This file
  resume.pdf      # (Optional) Your resume file placed here
```

### Getting Started
1. Open `index.html` directly in your browser (double-click or drag into the browser).
2. Test dark mode using the moon/sun button in the header.
3. Resize the window to see the responsive menu and layout.

### Customization
- **Name and Title**: Update header title and hero copy in `index.html`.
- **Projects**: Replace placeholder links in the `#projects` section with your live demos and repositories.
- **Skills/Education/Certifications**: Edit the relevant sections in `index.html`.
- **Colors/Theme**: Adjust CSS variables inside `:root` and `.dark` in `style.css`.
- **Animations**: Elements with `data-reveal` get a subtle entrance; add/remove this attribute to control.

### Resume Download
1. Export your resume as `resume.pdf`.
2. Place `resume.pdf` in the project root (same folder as `index.html`).
3. The "Download Resume" button will automatically link to it.

### Deployment (GitHub Pages)
1. Create a new GitHub repository and push this folder's contents.
2. In the repository settings, enable GitHub Pages (Deploy from branch, root).
3. Your site will be available at the Pages URL provided by GitHub.

### Deployment (Local Static Server, optional)
If you prefer a local server, you can use one of these options:
- VS Code Live Server extension
- Python 3: `python -m http.server 5500` (then open `http://localhost:5500`)

### Notes
- Fonts are loaded from Google Fonts (`Poppins`).
- No build tools or frameworks are required.

### License
This project is provided as-is. You may copy and modify it for personal use.


