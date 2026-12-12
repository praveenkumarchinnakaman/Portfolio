# Praveenkumar Portfolio - React Version

A modern portfolio website built with React and Vite, converted from static HTML/CSS.

## 📁 Project Structure

```
portfolio-react/
├── src/
│   ├── components/
│   │   ├── Header.jsx          # Navigation header component
│   │   ├── Header.css          # Header styles
│   │   ├── Hero.jsx            # Main hero section with profile
│   │   ├── Hero.css            # Hero section styles
│   │   ├── Footer.jsx          # Footer with contact info
│   │   └── Footer.css          # Footer styles
│   ├── assets/
│   │   └── profile.jpg         # Profile image
│   ├── App.jsx                 # Main App component
│   ├── App.css                 # App container styles
│   ├── index.css               # Global styles
│   └── main.jsx                # Entry point
├── public/
├── index.html
├── package.json
└── vite.config.js
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation & Running

1. **Navigate to the project folder:**
   ```bash
   cd portfolio-react
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```

4. **Open your browser:**
   - The app will run at `http://localhost:5173`
   - Vite will show you the exact URL in the terminal

### Build for Production

```bash
npm run build
```

The production-ready files will be in the `dist/` folder.

### Preview Production Build

```bash
npm run preview
```

## 🎨 Components Overview

### Header Component
- Logo with yellow dot indicator
- Name and role display
- Navigation menu (Resume, Projects, Contact, Blog)

### Hero Component
- Circular profile image
- Welcome message and introduction
- Three action buttons (Resume, Projects, Get in Touch)

### Footer Component
- Contact information (Phone, Email)
- Social media icons
- Copyright notice

## 🔧 Customization

### Update Personal Information

**In `src/components/Header.jsx`:**
- Change name and role

**In `src/components/Hero.jsx`:**
- Update introduction text
- Modify button links

**In `src/components/Footer.jsx`:**
- Update phone number and email
- Add social media links

### Change Profile Image
Replace `src/assets/profile.jpg` with your own image.

### Modify Colors
Edit the CSS files in `src/components/` to change:
- Yellow accent: `#ffc400`
- Red button: `#ff4c4c`
- Blue button: `#7de3e3`

## 📝 Key Changes from HTML to React

1. ✅ Converted `class` to `className`
2. ✅ Split into reusable components
3. ✅ Component-based CSS organization
4. ✅ Image imports using ES6 modules
5. ✅ Semantic component structure
6. ✅ Added hover effects and transitions

## 🛠️ Technologies Used

- **React 18** - UI library
- **Vite** - Build tool and dev server
- **CSS3** - Styling
- **ES6+** - Modern JavaScript

## 📱 Responsive Design

The portfolio maintains the original design and is optimized for desktop viewing. For mobile responsiveness, consider adding media queries in the CSS files.

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio!

## 📄 License

© 2025 by Praveenkumar. All rights reserved.
