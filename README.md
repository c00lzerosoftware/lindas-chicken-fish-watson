# Linda's Chicken & Fish - Website

## Business Overview

**Linda's Chicken & Fish** is a family-owned soul food and seafood restaurant located in Watson, Louisiana. Established in 1978 and operated by the Wall family for 48 years, Linda's has become a beloved local landmark serving authentic Louisiana cuisine to generations of families.

### Business Information
- **Name:** Linda's Chicken & Fish
- **Address:** 34790 LA-16, Watson, LA 70706
- **Phone:** (225) 665-8604
- **Established:** 1978
- **Ownership:** Wall family
- **Rating:** 4.5 stars (57 reviews)

### Hours of Operation
- **Monday - Friday:** 10:30 AM - 9:00 PM
- **Saturday - Sunday:** 10:30 AM - 3:00 PM

### Services
- Dine-in
- Drive-thru
- Takeaway
- Catering

## Website Purpose

This website serves as Linda's first professional online presence, designed to:

1. **Increase Visibility:** Establish online presence for local and Google searches
2. **Drive Orders:** Provide easy click-to-call functionality for phone orders
3. **Showcase Menu:** Display signature dishes and attract new customers
4. **Facilitate Catering:** Enable catering inquiry submissions
5. **Provide Information:** Clearly communicate hours, location, and services
6. **Build Trust:** Highlight 48-year heritage and customer testimonials

## Technologies Used

### Frontend
- **HTML5** - Semantic markup with accessibility features
- **CSS3** - Custom styling with CSS Grid and Flexbox for responsive layout
- **Vanilla JavaScript** - Smooth scrolling, mobile menu, form handling
- **Google Fonts** - Playfair Display (headings), Open Sans (body), Lobster Two (accents)

### Features
- **Mobile-First Responsive Design** - Breakpoints at 320px, 768px, 1024px, 1440px
- **Sticky Navigation** - Fixed header for easy access to menu and phone
- **Sticky Call Button** - Mobile-optimized floating call button
- **Smooth Scroll Navigation** - Enhanced user experience for single-page layout
- **Interactive Contact Form** - Client-side validation with custom messaging
- **Touch-Optimized** - 44px minimum touch targets for mobile users
- **Performance Optimized** - Fast loading for rural internet speeds
- **SEO Optimized** - Meta tags, semantic HTML, LocalBusiness schema-ready

### Design System

#### Color Palette
- **Primary Red:** #C8102E (appetite appeal and warmth)
- **Secondary Brown:** #8B4513 (comfort and tradition)
- **Accent Gold:** #DAA520 (Louisiana flair for CTAs)
- **Background Cream:** #FFF8F0 (inviting atmosphere)
- **Text Dark:** #2C1810
- **Text Light:** #FFFFFF

#### Typography
- **Headings:** Playfair Display (classic elegance)
- **Body:** Open Sans (excellent readability)
- **Accent:** Lobster Two (Southern charm)

## File Structure

```
site/
├── index.html          # Main website file (single-page application)
└── README.md          # This documentation file
```

## Website Sections

