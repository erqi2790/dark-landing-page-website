# Website Deployment Instructions

## Download Files
1. Download the `dark-landing-page-static.zip` file from this project
2. Extract the zip file to get the `out` folder containing all website files

## Deployment Options

### Option 1: Apache/Nginx Web Server
1. Upload the contents of the `out` folder to your web server's document root (e.g., `/var/www/html` or `/public_html`)
2. Ensure your web server is configured to serve static files
3. The main page will be accessible at your domain's root URL

### Option 2: Static Hosting Services
Upload the `out` folder contents to:
- **Netlify**: Drag & drop the `out` folder to netlify.com/drop
- **Vercel**: Connect your repository or upload the folder
- **GitHub Pages**: Upload to a GitHub repository and enable Pages
- **AWS S3**: Upload to an S3 bucket configured for static website hosting

### Option 3: Server Upload via FTP/SFTP
1. Connect to your server via FTP/SFTP client (FileZilla, WinSCP, etc.)
2. Navigate to your web server's document root directory
3. Upload all contents from the `out` folder to this directory
4. Ensure proper file permissions (usually 644 for files, 755 for directories)

## Important Notes
- The website is completely static (HTML, CSS, JS) - no server-side processing required
- Supports any web server that can serve static files
- Mobile responsive design included
- All assets are self-contained (no external dependencies)

## File Structure After Deployment
```
your-domain.com/
├── index.html          (main page)
├── 404.html           (error page)
├── _next/             (Next.js assets)
│   ├── static/        (CSS, JS, fonts)
│   └── ...
```

## Testing
After deployment, visit your domain to see the dark-themed landing page with:
- TechFlow Solutions branding
- Professional contact information
- Call-to-action button
- Getting started guide

## Support
If you encounter any issues during deployment, check:
1. File permissions on your server
2. Web server configuration for serving static files
3. Directory structure matches the above layout
