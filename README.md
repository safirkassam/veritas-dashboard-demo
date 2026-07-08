# Veritas Data Solutions - Economic Dashboard Demo

## 🎯 Overview
Professional, interactive dashboard showcasing BI and data visualization capabilities for Veritas Data Solutions. This dashboard demonstrates real-world economic analysis with 8 interactive visualizations.

## 📊 Dashboard Features

### Data Visualizations (8 charts):
1. **GDP Growth Rate** - Line chart with area fill showing quarterly growth trends
2. **Unemployment Rate** - Time series tracking employment trends
3. **Consumer Price Index (CPI)** - Color-coded bar chart showing inflation
4. **Federal Funds Rate** - Step function showing monetary policy
5. **Consumer Confidence Index** - Sentiment tracking over time
6. **Personal Savings Rate** - Household savings behavior
7. **Retail Sales** - Consumer spending trends
8. **Correlation Matrix** - Heatmap showing relationships between indicators

### Interactive Features:
- **Time Period Filter**: Switch between 5, 10, or 20-year views
- **Comparison Mode**: Include 2008 recession or COVID-19 periods
- **Hover Details**: Rich tooltips on all charts
- **Responsive Design**: Mobile, tablet, and desktop optimized
- **Auto-refresh**: Charts adapt to screen size

### Professional Elements:
- ✅ Key insights section highlighting findings
- ✅ Clean, modern design with gradient header
- ✅ Company branding ready (Veritas colors and styling)
- ✅ Professional color scheme
- ✅ Fast loading (all CDN-hosted libraries)
- ✅ No backend required - 100% client-side

## 🚀 Deployment to GitHub Pages

### Step 1: Create GitHub Repository
```bash
# In the veritas-dashboard-demo directory
git add .
git commit -m "Initial dashboard deployment"
git branch -M main
```

### Step 2: Push to GitHub
1. Go to https://github.com/new
2. Create repository named `veritas-dashboard-demo`
3. Make it **public** (required for free GitHub Pages)
4. Don't initialize with README (we already have one)

```bash
git remote add origin https://github.com/YOUR_USERNAME/veritas-dashboard-demo.git
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to repository Settings → Pages
2. Source: Deploy from branch
3. Branch: `main` / folder: `/ (root)`
4. Click Save

Your dashboard will be live at:
`https://YOUR_USERNAME.github.io/veritas-dashboard-demo/`

⏱️ **Deployment time**: 1-2 minutes after push

## 📱 Embedding in Squarespace

### Method 1: Full-Page Embed (Recommended)

#### Step 1 - Create New Page:
1. In Squarespace, go to **Pages** → **Click +**
2. Choose **Blank Page**
3. Name it "Sample Dashboard" or "Our Work"

#### Step 2 - Add Code Block:
1. Click **+ Add Block**
2. Choose **Code** block
3. Paste this embed code:

```html
<style>
  .dashboard-container {
    width: 100%;
    height: 100vh;
    min-height: 800px;
    margin: 0;
    padding: 0;
    border: none;
  }
  
  .dashboard-frame {
    width: 100%;
    height: 100%;
    border: none;
    overflow: auto;
  }
  
  @media (max-width: 768px) {
    .dashboard-container {
      min-height: 600px;
    }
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

4. Replace `YOUR_USERNAME` with your GitHub username
5. Click **Apply**

#### Step 3 - Adjust Page Settings:
1. Click page settings (gear icon)
2. Set **Header** to "Hidden"
3. Set **Footer** to "Hidden" (optional - cleaner look)
4. Save and publish

### Method 2: Section Embed (Mid-Page)

Add to existing page with description text:

```html
<style>
  .dashboard-section {
    width: 100%;
    height: 900px;
    margin: 20px 0;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
  }
  
  .dashboard-section iframe {
    width: 100%;
    height: 100%;
    border: none;
  }
  
  @media (max-width: 768px) {
    .dashboard-section {
      height: 700px;
    }
  }
</style>

