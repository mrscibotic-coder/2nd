# Aditya TS — Portfolio

A futuristic 3D animated personal portfolio website.

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 📁 Project Structure

```
portfolio/
├── index.html              # Entry HTML
├── vite.config.js          # Vite configuration
├── package.json
├── src/
│   ├── main.jsx            # React entry point
│   ├── App.jsx             # Root component
│   ├── assets/
│   │   └── embedded.js     # Base64 photo + resume PDF
│   └── components/
│       ├── constants.js    # Color palette
│       ├── GlobalStyle.jsx # CSS animations & global styles
│       ├── Particles.jsx   # Canvas particles, Grid3D, FloatOrb
│       ├── SectionHeader.jsx
│       ├── Nav.jsx
│       ├── Hero.jsx
│       ├── About.jsx
│       ├── Skills.jsx
│       ├── Projects.jsx
│       ├── Experience.jsx
│       ├── Education.jsx
│       ├── Certs.jsx
│       └── Contact.jsx
```

## 📧 EmailJS Setup

The contact form uses EmailJS. Credentials are already configured in `Contact.jsx`:
- Service ID: `service_mr.adityagowda`
- Template ID: `template_gsbfji3`
- Public Key: `9GbaPQ2GUB9EzWU5T`

Make sure your EmailJS template has these variables:
- `{{from_name}}` — sender name
- `{{from_email}}` — sender email
- `{{message}}` — message body
- `{{reply_to}}` — reply-to address

## 🌐 Deploy to Vercel (Recommended)

```bash
npm install -g vercel
vercel
```

## 🌐 Deploy to Netlify

```bash
npm run build
# Drag the dist/ folder to netlify.com/drop
```

## 🛠️ Tech Stack

- React 18 + Vite
- CSS animations (no external animation libraries needed)
- Canvas API for particles
- EmailJS REST API for contact form
- Google Fonts (Cormorant Garamond, DM Sans, Space Grotesk, Orbitron)
