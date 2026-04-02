# Lester's Portfolio Website

A professional portfolio website built with HTML, CSS, and Blazor components, showcasing your BSIT (Bachelor of Science in Information Technology) education and skills.

## 📁 Project Structure

```
Lester_Portfolio/
├── index.html          # Main portfolio page with HTML structure
├── style.css           # Complete styling and responsive design
├── App.razor           # Blazor component for interactive profile section
├── profile.jpg         # Your profile picture (add your image here)
└── README.md          # This file
```

## 🚀 Features

### 1. **Responsive Design**

- Mobile-friendly layout that works on all devices
- Adaptive navigation bar and sections
- Optimized for tablets, phones, and desktops

### 2. **BSIT Education Section**

- Displays your degree information
- Lists core courses and learning areas:
  - HTML: Web page structure and semantic markup
  - CSS: Styling, responsive design, animations
  - C Language: Programming fundamentals and data structures
  - Java: Object-oriented programming

### 3. **Skills Showcase**

- Visual skill cards with progress bars
- Interactive hover effects
- Six skill categories (HTML, CSS, C, Java, Blazor, Web Development)

### 4. **Blazor Integration**

- Interactive profile picture with animated overlay
- Blazor component (App.razor) for dynamic skill selection
- Real-time skill descriptions and proficiency levels
- Smooth animations and transitions

### 5. **Professional Sections**

- **Home/Hero**: Eye-catching introduction
- **About**: Your professional background
- **Skills**: Visual representation of your abilities
- **Education**: BSIT degree details and coursework
- **Contact**: Ways to reach you
- **Navigation**: Smooth scrolling between sections

## 📝 How to Use

### Option 1: Simple HTML/CSS (No Blazor Server)

1. Open `index.html` in any web browser
2. The portfolio will work immediately with all features active
3. The profile picture section includes Blazor-inspired interactivity via JavaScript

### Option 2: Full Blazor Integration

If you want to use the Blazor component properly:

1. Create a new Blazor WebApp:

   ```bash
   dotnet new blazor -n LesterPortfolio
   cd LesterPortfolio
   ```

2. Copy the `App.razor` file to your Blazor project's `Components` folder

3. Update your layout to include the Blazor component

4. Run the project:
   ```bash
   dotnet watch
   ```

## 🖼️ Adding Your Profile Picture

1. Prepare your profile picture (square format recommended, e.g., 400x400px)
2. Save it as `profile.jpg` in the same folder as `index.html`
3. Alternatively, rename your image and update the `src="profile.jpg"` reference in:
   - `index.html` (line with `<img id="profileImg"...`)
   - `App.razor` (line with `<img src="profile.jpg"...`)

## ✏️ Customization

### Update Personal Information

In `index.html`, find and update:

- Line with "Lester's Portfolio" → Your name
- Contact email address
- Phone number
- Social media links
- College/University name

### Modify Colors

In `style.css`, change the color variables at the top:

```css
:root {
  --primary-color: #6366f1; /* Main color */
  --secondary-color: #8b5cf6; /* Secondary color */
  --accent-color: #ec4899; /* Accent color */
  /* ... other colors ... */
}
```

### Adjust Skill Levels

In `App.razor`, modify the Skills list:

```csharp
private List<SkillItem> Skills = new()
{
    new SkillItem { Name = "HTML", Icon = "📝", Level = 90 },
    // Update Level (0-100) to reflect your proficiency
};
```

### Add More Skills

Add new skill items in the Skills list in `App.razor`:

```csharp
new SkillItem { Name = "JavaScript", Icon = "⚙️", Level = 75 },
```

And update the skill descriptions in the `GetSkillDescription()` method.

## 🎨 Design Features

### Color Scheme

- **Primary**: Indigo (#6366f1) - Main theme color
- **Secondary**: Purple (#8b5cf6) - Gradient accent
- **Accent**: Pink (#ec4899) - Interactive elements
- **Dark**: #0f172a - Footer background
- **Light**: #f8fafc - Section backgrounds

### Typography

- Font Family: Segoe UI, Tahoma, Geneva, Verdana, sans-serif
- Responsive font sizes that scale on mobile devices
- Clear hierarchy with H1-H4 headings

### Interactive Elements

- Smooth hover effects on buttons and cards
- Animated gradient backgrounds
- Fade-in animations on scroll
- Profile picture zoom effect
- Blazor overlay animation

## 📱 Responsive Breakpoints

- **Desktop**: Full layout with all features
- **Tablet (≤768px)**: Adjusted spacing and font sizes
- **Mobile (≤480px)**: Single column layout, optimized touch targets

## 🔧 Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🌐 Deploying Your Portfolio

### Option 1: GitHub Pages

1. Create a GitHub repository
2. Push your files to the repository
3. Enable GitHub Pages in repository settings
4. Your portfolio will be live at `https://yourusername.github.io/Lester_Portfolio`

### Option 2: Netlify

1. Connect your GitHub repository to Netlify
2. Set build command to empty (no build needed)
3. Deploy and get a live URL

### Option 3: Traditional Hosting

Upload all files to your web hosting provider via FTP/SSH.

## 📚 Learning Resources Used

- **HTML**: MDN Web Docs - HTML semantics and structure
- **CSS**: CSS-Tricks, MDN - Modern CSS layouts and animations
- **Blazor**: Microsoft Docs - Interactive web components with C#
- **Responsive Design**: Mobile-first approach and media queries

## 🎓 About BSIT

Bachelor of Science in Information Technology (BSIT) is a comprehensive program covering:

- Web Development (HTML, CSS, JavaScript)
- Programming Languages (C, Java, Python)
- Database Management
- Software Engineering
- IT Project Management

## 💡 Tips for Success

1. **Keep it Updated**: Regularly update your skills and projects
2. **Add Projects**: Create a projects section with links to GitHub
3. **Professional Photo**: Use a high-quality profile picture
4. **Regular Content**: Add blog posts or learning logs
5. **Optimize Performance**: Compress images and minimize CSS/JavaScript
6. **SEO**: Add meta tags and structured data

## 📧 Contact

Feel free to customize the contact section with your:

- Email address
- Phone number
- GitHub profile
- LinkedIn profile
- Twitter/X handle

## 📄 License

This portfolio template is free to use and modify for personal purposes.

## 🚀 Next Steps

1. Add your profile picture
2. Update contact information
3. Customize colors to match your brand
4. Add real projects to a portfolio section
5. Deploy to a hosting platform
6. Share with potential employers and collaborators

---

**Last Updated**: April 2, 2026

Happy coding! 🎉