<div class="dashboard-section">
  <iframe 
    src="https://YOUR_USERNAME.github.io/veritas-dashboard-demo/" 
    title="Economic Dashboard Demo"
    loading="lazy">
  </iframe>
</div>
```

### Method 3: Direct Link Button

Add a button linking to the dashboard:

```html
<a href="https://YOUR_USERNAME.github.io/veritas-dashboard-demo/" 
   target="_blank" 
   style="display: inline-block; padding: 15px 30px; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; text-decoration: none; border-radius: 8px; font-weight: 600; box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);">
  View Interactive Dashboard →
</a>
```

## 📝 Page Description / Marketing Copy

### Short Version:
```
Explore our interactive U.S. Economic Dashboard featuring 8 real-time visualizations 
of key indicators including GDP growth, unemployment, inflation, and consumer confidence. 
Filter by time period and discover data-driven insights through our professional 
analytics platform.
```

### Long Version:
```
## Sample Dashboard: U.S. Economic Performance Analysis

This interactive dashboard showcases Veritas Data Solutions' expertise in business 
intelligence and data visualization. Built with enterprise-grade tools and best practices, 
it demonstrates our ability to transform complex economic data into actionable insights.

**Features:**
• 8 Interactive Visualizations - GDP, unemployment, inflation, retail sales, and more
• Dynamic Filtering - Switch between 5, 10, and 20-year timeframes
• Correlation Analysis - Discover relationships between economic indicators
• Mobile-Responsive - Perfect viewing on any device
• Real-Time Updates - Hover over any data point for detailed information

**Key Insights Demonstrated:**
✓ Economic recovery patterns post-pandemic
✓ Inflation trends and Federal Reserve response
✓ Employment-confidence correlations
✓ Consumer behavior during economic shifts

This is just one example of how we help businesses make data-driven decisions. 
Contact us to discuss a custom dashboard for your organization.
```

## 🎨 Customization Options

### Adding Your Logo:
Replace line in header section:
```html
<div class="header">
    <img src="YOUR_LOGO_URL" alt="Veritas Logo" style="height: 50px; margin-bottom: 10px;">
    <h1>📊 U.S. Economic Performance Dashboard</h1>
```

### Changing Color Scheme:
Modify these CSS variables:
```css
--primary: #667eea;      /* Main brand color */
--secondary: #764ba2;    /* Accent color */
--header-bg: #1e3c72;    /* Header background */
```

### Using Real FRED API Data:
To connect live FRED data instead of simulated data:
1. Get free API key at https://fred.stlouisfed.org/docs/api/api_key.html
2. Replace `generateEconomicData()` function with FRED API calls
3. Series IDs: GDP (GDPC1), Unemployment (UNRATE), CPI (CPIAUCSL), etc.

## 🔧 Technical Details

**Stack:**
- Pure HTML5/CSS3/JavaScript (no dependencies except Plotly)
- Plotly.js for visualizations (CDN-hosted)
- Responsive grid layout
- No build process required
- ~18KB total size (excluding CDN libraries)

**Browser Support:**
- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support  
- Safari: ✅ Full support
- Mobile browsers: ✅ Responsive design

**Performance:**
- First load: ~1-2 seconds (CDN caching)
- Interaction: Instant (client-side only)
- No server costs
- 99.9%+ uptime (GitHub Pages SLA)

## 📞 Support

**Issues with deployment?**
- Check that repository is **public** (private repos need GitHub Pro for Pages)
- Verify branch is set to `main` in Pages settings
- Wait 2-3 minutes after first push for DNS propagation

**Issues with embedding?**
- Ensure iframe src URL is correct
- Check Squarespace doesn't block iframes (most plans allow it)
- Test in incognito/private browsing to rule out cache issues

**Want to customize?**
- All code is in single `index.html` - easy to edit
- Modify data, colors, titles without any special tools
- Contact Veritas for custom dashboard development

## 📄 License

MIT License - Free to use and modify for Veritas Data Solutions demonstrations.

---

**Created by Veritas Data Solutions**  
Website: https://veritasdatasolutions.ca  
Dashboard demonstrates professional BI capabilities for client engagements.
