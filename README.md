# Personal CV Website

A modern, responsive personal CV website inspired by clean design principles. Built with HTML, CSS, and JavaScript.

## Features

- 🎨 **Modern Design**: Clean, professional layout with smooth animations
- 📱 **Responsive**: Fully responsive design that works on all devices
- ⚡ **Fast Loading**: Optimized for performance and fast loading times
- 🎯 **SEO Friendly**: Semantic HTML structure for better search engine optimization
- ♿ **Accessible**: Built with accessibility in mind
- 🌟 **Interactive**: Smooth scrolling, hover effects, and animations

## Sections

1. **Hero Section**: Introduction with call-to-action buttons
2. **Experience**: Timeline-based work experience display
3. **Skills**: Categorized skills and technologies
4. **Projects**: Featured projects with images and links
5. **Contact**: Contact information and social media links

## Getting Started

### Prerequisites

- A modern web browser
- Basic knowledge of HTML, CSS, and JavaScript (for customization)

### Installation

1. Clone or download this repository
2. Open `index.html` in your web browser
3. Start customizing the content

## Customization Guide

### 1. Personal Information

Edit the following in `index.html`:

```html
<!-- Replace "Your Name" with your actual name -->
<title>Your Name - Personal CV</title>
<h1>Your Name</h1>
<h1 class="hero-title">Hi, I'm <span class="highlight">Your Name</span></h1>
```

### 2. Profile Photo

Replace the placeholder image URL with your actual photo:

```html
<img src="path/to/your/photo.jpg" alt="Your Name">
```

### 3. About Section

Update the hero description:

```html
<p class="hero-description">
    Your personal description here...
</p>
```

### 4. Experience

Update the timeline items in the experience section:

```html
<div class="timeline-item">
    <div class="timeline-marker"></div>
    <div class="timeline-content">
        <h3>Your Job Title</h3>
        <h4>Company Name</h4>
        <p class="timeline-date">Start Date - End Date</p>
        <p>Your job description...</p>
    </div>
</div>
```

### 5. Skills

Update the skills in each category:

```html
<div class="skill-category">
    <h3>Category Name</h3>
    <div class="skill-items">
        <span class="skill-item">Skill 1</span>
        <span class="skill-item">Skill 2</span>
        <!-- Add more skills -->
    </div>
</div>
```

### 6. Projects

Update project cards with your actual projects:

```html
<div class="project-card">
    <div class="project-image">
        <img src="path/to/project-image.jpg" alt="Project Name">
    </div>
    <div class="project-content">
        <h3>Project Name</h3>
        <p>Project description...</p>
        <div class="project-tech">
            <span>Technology 1</span>
            <span>Technology 2</span>
        </div>
        <div class="project-links">
            <a href="live-demo-url" class="project-link">Live Demo</a>
            <a href="github-url" class="project-link">Code</a>
        </div>
    </div>
</div>
```

### 7. Contact Information

Update contact details:

```html
<div class="contact-item">
    <i class="fas fa-envelope"></i>
    <div>
        <h4>Email</h4>
        <p>your.email@example.com</p>
    </div>
</div>
```

### 8. Social Media Links

Update social media URLs:

```html
<div class="social-links">
    <a href="your-github-url" class="social-link"><i class="fab fa-github"></i></a>
    <a href="your-linkedin-url" class="social-link"><i class="fab fa-linkedin"></i></a>
    <!-- Add more social links -->
</div>
```

### 9. Color Scheme

To change the color scheme, update the CSS variables in `styles.css`:

```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #5855eb;
    --text-color: #333;
    --background-color: #ffffff;
}
```

## Deployment

### Option 1: GitHub Pages

1. Create a new repository on GitHub
2. Upload your files to the repository
3. Go to Settings > Pages
4. Select source branch (usually `main`)
5. Your site will be available at `https://username.github.io/repository-name`

### Option 2: Netlify

1. Create a Netlify account
2. Drag and drop your project folder to Netlify
3. Your site will be deployed automatically
4. Customize the URL in the site settings

### Option 3: Vercel

1. Create a Vercel account
2. Import your GitHub repository
3. Deploy automatically
4. Customize domain in project settings

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance Tips

1. **Optimize Images**: Compress images before uploading
2. **Minify CSS/JS**: Use minified versions for production
3. **Use CDN**: Consider using CDN for external resources
4. **Lazy Loading**: Implement lazy loading for images if needed

## Customization Examples

### Adding a Blog Section

```html
<section class="blog" id="blog">
    <div class="section-header">
        <h2>Blog</h2>
        <p>My latest thoughts and articles</p>
    </div>
    <div class="blog-grid">
        <!-- Add blog post cards here -->
    </div>
</section>
```

### Adding a Contact Form

```html
<form class="contact-form">
    <input type="text" placeholder="Your Name" required>
    <input type="email" placeholder="Your Email" required>
    <textarea placeholder="Your Message" required></textarea>
    <button type="submit" class="btn btn-primary">Send Message</button>
</form>
```

## Contributing

Feel free to fork this project and customize it for your needs. If you have suggestions for improvements, please open an issue or submit a pull request.

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

If you need help customizing your CV website, feel free to:

1. Check the customization guide above
2. Look at the code comments for guidance
3. Open an issue for specific problems

## Credits

- Fonts: [Inter](https://fonts.google.com/specimen/Inter) by Google Fonts
- Icons: [Font Awesome](https://fontawesome.com/)
- Design inspiration: Modern web design principles

---

**Happy coding! 🚀**


