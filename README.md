# Syazwan Salleh - Portfolio Website

A clean, modern, and professional resume website built with HTML5, CSS3, and JavaScript.

## Features

- Responsive design (desktop, tablet, mobile)
- Fixed navigation with smooth scrolling
- Mobile-friendly hamburger menu
- Professional corporate styling
- Fast loading and optimized

## Deployment to GitHub Pages

### Step 1: Initialize Git Repository

Open your terminal in this project directory and run:

```bash
git init
git add .
git commit -m "Initial commit: Portfolio website"
```

### Step 2: Create GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Name it (e.g., `portfolio-website` or `syazwan-salleh-portfolio`)
5. **Do NOT** initialize with README, .gitignore, or license (we already have files)
6. Click "Create repository"

### Step 3: Push to GitHub

After creating the repository, GitHub will show you commands. Run these in your terminal:

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` and `YOUR_REPO_NAME` with your actual GitHub username and repository name.

### Step 4: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on "Settings" tab
3. Scroll down to "Pages" in the left sidebar
4. Under "Source", select "Deploy from a branch"
5. Select "main" branch and "/ (root)" folder
6. Click "Save"
7. Wait a few minutes for GitHub to build your site
8. Your website will be available at: `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`

## Customization

### Update Contact Information

Edit `index.html` and update:
- Email address (line ~178)
- LinkedIn profile URL (line ~182)

### Add Resume PDF

1. Add your resume PDF file to the project root as `resume.pdf`
2. In `script.js`, uncomment lines 80-87 to enable the download functionality

## Local Development

Simply open `index.html` in your web browser to view the website locally.

## License

© 2024 Syazwan Salleh. All rights reserved.

