# Linktree Clone - Personal Link-in-Bio Website

A beautiful, responsive personal website inspired by Linktree, showcasing social links, contact information, and bio in Polish and English. Built with pure HTML, CSS (Tailwind), and JavaScript.

## Features

- 🌙 **Dark Mode** - Toggle between colorful and dark themes
- 🌍 **Multilingual** - Switch between Polish (🇵🇱) and English (🇬🇧)
- 📱 **Responsive** - Works perfectly on mobile and desktop
- 🍪 **Cookie Consent** - GDPR-compliant cookie modal
- 🔗 **Social Links** - Direct links to Facebook, Instagram, LinkedIn, Email, Phone
- ✨ **Animations** - Smooth fade-in animations
- 🎨 **Modern Design** - Gradient backgrounds with Tailwind CSS

## Quick Start

1. Edit `index.html` and update the configuration:

```javascript
const CONFIG = {
    gaMeasurementId: 'G-YOUR-ID',
    avatar: './your-photo.jpg',
    name: 'Your Name',
    email: 'your@email.com',
    phone: '+48123456789',
    facebook: 'https://facebook.com/yourprofile',
    instagram: 'https://instagram.com/yourprofile',
    linkedin: 'https://linkedin.com/in/yourprofile'
};
```

2. Replace the avatar image:
   - Add your photo as `CV_foto_1.jpg` (or update the path in CONFIG)

3. Open `index.html` in a browser

## Customization

### Colors
Edit the gradient in the `<body>` tag:
```html
class="bg-gradient-to-br from-purple-900 via-pink-800 to-orange-600"
```

### Privacy Policy
Edit translations in the `TRANSLATIONS` object:
```javascript
privacyText: 'Your privacy policy text here...'
```

## Tech Stack

- **HTML5** - Semantic markup
- **Tailwind CSS** - Utility-first CSS framework (CDN)
- **Font Awesome** - Icons
- **Google Analytics** - Traffic analytics (optional)

## License

MIT License