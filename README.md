# Developer Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript.

## Features

- **Hero Section**: Eye-catching introduction with name, title, and tagline
- **About Me**: Profile section with bio and contact information
- **Projects**: Showcase of 3 projects with images, descriptions, and tech tags
- **Skills**: Visual representation of technical skills with animated progress bars
- **Contact Form**: Functional contact form with social media links
- **Responsive Design**: Fully responsive layout for mobile and desktop
- **Smooth Animations**: Scroll animations, hover effects, and transitions

## Customization Guide

### 1. Personal Information
Edit `index.html` to update:
- Name in the hero section (line 35)
- Job title (line 36)
- Tagline (line 37)
- About me bio (lines 50-52)
- Location and email (lines 54-61)

### 2. Profile Picture
Replace the placeholder image URL in the About section:
```html
<img src="https://via.placeholder.com/300" alt="Profile Picture">
```
Upload your image and update the `src` attribute.

### 3. Projects
Update project information in the Projects section:
- Project images (replace placeholder URLs)
- Project titles and descriptions
- Technology tags
- Project links (update `href="#"` with actual URLs)

### 4. Skills
Modify skills in the Skills section:
- Change skill names
- Update progress percentages in `data-progress` attributes
- Add or remove skill cards as needed

### 5. Social Media Links
Update social media URLs in the Contact section:
```html
<a href="#" class="social-link"><i class="fab fa-github"></i></a>
```
Replace `#` with your actual profile URLs.

### 6. Color Scheme
Customize colors in `styles.css` by modifying CSS variables:
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    --dark-color: #1e293b;
    /* ... */
}
```

### 7. Contact Form
The form currently shows an alert on submission. To make it functional:
- Integrate with a backend service (e.g., FormSpree, EmailJS)
- Or use a serverless function (e.g., Netlify Functions, Vercel)

## File Structure

```
portfolio/
│
├── index.html          # Main HTML file
├── styles.css          # All styling
├── script.js           # JavaScript functionality
└── README.md          # Documentation
```

## Technologies Used

- HTML5
- CSS3 (Flexbox, Grid, Animations)
- JavaScript (ES6+)
- Google Fonts (Poppins)
- Font Awesome Icons

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Getting Started

1. Download all files to a folder
2. Open `index.html` in your browser
3. Customize the content as needed
4. Deploy to your preferred hosting service

## Deployment

You can deploy this portfolio to:
- **GitHub Pages**: Free hosting for static sites
- **Netlify**: Drag and drop deployment
- **Vercel**: Quick deployment with CLI
- **Any web hosting service**: Upload files via FTP

## License

Free to use for personal and commercial projects.

---

Built with ❤️ by developers, for developers
