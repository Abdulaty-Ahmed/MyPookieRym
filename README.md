# 💕 Valentine's Day Website

A cute, interactive Valentine's Day website that asks "Will you be my Valentine?" with a playful twist!

## Features

- 💝 Beautiful gradient design with floating hearts
- 🐻 Cute animated bear GIFs
- 🎯 Interactive "No" button that moves away when hovered
- 💬 Different quotes appear after each attempt to click "No"
- 🎉 Confetti celebration when "Yes" is clicked
- 📱 Fully responsive design
- ✨ Smooth animations and transitions

## How It Works

1. The website asks "Will you be my Valentine?"
2. When hovering over the "No" button, it moves away
3. A different sweet quote appears after each attempt (6 total)
4. After 6 attempts, shows "You have no choice!"
5. Then displays two "Yes" buttons
6. Clicking "Yes" shows a happy celebration screen with confetti

## Deployment Instructions

### Deploy to Vercel

1. Install Vercel CLI (if not already installed):
   ```bash
   npm i -g vercel
   ```

2. From this directory, run:
   ```bash
   vercel
   ```

3. Follow the prompts - it will automatically detect it as a static site

**Or use Vercel's Web Interface:**
1. Go to [vercel.com](https://vercel.com)
2. Click "Add New" → "Project"
3. Import this Git repository (or drag and drop the folder)
4. Click "Deploy"

### Deploy to Netlify

1. Install Netlify CLI (if not already installed):
   ```bash
   npm i -g netlify-cli
   ```

2. From this directory, run:
   ```bash
   netlify deploy --prod
   ```

**Or use Netlify's Web Interface:**
1. Go to [netlify.com](https://netlify.com)
2. Drag and drop this folder onto the Netlify dashboard
3. Your site will be live in seconds!

**Or use Git:**
1. Push this code to a Git repository (GitHub, GitLab, etc.)
2. Go to [netlify.com](https://netlify.com)
3. Click "Add new site" → "Import an existing project"
4. Connect your repository and deploy

## Customization

Feel free to customize:
- The quotes in the `quotes` array (line 225)
- Colors in the CSS
- The success message (line 175)
- Number of attempts before showing "no choice" (change 6 to another number)

## Technologies Used

- Pure HTML, CSS, and JavaScript
- No dependencies required
- Works on all modern browsers

## Preview

Simply open `index.html` in any web browser to preview locally!

---

Made with ❤️ for Valentine's Day
