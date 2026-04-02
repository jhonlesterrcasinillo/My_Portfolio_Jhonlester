# Blazor Portfolio Project Setup

If you want to use this portfolio as a full Blazor WebApp project, follow these steps:

## Prerequisites

- .NET 8 SDK or later (download from https://dotnet.microsoft.com)
- Visual Studio Code or Visual Studio with Blazor support

## Setup Instructions

### 1. Create a New Blazor WebApp

Open your terminal and run:

```bash
dotnet new blazor -n LesterPortfolio
cd LesterPortfolio
```

### 2. Copy Files

- Copy `App.razor` to `LesterPortfolio/Components/App.razor` (overwrite existing)
- Copy `style.css` to `LesterPortfolio/wwwroot/app.css` (and import in App.razor)
- Copy your `profile.jpg` to `LesterPortfolio/wwwroot/profile.jpg`

### 3. Update Layout.razor

In `LesterPortfolio/Components/Layout/MainLayout.razor`, make sure the Blazor component loads correctly.

### 4. Run the Project

```bash
dotnet watch
```

The site will be available at `https://localhost:5001`

## Project Structure (for Blazor WebApp)

```
LesterPortfolio/
├── Components/
│   ├── App.razor              (Copy from our App.razor)
│   ├── Layout/
│   │   └── MainLayout.razor
│   └── Pages/
├── wwwroot/
│   ├── profile.jpg            (Your profile picture)
│   ├── app.css                (Copy from our style.css)
│   └── app.js
├── Properties/
│   └── launchSettings.json
├── appsettings.json
├── Program.cs
└── LesterPortfolio.csproj
```

## Key Features in Blazor Version

1. **Interactive Skills Section**
   - Click skill badges to see details
   - Real-time proficiency updates
   - Smooth animations

2. **Server-side Processing**
   - Skill descriptions stored in C#
   - Dynamic content rendering
   - Responsive to user interactions

3. **Component-based Architecture**
   - Reusable components
   - Better code organization
   - Easier to maintain and extend

## Adding Interactivity

The Blazor component includes:

```csharp
@foreach (var skill in Skills)
{
    <div class="skill-badge @(selectedSkill == skill.Name ? "active" : "")"
         @onclick="() => SelectSkill(skill.Name)">
        <span class="skill-icon">@skill.Icon</span>
        <span>@skill.Name</span>
    </div>
}
```

This allows users to:

- Click on skills to see details
- View proficiency levels dynamically
- Get instant feedback with animations

## Customizing Skills in Blazor

Edit the Skills list in `App.razor`:

```csharp
private List<SkillItem> Skills = new()
{
    new SkillItem { Name = "HTML", Icon = "📝", Level = 90 },
    new SkillItem { Name = "CSS", Icon = "🎨", Level = 85 },
    new SkillItem { Name = "C Language", Icon = "⚙️", Level = 80 },
    new SkillItem { Name = "Java", Icon = "☕", Level = 75 },
    new SkillItem { Name = "Blazor", Icon = "⚡", Level = 70 },
    // Add more skills here
};
```

## Deploying Blazor Project

### Azure (Microsoft Cloud)

1. Install Azure CLI
2. Build release: `dotnet publish -c Release`
3. Deploy to Azure App Service

### Docker (Container)

1. Install Docker
2. Create Dockerfile in project root
3. Build and push to container registry

### Self-Hosted Server

1. Build: `dotnet publish -c Release`
2. Copy published files to server
3. Run with `dotnet LesterPortfolio.dll`

## Comparing HTML/CSS vs Blazor Version

| Feature          | HTML/CSS         | Blazor       |
| ---------------- | ---------------- | ------------ |
| Setup Time       | 1 minute         | 10 minutes   |
| No Server Needed | ✅               | ❌           |
| Interactivity    | Basic JavaScript | Advanced C#  |
| Performance      | Very Fast        | Fast         |
| Learning Value   | HTML/CSS         | C# & Web Dev |
| Deployment       | Any host         | .NET host    |

## For This Portfolio

**Use HTML/CSS version** if you want:

- Quick deployment
- Simple and lightweight
- No server requirements
- Easy to host anywhere

**Use Blazor version** if you want:

- Learn advanced web development
- Interactive server-side features
- Better C# practice
- Professional web architecture

## Troubleshooting Blazor

**Port 5001 already in use?**

```bash
dotnet watch -- --urls "https://localhost:5002"
```

**CSS not loading?**

- Ensure `app.css` is in `wwwroot/` folder
- Check file path references in layout

**Component not rendering?**

- Verify `App.razor` has `@page "/"` directive
- Check console for JavaScript errors

## Next Steps

1. Start with HTML/CSS version (this portfolio)
2. Learn the basics of Blazor
3. Convert to Blazor WebApp for more features
4. Add database integration later

---

**Recommendation**: Use the HTML/CSS version for now to get your portfolio online quickly, then explore Blazor as you progress in your BSIT studies!
