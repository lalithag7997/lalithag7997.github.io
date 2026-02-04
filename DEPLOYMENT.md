# 🚀 Deployment Guide

## Deploy to GitHub Pages in 5 Steps

### Step 1: Create the GitHub Repository

Go to [GitHub](https://github.com) and create a new repository with the name:
```
lalithag7997.github.io
```

**Important:**
- Make it **PUBLIC**
- Do **NOT** check "Initialize with README"
- Do **NOT** add .gitignore or license

### Step 2: Open Terminal and Navigate to Your Website Folder

```bash
cd /Users/lalithagiridhar/personal-website
```

### Step 3: Initialize Git and Push to GitHub

Run these commands one by one:

```bash
# Initialize git repository
git init

# Add all files
git add .

# Create first commit
git commit -m "Initial commit: Modern personal website with animations"

# Rename branch to main
git branch -M main

# Connect to GitHub (use your repository)
git remote add origin https://github.com/lalithag7997/lalithag7997.github.io.git

# Push to GitHub
git push -u origin main
```

### Step 4: Enable GitHub Pages

1. Go to your repository: `https://github.com/lalithag7997/lalithag7997.github.io`
2. Click on **Settings** (top right)
3. Click on **Pages** (left sidebar)
4. Under "Source", select **main** branch
5. Click **Save**

### Step 5: Wait and Visit!

- GitHub will build your site (takes 1-5 minutes)
- Your website will be live at: **https://lalithag7997.github.io**
- You'll see a green checkmark when it's ready

## 📝 Making Updates

Whenever you want to update your website:

```bash
cd /Users/lalithagiridhar/personal-website

# Make your changes to the files
# Then:

git add .
git commit -m "Updated [describe what you changed]"
git push
```

Your site will automatically update in a few minutes!

## 🖼️ Adding Your Profile Photo

1. Add your photo to the `images` folder and name it `profile.jpg`
2. In `index.html`, find line 67 and change:
   ```html
   <div class="image-placeholder">
       <i class="fas fa-user-circle"></i>
       <!-- Replace with: <img src="images/profile.jpg" alt="Lalitha Giridhar"> -->
   </div>
   ```

   To:
   ```html
   <div class="image-placeholder">
       <img src="images/profile.jpg" alt="Lalitha Giridhar">
   </div>
   ```

3. Commit and push:
   ```bash
   git add .
   git commit -m "Added profile photo"
   git push
   ```

## 🔗 Update Your Social Links

In `index.html`, update these URLs:

1. **LinkedIn** (line 54): Change `http://linkedin.com` to your actual LinkedIn URL
2. **Google Scholar** (line 57): Change to your Google Scholar profile URL
3. **Contact section** (line 313): Update LinkedIn URL again

Then commit and push the changes.

## 🎨 Customization Tips

### Change Colors
Edit `styles.css`, lines 10-12:
```css
--primary-color: #6366f1;      /* Main purple color */
--secondary-color: #ec4899;    /* Pink accent */
--accent-color: #14b8a6;       /* Teal accent */
```

### Add Research Images
1. Put images in `images/research/` folder
2. Reference them in your research cards

### Enable Advanced Features
In `script.js`, uncomment these sections:
- Line 56: Particle background
- Line 120: Cursor trail effect
- Line 148: Typing animation

## ⚡ Quick Preview (Before Deploying)

To preview your site locally:

```bash
cd /Users/lalithagiridhar/personal-website
python3 -m http.server 8000
```

Then visit: `http://localhost:8000`

Press `Ctrl+C` to stop the server.

## 🆘 Troubleshooting

**Site not showing up?**
- Make sure repository name is exactly `lalithag7997.github.io`
- Check that it's PUBLIC
- Wait 5-10 minutes for GitHub to build it
- Check the Actions tab in your repo for build status

**Changes not appearing?**
- Clear your browser cache (Ctrl+Shift+R or Cmd+Shift+R)
- Wait a few minutes for GitHub to rebuild
- Check you pushed correctly: `git status` should say "nothing to commit"

**Images not loading?**
- Make sure image paths are correct
- Check file names match exactly (case-sensitive)
- Ensure images are committed: `git add images/` then `git commit` and `git push`

## 📧 Need Help?

If something doesn't work, check:
1. Repository is public
2. Repository name is correct
3. You've enabled GitHub Pages in settings
4. You've waited a few minutes

---

Good luck with your deployment! 🎉
