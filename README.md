# Cinematic Vision Studios Website

A premium, luxury cinematic website for Cinematic Vision Studios built with React, Tailwind CSS, and Framer Motion.

## 🎬 Features

✨ **Premium Dark Theme**
- Black and white luxury aesthetic
- Cinematic typography and elegant animations
- Glassmorphism effects throughout
- Fully responsive design

📱 **Complete Pages**
- Home with hero section and featured services
- About Us with mission and team
- Services with 8 service categories
- Portfolio with category filtering
- Testimonials from satisfied clients
- Pricing with multiple packages
- Contact form and information
- Professional footer

🎨 **Modern Components**
- Smooth navigation with mobile menu
- Hero sections with animations
- Service cards with hover effects
- Portfolio grid with category filters
- Contact forms and integration ready
- Footer with newsletter signup

## 🛠️ Tech Stack

- **React 18** - UI library
- **React Router** - Client-side routing
- **Tailwind CSS** - Utility-first CSS
- **Framer Motion** - Animation library
- **React Icons** - Icon library
- **Vite** - Build tool

## 📦 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/vnvharik-hub/cvc.git
cd cvc

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## 📁 Project Structure

```
src/
├── components/
│   ├── Navigation.jsx
│   ├── Footer.jsx
│   └── HeroSection.jsx
├── pages/
│   ├── Home.jsx
│   ├── About.jsx
│   ├── Services.jsx
│   ├── Portfolio.jsx
│   ├── Testimonials.jsx
│   ├── Pricing.jsx
│   └── Contact.jsx
├── styles/
│   └── globals.css
├── App.jsx
└── main.jsx
```

## 🎨 Customization

### Update Colors
Edit `tailwind.config.js`:
```javascript
colors: {
  accent: {
    gold: '#d4af37',
  },
}
```

### Replace Content
- **Services**: Edit `src/pages/Services.jsx`
- **Pricing**: Edit `src/pages/Pricing.jsx`
- **Testimonials**: Edit `src/pages/Testimonials.jsx`
- **Contact Info**: Edit `src/pages/Contact.jsx`

### Update Images
Replace placeholder images with your own in:
- Portfolio: `src/pages/Portfolio.jsx`
- About: `src/pages/About.jsx`
- Hero sections: Component props

### Form Integration
Update contact form in `src/pages/Contact.jsx` to integrate with:
- EmailJS
- Formspree
- Your backend API

## 🚀 Deployment

### Vercel
```bash
npm run build
vercel
```

### Netlify
Connect your GitHub repo and enable auto-deploy

### GitHub Pages
Configure for static deployment

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📊 Performance

- Optimized for Core Web Vitals
- Smooth animations with performance in mind
- Responsive images ready
- SEO-friendly structure

## 📄 License

MIT License

## 🤝 Support

For issues or suggestions, create a GitHub issue.

---

**Cinematic Vision Studios** - We Don't Just Capture Moments. We Create Cinematic Stories.
