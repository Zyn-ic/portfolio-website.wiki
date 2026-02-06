# Assets & Media Management

## Directory Structure
All static assets should be placed in the `public/` directory.

```
public/
├── images/
│   ├── profile.jpg       # Your main profile picture
│   └── projects/         # Project screenshots (optional organization)
├── icon.png              # Favicon
└── background.mp4        # Background video loop
```

## Profile Picture
- **Location**: `public/images/profile.jpg`
- **Recommended Size**: 500x500px (Square)
- **Format**: JPG or PNG (JPG recommended for photos)

## Project Images
You can host project images externally (e.g., Imgur, GitHub Assets) or locally in `public/images/`.
- **External**: Use the full URL in `projects.json` (e.g., `"https://imgur.com/..."`).
- **Local**: Use the absolute path from public (e.g., `"/images/my-project.png"`).

## Background Video (`background.mp4`)
The site uses a highly optimized MP4 loop for the background to ensure performance.
- **Location**: `public/background.mp4`
- **Recommended Settings**:
  - **Codec**: H.264
  - **Resolution**: 720p or lower (e.g., 1280x720)
  - **Audio**: Muted / Removed
  - **Size Target**: Under 5MB

**Tip:** If you have a GIF, convert it to MP4 using tools like `ffmpeg` or online converters to significantly improve site load times.
