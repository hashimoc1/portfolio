# Hosting Your Portfolio

Since your portfolio is a static site (HTML/CSS/JS), you have several free and professional options to host it.

## Local Development (Preview)
To view your site locally with a proper server:

### Option A: VS Code Live Server (Recommended)
1.  Install the "Live Server" extension in VS Code.
2.  Right-click `index.html` and select "Open with Live Server".

### Option B: Python
If you have Python installed:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

### Option C: Node.js
If you have Node.js installed:
```bash
npx serve .
```

---

## Option 1: GitHub Pages (Recommended for Public)
As a developer, this is the most professional way to host your portfolio.

1.  **Initialize Git**:
    ```bash
    git init
    git add .
    git commit -m "Initial commit"
    ```
2.  **Create a Repository on GitHub**:
    - Go to GitHub.com and create a new repository (e.g., `portfolio`).
3.  **Push your code**:
    ```bash
    git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
    git branch -M main
    git push -u origin main
    ```
4.  **Enable Pages**:
    - Go to Repository Settings > Pages.
    - Select `main` branch and save.
    - Your site will be live at `https://YOUR_USERNAME.github.io/portfolio`.

## Option 2: Netlify (Easiest)
1.  Go to [Netlify Drop](https://app.netlify.com/drop).
2.  Drag and drop your `portfolio` folder into the browser.
3.  It will be live instantly. You can change the domain name in "Site Settings".

## Option 3: Vercel
1.  Install Vercel CLI: `npm i -g vercel`
2.  Run `vercel` in your project folder.
3.  Follow the prompts.
