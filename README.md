# KARANJA WARDROBE - Premium Clothing Brand Website

## 🎨 Overview
A modern, responsive website for KARANJA WARDROBE clothing brand built with pure HTML, CSS, and JavaScript.

## ✨ Features

### Responsive Design
- Mobile-first approach
- Works on all screen sizes (mobile, tablet, desktop)
- Smooth animations and transitions

### Key Sections
1. **Navigation Bar** - Sticky navbar with smooth scroll links
2. **Hero Section** - Eye-catching banner with call-to-action button
3. **About Section** - Brand story and values
4. **Products Section** - Featured products grid with hover effects
5. **Contact Section** - Contact form for customer inquiries
6. **Footer** - Social media links and copyright info

### Interactive Elements
- Smooth scroll navigation
- Mobile hamburger menu
- Product "Add to Cart" functionality
- Contact form validation
- Hover effects and animations
- Dynamic navbar effects on scroll

## 📁 File Structure

```
KARANJA-WARDROBE/
├── index.html      # Main HTML file
├── styles.css      # All styling
├── script.js       # Interactive functionality
└── README.md       # This file
```

## 🚀 Quick Start

### Option 1: Open Locally
1. Clone the repository
   ```bash
   git clone https://github.com/karanja-maker/KARANJA-WARDROBE.git
   cd KARANJA-WARDROBE
   ```
2. Open `index.html` in your web browser
   - Right-click → Open with → Browser
   - Or use Live Server extension in VS Code

### Option 2: Deploy to GitHub Pages
1. Go to repository settings
2. Find "Pages" section
3. Select `main` branch as source
4. Your site will be live at: `https://karanja-maker.github.io/KARANJA-WARDROBE/`

### Option 3: Deploy to Other Platforms
- **Netlify**: Connect your GitHub repo and auto-deploy
- **Vercel**: Similar to Netlify with easy setup
- **Heroku**: Push to Heroku for live hosting

## 🎯 Customization Guide

### Change Brand Colors
Edit `styles.css`:
- Primary color (dark blue): `#2c3e50`
- Accent color (gold): `#d4af37`
- Background: `#f8f9fa`

### Update Product Information
Edit `index.html` - modify the products grid section:
```html
<div class="product-card">
    <div class="product-image" style="background-color: #YOUR_COLOR;"></div>
    <h3>Your Product Name</h3>
    <p class="price">$XX.99</p>
    <button class="add-to-cart">Add to Cart</button>
</div>
```

### Add Product Images
Replace `background-color` with actual images:
```html
<div class="product-image" style="background-image: url('path/to/image.jpg'); background-size: cover;"></div>
```

### Update Social Links
Edit footer section in `index.html`:
```html
<a href="https://facebook.com/yourpage">Facebook</a>
<a href="https://instagram.com/yourpage">Instagram</a>
<a href="https://twitter.com/yourpage">Twitter</a>
```

## 🛠️ Technologies Used
- **HTML5** - Structure
- **CSS3** - Styling & Animations
- **JavaScript (ES6)** - Interactivity

## 📱 Browser Compatibility
- Chrome (Latest)
- Firefox (Latest)
- Safari (Latest)
- Edge (Latest)
- Mobile browsers (Chrome, Safari)

## 🎬 Features Explained

### Smooth Scrolling
Click any navigation link to smoothly scroll to that section.

### Mobile Menu
On mobile devices, click the hamburger icon to toggle the navigation menu.

### Add to Cart
Click "Add to Cart" to add products (displays count and confirmation).

### Contact Form
Fill in the contact form to send inquiries (displays confirmation message).

## 📧 Contact & Support
For questions or issues, contact: karanja-maker@example.com

## 📄 License
MIT License - Feel free to use this template for your clothing brand!

## 🎉 Next Steps
1. Customize colors and branding
2. Add your actual product images
3. Update social media links
4. Deploy to GitHub Pages or your hosting
5. Add more products and content
6. Consider adding payment integration (Stripe, PayPal)

Happy selling! 🛍️