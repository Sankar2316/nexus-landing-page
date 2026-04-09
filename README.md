# Nexus Landing Page

A beautiful, premium, frontend-only landing page template designed specifically to be hosted on **GitHub Pages**. built using raw HTML, CSS and pure JavaScript for maximum performance and easy deployment.

## Features
- **Glassmorphism Design:** Modern aesthetic with interactive elements.
- **Micro-animations:** Smooth scrolling, intersection observers, and hover states.
- **GitHub Pages Ready:** Pre-configured with a `.github/workflows/static.yml` GitHub action.

## Deployment Instructions

To host this repository on GitHub Pages:

1. In your terminal, initialize this directory as a git repository (if it isn't already):
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```
2. Create a new public repository on GitHub.
3. Push everything to the `main` branch.
   ```bash
   git branch -M main
   git remote add origin https://github.com/your-username/your-repo-name.git
   git push -u origin main
   ```
4. Once pushed, navigate to your repository on GitHub.
5. Go to **Settings > Pages**.
6. Under **Build and deployment**, ensure the **Source** is set to **GitHub Actions**.
7. The included `.github/workflows/static.yml` will automatically detect your push and deploy your application. You will be provided with a link to your live site!

## Development
Just open `index.html` in any web browser to view the application locally, no build tools or servers are required!
