# 🚀 Quick Start Guide - Lester's Portfolio

## Getting Started (3 Steps)

### Step 1: Add Your Profile Picture

1. Take or prepare a square profile picture (ideally 400x400px or larger)
2. Save it as **`profile.jpg`** in the `Lester_Portfolio` folder
3. Make sure it's in the same folder as `index.html`

### Step 2: Update Your Information

Open `index.html` and find these sections to customize:

**Find and Replace:**

- `Lester's Portfolio` → Your name
- `Your College Name` → Your actual college/university name
- `your.email@example.com` → Your actual email
- `+1 (234) 567-890` → Your phone number (or remove the section)

**Social Links (search for contact section):**

```html
<a href="#" class="social-link">GitHub</a> → Add your GitHub URL
<a href="#" class="social-link">LinkedIn</a> → Add your LinkedIn URL
<a href="#" class="social-link">Twitter</a> → Add your Twitter URL
```

### Step 3: Open and View

1. Double-click `index.html` to open in your default browser
2. Your portfolio is ready to view!

## 📌 Key Features Already Included

✅ **Professional Design**

- Modern gradient colors
- Smooth animations
- Fully responsive (mobile, tablet, desktop)

✅ **BSIT Education Section**

- Displays your degree and coursework
- Lists: HTML, CSS, C Language, Java
- Ready to add more courses

✅ **Interactive Skills Section**

- Visual progress bars
- Hover animations
- Professional layout

✅ **Blazor Integration**

- Interactive profile picture overlay
- Animated profile badge
- JavaScript-based interactivity (no server needed)

✅ **Navigation**

- Sticky navigation bar
- Smooth scrolling between sections
- Mobile-friendly menu

## 🎨 Easy Customization

### Change Colors

Edit `style.css` (near the top):

```css
:root {
  --primary-color: #6366f1; /* Change this color */
  --secondary-color: #8b5cf6; /* And this one */
  --accent-color: #ec4899; /* And this one */
}
```

### Update Skill Levels

Edit the skill cards in `index.html` (search for "skill-card"):

```html
<div class="progress" style="width: 90%;"></div>
<!-- Change 90% to your level -->
```

### Add More Skills

In the Skills section of `index.html`, duplicate a skill card:

```html
<div class="skill-card">
  <div class="skill-icon">📚</div>
  <h3>Your New Skill</h3>
  <p>Description of what you learned</p>
  <div class="progress-bar">
    <div class="progress" style="width: 75%;"></div>
  </div>
</div>
```

## 📊 File Descriptions

| File            | Purpose                                       |
| --------------- | --------------------------------------------- |
| `index.html`    | Main portfolio page with structure            |
| `style.css`     | All styling and responsive design             |
| `App.razor`     | Blazor component (optional, for advanced use) |
| `manifest.json` | PWA manifest (allows installing as app)       |
| `README.md`     | Detailed documentation                        |
| `profile.jpg`   | Your profile picture (add this)               |

## 🌐 Deploying Online (Choose One)

### Option A: GitHub Pages (Free)

1. Create GitHub account at github.com
2. Create repository named `Lester_Portfolio`
3. Upload all files to the repository
4. Go to Settings → Pages → Set source to `main` branch
5. Your site will be live at: `https://yourusername.github.io/Lester_Portfolio`

### Option B: Netlify (Free)

1. Go to netlify.com
2. Click "Drop files here to deploy"
3. Drag and drop your `Lester_Portfolio` folder
4. Your site is instantly live!

### Option C: Vercel (Free)

1. Go to vercel.com
2. Click "New Project"
3. Upload your files or connect GitHub
4. Your site is deployed!

## ✨ Available Sections

Your portfolio currently has:

1. **Home/Hero** - Introduction with profile picture
2. **About** - Your background and passion
3. **Skills** - Visual display of your abilities
4. **Education** - BSIT degree details
5. **Contact** - Ways to reach you

## 🎯 Tips for Success

1. **Professional Photo**: Use a clear, well-lit profile picture
2. **Accurate Information**: Double-check email and phone number
3. **Regular Updates**: Add new skills and projects as you learn
4. **Mobile Check**: Test on phone to ensure it looks good
5. **Link Testing**: Verify all links work correctly

## 🆘 Troubleshooting

**Profile picture not showing?**

- Ensure `profile.jpg` is in the same folder as `index.html`
- Check that the filename matches exactly (case-sensitive on some systems)

**Styling looks broken?**

- Make sure `style.css` is in the same folder as `index.html`
- Try refreshing the browser (Ctrl+R or Cmd+R)
- Clear browser cache if needed

**Links not working?**

- Check that email addresses have `mailto:` prefix
- Check that phone numbers have `tel:` prefix
- Verify social media URLs are complete

## 📚 Learning Path Suggestion

1. ✅ Get your portfolio online
2. ✅ Add 2-3 school projects
3. ✅ Learn JavaScript next
4. ✅ Build a small project
5. ✅ Add project details to portfolio
6. ✅ Share with classmates and professors

## 🎓 BSIT Course Roadmap

Your portfolio mentions:

- **HTML** - Foundation of web development ✓
- **CSS** - Visual design and layout ✓
- **C Language** - Programming fundamentals ✓
- **Java** - Object-oriented programming ✓

**Next steps to explore:**

- JavaScript - Make web pages interactive
- Databases - Store and retrieve data
- Web Frameworks - Build faster with tools
- Git/GitHub - Version control

## 💬 Questions?

Check the `README.md` file for detailed information about:

- All features explained
- Browser compatibility
- More customization options
- Advanced deployment options

---

**Everything you need is ready. Just add your profile picture and update your information!** 🎉

Good luck with your BSIT studies and portfolio! 📚👨‍💻
