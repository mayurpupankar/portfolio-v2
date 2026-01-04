# 🚀 Complete Deployment Steps

## Step 1: Create Project Structure

```bash
# Create main folder
mkdir portfolio-v2-vercel
cd portfolio-v2-vercel

# Create all subfolders
mkdir -p .github/workflows
mkdir -p public/assets/images/projects
mkdir -p public/assets/documents
mkdir -p public/css
mkdir -p public/js
```

## Step 2: Copy All Files

Copy content from artifacts to respective files:

1. **index.html** - Main HTML (from artifact 1)
2. **public/css/style.css** - Styling (from CSS artifact)
3. **public/js/main.js** - JavaScript (above)
4. **vercel.json** - Vercel config (above)
5. **.vercelignore** - Ignore rules (above)
6. **.gitignore** - Git ignore (above)
7. **package.json** - Package config (above)
8. **.github/workflows/vercel-deploy.yml** - GitHub Actions (above)
9. **README.md** - Documentation (above)

## Step 3: Add Your Assets

```bash
# Add your profile photo (180x180px recommended)
# Save to: public/assets/images/profile.jpg

# Add your resume PDF
# Save to: public/assets/documents/resume.pdf

# Optional: Add project screenshots
# Save to: public/assets/images/projects/
```

## Step 4: Test Locally

```bash
# Using Python
python -m http.server 8000

# OR using Node.js
npx http-server -p 8000

# Visit: http://localhost:8000
```

## Step 5: Initialize Git

```bash
git init
git add .
git commit -m "Initial commit - Portfolio V2"
```

## Step 6: Create GitHub Repository

1. Go to https://github.com/new
2. Create repository named: `portfolio-v2-vercel`
3. Don't initialize with README (we already have one)

## Step 7: Push to GitHub

```bash
git branch -M main
git remote add origin https://github.com/yourusername/portfolio-v2-vercel.git
git push -u origin main
```

## Step 8: Deploy to Vercel

### Option A: Via Vercel Dashboard (Recommended)

1. Go to https://vercel.com
2. Sign up/Login with GitHub
3. Click "Add New Project"
4. Select your `portfolio-v2-vercel` repository
5. Configure:
   - **Framework Preset:** Other
   - **Root Directory:** ./
   - **Build Command:** (leave empty)
   - **Output Directory:** ./
6. Click "Deploy"
7. Wait ~1 minute
8. Your site is live! 🎉

**Your URL:** `https://portfolio-v2-vercel.vercel.app`

### Option B: Via Vercel CLI

```bash
# Install Vercel CLI
npm install -g vercel

# Login to Vercel
vercel login

# Deploy to production
vercel --prod

# Follow the prompts:
# ? Set up and deploy? [Y/n] y
# ? Which scope? Your Account
# ? Link to existing project? [y/N] n
# ? What's your project's name? portfolio-v2-vercel
# ? In which directory is your code located? ./
```

## Step 9: Setup GitHub Actions (Optional - Auto Deploy)

### Get Vercel Credentials:

1. **Get Vercel Token:**
   - Go to https://vercel.com/account/tokens
   - Create new token
   - Copy token

2. **Get Project IDs:**
   ```bash
   # In your project folder
   vercel link
   
   # This creates .vercel/project.json
   # Get VERCEL_ORG_ID and VERCEL_PROJECT_ID from:
   cat .vercel/project.json
   ```

### Add GitHub Secrets:

1. Go to GitHub repo → Settings → Secrets and variables → Actions
2. Click "New repository secret"
3. Add three secrets:
   - **Name:** `VERCEL_TOKEN` | **Value:** Your token
   - **Name:** `VERCEL_ORG_ID` | **Value:** From project.json
   - **Name:** `VERCEL_PROJECT_ID` | **Value:** From project.json

### Test Auto Deployment:

```bash
# Make a small change
echo "Updated" >> README.md

# Commit and push
git add .
git commit -m "Test auto deployment"
git push

# Check GitHub Actions tab to see deployment progress
# Your site will auto-update!
```

## Step 10: Configure Custom Domain (Optional)

1. Go to Vercel Dashboard → Your Project → Settings → Domains
2. Add your custom domain
3. Update DNS records as instructed by Vercel
4. Wait for SSL certificate (automatic, ~5 minutes)
5. Your site is live on custom domain! 🎉

## ✅ Final Checklist

Before going live, verify:

- [ ] All personal information updated
- [ ] Profile photo uploaded
- [ ] Resume PDF uploaded
- [ ] All contact links work
- [ ] All project links valid
- [ ] No placeholder text
- [ ] Mobile responsive tested
- [ ] Resume modal opens correctly
- [ ] All sections display properly
- [ ] No console errors
- [ ] Fast loading (test on slow 3G)

## 🎯 Post-Deployment

1. **Test Your Site:**
   ```
   Visit: https://your-project.vercel.app
   Test all features
   Check mobile view
   Test on different browsers
   ```

2. **Share Your Portfolio:**
   - Add to LinkedIn profile
   - Add to GitHub profile README
   - Share in job applications
   - Add to email signature

3. **Monitor Performance:**
   - Vercel Dashboard → Analytics
   - Check page views
   - Monitor load times
   - View visitor locations

## 🐛 Troubleshooting

### Issue: Resume not loading
**Solution:** Check file path is exactly `/public/assets/documents/resume.pdf`

### Issue: 404 on assets
**Solution:** Ensure all paths start with `/public/`

### Issue: GitHub Actions failing
**Solution:** Verify all three secrets are added correctly

### Issue: Slow loading
**Solution:** Optimize images (use TinyPNG, keep under 500KB each)

## 📧 Support

Need help? 
- Check Vercel docs: https://vercel.com/docs
- Create GitHub issue
- Join Vercel Discord: https://vercel.com/discord

---

**Congratulations! Your professional portfolio is now live! 🎉**
EOF

echo "✅ All configuration files created successfully!"
echo "📁 Folder structure ready"
echo "🚀 Ready to deploy to Vercel"
echo ""
echo "Next steps:"
echo "1. Copy all file contents from artifacts"
echo "2. Add your profile photo and resume"
echo "3. Test locally"
echo "4. Deploy to Vercel"
echo ""
echo "Good luck! 🌟"