# Quick Deployment Guide for Cloudflare Pages

## Option 1: Direct Upload (5 minutes)

1. **Go to Cloudflare Pages Dashboard**
   - Visit: https://dash.cloudflare.com/
   - Navigate to: Workers & Pages > Pages

2. **Create New Project**
   - Click "Create a project"
   - Select "Upload assets"

3. **Upload Your Files**
   - Upload all files from this folder:
     - index.html
     - styles.css
     - script.js
     - 404.html
     - README.md
   - Project name: "digi-t-kanta" (or your choice)

4. **Deploy**
   - Click "Deploy site"
   - Wait 30-60 seconds
   - Your site will be live at: https://[project-name].pages.dev

5. **Add Custom Domain (Optional)**
   - In project settings, go to "Custom domains"
   - Add "digi-t-kanta.fi"
   - Follow DNS setup instructions

## Option 2: Git Integration (Recommended for updates)

1. **Create Git Repository**
   ```bash
   cd digi-t-kanta-website
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. **Push to GitHub/GitLab**
   ```bash
   git remote add origin [your-repo-url]
   git push -u origin main
   ```

3. **Connect to Cloudflare Pages**
   - In Cloudflare Pages, click "Create a project"
   - Select "Connect to Git"
   - Authorize and select your repository
   - Build settings:
     - Build command: (leave empty)
     - Build output directory: /
   - Click "Save and Deploy"

4. **Automatic Deployments**
   - Every git push will trigger automatic deployment
   - Perfect for ongoing updates

## Custom Domain Setup

After deployment, configure your domain:

1. **In Cloudflare Pages:**
   - Go to project > Custom domains
   - Click "Set up a custom domain"
   - Enter: digi-t-kanta.fi

2. **DNS Records (if domain is in Cloudflare):**
   - Cloudflare will automatically configure
   - Just click "Activate domain"

3. **DNS Records (if domain is elsewhere):**
   - Add CNAME record:
     - Name: @ (or www)
     - Target: [your-project].pages.dev
   - Wait for DNS propagation (up to 24 hours)

## Post-Deployment

### Enable HTTPS
- Automatic with Cloudflare
- Free SSL certificate included

### Performance
- Cloudflare CDN automatically enabled
- Global edge network delivery

### Updates
- **Direct Upload**: Re-upload files through dashboard
- **Git Integration**: Push to repository

## Testing Your Site

After deployment, test:
- [ ] Homepage loads correctly
- [ ] Navigation works
- [ ] Mobile responsive design
- [ ] Contact form validation
- [ ] All sections visible
- [ ] 404 page works

## Support

If you need help:
- Cloudflare Docs: https://developers.cloudflare.com/pages/
- Community: https://community.cloudflare.com/

## Cost

- Cloudflare Pages: FREE
- Includes:
  - Unlimited bandwidth
  - 500 builds per month
  - Unlimited requests
  - Free SSL
  - Global CDN

---

**Ready to deploy?** Follow Option 1 for quickest deployment!
