# Multi Tools

> A comprehensive collection of **13 free, professional-grade online calculators and utilities**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-6.0-646CFF?logo=vite)](https://vitejs.dev/)

## 🌟 Features

- **13 Professional Tools** - Age Calculator, BMI Calculator, Password Generator, Unit Converter, Text Counter, Tip Calculator, Quote Generator, Currency Converter, Percentage Calculator, Discount Calculator, Loan/EMI Calculator, Color Converter, Base64 Encoder/Decoder
- **100% Free** - No subscriptions, no paywalls, no hidden fees
- **Privacy First** - All calculations happen locally in your browser
- **No Sign-Up** - Start using tools immediately
- **Fully Responsive** - Works perfectly on desktop, tablet, and mobile
- **Fast & Lightweight** - Optimized with code splitting and lazy loading
- **Dark Mode** - Eye-friendly interface with theme toggle
- **SEO Optimized** - Complete with meta tags, sitemap, and structured data
- **AdSense Ready** - Comprehensive Privacy Policy and Terms of Service

## 🚀 Live Demo

Visit [multitools.com](https://multitools.com) to see it in action!

## 📦 Tech Stack

- **Framework**: React 18.3
- **Build Tool**: Vite 6.0
- **Routing**: React Router DOM 7
- **Styling**: Custom CSS with CSS Variables for theming
- **Fonts**: Inter (Google Fonts)
- **Testing**: Vitest + React Testing Library

## 🛠️ Tools Included

### 1. Age Calculator
Calculate exact age in years, months, and days from birth date.

### 2. BMI Calculator
Body Mass Index calculator with age-specific guidance (pediatric & adult).

### 3. Password Generator
Generate cryptographically secure passwords with customizable options.

### 4. Unit Converter
Convert weight, length, and temperature units (kg/lbs, cm/inches, °C/°F).

### 5. Text Counter
Count words, characters (with/without spaces) in real-time.

### 6. Tip Calculator
Calculate tips and split bills among multiple people.

### 7. Quote Generator
Random inspirational quotes from famous thinkers.

### 8. Currency Converter
Convert between major world currencies with reference rates.

### 9. Percentage Calculator
Calculate percentages, increases, and decreases.

### 10. Discount Calculator
Calculate final prices after discounts and savings.

### 11. Loan/EMI Calculator
Calculate monthly EMI payments for loans and mortgages.

### 12. Color Converter
Convert colors between HEX, RGB, and HSL formats.

### 13. Base64 Encoder/Decoder
Encode and decode text to/from Base64.

## 📋 Prerequisites

- Node.js 18+ 
- npm or yarn

## 🔧 Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/multi-tools.git
cd multi-tools
```

2. **Install dependencies**
```bash
npm install
```

3. **Configure Contact Form (Optional)**

To enable the contact form functionality with FormSubmit.co:

```bash
# Copy the example environment file
cp .env.example .env
```

Then edit `.env` and follow these steps:
1. Visit [formsubmit.co](https://formsubmit.co/)
2. Submit the form once with your email address to activate it
3. Check your email and click the confirmation link
4. FormSubmit will provide you with a hash (e.g., `abc123xyz`)
5. Update `VITE_FORMSUBMIT_ENDPOINT` in `.env` with either:
   - Your email address: `VITE_FORMSUBMIT_ENDPOINT=your@email.com`
   - The hash (recommended for privacy): `VITE_FORMSUBMIT_ENDPOINT=abc123xyz`

> **Note:** If you skip this step, the contact form will show an error message. All other features work without this configuration.

4. **Start development server**
```bash
npm run dev
```

The app will be available at `http://localhost:5000`

## 📜 Available Scripts

### Development
```bash
npm run dev         # Start development server on port 5000
```

### Production Build
```bash
npm run build       # Build optimized production bundle
npm run preview     # Preview production build locally
```

### Testing
```bash
npm test            # Run unit tests with Vitest
npm run test:ui     # Open Vitest UI
npm run test:coverage  # Generate test coverage report
```

## 🚢 Deployment

### Netlify (Recommended)

1. **Install Netlify CLI** (optional)
```bash
npm install -g netlify-cli
```

2. **Build the project**
```bash
npm run build
```

3. **Deploy to Netlify**
   - **Option A: Drag & Drop**
     - Go to [Netlify Drop](https://app.netlify.com/drop)
     - Drag the `dist` folder
   
   - **Option B: CLI**
     ```bash
     netlify deploy --prod --dir=dist
     ```
   
   - **Option C: Git Integration**
     - Connect your GitHub repository to Netlify
     - Set build command: `npm run build`
     - Set publish directory: `dist`

### Vercel

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel --prod
```

### Other Platforms

The `dist` folder contains static files that can be deployed to:
- GitHub Pages
- Cloudflare Pages
- AWS S3 + CloudFront
- Firebase Hosting
- Any static hosting service

**Build settings:**
- Build command: `npm run build`
- Publish directory: `dist`
- Node version: 18+

## 📁 Project Structure

```
multi-tools/
├── public/
│   ├── favicon.svg           # Site favicon
│   ├── robots.txt            # Search engine instructions
│   └── sitemap.xml           # SEO sitemap
├── src/
│   ├── components/
│   │   ├── tools/            # Individual tool components
│   │   │   ├── AgeCalculator.jsx
│   │   │   ├── BMICalculator.jsx
│   │   │   ├── PasswordGenerator.jsx
│   │   │   └── ... (10 more tools)
│   │   ├── About.jsx         # About page
│   │   ├── Contact.jsx       # Contact page with form
│   │   ├── Footer.jsx        # Footer component
│   │   ├── Home.jsx          # Landing page
│   │   ├── Navigation.jsx    # Navigation bar
│   │   ├── Privacy.jsx       # Privacy Policy
│   │   ├── Terms.jsx         # Terms of Service
│   │   ├── Tools.jsx         # Tools listing page
│   │   └── ToolPage.jsx      # Individual tool page wrapper
│   ├── config/
│   │   └── toolsData.js      # Tool metadata & lazy loading
│   ├── App.jsx               # Main app component
│   ├── App.css               # Global app styles
│   ├── index.css             # Base styles & CSS variables
│   └── main.jsx              # App entry point
├── tests/                    # Unit tests
├── index.html                # HTML template
├── package.json              # Dependencies
├── tailwind.config.js        # Tailwind configuration
├── postcss.config.js         # PostCSS configuration
├── vite.config.js            # Vite configuration
└── README.md                 # This file
```

## 🧪 Testing

We use Vitest and React Testing Library for unit tests.

**Run tests:**
```bash
npm test
```

**Test coverage includes:**
- BMI calculation logic (adult & pediatric)
- Unit conversion formulas
- Password generation algorithm

## 🎨 Customization

### Theme Colors

The app uses CSS custom properties for theming with built-in dark mode support. Edit `src/index.css` to customize the color scheme:

```css
:root {
  --primary-color: #6366f1;
  --secondary-color: #10b981;
  /* ... more variables */
}

[data-theme="dark"] {
  /* Dark mode color overrides */
}
```

### Adding New Tools

1. Create component in `src/components/tools/YourTool.jsx`
2. Add tool metadata to `src/config/toolsData.js`
3. Tool will automatically appear in the grid

## 🔒 Privacy & Security

- **No Data Collection**: All calculations happen client-side
- **No Analytics**: We don't track user behavior
- **No Cookies**: Minimal cookie usage (theme preference only)
- **Open Source**: Full code transparency

See our [Privacy Policy](https://multitools.com/privacy) for details.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📧 Contact

- **Website**: [multitools.com](https://multitools.com)
- **Email**: contact@multitools.com
- **Twitter**: [@MultiTools](https://twitter.com/MultiTools)

## 🙏 Acknowledgments

- Icons: Emoji (built-in)
- Fonts: [Inter](https://fonts.google.com/specimen/Inter) by Google Fonts
- Framework: [React](https://reactjs.org/)
- Build Tool: [Vite](https://vitejs.dev/)
- Routing: [React Router](https://reactrouter.com/)

---

**Made with ❤️ by the Multi Tools Team**

⭐ Star us on GitHub if you find this useful!
"# MyToolVerse" 
"# MyToolVerse" 
