# PaintPro - Professional Painting Company Website

A modern, responsive static website for a painting company specializing in manpower services.

## Overview

This is a complete static website built with HTML5, CSS3, and vanilla JavaScript. It showcases the services of a professional painting company with a focus on providing skilled manpower for residential and commercial painting projects.

## Features

- **Responsive Design**: Mobile-first approach that works seamlessly on all devices
- **7 Complete Pages**: Homepage, Services, Gallery, About, Contact, Team, and Quote Request
- **Interactive Gallery**: Image lightbox with category filtering
- **Form Validation**: Client-side validation for contact and quote forms
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Accessible**: Semantic HTML with ARIA labels for better accessibility

## Project Structure

```
PHP/
├── index.html          # Homepage
├── services.html       # Services page
├── gallery.html        # Portfolio gallery
├── about.html          # About us page
├── contact.html        # Contact page
├── team.html           # Team/manpower page
├── quote.html          # Quote request form
├── css/
│   ├── style.css       # Main stylesheet
│   └── responsive.css  # Responsive styles
├── js/
│   ├── main.js         # Navigation and interactive features
│   └── form-validation.js  # Form validation
├── images/
│   ├── logo/           # Logo images
│   ├── gallery/        # Gallery images
│   └── team/           # Team photos
└── README.md           # This file
```

## Pages

1. **Homepage (index.html)**: Hero section, services overview, why choose us, testimonials
2. **Services (services.html)**: Detailed service offerings including residential, commercial, and manpower services
3. **Gallery (gallery.html)**: Portfolio with filtering and lightbox functionality
4. **About (about.html)**: Company history, mission, values, and statistics
5. **Contact (contact.html)**: Contact form and company information
6. **Team (team.html)**: Team structure, key personnel, and training information
7. **Quote (quote.html)**: Comprehensive quote request form

## Technologies Used

- HTML5
- CSS3 (Grid, Flexbox, Custom Properties)
- Vanilla JavaScript (ES6+)
- No frameworks or dependencies

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Getting Started

1. Clone or download this repository
2. Open `index.html` in a web browser
3. No build process or server required - it's a static site!

## Customization

### Colors
Edit CSS custom properties in `css/style.css`:
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #f59e0b;
    --accent-color: #10b981;
    /* ... */
}
```

### Content
- Update text content directly in HTML files
- Replace placeholder images in the gallery
- Modify contact information in footer sections

### Images
- Add logo to `images/logo/`
- Add gallery images to `images/gallery/`
- Add team photos to `images/team/`

## Form Handling

Currently, forms use client-side validation only. To enable form submissions:
- Integrate with a backend service (PHP, Node.js, etc.)
- Use a form service (Formspree, Netlify Forms, etc.)
- Connect to an email service

## Features in Detail

### Navigation
- Sticky header
- Mobile hamburger menu
- Active page highlighting
- Smooth scroll navigation

### Gallery
- Category filtering (All, Residential, Commercial, Interior, Exterior)
- Lightbox image viewer
- Responsive grid layout

### Forms
- Real-time validation
- Error messages
- Success notifications
- Required field indicators

## License

This project is open source and available for use.

## Support

For questions or support, please contact the development team.

---

Built with ❤️ for PaintPro

