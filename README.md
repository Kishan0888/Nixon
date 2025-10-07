# Nixon Corp - Modern Website Redesign

A modern, animated website redesign for Nixon Corp with attractive animations and functional contact form.

## Features

✨ **Modern Design**
- Gradient hero section with animated background
- Smooth scroll animations
- Hover effects and transitions
- Responsive design for all devices

🎨 **Attractive Animations**
- Fade-in animations on page load
- Scroll-triggered animations
- 3D card tilt effects
- Floating icons
- Particle effects in hero section
- Counter animations for statistics
- Smooth page transitions

📧 **Contact Form with Email Integration**
- Three email integration methods included
- Form validation
- Loading states
- Success/error messages

## Email Setup Options

### Option 1: FormSubmit.co (Easiest - No Configuration Required)

The website is currently configured to use FormSubmit.co, which requires no setup:

1. The form will automatically send emails to: `info.nixoncorp@gmail.com`
2. On first submission, FormSubmit will send a confirmation email to activate the service
3. Click the confirmation link in that email
4. All future submissions will be delivered automatically

**Note:** Replace `info.nixoncorp@gmail.com` in `script.js` line 196 with your desired email address.

### Option 2: EmailJS (Recommended for Production)

For more control and customization:

1. Sign up at [https://www.emailjs.com/](https://www.emailjs.com/)
2. Create an email service (Gmail, Outlook, etc.)
3. Create an email template
4. Get your credentials:
   - Public Key
   - Service ID
   - Template ID
5. Add EmailJS library to `index.html` before closing `</body>` tag:
   ```html
   <script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
   ```
6. In `script.js`, uncomment lines 167-185 and add your credentials
7. Comment out the FormSubmit.co code (lines 189-215)

### Option 3: Custom Backend

If you have your own backend:

1. Replace the `sendEmail()` function in `script.js`
2. Send a POST request to your API endpoint
3. Handle the response accordingly

## File Structure

```
nixon/
├── index.html          # Main HTML file
├── styles.css          # All styles and animations
├── script.js           # JavaScript functionality
└── README.md          # This file
```

## How to Use

1. **Open the website:**
   - Simply open `index.html` in your web browser
   - Or use a local server for better performance

2. **Using Live Server (Recommended):**
   ```bash
   # If you have VS Code with Live Server extension
   Right-click on index.html → Open with Live Server
   ```

3. **Test the contact form:**
   - Fill out all fields
   - Click "Send Message"
   - Check your email for submissions

## Customization

### Change Colors

Edit the CSS variables in `styles.css` (lines 8-17):

```css
:root {
    --primary-color: #2563eb;    /* Main brand color */
    --secondary-color: #1e40af;  /* Secondary color */
    --accent-color: #3b82f6;     /* Accent color */
    /* ... */
}
```

### Change Content

Edit the text directly in `index.html`:
- Company information
- Product descriptions
- Contact details
- Social media links

### Add Images

Replace the placeholder elements with actual images:

1. **About Section Image** (line 74 in index.html):
   ```html
   <div class="about-image">
       <img src="your-image.jpg" alt="About Nixon Corp">
   </div>
   ```

2. **Gallery Images** (lines 184-209 in index.html):
   ```html
   <div class="gallery-item">
       <img src="gallery-1.jpg" alt="Gallery Image">
   </div>
   ```

### Modify Animations

Adjust animation speeds in `styles.css`:
- Search for `animation:` or `transition:` properties
- Modify duration values (e.g., `1s`, `0.3s`)

## Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers

## Performance

- Lightweight design (no heavy frameworks)
- Optimized animations
- Fast loading times
- Smooth 60fps animations

## Troubleshooting

### Contact Form Not Working?

1. **Check browser console** for errors (F12 → Console)
2. **Verify email address** in `script.js` line 196
3. **Check FormSubmit confirmation** - you need to confirm the first email
4. **Try the mailto fallback** - it will open your email client

### Animations Not Smooth?

1. Use a modern browser
2. Close other heavy applications
3. Reduce the number of particles in hero section (line 391 in script.js)

### Mobile Menu Not Working?

1. Clear browser cache
2. Check if JavaScript is enabled
3. Verify `script.js` is loaded properly

## Credits

- **Design & Development:** Custom design for Nixon Corp
- **Icons:** Font Awesome 6.4.0
- **Fonts:** Segoe UI (system font)

## Contact

For support or questions about this website:
- Email: info.nixoncorp@gmail.com
- Phone: +91-9068033308/18/28

## License

© 2024 NixonCorp. All rights reserved.

---

**Enjoy your new modern website! 🚀**
