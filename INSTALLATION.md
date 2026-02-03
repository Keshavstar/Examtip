# Installation Guide - Tools Utility Blog Theme

## Quick Start

### Step 1: Download the Theme
- Download the `tools-utility-blog-theme.xml` file from this repository

### Step 2: Access Blogger Dashboard
1. Go to [Blogger.com](https://www.blogger.com)
2. Sign in with your Google account
3. Select the blog you want to apply the theme to

### Step 3: Upload the Theme
1. From the left sidebar, click on **Theme**
2. Click the dropdown arrow (▼) next to the **Customize** button
3. Select **Restore** from the dropdown menu
4. Click **Upload** button
5. Choose the `tools-utility-blog-theme.xml` file
6. Click **Upload** to apply the theme

### Step 4: Verify Installation
- Click **View blog** to see your new theme in action
- The theme should load with the hero section, navigation, and all features

## Post-Installation Setup

### Configure Layout Widgets

1. Go to **Layout** from the sidebar
2. You'll see various sections:
   - **Header** - Contains logo and navigation
   - **Featured Tools** - Shows posts with "Featured" label
   - **Latest Tools** - Displays all recent posts
   - **Sidebar** - Search, popular posts, categories
   - **Footer** - About, links, newsletter

3. Click **Edit** on any widget to customize its content

### Set Up Labels

For optimal theme performance, use these labels on your posts:

**Category Labels:**
- Text
- Image
- Code
- Converter
- Calculator
- Generator
- Utility
- SEO

**Status Labels:**
- Featured (shows in featured section)
- Popular (highlights in listings)
- New (marks as new tool)

**How to Add Labels:**
1. Create or edit a post
2. On the right sidebar, find **Labels**
3. Add relevant labels separated by commas
4. Publish the post

### Customize Navigation Menu

1. Go to **Layout**
2. Find the **Navigation Menu** widget in the header
3. Click **Edit**
4. Update the HTML to change menu items:

```html
<a href='/'>Home</a>
<a href='/search/label/Popular'>Popular Tools</a>
<a href='/search/label/New'>New Tools</a>
<a href='/p/about.html'>About</a>
<a href='/p/contact.html'>Contact</a>
```

5. Click **Save**

### Create Static Pages

Create these recommended pages:

1. **About Page** (`/p/about.html`)
   - Go to **Pages** → **New page**
   - Title: "About"
   - Add content about your tools blog
   - Publish

2. **Contact Page** (`/p/contact.html`)
   - Create new page
   - Title: "Contact"
   - Add contact information or form
   - Publish

3. **Privacy Policy** (`/p/privacy-policy.html`)
4. **Terms of Service** (`/p/terms-of-service.html`)
5. **Disclaimer** (`/p/disclaimer.html`)

### Configure Blog Settings

1. Go to **Settings** → **Basic**
2. Set your blog title and description
3. Add blog icon/favicon (recommended: 32x32px)

4. Go to **Settings** → **Search preferences**
5. Enable custom meta tags:
   - Click **Edit** next to "Meta tags"
   - Enable custom meta tags
   - Add: `Discover powerful utility tools to enhance your productivity`

### Customize Colors (Optional)

1. Go to **Theme** → **Customize**
2. Select **Advanced** → **Add CSS**
3. Add custom CSS to override colors:

```css
:root {
  --primary: #6366f1;        /* Primary brand color */
  --secondary: #10b981;      /* Secondary accent */
  --accent: #f59e0b;         /* Accent color */
}
```

4. Click **Apply to blog**

### Update Social Media Links

1. Go to **Layout**
2. Find footer widgets
3. Click **Edit** on social media sections
4. Replace `#` with your actual social media URLs:
   - Facebook: `https://facebook.com/yourpage`
   - Twitter: `https://twitter.com/yourhandle`
   - LinkedIn: `https://linkedin.com/in/yourprofile`
   - Instagram: `https://instagram.com/yourhandle`

### Test Dark Mode

1. Visit your blog
2. Click the theme toggle button in the header (sun/moon icon)
3. Verify dark mode activates correctly
4. Check that preference is saved on page reload

## Creating Your First Tool Post

1. Go to **Posts** → **New post**
2. Add a title: "Tool Name - Brief Description"
3. Add content:
   - Tool description
   - Features list
   - How to use
   - Examples
4. Add a featured image (recommended: 1600x900px)
5. Add relevant labels: `Text`, `Featured`, `Utility`
6. Publish!

## Best Practices

### Images
- **Featured Images**: 1600x900px (16:9 ratio)
- **Widget Thumbnails**: 400x400px
- **Format**: JPG for photos, PNG for graphics
- **Size**: Keep under 200KB for fast loading

### Post Structure
```
# Tool Name

Brief introduction paragraph

## Features
- Feature 1
- Feature 2
- Feature 3

## How to Use
Step-by-step instructions

## Examples
Usage examples with code blocks if applicable

## Conclusion
Summary and call-to-action
```

### Labels
- Use 2-4 labels per post
- Always include at least one category label
- Add "Featured" to your best tools
- Be consistent with label naming

### SEO Tips
- Write descriptive titles (50-60 characters)
- Add meaningful post descriptions
- Use headings (H2, H3) to structure content
- Include internal links to related tools
- Add alt text to all images

## Troubleshooting

### Theme Not Displaying Correctly
- Clear browser cache (Ctrl+F5)
- Try a different browser
- Re-upload the theme XML file

### Widgets Not Appearing
- Go to **Layout** and drag widgets to desired positions
- Ensure widgets are not hidden
- Check if maximum widgets limit is reached

### Featured Tools Not Showing
- Verify posts have the "Featured" label
- Check that Featured Tools widget is added to Layout
- Refresh the blog page

### Dark Mode Not Working
- Clear browser localStorage
- Check browser console for JavaScript errors
- Ensure JavaScript is enabled in browser

### Mobile Menu Not Opening
- Clear cache and hard reload
- Check if multiple theme files conflict
- Verify JavaScript is loading correctly

### Search Not Working
- Blogger search requires site indexing
- Wait 24-48 hours after publishing posts
- Ensure search widget is properly configured

## Advanced Customization

### Modify Hero Section

Edit the hero section in Layout:
1. Find the hero section in the theme
2. Adjust gradient colors by modifying `--gradient-hero`
3. Change hero text directly in Layout editor

### Add Custom Widgets

1. Go to **Layout**
2. Click **Add a Gadget** in sidebar or footer
3. Choose **HTML/JavaScript**
4. Add custom content
5. Style with inline CSS if needed

### Google Analytics Integration

1. Get your Google Analytics ID
2. Go to **Settings** → **Basic**
3. Find **Google Analytics Property ID**
4. Enter your ID (format: UA-XXXXX-Y or G-XXXXXXXXXX)
5. Save settings

### Custom Domain Setup

1. Go to **Settings** → **Basic**
2. Find **Publishing** section
3. Click **Custom domain**
4. Enter your domain (e.g., tools.yourdomain.com)
5. Follow DNS configuration instructions
6. Wait for propagation (24-48 hours)

## Support Resources

- **Blogger Help Center**: https://support.google.com/blogger
- **Community Forum**: https://support.google.com/blogger/community
- **HTML/CSS Reference**: https://www.w3schools.com

## Backup Your Theme

Always backup before making changes:
1. Go to **Theme**
2. Click dropdown (▼) next to **Customize**
3. Select **Backup**
4. Download current theme
5. Store safely

## Version History

- **v1.0.0** (2024) - Initial release
  - Complete theme with all features
  - Dark mode support
  - Responsive design
  - SEO optimized

---

**Need Help?** Check the README.md file for detailed feature documentation.
