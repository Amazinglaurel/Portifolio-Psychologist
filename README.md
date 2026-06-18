# Kibidi Derick Ayumba - Professional Portfolio

This is a modern, responsive, and professional portfolio website built with HTML, CSS (Tailwind via CDN), and JavaScript.

## Folder Structure

When adding your personal files and documents, ensure they follow this structure:

```text
portofolio/
├── index.html          # Main HTML file
├── styles.css          # Custom CSS & Animations
├── script.js           # Interactions & Interactivity
├── README.md           # Deployment Guide
└── assets/             # Folder for all your assets
    ├── images/         # Place your images here
    │   ├── profile-placeholder.jpg   # Replace with your actual profile picture
    │   ├── about-image.jpg           # Replace with a professional photo for the about section
    │   ├── project-hr1.jpg           # Project thumbnails
    │   ├── project-cyber1.jpg
    │   └── project-academic1.jpg
    └── docs/           # Place your documents here
        └── CV.pdf      # Replace with your actual CV/Resume
```

## Setup Instructions

1.  **Add Your Profile Picture:**
    Place your professional profile photo in `assets/images/` and ensure the name matches what is in `index.html` (e.g., `profile-placeholder.jpg`, or update the `src` attribute in the HTML if you rename it).

2.  **Add Your CV:**
    Place your professional CV (PDF format) in `assets/docs/` and name it `CV.pdf`. If you use a different name, make sure to update the `href` attribute on the "Download CV" button in `index.html`.

3.  **Update Project Images:**
    Replace the placeholder images in `assets/images/` with screenshots or thumbnails of your actual projects.

---

## Deployment Guide

You can easily deploy this static portfolio for free using **GitHub Pages** or **Netlify**. Both are excellent options.

### Option 1: GitHub Pages Deployment (Recommended for Developers)

1.  Create a GitHub account if you don't have one: [https://github.com/](https://github.com/)
2.  Create a new repository named `yourusername.github.io` (e.g., `kibididerick.github.io`).
3.  Upload all the files from this `portofolio` folder (`index.html`, `styles.css`, `script.js`, and the `assets` folder) to your new repository.
4.  Once the files are committed and pushed to the `main` branch, go to your repository's **Settings**.
5.  On the left sidebar, click on **Pages**.
6.  Under "Build and deployment", select the **Source** as "Deploy from a branch".
7.  Select the `main` branch and `/ (root)` folder, then click **Save**.
8.  Within a few minutes, your portfolio will be live at `https://yourusername.github.io`.

### Option 2: Netlify Deployment (Easiest & Fastest)

1.  Create a Netlify account: [https://app.netlify.com/](https://app.netlify.com/)
2.  Once logged in, go to your Team Dashboard.
3.  Click on the **"Add new site"** button and select **"Deploy manually"**.
4.  Drag and drop the entire `portofolio` folder into the designated area on the screen.
5.  Netlify will automatically upload the files and deploy your site.
6.  Once deployed, Netlify will provide you with a random live URL (e.g., `https://random-name-123456.netlify.app`).
7.  You can change this URL by going to **Site settings** > **Domain management** > **Options** > **Edit site name** to make it more professional (e.g., `https://kibididerick.netlify.app`).

### Option 3: Vercel Deployment

1.  Sign up for Vercel: [https://vercel.com/](https://vercel.com/)
2.  Install the Vercel CLI or link your GitHub repository.
3.  If using drag and drop (similar to Netlify), just drag your folder. Vercel will instantly host it.

---

## Technical Details

-   **HTML5:** Semantic markup ensuring accessibility.
-   **CSS Framework:** Tailwind CSS (via CDN) for rapid, responsive UI development.
-   **Icons:** FontAwesome (via CDN).
-   **Interactions:** Vanilla JavaScript (No heavy frameworks like React/Vue needed for optimal loading speed).
-   **Features:** Dark/Light mode toggle, Smooth scrolling, Typewriter effect, Animated statistics counters, Intersection Observer for reveal animations.
