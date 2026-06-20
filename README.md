# Modern Responsive Portfolio Website

A professional, modern personal portfolio website built with HTML, CSS, and JavaScript. Features a clean dark theme with blue accents, smooth animations, and full mobile responsiveness.

## 📁 Project Structure

```
portfolio/
├── index.html           # Home page with hero section
├── about.html           # About me page with education and career goals
├── skill.html           # Skills page with skill cards
├── project.html         # Projects page showcasing portfolio projects
├── contact.html         # Contact page with contact form
├── css/
│   └── style.css        # Main stylesheet with all styling and animations
└── js/
    └── script.js        # JavaScript for interactivity and functionality
```

## 🎨 Features

### Design & UI
- **Dark Theme**: Professional dark background with blue accent colors
- **Modern Layout**: Clean, minimalist design with spacious components
- **Responsive Design**: Mobile-first approach, works on all screen sizes
- **Smooth Animations**: CSS animations and transitions for engaging UX
- **Flexbox Layout**: Flexible, modern layout system

### Functionality
- **Sticky Navigation Bar**: Easy access to all pages
- **Mobile Menu Toggle**: Hamburger menu for mobile devices
- **Smooth Scrolling**: Smooth page transitions and anchor links
- **Active Link Highlighting**: Visual indication of current page
- **Contact Form**: Fully functional contact form with validation
- **Scroll-to-Top Button**: Quick navigation to top of page
- **Hover Effects**: Interactive effects on buttons and links

### Pages

#### 1. **Home Page (index.html)**
- Hero section with name and title
- Introduction text
- Call-to-action buttons (View Projects, Get In Touch)

#### 2. **About Page (about.html)**
- Personal introduction
- Profile image
- Education and career goals
- Info boxes with key information

#### 3. **Skills Page (skill.html)**
- 6 skill categories displayed as cards:
  - Frontend Development
  - Backend Development
  - Programming Languages
  - Database & Tools
  - AI & Machine Learning
  - Design & UX
- Each card lists relevant technologies

#### 4. **Projects Page (project.html)**
- 6 featured projects:
  - Field Sense Net (IoT Agriculture)
  - AI Irrigation System (AI & Automation)
  - Personal Portfolio (Web Design)
  - Task Management App (Web App)
  - Weather Prediction System (ML)
  - E-commerce Platform (Full-Stack)
- Project cards with descriptions and links

#### 5. **Contact Page (contact.html)**
- Contact information (email, phone, location)
- Social media links
- Contact form with validation
- Form fields: Name, Email, Subject, Message

## 🎯 Design Features

### Color Palette
- **Primary Background**: `#0f172a` (Deep Navy)
- **Secondary Background**: `#1a2941` (Dark Blue)
- **Tertiary Background**: `#2d3f5b` (Medium Blue)
- **Accent Color**: `#3b82f6` (Bright Blue)
- **Text Primary**: `#f1f5f9` (Light Gray)
- **Text Secondary**: `#cbd5e1` (Medium Gray)

### Typography
- Font Family: `Segoe UI`, Tahoma, Geneva, Verdana, sans-serif
- Responsive font sizes for all screen sizes
- Proper heading hierarchy

### Responsive Breakpoints
- **Desktop**: Full layout (1200px+)
- **Tablet**: Optimized grid layout (769px - 1199px)
- **Mobile**: Single column layout (480px - 768px)
- **Small Mobile**: Minimal layout (<480px)

## 🚀 Getting Started

### Prerequisites
- Any modern web browser (Chrome, Firefox, Safari, Edge)
- Text editor for making modifications

### Installation
1. Download or clone the portfolio files
2. Ensure all files are in the same folder structure
3. Open `index.html` in your web browser
4. Navigate using the navigation bar

### Running the Local Email Server (Contact Form)

To make the contact form send email to your address, run the small Node.js email server included in the project.

1. Install dependencies:

```bash
cd portfolio
npm install
```

2. Copy `.env.example` to `.env` and edit the values:

