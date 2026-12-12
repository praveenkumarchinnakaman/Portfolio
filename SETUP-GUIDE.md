# 🚀 Quick Setup Guide

## Step-by-Step Instructions

### 1️⃣ Open Terminal in Project Folder
Navigate to the `portfolio-react` folder:
```bash
cd portfolio-react
```

### 2️⃣ Install Dependencies
Run this command once to install all required packages:
```bash
npm install
```

### 3️⃣ Start Development Server
```bash
npm run dev
```

### 4️⃣ View Your Portfolio
Open your browser and go to:
```
http://localhost:5173
```
(or the port shown in your terminal)

---

## 📂 What Was Created?

### Components (in `src/components/`)
- **Header.jsx** - Top navigation bar with your name and menu
- **Hero.jsx** - Main section with profile picture and intro
- **Footer.jsx** - Bottom section with contact info

### Styles (CSS files)
- Each component has its own CSS file
- `index.css` - Global styles
- `App.css` - Container styles

### Assets
- `profile.jpg` - Your profile image

---

## ✏️ How to Customize

### Change Your Info
1. **Name & Role**: Edit `src/components/Header.jsx`
2. **Introduction**: Edit `src/components/Hero.jsx`
3. **Contact Info**: Edit `src/components/Footer.jsx`

### Change Profile Picture
Replace `src/assets/profile.jpg` with your image

### Change Colors
Edit the CSS files:
- Yellow: `#ffc400`
- Red: `#ff4c4c`
- Blue: `#7de3e3`

---

## 🎯 Key React Concepts Used

1. **Components** - Reusable UI pieces
2. **JSX** - HTML-like syntax in JavaScript
3. **Props** - Pass data between components (ready for future use)
4. **CSS Modules** - Organized styling per component
5. **ES6 Imports** - Modern JavaScript imports

---

## 🔥 Hot Module Replacement (HMR)
When you save any file, the browser automatically updates without refresh!

---

## 📦 Build for Production

When ready to deploy:
```bash
npm run build
```

This creates optimized files in the `dist/` folder.

---

## ❓ Troubleshooting

**Port already in use?**
- Vite will automatically try another port (5174, 5175, etc.)

**Image not showing?**
- Make sure `profile.jpg` exists in `src/assets/`
- Check the import path in `Hero.jsx`

**Styles not applying?**
- Verify CSS files are imported in component files
- Check for typos in className attributes

---

## 🎉 You're All Set!

Your static HTML/CSS portfolio is now a modern React application with:
- ✅ Component-based architecture
- ✅ Fast development with Vite
- ✅ Hot reload for instant updates
- ✅ Production-ready build system
- ✅ Clean, maintainable code structure

Happy coding! 🚀
