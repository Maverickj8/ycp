# YCP Website - Young Catholic Professionals

A clean, elegant, and modern website for the Young Catholic Professionals (YCP) organization, featuring a beautiful Purple, Pink, and White color scheme.

## Features

### 🎨 Design
- **Color Scheme**: Purple (#6A1B9A, #9C27B0), Pink (#E91E63), and White
- **Clean Navigation**: Simple, elegant navigation bar with smooth scrolling
- **Responsive Design**: Fully responsive for all devices (desktop, tablet, mobile)
- **Modern UI**: Beautiful gradients, shadows, and animations

### 📄 Pages & Sections

1. **Hero Section**
   - Background carousel with YCP Logo and St. Augustine image
   - Customizable greeting/motto
   - Auto-playing carousel with manual controls

2. **About Page**
   - Brief introduction of YCP
   - Mission and Vision statements
   - Beautiful card-based layout

3. **History Page**
   - Establishment date display
   - Founding members/pioneer executives
   - Interactive growth timeline

4. **Executives Page**
   - Photo gallery of current executives
   - Names and contact information
   - Automatically updatable structure

5. **Join/Membership Page**
   - Simple registration form
   - Form validation
   - Email submission to official YCP email
   - Local data storage for documentation

6. **News & Announcements**
   - Filterable news cards by category
   - Activities, mass schedules, events, charity projects
   - Ready for admin panel integration

7. **Adverts Section**
   - Member business advertisements
   - Promotes networking and supports members' businesses
   - Easy to add new ads

8. **Gallery**
   - Photo gallery from major events
   - Filterable by event type
   - Lightbox modal for viewing images
   - Categories: Events, Charity Programs, Retreats, Meetings

## File Structure

```
YCP/
├── index.html          # Main HTML file
├── styles.css          # All styling
├── script.js           # JavaScript functionality
└── README.md          # This file
```

## Customization Guide

### 1. Update YCP Email
In `index.html`, search for `[Insert YCP Email Here]` and replace with your actual email address in:
- Join/Membership section form info
- Footer contact section

In `script.js`, update the `ycpEmail` variable:
```javascript
const ycpEmail = 'your-email@ycp.org';
```

### 2. Update Hero Section
- **Logo**: Replace the placeholder logo image URL with your actual YCP logo
- **St. Augustine Image**: Replace the placeholder with your actual image
- **Motto/Greeting**: Update the text in the hero section

### 3. Update About Section
- Edit the introduction text
- Update Mission and Vision statements

### 4. Update History Section
- Add the actual establishment date
- Replace `[Founding Member Name]` with actual names
- Update the timeline with real dates and events

### 5. Update Executives
You can update executives in two ways:

**Option A: Edit HTML directly**
- Find the `.executive-card` elements in `index.html`
- Replace placeholder images, names, positions, and contact info

**Option B: Use JavaScript (Recommended for dynamic updates)**
- Store executive data in localStorage or connect to a backend API
- Use the `updateExecutives()` function in `script.js`

Example:
```javascript
const executives = [
    {
        name: "John Doe",
        position: "President",
        email: "john@ycp.org",
        phone: "+123 456 7890",
        photo: "path/to/photo.jpg"
    },
    // Add more executives...
];
localStorage.setItem('ycpExecutives', JSON.stringify(executives));
updateExecutives(executives);
```

### 6. Update News & Announcements
- Replace placeholder news cards with actual announcements
- Update dates, titles, and content
- Add more cards as needed

### 7. Update Adverts
- Replace placeholder business ads with actual member advertisements
- Update images, business names, descriptions, and contact info

### 8. Update Gallery
- Replace placeholder images with actual event photos
- Update the `data-category` attribute to match event types
- Add more gallery items as needed

## How to Use

1. **Open the Website**
   - Simply open `index.html` in a web browser
   - For best results, use a local server (see below)

2. **Using a Local Server** (Recommended)
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js (http-server)
   npx http-server
   
   # Using PHP
   php -S localhost:8000
   ```
   Then open `http://localhost:8000` in your browser

3. **Deploy to Web Hosting**
   - Upload all files to your web hosting service
   - Ensure `index.html` is in the root directory
   - The website will work immediately

## Form Submission

The membership form currently uses a `mailto:` link to open the user's email client. For production, you should:

1. **Backend Integration**: Connect to a backend service (PHP, Node.js, etc.)
2. **Email Service**: Use services like SendGrid, Mailgun, or AWS SES
3. **Database**: Store submissions in a database for documentation

Example backend integration:
```javascript
// Replace the form submission handler in script.js
membershipForm.addEventListener('submit', async (e) => {
    e.preventDefault();
    const formData = new FormData(membershipForm);
    
    try {
        const response = await fetch('/api/submit-membership', {
            method: 'POST',
            body: formData
        });
        // Handle response
    } catch (error) {
        // Handle error
    }
});
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Future Enhancements

- [ ] Admin panel for managing content
- [ ] Backend API integration
- [ ] Database for storing members and submissions
- [ ] Email notification system
- [ ] User authentication for members
- [ ] Event registration system
- [ ] Payment integration for donations/dues

## Notes

- All placeholder images use `via.placeholder.com` - replace these with actual images
- The website uses Font Awesome icons via CDN
- All form data is stored in localStorage for now (can be replaced with backend)
- The design is fully responsive and works on all screen sizes

## Support

For questions or customization help, refer to the code comments or update the sections marked with `[Insert...]` placeholders.

---

**Built with ❤️ for YCP - Building Faith, Building Future**

