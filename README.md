# Professional Angular 21 Portfolio

A modern, responsive, and animated professional portfolio website built with Angular 21, Angular Material, and TypeScript.

## 🎨 Features

### Design & Animations
- **Dynamic Animations**: Smooth transitions and slide-in effects throughout the site
- **Material Design**: Built with Angular Material components
- **Responsive Layout**: Fully responsive design that works on all devices
- **Dark/Light Theme**: Beautiful dark theme by default with light mode option
- **Custom Theme Support**: Create and customize your own themes

### Pages
- **Home**: Hero section with quick stats and call-to-action
- **Projects**: Showcase of featured projects with filtering
- **Skills**: Technical skills with proficiency bars and categories
- **About**: Professional experience timeline and education
- **Contact**: Contact form with validation and social links

### Technical Features
- Standalone components architecture
- TypeScript strict mode enabled
- Reactive forms with validation
- Theme persistence using localStorage
- Angular Material theme system
- SCSS styling with CSS variables
- Smooth routing with animations
- SEO-friendly HTML structure

## 🚀 Quick Start

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn

### Installation

1. **Install dependencies**
```bash
npm install
```

2. **Start development server**
```bash
npm start
```

The application will open at `http://localhost:4200`

## 📦 Project Structure

```
folio/
├── src/
│   ├── app/
│   │   ├── components/
│   │   │   ├── navbar/          # Navigation bar with theme toggle
│   │   │   └── footer/          # Footer with social links
│   │   ├── pages/
│   │   │   ├── home/            # Hero and home section
│   │   │   ├── projects/        # Projects showcase
│   │   │   ├── skills/          # Skills and proficiencies
│   │   │   ├── about/           # About and experience
│   │   │   └── contact/         # Contact form
│   │   ├── services/
│   │   │   └── theme.service.ts # Theme management service
│   │   ├── animations/
│   │   │   └── animations.ts    # Reusable animations
│   │   ├── app.component.ts     # Root component
│   │   ├── app.routes.ts        # Route configuration
│   │   └── ...
│   ├── styles.scss              # Global styles and theme variables
│   ├── main.ts                  # Application entry point
│   └── index.html               # HTML template
├── package.json                 # Dependencies and scripts
├── angular.json                 # Angular configuration
├── tsconfig.json                # TypeScript configuration
└── README.md                    # This file
```

## 🎯 Customization

### Update Personal Information

Edit the following files with your information:

1. **Name & Title** - Update in `src/app/pages/home/home.component.html`
2. **About Section** - Edit `src/app/pages/about/about.component.ts` and `.html`
3. **Projects** - Update project data in `src/app/pages/projects/projects.component.ts`
4. **Skills** - Modify skills in `src/app/pages/skills/skills.component.ts`
5. **Contact Info** - Update in `src/app/pages/contact/contact.component.ts` and footer

### Theme Customization

The portfolio uses CSS variables for theming. Edit `src/styles.scss` to customize:

```scss
:root {
  --primary-color: #1f1f1f;
  --secondary-color: #2d2d2d;
  --accent-color: #00bcd4;
  --accent-light: #4dd0e1;
  --text-primary: #ffffff;
  --text-secondary: #b0bec5;
  --surface-color: #121212;
  --border-color: #424242;
}
```

### Create Custom Themes

Use the `ThemeService` to create custom themes:

```typescript
const customTheme: ThemeConfig = {
  name: 'ocean',
  primary: '#001a33',
  secondary: '#003366',
  accent: '#0099ff',
  accentLight: '#33b3ff',
  textPrimary: '#ffffff',
  textSecondary: '#cccccc',
  surfaceColor: '#000d1a',
  borderColor: '#004d99'
};

this.themeService.createCustomTheme('ocean', customTheme);
```

## 📱 Responsive Breakpoints

- **Extra Small** (< 480px): Mobile phones
- **Small** (480px - 767px): Tablets
- **Medium** (768px - 1199px): Tablets and small desktops
- **Large** (≥ 1200px): Desktop computers

## 🔧 Available Scripts

```bash
# Start development server
npm start

# Build for production
npm run build

# Build optimized production bundle
npm run build:prod

# Run unit tests
npm test

# Run linting
npm lint

# Open in browser during development
npm run dev
```

## 📚 Dependencies

### Core
- `@angular/core` - Angular framework
- `@angular/common` - Common Angular utilities
- `@angular/router` - Routing module
- `@angular/animations` - Animation library
- `@angular/forms` - Forms handling

### Material
- `@angular/material` - Material Design components
- `@angular/cdk` - Component Dev Kit

### Other
- `rxjs` - Reactive extensions
- `typescript` - TypeScript compiler

## 🎨 Color Palette

### Dark Theme
- Primary: `#1f1f1f`
- Secondary: `#2d2d2d`
- Accent: `#00bcd4`
- Text Primary: `#ffffff`
- Text Secondary: `#b0bec5`

### Light Theme
- Primary: `#f5f5f5`
- Secondary: `#eeeeee`
- Accent: `#00897b`
- Text Primary: `#212121`
- Text Secondary: `#757575`

## 🚀 Deployment

### Build for Production
```bash
npm run build:prod
```

### Deploy to Netlify
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
netlify deploy --prod --dir=dist/portfolio
```

### Deploy to GitHub Pages
```bash
npm install -g angular-cli-ghpages

ng build --base-href /your-repo-name/
ngh
```

### Deploy to Firebase
```bash
npm install -g firebase-tools

firebase login
firebase init
firebase deploy
```

## 📋 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🐛 Troubleshooting

### Port 4200 already in use
```bash
ng serve --port 4201
```

### Module not found errors
```bash
npm install
rm -rf node_modules package-lock.json
npm install
```

### Styles not applying
Clear the browser cache and restart the development server:
```bash
npm start
```

## 📄 License

This project is open source and available under the MIT License.

## 💡 Tips & Tricks

1. **Use placeholder images**: Replace with your own images from services like Unsplash, Pexels, or Pixabay
2. **Optimize images**: Compress images before deployment
3. **Update favicon**: Replace `src/favicon.ico` with your own
4. **Add Google Analytics**: Include GA tracking code in `index.html`
5. **SEO optimization**: Update meta tags in `index.html`
6. **Add Sitemap**: Create `sitemap.xml` for better search indexing

## 🤝 Contributing

Feel free to fork this project and customize it for your needs. If you make improvements, consider sharing them back!

## 📞 Support

For issues, questions, or suggestions, please open an issue on the repository.

---

**Created with ❤️ using Angular 21**
# folio
