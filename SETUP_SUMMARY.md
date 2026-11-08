# Website Setup Summary

Your academic website has been created with Bootstrap 5! Here's what you have:

## ✅ Files Created

### Main Pages
- **index.html** - Landing page with profile, bio, and recent papers
- **research.html** - Research projects showcase
- **software.html** - Software packages and tools
- **cv.html** - Curriculum Vitae

### Supporting Files
- **css/custom.css** - Argonne National Laboratory color scheme
- **papers/paper1.html** - Template for individual paper pages
- **.nojekyll** - Ensures GitHub Pages works correctly
- **README.md** - General documentation
- **CUSTOMIZATION_GUIDE.md** - Step-by-step customization instructions

### Directory Structure
```
.
├── index.html
├── cv.html
├── research.html
├── software.html
├── css/
│   └── custom.css
├── images/
│   ├── papers/
│   └── research/
└── papers/
    └── paper1.html
```

## 🎨 Design Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile
- **Argonne Colors**:
  - Primary Blue: #003D79
  - Accent Teal: #00A19C
- **Clean Navigation**: Sticky navbar with mobile hamburger menu
- **No JavaScript Frameworks**: Pure HTML/CSS/Bootstrap
- **Fast Loading**: Minimal dependencies, CDN-hosted Bootstrap

## 📋 Next Steps

### Immediate Tasks

1. **Add Your Images**
   ```
   images/headshot.jpg (400x400px recommended)
   images/papers/paper1.jpg, paper2.jpg, etc.
   images/research/project1.jpg, project2.jpg, etc.
   ```

2. **Update Personal Information**
   - Your name, title, and affiliation
   - Email and contact details
   - Social media links (GitHub, LinkedIn, Scholar, ORCID)

3. **Customize Content**
   - Bio in `index.html`
   - Research projects in `research.html`
   - Software packages in `software.html`
   - CV details in `cv.html`

4. **Add Your Papers**
   - Update paper cards in `index.html`
   - Create detail pages in `papers/` folder using `paper1.html` as template

### Testing Locally

The site now uses Jekyll. Build and serve it locally with:
```bash
export PATH="/opt/homebrew/opt/ruby/bin:$PATH" # macOS with Homebrew Ruby
bundle exec jekyll serve
```
Then visit: http://localhost:4000

The `export` is needed once per new terminal session, not each time you open the website. To make it permanent for zsh, add `export PATH="/opt/homebrew/opt/ruby/bin:$PATH"` to `~/.zshrc`, then run `source ~/.zshrc` once or open a new terminal. Future sessions can run `bundle exec jekyll serve` directly from this directory.

Opening the source `index.html` directly or serving the repository with Python/Live Server skips Jekyll processing, so layouts and styles will be missing. See README.md for the current architecture; the remaining setup notes below describe the original template.

### Deploy to GitHub Pages

1. Commit your changes:
   ```bash
   git add .
   git commit -m "Set up academic website"
   git push origin main
   ```

2. Enable GitHub Pages in repository settings
3. Your site will be live at: https://fadikar.github.io

## 📖 Documentation

- **CUSTOMIZATION_GUIDE.md** - Detailed instructions for all customizations
- **README.md** - General overview and features
- **images/README.md** - Image size and format guidelines

## 🔧 Common Customizations

### Change Colors
Edit `css/custom.css` and update the CSS variables at the top.

### Add a New Paper
1. Add image to `images/papers/`
2. Copy `papers/paper1.html` to `papers/your-paper.html`
3. Update content in the new file
4. Add card to `index.html` recent papers section

### Add Google Analytics
Add tracking code to `<head>` of all HTML files.

### Add PDF CV Download
Upload your CV PDF and update the link in `cv.html`.

## 🎯 Key Features by Page

### Landing Page (index.html)
- Left sidebar: Photo, contact, social links
- Right content: Bio and recent papers grid
- Responsive: Sidebar moves to top on mobile

### Research (research.html)
- Grid of research projects
- Badge tags for topics
- Publication counts
- Collaborations section

### Software (software.html)
- Software package cards
- GitHub/documentation links
- Status badges (Active/Maintenance)
- Contributions section

### CV (cv.html)
- Education and experience
- Publications with DOI links
- Honors and awards
- Professional service
- Skills with badges
- PDF download button

### Paper Detail (papers/paper1.html)
- Full paper information
- Abstract and key contributions
- Links to PDF, DOI, code, data
- BibTeX citation
- Related publications

## ⚡ Quick Reference

**Bootstrap 5 Docs**: https://getbootstrap.com/docs/5.3/
**Bootstrap Icons**: https://icons.getbootstrap.com/
**GitHub Pages Docs**: https://docs.github.com/en/pages

## 💡 Tips

- Keep images optimized (under 200KB each)
- Use consistent image sizes for clean layouts
- Test mobile responsiveness before deploying
- Update copyright year in footers annually
- Keep content concise and scannable

---

**You're all set!** Follow the CUSTOMIZATION_GUIDE.md for detailed instructions on updating your content.
