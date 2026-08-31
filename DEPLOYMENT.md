# Deployment Guide

## GitHub Pages Deployment

This portfolio is configured to deploy on GitHub Pages for free hosting.

### Prerequisites
- GitHub account
- Repository created and public
- Files pushed to repository

### Step-by-Step Deployment

#### 1. Enable GitHub Pages

1. Go to your repository: `https://github.com/zaharaddinmhadi-ship-it/portfolio`
2. Click **Settings** (gear icon)
3. Scroll to **Pages** section (left sidebar)
4. Under "Source", select:
   - **Branch**: `main`
   - **Folder**: `/ (root)`
5. Click **Save**

#### 2. GitHub Pages URL

Your portfolio will be live at:
```
https://zaharaddinmhadi-ship-it.github.io/portfolio/
```

*Note: It may take 1-2 minutes for changes to appear*

### Verify Deployment

1. Navigate to the URL above
2. Check that all pages load correctly
3. Test navigation links
4. Verify responsive design on mobile
5. Check console for any JavaScript errors (F12)

### Making Updates

1. Edit files locally or on GitHub
2. Commit changes to `main` branch
3. Push to GitHub
4. GitHub Pages automatically rebuilds (30 seconds - 2 minutes)
5. Refresh browser to see changes

### Custom Domain (Optional)

To use a custom domain (e.g., zaharaddin.com):

1. Go to **Settings → Pages**
2. Under "Custom domain", enter your domain
3. Click **Save**
4. Update DNS records with your domain registrar:
   ```
   CNAME record: portfolio.github.io
   OR
   A records (for root domain):
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```
5. Wait for DNS propagation (24-48 hours)

### Troubleshooting

**Pages not loading?**
- Verify repository is public
- Check Settings → Pages for any errors
- Ensure `index.html` exists in root
- Clear browser cache (Ctrl+Shift+Del)

**Changes not updating?**
- Clear browser cache
- Hard refresh (Ctrl+Shift+R)
- Wait 2-3 minutes for rebuild
- Check GitHub Actions for build status

**404 errors?**
- Verify file paths are correct
- Check that relative links are accurate
- Ensure `index.html` is in root directory

## Alternative Deployment Options

### Netlify (Free Tier)

1. Go to [netlify.com](https://netlify.com)
2. Click **New site from Git**
3. Connect GitHub repository
4. Deploy settings:
   - **Build command**: (leave empty)
   - **Publish directory**: (root)
5. Click **Deploy**

**Advantages:**
- Automatic deployments on push
- Custom domain support
- Form submissions support (with paid plans)
- Better performance with CDN

### Vercel (Free Tier)

1. Go to [vercel.com](https://vercel.com)
2. Click **New Project**
3. Import GitHub repository
4. Click **Deploy**

**Advantages:**
- Simple deployment
- Custom domain support
- Fast global CDN
- Automatic SSL

### Local Server (Testing)

For local testing before deploying:

**Python 3:**
```bash
cd portfolio
python -m http.server 8000
# Visit http://localhost:8000
```

**Python 2:**
```bash
python -m SimpleHTTPServer 8000
```

**Node.js (http-server):**
```bash
npm install -g http-server
http-server
```

**PHP:**
```bash
php -S localhost:8000
```

## Performance Optimization

### Before Deployment

1. **Test Responsiveness**
   - Open DevTools (F12)
   - Toggle device toolbar (Ctrl+Shift+M)
   - Test on various screen sizes

2. **Check Links**
   - Verify all navigation links work
   - Test social media links
   - Check email/phone links

3. **Browser Compatibility**
   - Test in Chrome, Firefox, Safari, Edge
   - Verify mobile browsers

4. **Performance**
   - Check Network tab in DevTools
   - Monitor load times
   - Verify no console errors

### After Deployment

1. **Monitor Performance**
   - Use Google PageSpeed Insights
   - Check GitHub Pages analytics
   - Monitor uptime

2. **SEO**
   - Submit sitemap to Google Search Console
   - Verify mobile-friendly in Search Console
   - Monitor search rankings

## Continuous Deployment

### GitHub Actions (Automatic)

GitHub Pages automatically deploys when you push to main:

```yaml
# .github/workflows/pages.yml (auto-created by GitHub)
name: Deploy to GitHub Pages

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./
```

### Manual Deployment Checklist

- [ ] All changes tested locally
- [ ] No console errors
- [ ] Links verified
- [ ] Mobile responsive tested
- [ ] Commit message is descriptive
- [ ] Push to main branch
- [ ] Verify live URL
- [ ] Test on different browsers

## Maintenance

### Regular Updates

1. Update content as needed
2. Add new projects/experience
3. Refresh skills list
4. Update contact information
5. Keep dependencies current

### Backup

Always keep a local copy:
```bash
git clone https://github.com/zaharaddinmhadi-ship-it/portfolio.git
```

### Analytics

Add Google Analytics (optional):
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

## Support

For GitHub Pages issues:
- [GitHub Pages Documentation](https://pages.github.com/)
- [GitHub Pages Help](https://docs.github.com/en/pages)
- [GitHub Community](https://github.community/)

---

**Last Updated**: August 31, 2026
