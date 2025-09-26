# Sample Landing Page - Cloudflare Pages

A modern, responsive wireframe-style landing page built for deployment on Cloudflare Pages. This project demonstrates clean design principles, modern web development practices, and optimized performance.

## 🚀 Features

- **Modern Design**: Clean, wireframe-style design with professional typography
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices  
- **Performance Optimized**: Fast loading with minimal dependencies
- **Interactive Elements**: Smooth animations, form handling, and mobile navigation
- **Cloudflare Pages Ready**: Configured for seamless deployment on Cloudflare Pages

## 📁 Project Structure

```
cloudflare-pages/
├── index.html          # Main HTML file
├── styles.css          # CSS stylesheet
├── script.js           # JavaScript functionality
├── README.md           # Project documentation
└── _headers            # Cloudflare Pages headers configuration
```

## 🛠️ Technologies Used

- **HTML5**: Semantic markup with accessibility features
- **CSS3**: Modern CSS with Flexbox and Grid layouts
- **Vanilla JavaScript**: No frameworks - pure, lightweight JavaScript
- **Google Fonts**: Inter font family for modern typography

## 📱 Sections Included

1. **Header/Navigation**: Fixed header with responsive mobile menu
2. **Hero Section**: Eye-catching introduction with call-to-action buttons
3. **Features**: Grid layout showcasing key features with icons
4. **About**: Information section with statistics
5. **Contact**: Contact form with validation and contact information
6. **Footer**: Links and additional information

## 🚀 Deployment on Cloudflare Pages

### Option 1: Git Integration (Recommended)

1. **Push to Git Repository**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Sample landing page"
   git branch -M main
   git remote add origin https://github.com/yourusername/your-repo.git
   git push -u origin main
   ```

2. **Connect to Cloudflare Pages**:
   - Log in to your Cloudflare dashboard
   - Go to Pages > Create a project
   - Connect your Git repository
   - Select your repository and branch
   - Configure build settings:
     - Build command: (leave empty - static site)
     - Build output directory: `/` (root directory)
   - Deploy

### Option 2: Direct Upload

1. **Zip your files**:
   ```bash
   zip -r landing-page.zip index.html styles.css script.js _headers
   ```

2. **Upload to Cloudflare Pages**:
   - Go to Pages > Create a project > Direct upload
   - Upload your zip file
   - Deploy

## ⚙️ Configuration

The project includes a `_headers` file for Cloudflare Pages that sets up:
- Security headers
- Cache control
- Performance optimizations

## 🎨 Customization

### Colors
The main brand color is defined as `#0066cc`. To change it:
1. Update the CSS custom properties in `styles.css`
2. Search and replace color values throughout the file

### Content
- Update text content in `index.html`
- Modify company/brand information
- Replace placeholder contact information

### Features
- Add or remove feature cards in the features section
- Update icons (currently using emoji - can be replaced with icon fonts or SVGs)

## 📈 Performance Features

- Minimal CSS and JavaScript footprint
- Optimized images (placeholder design for now)
- Efficient animations using CSS transforms
- Lazy loading considerations for future image additions

## 🔧 Development

To work on this project locally:

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/your-repo.git
   cd your-repo
   ```

2. **Serve locally** (optional):
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js (if you have npx)
   npx serve .
   
   # Or simply open index.html in your browser
   ```

3. **Make changes** and test in browser
4. **Commit and push** to trigger automatic deployment

## 📝 Browser Support

- Chrome/Chromium 60+
- Firefox 60+
- Safari 12+
- Edge 79+

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements.

## 📞 Support

If you have any questions or need help with deployment, feel free to:
- Open an issue in the repository
- Check Cloudflare Pages documentation
- Contact support

---

**Built with ❤️ for Cloudflare Pages**