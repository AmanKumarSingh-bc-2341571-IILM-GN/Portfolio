git --version# How to Connect Your Portfolio to GitHub

This guide will help you push your portfolio code to GitHub and host it for free using GitHub Pages.

---

## Step 1: Create a GitHub Account (if you don't have one)

1. Go to [github.com](https://github.com)
2. Click "Sign up" and follow the instructions
3. Verify your email address

---

## Step 2: Install Git (if not already installed)

Download and install Git from: https://git-scm.com

---

## Step 3: Create a New Repository

1. Log in to your GitHub account
2. Click the **+** icon in the top-right corner → **New repository**
3. Repository name: `portfolio` (or any name you prefer)
4. Choose **Public**
5. Click **Create repository**
6. **Don't initialize with README** (we'll push existing code)

---

## Step 4: Push Your Code to GitHub

Open your terminal/command prompt in your portfolio folder and run:

```
bash
# Initialize git
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit - Portfolio website"

# Add GitHub repository (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git

# Push to GitHub
git branch -M main
git push -u origin main
```

---

## Step 5: Enable GitHub Pages (to host your website)

1. Go to your repository on GitHub
2. Click **Settings** tab
3. In the left sidebar, click **Pages**
4. Under "Build and deployment":
   - Source: Select **Deploy from a branch**
   - Branch: Select **main** (or master)
   - Folder: Select **/ (root)**
5. Click **Save**
6. Wait 1-2 minutes, then refresh the page
7. You'll see a link like: `https://YOUR_USERNAME.github.io/portfolio/`

---

## Step 6: Update Your Portfolio with GitHub Link

Once your site is live, you can update your portfolio.html to include your GitHub link:

In the "Quick Links" section, you can add:
```
html
<div class="muted" style="font-size:13px">
  <a href="https://github.com/YOUR_USERNAME/portfolio" target="_blank">GitHub</a> • 
  <a href="#projects">Projects</a> • 
  <a href="#skills">Skills</a>
</div>
```

---

## Useful Git Commands

```
bash
# Check status
git status

# Add specific file
git add portfolio.html

# Commit changes
git commit -m "Updated portfolio"

# Push changes
git push

# Pull latest changes
git pull
```

---

## Troubleshooting

- **Permission denied**: Make sure you're logged into GitHub locally
- **Repository not found**: Check your repository URL is correct
- **Pages not loading**: Wait a few minutes and check the Pages settings again

---

## Quick Summary

| Step | Action |
|------|--------|
| 1 | Create GitHub account |
| 2 | Install Git |
| 3 | Create new repository on GitHub |
| 4 | Run git commands to push code |
| 5 | Enable GitHub Pages in Settings |
| 6 | Share your live URL! |

Your portfolio will be live at: `https://YOUR_USERNAME.github.io/portfolio/`
