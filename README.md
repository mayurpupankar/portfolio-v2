# Professional Portfolio V2

A modern, ATS-optimized portfolio website designed from a recruiter and hiring manager perspective.

## 🚀 Features

- ✅ ATS-Friendly Design (no skill bars)
- ✅ Recruiter-Optimized Layout
- ✅ Quantified Achievements
- ✅ Professional Structure
- ✅ Fast Performance
- ✅ Vercel Deployment Ready

## 📁 Project Structure

```
portfolio-v2-vercel/
├── .github/workflows/vercel-deploy.yml
├── public/
│   ├── assets/
│   ├── css/
│   └── js/
├── index.html
├── vercel.json
└── package.json
```

## 🛠️ Setup

```bash
# Clone repository
git clone https://github.com/yourusername/portfolio-v2-vercel.git
cd portfolio-v2-vercel

# Install dependencies (optional)
npm install

# Test locally
python -m http.server 8000
# Visit: http://localhost:8000
```

## 📝 Customization

1. Update `index.html` with your information
2. Add your profile photo to `public/assets/images/profile.jpg`
3. Add your resume to `public/assets/documents/resume.pdf`
4. Customize colors in `public/css/style.css`

## 🚀 Deploy to Vercel

### Method 1: Vercel Dashboard (Easiest)
1. Push code to GitHub
2. Go to https://vercel.com
3. Import your GitHub repository
4. Click Deploy
5. Done! ✨

### Method 2: Vercel CLI
```bash
# Install Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy
vercel --prod
```

### Method 3: GitHub Actions (Automatic)
1. Get Vercel token from https://vercel.com/account/tokens
2. Link project: `vercel link`
3. Add secrets to GitHub:
   - VERCEL_TOKEN
   - VERCEL_ORG_ID
   - VERCEL_PROJECT_ID
4. Push to main branch - auto deploys!

## 📊 Performance

- Lighthouse Score: 95+
- First Contentful Paint: <1s
- Time to Interactive: <2s
- Fully ATS Compatible

## 📄 License

MIT License - Feel free to use for your personal portfolio

## 🙏 Support

For issues or questions, create an issue on GitHub.

---

**Made with ❤️ for job seekers**