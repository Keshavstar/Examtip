# Tools Utility Blog - Blogger Theme

A complete, production-ready Blogger theme designed specifically for Tools Utility Blog websites.

## Features

### Design & UX
- ✅ Clean white background with light mode default
- ✅ Professional, modern SaaS-style UI
- ✅ Beautiful gradient hero section on homepage
- ✅ Elegant Google Fonts typography (Inter & Fira Code)
- ✅ Responsive card-based grid layout
- ✅ Sticky header with modern navigation
- ✅ Fully responsive mobile-first design
- ✅ Multi-column professional footer

### Dark Mode
- ✅ Header toggle for dark/light mode
- ✅ CSS variables for theming
- ✅ localStorage persistence of user preference
- ✅ Smooth transitions between modes

### Functional Features
- ✅ Featured tools section (label-driven)
- ✅ Latest tools grid displaying posts as cards
- ✅ Category-wise sections driven by Blogger labels
- ✅ Sidebar with: search functionality, popular tools, categories
- ✅ Breadcrumbs on single post pages
- ✅ Related tools section
- ✅ Pagination functionality
- ✅ Mobile hamburger menu
- ✅ Back-to-top button
- ✅ Smooth scrolling

### Single Tool Post Page
- ✅ Featured image at top
- ✅ Professional post layout
- ✅ Reading progress bar
- ✅ Automatic table of contents for long posts
- ✅ Social share buttons (Facebook, Twitter, LinkedIn, WhatsApp)
- ✅ Related tools section
- ✅ Newsletter signup UI
- ✅ Author box with social links

### SEO & Accessibility
- ✅ Semantic HTML5 structure
- ✅ Meta tags and Open Graph tags
- ✅ Schema.org structured data (JSON-LD)
- ✅ Lazy loading for images
- ✅ Optimized, minified CSS and vanilla JavaScript
- ✅ ARIA labels for accessibility
- ✅ Proper heading hierarchy

### Bonus Features
- ✅ Smooth animations and micro-interactions
- ✅ Styled 404 error page inside theme
- ✅ Smooth page transitions
- ✅ Copy-to-clipboard functionality for code snippets
- ✅ Auto-generated table of contents
- ✅ Intersection Observer for lazy loading
- ✅ Mobile menu auto-close on navigation

## Installation

1. Go to your Blogger Dashboard
2. Navigate to **Theme** section
3. Click on the dropdown arrow next to **Customize** button
4. Select **Restore** → **Upload**
5. Upload the `tools-utility-blog-theme.xml` file
6. Click **Upload** and confirm

## Configuration

### Setting Up Labels
For the theme to work optimally, use these labels on your posts:

- `Featured` - For featured tools on the homepage
- `Popular` - For popular tools
- `New` - For new tools
- `Text` - Text-related tools
- `Image` - Image-related tools
- `Code` - Code-related tools
- `Converter` - Converter tools
- `Calculator` - Calculator tools
- `Generator` - Generator tools
- `Utility` - Utility tools
- `SEO` - SEO tools

### Customizing Navigation
Edit the navigation menu in the Blogger Layout panel:
1. Go to **Layout**
2. Find the **Navigation Menu** widget
3. Click **Edit** to modify links

### Customizing Colors
The theme uses CSS variables for easy customization. To change colors:
1. Go to **Theme** → **Customize** → **Advanced** → **Add CSS**
2. Override the CSS variables:

```css
:root {
  --primary: #6366f1; /* Change primary color */
  --secondary: #10b981; /* Change secondary color */
  --accent: #f59e0b; /* Change accent color */
}
```

### Adding Social Media Links
Update the social media links in the footer and author sections:
1. Go to **Layout**
2. Find the footer widgets
3. Edit the HTML to add your social media URLs

## Widgets

The theme includes the following editable sections:

### Header
- Navigation Menu (HTML widget)

### Homepage
- Featured Tools (Blog widget - shows posts with "Featured" label)
- Latest Tools (Blog widget - shows all recent posts)
- Categories Grid (HTML widget)

### Sidebar
- Search Box (HTML widget)
- Popular Tools (PopularPosts widget)
- Categories (Label widget)

### Single Post
- Quick Info (HTML widget)
- Trending Tools (PopularPosts widget)
- Related Tools (Blog widget)

### Footer
- About section
- Quick Links
- Categories
- Newsletter signup

## Post Structure

Each blog post represents a tool. For best results:

1. **Title**: Name of the tool (e.g., "Text Case Converter")
2. **Featured Image**: Tool screenshot or icon (recommended: 1600x900px)
3. **Content**: Tool description, features, and instructions
4. **Labels**: Add relevant labels (Featured, Popular, Text, etc.)
5. **Snippet**: Brief description (auto-generated or custom)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Optimized CSS (minified inline styles)
- Vanilla JavaScript (no jQuery dependency)
- Lazy loading images
- Minimal external dependencies (only Google Fonts)
- Fast page load times

## Accessibility

- ARIA labels on interactive elements
- Keyboard navigation support
- Screen reader friendly
- Proper heading hierarchy
- High contrast ratios

## XML Compliance

- 100% valid XML
- No unescaped special characters
- All tags properly closed
- Uses numeric entities (&#169;) instead of HTML entities
- CDATA sections for CSS and JavaScript
- Direct upload ready to Blogger

## Support

For issues or questions:
1. Check Blogger's theme documentation
2. Verify all labels are correctly applied
3. Ensure widgets are properly configured in Layout panel
4. Test in multiple browsers

## License

This theme is provided as-is for use in Blogger blogs.

## Credits

- Google Fonts: Inter, Fira Code
- Icons: Inline SVG icons
- Design: Custom SaaS-inspired design

---

**Version**: 1.0.0  
**Last Updated**: 2024  
**Compatibility**: Blogger (all versions)
