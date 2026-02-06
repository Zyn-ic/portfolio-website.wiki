# Configuration & Content

This portfolio is designed to be content-driven. You can control almost all data displayed on the site by editing simple JSON files located in `src/data/`.

## 1. Personal Information (`src/data/about.json`)

This file contains your main profile information displayed in the Hero and About sections.

```json
{
  "name": "Your Name",
  "title": "Your Job Title",
  "bio": "A short bio about yourself...",
  "location": "City, Country or 'Remote'",
  "timeZone": "America/New_York", 
  "email": "your.email@example.com",
  "github": "https://github.com/yourusername",
  "skills": ["React", "TypeScript", "Node.js"],
  "experience": "5+ years",
  "profileImage": "/images/profile.jpg"
}
```

### 🕒 Dynamic Timezone Setup
To protect your privacy while still showing your active hours, we use a generalized timezone format.
- **Find your timezone**: Look up your timezone string (e.g., `America/Los_Angeles`, `Europe/London`).
- **Privacy Option**: Use generic offsets like `"Etc/GMT+5"` (Note: POSIX signs are inverted, so `GMT+5` is actually 5 hours *behind* GMT, i.e., EST).
- **Edit**: Update the `"timeZone"` field in `about.json`.

## 2. Projects (`src/data/projects.json`)

This file powers your project gallery and the detailed modal views.

```json
[
  {
    "id": "project-1",
    "title": "Project Name",
    "description": "Short summary for the card view.",
    "longDescription": "Detailed description shown in the modal.",
    "icon": "https://example.com/icon.png",
    "images": [
      "https://example.com/screenshot1.png",
      "https://example.com/screenshot2.png"
    ],
    "technologies": ["React", "Next.js"],
    "category": "Frontend",
    "githubUrl": "https://github.com/...",
    "liveUrl": "https://demo.com",
    "featured": true,
    "keyFeatures": [
      "Feature 1",
      "Feature 2"
    ]
  }
]
```

## 3. Contact Methods (`src/data/contact.json`)

Configure the cards in the "Get In Touch" section.

```json
[
  {
    "id": "email",
    "title": "Email",
    "description": "Send me a message directly.",
    "icon": "Mail",
    "actionType": "modal", // 'modal' (copy text) or 'link' (open URL)
    "actionValue": "you@example.com",
    "buttonText": "Send Email"
  }
]
```
**Supported Icons:** `Mail`, `Github`, `Discord`, `Twitter`, `Roblox`.
