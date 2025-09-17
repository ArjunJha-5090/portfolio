# Arjun Jha - Portfolio

A modern, responsive portfolio website showcasing your skills, projects, and experience as a Computer Science student at SRM Institute of Science and Technology.

## 🚀 Features

- Responsive design that works on all devices
- Modern animations and smooth scrolling
- Interactive contact form
- Social media integration
- Professional timeline layout
- Skill showcase with hover effects

## 📁 Project Structure

```
portfolio/
│
├── index.html          # Main HTML file
├── styles.css          # CSS styles
├── script.js           # JavaScript functionality
├── images/             # Image assets folder
│   └── profile.jpg     # Your profile photo (add this)
└── README.md          # This file
```

## 🖼️ Adding Your Photo

1. **Prepare your photo:**
   - Use a square image for best results (e.g., 500x500 pixels)
   - Supported formats: JPG, PNG, WebP
   - Keep file size under 1MB for faster loading

2. **Add the photo:**
   - Save your photo as `profile.jpg` in the `images/` folder
   - Or rename the file and update the HTML accordingly

3. **If using a different filename:**
   - Open `index.html`
   - Find line 73: `<img src="images/profile.jpg" alt="Arjun Jha" id="profileImage">`
   - Change `profile.jpg` to your filename

## 🛠️ Customization

### Adding Your Projects

1. Open `index.html`
2. Find the projects section (around line 192)
3. Replace the placeholder project cards with your actual projects:

```html
<div class="project-card">
    <div class="project-icon">
        <i class="fas fa-code"></i> <!-- Change icon -->
    </div>
    <h3>Your Project Name</h3>
    <p>Description of what your project does and the problem it solves.</p>
    <div class="project-tech">
        <span class="tech-tag">HTML</span>
        <span class="tech-tag">CSS</span>
        <span class="tech-tag">JavaScript</span>
    </div>
    <div class="project-links">
        <a href="https://github.com/ArjunJha-5090/your-repo" class="project-link">
            <i class="fab fa-github"></i> Code
        </a>
        <a href="your-live-demo-link" class="project-link">
            <i class="fas fa-external-link-alt"></i> Live
        </a>
    </div>
</div>
```

### Updating Skills

1. Find the skills section in `index.html` (around line 119)
2. Add or modify skill items:

```html
<div class="skill-item">
    <i class="fab fa-react"></i> <!-- Icon -->
    <span>React</span>          <!-- Skill name -->
</div>
```

### Modifying Colors

1. Open `styles.css`
2. Look for color variables at the top or search for specific colors:
   - Primary color: `#3498db` (blue)
   - Secondary color: `#2c3e50` (dark blue)
   - Accent color: `#ffd700` (gold)

## 🌐 Deployment Options

### Option 1: GitHub Pages
1. Create a new repository on GitHub
2. Upload all portfolio files
3. Go to Settings > Pages
4. Select main branch as source
5. Your site will be available at: `https://yourusername.github.io/repository-name`

### Option 2: Netlify
1. Create account on netlify.com
2. Drag and drop your portfolio folder
3. Get instant deployment with custom URL

### Option 3: Vercel
1. Create account on vercel.com
2. Import from GitHub or upload files
3. Get automatic deployment

## 📱 Testing

1. **Open the portfolio:**
   ```bash
   # Navigate to portfolio folder
   cd /Users/arjunjha/portfolio
   
   # Open in browser (macOS)
   open index.html
   ```

2. **Test responsiveness:**
   - Open in different browsers
   - Test on mobile devices
   - Use browser dev tools to simulate different screen sizes

## 🎨 Icons

This portfolio uses Font Awesome icons. You can find more icons at:
- https://fontawesome.com/icons

To change an icon, replace the class name:
```html
<i class="fas fa-code"></i>     <!-- Code icon -->
<i class="fas fa-gamepad"></i>  <!-- Gaming icon -->
<i class="fab fa-python"></i>   <!-- Python icon -->
```

## 📝 Content Updates

### Personal Information
- Update your bio in the about section
- Modify contact details
- Add or remove social links

### Experience Timeline
- Add new experiences
- Update dates and descriptions
- Reorder items chronologically

## 🔧 Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge

## 📞 Support

If you need help customizing your portfolio:
1. Check the comments in the code files
2. Refer to this README
3. Look up HTML/CSS/JavaScript tutorials online

## 📄 License

This portfolio template is free to use and modify for personal projects.

---

**Created for Arjun Jha - SRM Institute of Science and Technology**
*Expected Graduation: May 2029*