```bash
cp .env.example .env
```

Then update `.env` with your SMTP provider information:

```text
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your_smtp_username
SMTP_PASS=your_smtp_password
EMAIL_TO=rsrivarun7@gmail.com
PORT=3000
```

3. Start the server:

```bash
npm run start
```

4. Keep the server running while you use the site, then submit the contact form.

The contact form POSTs to `http://localhost:3000/send`. If you see a backend connection error, confirm these points:
- `npm install` was run successfully and `node_modules` exists
- `.env` exists in the project root
- the server is running on port `3000`
- your SMTP credentials are correct and allowed by the provider

### Example SMTP providers

- Gmail: use `smtp.gmail.com`, port `587`, `SMTP_SECURE=false`, and an App Password
- SendGrid: use `smtp.sendgrid.net`
- Mailgun: use `smtp.mailgun.org`

If you prefer not to run a local server, I can also switch the form to a hosted service like EmailJS or Formspree.

### Customization

#### Update Personal Information
- **Home Page**: Edit the name, title, and introduction in `index.html`
- **About Page**: Update personal bio, education, and career information
- **Skills**: Modify skill categories and technologies in `skill.html`
- **Projects**: Add or update project information in `project.html`
- **Contact**: Update email, phone, and social media links in `contact.html`

#### Change Colors
Edit the CSS variables in `css/style.css`:
```css
:root {
  --primary-bg: #0f172a;
  --accent-color: #3b82f6;
  /* ... other variables */
}
```

#### Modify Animations
All animations are defined in `css/style.css`. Key animations:
- `fadeInUp`: Fade in with upward movement
- `slideInDown`: Slide down animation
- `scaleIn`: Scale animation
- `float`: Floating animation

## 📱 Responsive Features

- **Mobile Menu**: Hamburger menu appears on screens ≤768px
- **Grid Layout**: Automatically adjusts columns based on screen size
- **Font Scaling**: Text sizes scale appropriately for different devices
- **Touch Friendly**: Larger touch targets for mobile users
- **Flexible Images**: Images scale responsively

## ✨ Interactive Features

### JavaScript Functionality
1. **Mobile Menu Toggle**: Click hamburger to open/close menu
2. **Active Link Detection**: Highlights current page
3. **Form Validation**: Validates contact form before submission
4. **Scroll Animations**: Elements animate in on scroll
5. **Scroll-to-Top Button**: Appears after scrolling down
6. **Keyboard Navigation**: Escape key closes mobile menu

### Animations & Transitions
- Fade in animations on page load
- Hover effects on buttons and cards
- Smooth transitions for color changes
- Transform animations on interaction
- Scroll-based reveal animations

## 📧 Contact Form

The contact form includes:
- Name validation
- Email validation
- Subject field
- Message textarea
- Submit button
- Success message on submission

**Note**: Currently, the form displays a success message and logs data to console. To send emails, integrate with a backend service (e.g., EmailJS, Formspree, or your own server).

## 🔗 External Resources

- **Profile Image**: Currently uses placeholder (https://via.placeholder.com/)
- **Social Links**: Placeholder links - update with real social profiles

## 🛠 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📝 Best Practices Implemented

- **Semantic HTML**: Proper use of HTML5 semantic elements
- **CSS Organization**: Well-organized and commented CSS
- **Responsive Design**: Mobile-first approach
- **Performance**: Optimized animations and transitions
- **Accessibility**: Proper contrast ratios and focus states
- **Cross-browser Compatibility**: Works across all modern browsers

## 🔄 Future Enhancements

Possible improvements:
- Backend integration for contact form
- Dark/Light theme toggle
- Blog section
- Testimonials section
- Skills progress bars
- Project filters
- Image galleries
- Search functionality

## 📄 License

This portfolio template is free to use and customize for personal projects.

## 👨‍💻 Author

Created as a modern portfolio template for developers and professionals.

---

**Enjoy your new portfolio! 🎉**

For questions or customization help, feel free to modify the code directly or consult the comments in each file.
