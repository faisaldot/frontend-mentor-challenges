# QR Code Component

![QR Code Component preview](/qr-code-component/design/desktop-design.jpg)

## 📋 Overview

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

### The Challenge

Users should be able to:

- [x] View the optimal layout depending on their device's screen size
- [x] See a QR code card component that is centered and responsive

### Screenshot

![Solution screenshot](./screenshot.jpg)

## 🛠️ Built With

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

## 💡 What I Learned

This challenge helped me practice:

**Centering elements with Flexbox:**

```css
body {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
}
```

**Using custom properties for consistent design:**

```css
:root {
  --color-white: hsl(0, 0%, 100%);
  --color-slate-300: hsl(212, 45%, 89%);
  --color-slate-500: hsl(216, 15%, 48%);
  --color-slate-900: hsl(218, 44%, 22%);
}
```

**Creating a card component:**

```css
.card {
  width: 320px;
  background-color: var(--color-white);
  padding: 16px;
  border-radius: 20px;
  box-shadow: 0 25px 25px rgba(0, 0, 0, 0.05);
}
```

## 📚 Useful Resources

- [CSS Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - Complete guide to Flexbox
- [HSL Color Picker](https://hslpicker.com/) - Helpful for working with HSL colors
- [A Modern CSS Reset](https://piccalil.li/blog/a-modern-css-reset/) - Great CSS reset baseline

## 👤 Author

- Frontend Mentor - [@faisaldot](https://www.frontendmentor.io/profile/faisaldot)
- GitHub - [@faisaldot](https://github.com/faisaldot)

## 🎯 Challenge Details

**Difficulty:** 🟢 Newbie  
**Technologies:** HTML, CSS  
**Estimated Time:** 30-60 minutes
