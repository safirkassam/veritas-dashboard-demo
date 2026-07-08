# 🚀 Quick Start Guide - Deploy in 5 Minutes

## What You're Deploying
A professional, interactive economic dashboard with 8 visualizations that showcase Veritas Data Solutions' BI capabilities.

## Prerequisites
- GitHub account (free)
- 5 minutes

## Step-by-Step Deployment

### 1️⃣ Upload to GitHub (2 minutes)

**Option A: Via GitHub Web Interface (Easiest)**
1. Go to https://github.com/new
2. Repository name: `veritas-dashboard-demo`
3. Make it **Public** ✅
4. ❌ Don't add README, .gitignore, or license
5. Click **Create repository**
6. On the next page, click **uploading an existing file**
7. Drag and drop `index.html` and `README.md`
8. Click **Commit changes**

**Option B: Via Git Command Line**
```bash
# In this directory (veritas-dashboard-demo)
git add .
git commit -m "Deploy Veritas economic dashboard"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/veritas-dashboard-demo.git
git push -u origin main
```

### 2️⃣ Enable GitHub Pages (1 minute)
1. In your repository, click **Settings** (top right)
2. Scroll down to **Pages** (left sidebar)
3. Under "Source", select **Deploy from a branch**
4. Branch: Select **main**, folder: **/ (root)**
5. Click **Save**

✅ Your dashboard will be live in 1-2 minutes at:
```
https://YOUR_USERNAME.github.io/veritas-dashboard-demo/
```

### 3️⃣ Embed in Squarespace (2 minutes)

1. **Create new page:**
   - Pages → + → Blank Page
   - Name: "Sample Dashboard"

2. **Add embed code:**
   - Click "+ Add Block"
   - Choose "Code"
   - Paste this (replace YOUR_USERNAME):

```html
<style>
  .dashboard-container {
    width: 100%;
    height: 100vh;
    min-height: 800px;
    margin: 0;
    padding: 0;
  }
  .dashboard-frame {
    width: 100%;
    height: 100%;
    border: none;
  }
  @media (max-width: 768px) {
    .dashboard-container {min-height: 600px;}
  }
</style>

<div class="dashboard-container">
  <iframe 
    src="https://YOUR_USERNAME.github.io/veritas-dashboard-demo/" 
    class="dashboard-frame"
    title="Interactive Economic Dashboard"
    loading="lazy">
  </iframe>
</div>
```

3. **Optional page settings:**
   - Hide header/footer for full-screen experience
   - Add SEO description: "Interactive economic dashboard demo"

4. **Publish!**

## ✅ Verification Checklist

- [ ] GitHub repository is **public**
- [ ] index.html is in repository root
- [ ] GitHub Pages is enabled in Settings
- [ ] Dashboard loads at github.io URL (wait 2 min after enabling)
- [ ] Embed code has YOUR actual GitHub username
- [ ] Dashboard displays correctly in Squarespace preview
- [ ] Mobile view works (test on phone)

## 🔥 Feature Highlights to Show Clients

When demonstrating the dashboard:

1. **Interactive Filters** - Change time period (5/10/20 years)
2. **Hover Tooltips** - Point to any data point for details
3. **Responsive Design** - Resize browser to show mobile adaptation
4. **Multiple Chart Types** - Line, bar, heatmap, area fills
5. **Key Insights Panel** - Automated insights from data
6. **Correlation Analysis** - Heatmap showing indicator relationships
7. **Professional Branding** - Clean design matching modern BI tools
8. **Fast Loading** - Show page speed

## 📊 Data Story (For Your "Sample" Page)

**Page Title:** Sample Dashboard

**Description Text:**
```
Explore our interactive U.S. Economic Performance Dashboard featuring real-time 
analysis of 8 key indicators including GDP growth, unemployment rates, inflation 
trends, and consumer confidence.

Built with professional BI tools, this dashboard demonstrates our ability to 
transform complex data into clear, actionable insights. Filter by time period, 
explore correlations, and discover economic patterns through interactive 
visualizations.

This is just one example of how Veritas Data Solutions helps businesses make 
data-driven decisions. Contact us to discuss a custom analytics solution for 
your organization.
```

## 🎨 Quick Customizations

### Add Your Logo
In `index.html`, find the header section and add:
```html
<img src="https://veritasdatasolutions.ca/logo.png" 
     alt="Veritas Logo" 
     style="height: 60px; margin-bottom: 15px;">
```

### Change Colors
Find these lines in the CSS:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```
Replace with your brand colors.

### Update Company Name
Find all instances of "Veritas Data Solutions" and update if needed.

## 🆘 Troubleshooting

**Dashboard not loading?**
- Wait 2-3 minutes after enabling Pages
- Check repository is PUBLIC (not private)
- Verify URL: must end with `/veritas-dashboard-demo/` (with trailing slash)

**Blank page in Squarespace?**
- Check iframe src URL is correct
- Try adding `https://` explicitly
- Test the GitHub Pages URL directly first

**Mobile view broken?**
- The dashboard is responsive by default
- Check you copied the full CSS including media queries

**Want to update?**
- Edit index.html in GitHub web interface
- Changes go live automatically in 30-60 seconds

## 📞 Next Steps

1. ✅ Deploy dashboard to GitHub Pages
2. ✅ Embed on veritasdatasolutions.ca
3. 📸 Take screenshots for marketing materials
4. 📧 Share link with prospects: "Here's a live demo of our work"
5. 🎯 Customize colors/branding to match your site
6. 💡 Consider adding more dashboards (retail, sales, finance)

---

**Total Setup Time:** ~5 minutes  
**Cost:** $0 (completely free)  
**Uptime:** 99.9%+ (GitHub infrastructure)  
**Maintenance:** Zero (static hosting)

**Questions?** All details in the full README.md
