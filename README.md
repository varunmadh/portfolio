# Sales Portfolio - Varun Madhavan

A professional, modern portfolio website showcasing sales expertise and track record. Built with clean HTML, CSS, and JavaScript. Optimized for US and Canada markets.

## 🎯 Features

✅ **Professional Design**
- Modern, clean aesthetic with navy and teal color scheme
- Responsive design (mobile, tablet, desktop)
- Smooth animations and transitions
- Fast loading performance

✅ **Content Sections**
- Hero section with key value proposition
- Professional experience timeline
- Core competencies and skills
- Quick stats overview
- Contact methods and CTA

✅ **Optimized for Sales**
- Emphasis on metrics and achievements
- Clear value proposition
- Strong call-to-action elements
- Mobile-optimized for recruiters

✅ **Technical**
- Pure HTML5, CSS3, and vanilla JavaScript
- No dependencies or build tools required
- GitHub Pages compatible
- SEO-friendly structure
- Accessibility features included

## 📂 File Structure

```
├── index.html        # Main portfolio page
├── style.css         # Styling and responsive design
├── script.js         # Interactivity and animations
├── README.md         # This file
└── .gitignore        # Git ignore file (optional)
```

## 🚀 Deployment Guide - GitHub Pages

### Step 1: Create a GitHub Account (if you don't have one)
1. Go to [github.com](https://github.com)
2. Click "Sign up"
3. Follow the registration process

### Step 2: Create a New Repository

1. Log in to GitHub
2. Click the **"+"** icon in the top right corner
3. Select **"New repository"**
4. Name your repository: `portfolio` (or any name you prefer)
5. Add description: "Sales Portfolio"
6. Choose **Public** (important for GitHub Pages)
7. Click **"Create repository"**

### Step 3: Upload Your Files

#### Option A: Using GitHub Web Interface (Easiest)

1. In your new repository, click **"Add file"** → **"Upload files"**
2. Drag and drop these files:
   - `index.html`
   - `style.css`
   - `script.js`
3. Click **"Commit changes"**

#### Option B: Using Git (Command Line)

1. Open Terminal/Command Prompt
2. Navigate to your project folder:
   ```bash
   cd /path/to/your/portfolio
   ```

3. Initialize git (if not already done):
   ```bash
   git init
   ```

4. Add all files:
   ```bash
   git add .
   ```

5. Commit your changes:
   ```bash
   git commit -m "Initial portfolio commit"
   ```

6. Add your GitHub repository as remote:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
   ```

7. Push to GitHub:
   ```bash
   git branch -M main
   git push -u origin main
   ```

### Step 4: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **"Settings"** (gear icon)
3. Scroll down to **"Pages"** section (left sidebar)
4. Under "Source", select:
   - Branch: **`main`**
   - Folder: **`/ (root)`**
5. Click **"Save"**
6. Wait 1-2 minutes for deployment

### Step 5: Access Your Portfolio

Your portfolio will be live at:
- `https://YOUR_USERNAME.github.io/portfolio`

**Example:** If your GitHub username is `varunmadhavan`, your URL will be:
- `https://varunmadhavan.github.io/portfolio`

## 🔄 Custom Domain (Optional)

To use a custom domain (e.g., `varunmadhavan.com`):

1. Purchase a domain from services like Namecheap, GoDaddy, or Google Domains
2. In GitHub Settings → Pages, add your custom domain in the "Custom domain" field
3. Update your domain registrar's DNS settings to point to GitHub
4. GitHub will provide specific DNS records to add

## ✏️ Customization Guide

### Update Your Information

Edit `index.html` to personalize:

1. **Name and Title** (Hero Section):
   ```html
   <h1 class="hero-title">Your Title Here</h1>
   ```

2. **Contact Information**:
   ```html
   <a href="mailto:your-email@gmail.com">Your Email</a>
   <a href="tel:+1234567890">Your Phone</a>
   ```

3. **LinkedIn & Social Links**:
   ```html
   <a href="https://linkedin.com/in/your-profile/" target="_blank">LinkedIn Profile</a>
   ```

4. **Update Experience, Skills, and Achievement**

### Change Colors

Edit `:root` variables in `style.css`:

```css
:root {
    --navy: #0f1a2e;        /* Primary dark color */
    --teal: #00a8a8;        /* Accent color */
    --accent: #00c9b7;      /* Highlight color */
    /* ... other variables ... */
}
```

### Modify Fonts

Change typography in `style.css`:

```css
--font-display: 'Merriweather', serif;  /* Headings */
--font-body: 'Inter', sans-serif;       /* Body text */
```

Visit [Google Fonts](https://fonts.google.com) for more options.

## 📱 Responsive Design

The portfolio is fully responsive and tested on:
- ✅ Desktop (1920px, 1440px, 1024px)
- ✅ Tablet (768px, 810px)
- ✅ Mobile (480px, 640px)

## ♿ Accessibility

Features included:
- Semantic HTML structure
- ARIA labels where needed
- Keyboard navigation support
- Focus states for interactive elements
- Reduced motion preferences respected

## 🔍 SEO Optimization

The portfolio includes:
- Meta description
- Semantic HTML tags
- Proper heading hierarchy
- Mobile-friendly viewport settings

## 🐛 Troubleshooting

### Portfolio not showing up?
- Wait 2-3 minutes after enabling Pages
- Refresh the GitHub Pages settings page
- Check that repository is **Public**
- Verify branch is **main** and folder is **/(root)**

### Styling looks broken?
- Clear browser cache (Ctrl+Shift+Delete on Windows, Cmd+Shift+Delete on Mac)
- Try a different browser
- Check that all three files (HTML, CSS, JS) are uploaded

### Links not working?
- Check the URL path matches your repository name
- Update internal links if you renamed your repository
- External links should include `https://` protocol

### Custom domain not working?
- Wait 24-48 hours for DNS propagation
- Verify DNS records in your registrar
- Check GitHub Pages is showing your custom domain

## 📈 Next Steps

1. **Add a Portfolio Project Section** (Optional)
   - Showcase specific sales wins or campaigns

2. **Add a Blog** (Optional)
   - Share sales tips and insights

3. **Track Analytics** (Optional)
   - Add Google Analytics to track visitors

4. **Get Feedback**
   - Share with mentors and colleagues
   - Iterate based on feedback

## 🔗 Useful Resources

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [GitHub Desktop (GUI Client)](https://desktop.github.com)
- [Markdown Guide](https://www.markdownguide.org)
- [HTML/CSS Reference](https://developer.mozilla.org)

## 📞 Contact & Updates

Keep your portfolio updated:
- Update experience when you change roles
- Refresh skills section as you learn new tools
- Update contact information if it changes
- Review and refresh annually

## 📄 License

This portfolio template is free to use and modify for personal use.

---

**Built with ❤️ for Sales Professionals**

Ready to showcase your sales expertise? Your portfolio is now live! 🚀
