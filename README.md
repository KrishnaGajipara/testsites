# The Standard Build - Exact Website Replica

This is a pixel-perfect replica of The Standard Build website (https://www.thestandardbuild.com/), recreated with modern HTML, CSS, and JavaScript.

## ✨ Features Replicated

### Design & Layout
- ✅ Exact layout matching the original site
- ✅ Identical typography using Inter font family
- ✅ Precise color scheme (black, white, gray palette)
- ✅ All sections in correct order
- ✅ Mobile-responsive design
- ✅ Fixed header navigation

### Animations & Interactions
- ✅ Hero section fade-in animations with staggered delays
- ✅ Scroll-triggered reveal animations
- ✅ Counter animations for statistics (250+, 25%, 3.2x, 10+)
- ✅ Smooth hover effects on cards and images
- ✅ FAQ accordion functionality
- ✅ Image zoom effects on hover
- ✅ Parallax scrolling on hero section
- ✅ Mobile menu overlay with slide animation

### Components
1. **Header Navigation**
   - Fixed position with scroll shadow effect
   - Desktop navigation links
   - Contact information (phone & email)
   - Mobile menu toggle

2. **Hero Section**
   - Animated tagline
   - Large title: "The Standard Build®"
   - Subtitle: "Website & Hosting Co."
   - Two CTA buttons
   - Parallax scroll effect

3. **Stats Section**
   - Animated counters
   - 4 statistics displayed horizontally

4. **Selected Work**
   - 3 project showcases
   - Hover effects on images
   - Project tags

5. **Services Section**
   - 3 service cards (Design Strategy, Lead Collection, SEO & Content)
   - Images with hover effects
   - Detailed service lists

6. **Testimonials**
   - Rating display (4.9/5)
   - Large quote
   - Author information with image

7. **Process Section**
   - 3 steps with numbered labels
   - Detailed descriptions

8. **FAQ Section**
   - 6 accordion items
   - Smooth expand/collapse animations

9. **CTA Section**
   - Dark background
   - Centered call-to-action

10. **Newsletter Section**
    - Email subscription form
    - Back/Next navigation buttons

11. **Footer**
    - Navigation links
    - Copyright information
    - Large brand name

## 🚀 Quick Start

### Option 1: Open Locally
1. Download all files (index.html, styles.css, script.js)
2. Open `index.html` in your web browser
3. That's it! The site will work locally.

### Option 2: Deploy to Cloudflare Pages
1. Create a [Cloudflare account](https://dash.cloudflare.com/sign-up)
2. Go to Pages → Create a project
3. Upload all files or connect your Git repository
4. Deploy - your site will be live at `your-project.pages.dev`

### Option 3: Deploy to Netlify
1. Create a [Netlify account](https://www.netlify.com/)
2. Drag and drop your project folder
3. Site is instantly live with a custom URL

### Option 4: Deploy to GitHub Pages
1. Create a GitHub repository
2. Upload all files
3. Settings → Pages → Select branch
4. Site live at `username.github.io/repository-name`

## 📋 File Structure

```
├── index.html          # Main HTML structure
├── styles.css          # All CSS styling and animations
├── script.js           # JavaScript functionality
└── README.md          # This file
```

## 🎨 Customization Guide

### Colors
Edit CSS variables in `styles.css` (lines 1-15):
```css
:root {
    --color-black: #000000;
    --color-white: #ffffff;
    --color-gray: #666666;
    --color-light-gray: #f5f5f5;
    --color-border: #e0e0e0;
}
```

### Typography
The site uses **Inter** font family from Google Fonts. To change:
1. Update the Google Fonts link in `index.html`
2. Modify `--font-primary` in `styles.css`

### Content
All text content is in `index.html`. Main sections:
- Hero: Lines 50-75
- Stats: Lines 80-110
- Work: Lines 115-180
- Services: Lines 185-250
- Testimonials: Lines 255-290
- Process: Lines 295-325
- FAQ: Lines 330-395
- Contact: Lines 400-420

## 🎬 Animations Breakdown

### On Page Load
- Hero tagline fades in sequentially
- Copyright notice appears
- Title and subtitle animate upward
- CTA buttons fade in
- Description text reveals

### On Scroll
- All sections with `.scroll-reveal` class fade up when visible
- Stats counters animate from 0 to target numbers
- Images get lazy-loaded
- Work items and service cards reveal progressively

### On Hover
- Navigation links underline
- Buttons lift with shadow
- Work items zoom and lift
- Service cards lift with shadow
- Images scale up slightly
- FAQ items expand/collapse

### Interactive
- Mobile menu slides in from left
- FAQ accordion smooth open/close
- Form submission shows modal
- Smooth scroll to sections

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above (full layout)
- **Tablet**: 968px - 1199px (adjusted grid)
- **Mobile**: 640px - 967px (stacked layout)
- **Small Mobile**: Below 640px (optimized for phones)

## ⚡ Performance Features

- Debounced scroll events for better performance
- Intersection Observer for lazy loading
- CSS-only animations where possible
- Minimal JavaScript bundle
- Optimized image loading
- Smooth 60fps animations

## 🔧 Technical Details

### HTML5 Features
- Semantic markup
- Accessibility attributes
- SEO-optimized structure
- Meta tags for social sharing

### CSS3 Features
- CSS Grid and Flexbox
- Custom properties (variables)
- Smooth transitions
- Keyframe animations
- Media queries
- Transform and filter effects

### JavaScript Features
- Intersection Observer API
- Event delegation
- Debouncing
- Smooth scrolling
- Form validation
- Modal system
- Counter animations

## 📨 Form Integration

The contact form is connected to Formspree:
- Form ID: `xpqjazga`
- Already configured in `index.html`
- Success/error modals included

## 🌐 Browser Support

Tested and working on:
- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile Safari (iOS)
- ✅ Chrome Mobile (Android)

## 🎯 What's Included

- [x] All sections from original site
- [x] All animations and transitions
- [x] Mobile menu functionality
- [x] FAQ accordion
- [x] Scroll animations
- [x] Counter animations
- [x] Hover effects
- [x] Parallax effects
- [x] Form integration
- [x] Modal system
- [x] Responsive design
- [x] All original images
- [x] All original text content

## 📝 Notes

- All images are loaded from the original CDN URLs
- Forms submit to Formspree (configured)
- Links to /about and /contact will need those pages created
- Custom cursor is commented out (can be enabled in script.js)
- Advanced text split animation is commented out (can be enabled)

## 🚨 Important

This is a replica for educational/development purposes. The original design belongs to The Standard Build. All content, images, and branding are property of their respective owners.

## 📞 Original Contact Information

- Phone: 973 437 7603
- Email: contact@thestandardbuild.com
- Website: https://www.thestandardbuild.com/

## 🛠️ Built With

- HTML5
- CSS3
- Vanilla JavaScript
- Google Fonts (Inter)
- Formspree (form backend)

---

**Ready to deploy!** All files are production-ready and optimized for performance.
