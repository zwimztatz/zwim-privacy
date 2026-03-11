# Zwim Privacy Policy - GitHub Pages Setup

This folder contains the Zwim Fantasy Swimming Privacy Policy as a standalone webpage for GitHub Pages.

## Quick Setup (New Repo)

1. **Create a new repository on GitHub**
   - Go to [github.com/new](https://github.com/new)
   - Name it something like `zwim-privacy` or `zwim-policy`
   - Make it **public**
   - Do NOT initialize with a README (we're adding our own files)
   - Click "Create repository"

2. **Push these files to the new repo**
   ```bash
   cd privacy-pages
   git init
   git add index.html
   git commit -m "Add Zwim privacy policy"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/zwim-privacy.git
   git push -u origin main
   ```
   Replace `YOUR_USERNAME` with your GitHub username (e.g., `ZwimZtatZ`).

3. **Enable GitHub Pages**
   - Go to your repo on GitHub
   - Click **Settings** → **Pages** (in the left sidebar)
   - Under "Source", select **Deploy from a branch**
   - Branch: **main**, Folder: **/ (root)**
   - Click **Save**

4. **Your privacy policy URL**
   - After a minute or two, it will be live at:
   - `https://YOUR_USERNAME.github.io/zwim-privacy/`
   - Example: `https://zwimztatz.github.io/zwim-privacy/`

## Use This URL in App Store Connect

When submitting to Apple, enter your GitHub Pages URL as the **Privacy Policy URL** (e.g., `https://zwimztatz.github.io/zwim-privacy/`).
