# Deployment Guide

This portfolio is built as a **static site**, meaning it can be hosted for free on almost any platform.

## 1. Netlify (Recommended)

This project is pre-configured for Netlify with `netlify.toml`.

1. **Push to GitHub**: Ensure your code is in a GitHub repository.
2. **Log in to Netlify**: Go to [netlify.com](https://www.netlify.com/) and log in.
3. **Add New Site**: Click "Add new site" > "Import an existing project".
4. **Select Repo**: Choose your portfolio repository.
5. **Deploy**: Netlify will detect the settings from `netlify.toml` automatically.
   - **Build Command**: `bun run build`
   - **Publish Directory**: `out`

## 2. GitHub Pages

1. **Push to GitHub**.
2. **Go to Settings**: Navigate to your repository settings -> **Pages**.
3. **Source**: Select **GitHub Actions**.
4. **Commit**: Any push to `main` will trigger the build action (see `.github/workflows` if configured, otherwise use the manual upload method).

## 3. Vercel

1. **Install Vercel CLI** or connect via the Vercel Dashboard.
2. **Import Project**: Select your Git repository.
3. **Framework Preset**: Select **Next.js**.
4. **Deploy**: Click Deploy. Vercel handles Next.js projects natively.