1. **Hero Section** - Eye-catching introduction with dual CTAs (Order Now, View Menu)
2. **Signature Dishes** - Showcase of famous menu items (Fried Chicken, Seafood, Po'Boys, Gumbo)
3. **About Section** - Wall family story, 48-year heritage, authenticity highlights
4. **Services** - Dine-in, Drive-thru, Takeaway badges
5. **Testimonials** - Customer reviews highlighting quality and tradition
6. **Hours & Location** - Detailed hours, address, directions with map integration
7. **Contact Form** - Inquiry form for general questions and catering requests
8. **Footer** - Quick links, contact information, business details

## Deployment Instructions

### Option 1: Netlify (Recommended)

1. **Install Netlify CLI** (if not already installed):
   ```bash
   npm install -g netlify-cli
   ```

2. **Deploy from the site directory**:
   ```bash
   cd /workspace/group/projects/watson-test/site
   netlify deploy
   ```

3. **For production deployment**:
   ```bash
   netlify deploy --prod
   ```

4. **Follow prompts**:
   - Authorize Netlify account
   - Create new site or link to existing
   - Publish directory: `.` (current directory)

5. **Custom Domain** (optional):
   - In Netlify dashboard, add custom domain: `lindaschickenandfishwatson.com`
   - Configure DNS settings as instructed

### Option 2: GitHub Pages

1. **Create GitHub repository**:
   ```bash
   cd /workspace/group/projects/watson-test/site
   git init
   git add .
   git commit -m "Initial commit - Linda's Chicken & Fish website"
   ```

2. **Push to GitHub**:
   ```bash
   git remote add origin https://github.com/yourusername/lindas-chicken-fish.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages**:
   - Go to repository Settings > Pages
   - Source: Deploy from branch `main`
   - Folder: `/ (root)`
   - Save

4. **Access site**: `https://yourusername.github.io/lindas-chicken-fish`

### Option 3: Traditional Web Hosting

1. **Upload via FTP/SFTP**:
   - Connect to your web hosting server
   - Upload `index.html` to public_html or www directory
   - Ensure file permissions are set correctly (644 for files)

2. **Access site**: `https://lindaschickenandfishwatson.com`

## Performance Targets

- **Page Load Time:** < 2 seconds
- **Lighthouse Performance:** 90+
- **Lighthouse Accessibility:** 95+
- **Lighthouse SEO:** 95+
- **Mobile Friendly:** 100%

## SEO Keywords

### Primary Keywords
- soul food Watson LA
- fried chicken Watson Louisiana
- seafood restaurant Highway 16
- Linda's Chicken Fish
- Watson restaurant
- soul food Denham Springs

### Meta Description
"Linda's Chicken & Fish has served Watson's favorite soul food and fresh seafood since 1978. Famous fried chicken, shrimp po'boys, and homemade gumbo. Dine-in, drive-thru, and catering available."

## Browser Support

- Chrome (latest)
- Safari (latest)
- Firefox (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Android)

## Accessibility Features

- WCAG AA compliance
- Semantic HTML structure
- Alt text ready for images
- Keyboard navigation support
- Focus indicators on interactive elements
- Minimum 4.5:1 contrast ratio
- Readable font sizes (16px minimum)
- ARIA labels for icon buttons

## Future Enhancements (Phase 2)

1. **Online Ordering Integration** - Partner with delivery platforms or custom ordering system
2. **Email Newsletter** - Capture emails for promotions and updates
3. **Daily Specials Banner** - Highlight rotating menu items
4. **Photo Gallery** - Customer and food photography
5. **Social Media Integration** - Facebook/Instagram feed
6. **Gift Cards** - Online gift card sales
7. **Loyalty Program** - Digital rewards for repeat customers
8. **Analytics Integration** - Google Analytics tracking
9. **Live Chat** - Customer support widget
10. **Menu PDF Download** - Printable menu option

## Contact Form Integration

The contact form currently uses client-side validation and displays a success message. For production use, integrate with:

- **Netlify Forms** (if using Netlify hosting)
- **FormSpree** (simple email forwarding)
- **Custom Backend** (PHP, Node.js, etc.)
- **Email Service** (SendGrid, Mailgun)

To enable Netlify Forms, add `netlify` attribute to form tag:
```html
<form id="contactForm" name="contact" method="POST" netlify>
```

## Local Testing

To test the website locally:

1. **Simple HTTP Server** (Python):
   ```bash
   cd /workspace/group/projects/watson-test/site
   python3 -m http.server 8000
   ```
   Access at: `http://localhost:8000`

2. **Live Server** (VS Code extension):
   - Install "Live Server" extension
   - Right-click `index.html`
   - Select "Open with Live Server"

## Support & Maintenance

For website updates or technical support, contact the development team. Recommended maintenance schedule:

- **Monthly:** Review and respond to contact form submissions
- **Quarterly:** Update menu items and pricing if changed
- **Annually:** Refresh testimonials and photos
- **As Needed:** Update hours, phone number, or address

## License

Copyright © 2026 Linda's Chicken & Fish. All rights reserved.

---

**Website Built By:** Watson Website Builder Team
**Build Date:** February 26, 2026
**Version:** 1.0.0
