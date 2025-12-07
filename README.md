# Spaced

A simple spaced repetition app for iOS.

## GitHub Pages Website

This repository hosts a GitHub Pages website providing app information for the Spaced app available on the Apple App Store.

### Website Pages

- **Homepage** (`index.html`): Landing page with app features and download link
- **Privacy Policy** (`privacy.html`): Privacy policy for the app
- **Support** (`support.html`): Support page with FAQs and contact information

### Setup Instructions

#### 1. Update Placeholder Content

Before deploying, update the following placeholders in the HTML files:

- **index.html**, line 23: Update the App Store URL
  ```html
  <a href="https://apps.apple.com/app/spaced" ...>
  ```
  Replace with your actual App Store URL.

- **support.html**, line 102: Update the support email
  ```html
  Email: support@example.com (Update with your actual support email)
  ```
  Replace with your actual support email address.

#### 2. Enable GitHub Pages

1. Go to repository **Settings** → **Pages**
2. Under "Source", select **Deploy from a branch**
3. Select the branch containing your website files (e.g., `main` or `copilot/host-github-pages-website`)
4. Select folder: **/ (root)**
5. Click **Save**

Your website will be available at: `https://swwol.github.io/spaced/`

### Local Testing

To test the website locally:

```bash
python3 -m http.server 8000
```

Then open your browser to `http://localhost:8000`

### Customization

The website uses a modern, responsive design with:
- Clean typography using system fonts
- Purple gradient headers
- Mobile-friendly layout
- Accessible navigation

You can customize the appearance by editing `style.css`.