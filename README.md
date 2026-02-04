# Lalitha Giridhar - Personal Website

A modern, dynamic personal website showcasing research, publications, and professional experience in signal processing and wireless communications.

## Features

- **Animated Hero Section** with gradient orbs and smooth transitions
- **Responsive Design** that works on all devices
- **Interactive Research Cards** with hover effects
- **Timeline for News & Updates** with smooth animations
- **Publications Section** with citation copying
- **Smooth Scrolling Navigation** with active link highlighting
- **Mobile-Friendly Menu** with hamburger toggle
- **Scroll-to-Top Button** for easy navigation
- **Dynamic Animations** triggered on scroll

## Quick Start

### Option 1: GitHub Pages (Recommended - Free Hosting)

1. **Create a new repository on GitHub:**
   - Repository name: `lalithag7997.github.io`
   - Make it public
   - Don't initialize with README (we already have one)

2. **Push this code to GitHub:**
   ```bash
   cd personal-website
   git init
   git add .
   git commit -m "Initial commit: Modern personal website"
   git branch -M main
   git remote add origin https://github.com/lalithag7997/lalithag7997.github.io.git
   git push -u origin main
   ```

3. **Enable GitHub Pages:**
   - Go to your repository settings
   - Navigate to "Pages" in the left sidebar
   - Under "Source", select "main" branch
   - Click "Save"

4. **Your site will be live at:** `https://lalithag7997.github.io`
   (It may take a few minutes to deploy)

### Option 2: Local Testing

Open `index.html` in your browser or use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (if you have it)
npx http-server
```

Then visit `http://localhost:8000`

## Customization

### Adding Your Profile Photo

1. Add your photo to the `images` folder as `profile.jpg`
2. In `index.html`, find this line (around line 67):
   ```html
   <!-- Replace with: <img src="images/profile.jpg" alt="Lalitha Giridhar"> -->
   ```
3. Replace the placeholder with:
   ```html
   <img src="images/profile.jpg" alt="Lalitha Giridhar">
   ```

### Updating Social Links

In `index.html`, update these links (around line 53-62):
- LinkedIn: Replace `http://linkedin.com` with your actual LinkedIn URL
- Google Scholar: Replace `https://scholar.google.com` with your Google Scholar profile URL
- GitHub: Already set to `https://github.com/lalithag7997`

### Adding PDF Links to Publications

For each publication in the Publications section, update the PDF links:
```html
<a href="path/to/your/paper.pdf" class="pub-link"><i class="fas fa-file-pdf"></i> PDF</a>
```

### Customizing Colors

Edit `styles.css` at the top to change the color scheme:
```css
:root {
    --primary-color: #6366f1;  /* Change this */
    --secondary-color: #ec4899; /* And this */
    --accent-color: #14b8a6;   /* And this */
}
```

### Adding More Research Images

1. Add images to the `images/research/` folder
2. Reference them in the research cards or create a gallery section

## File Structure

```
personal-website/
├── index.html          # Main HTML file
├── styles.css          # All styling and animations
├── script.js           # Interactive features
├── README.md           # This file
└── images/             # Your images go here
    ├── profile.jpg     # Your profile photo
    └── research/       # Research-related images
```

## Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with gradients, animations, and grid/flexbox
- **Vanilla JavaScript** - No frameworks, just clean JS
- **Font Awesome** - Icons
- **Google Fonts** - Inter & Space Grotesk fonts

## Features Breakdown

### Animations
- Gradient orbs floating in the background
- Fade-up animations on scroll
- Hover effects on cards and buttons
- Smooth page transitions
- Wave animation on the emoji

### Interactive Elements
- Responsive navigation with mobile menu
- Scroll-to-top button
- Citation copying to clipboard
- Active section highlighting in navbar
- Smooth scrolling to sections

### Advanced Features (Optional - Currently Commented Out)
- Particle background system
- Cursor trail effect
- Typing animation for hero subtitle

To enable these, uncomment the relevant sections in `script.js`

## Browser Support

Works on all modern browsers:
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Performance

- Optimized animations using CSS transforms
- Efficient scroll listeners with throttling
- Minimal dependencies (only Font Awesome CDN)
- Fast loading time

## Next Steps

1. Add your profile photo
2. Update all social media links
3. Add PDF links to your publications
4. Customize colors if desired
5. Add any additional sections you need
6. Deploy to GitHub Pages!

## Support

If you have any questions about customizing or deploying this site, feel free to reach out!

## License

Feel free to use this as a template for your own website.

---

Built with ❤️ for research and innovation
