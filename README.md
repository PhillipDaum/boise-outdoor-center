# Boise Outdoor Center Website

A simple website for Boise Outdoor Center, connecting people with outdoor activities for wellness and community.

## File Structure
```
boise-outdoor-center/
├── index.html              # Main webpage
├── css/
│   ├── reset.css           # CSS reset (boilerplate code)
│   └── styles.css          # Custom styling and colors
├── js/
│   └── script.js           # JavaScript functionality
├── images/
│   ├── boc-logo.svg        # Website logo
│   └── (other images)      # Photos and graphics go here
└── README.md               # This file
```

## How to Edit This Website

### Changing Colors
Open `css/styles.css` and edit the color variables at the top:
```css
:root {
    --background-main: #f8f9fa;           /* Main page background */
    --background-header-footer: #83bbfb;  /* Header and footer background */
    --background-section: #f7ceb2;        /* Section backgrounds */
    --button-color: #1a4d2e;              /* Button color */
    --border-primary: #2c5f41;            /* Border color */
}
```

### Changing Fonts
In the same CSS file, you can change the fonts:
```css
--sans-serif: 'Roboto', sans-serif;        /* For headings */
--serif: 'Merriweather', serif;            /* For body text */
```
Find more fonts at [Google Fonts](https://fonts.google.com/)

### Editing Content
Open `index.html` to change:
- Main headline and descriptions
- Activities list (add or remove items)
- Contact information
- Footer text

### Adding Images
1. Save your images in the `images/` folder
2. Use descriptive filenames like `kayaking-lesson.jpg`
3. Reference them in HTML like: `<img src="images/your-image.jpg" alt="Description">`

## Setting Up the Contact Form

The contact form uses **Web3Forms** - a free service that sends form submissions to your email.

### Step 1: Get Your Web3Forms Access Key
1. Go to [web3forms.com](https://web3forms.com)
2. Enter your email address
3. Click "Get Access Key"
4. Check your email and copy your access key

### Step 2: Add Your Access Key
1. Open `index.html`
2. Find this line: `<input type="hidden" name="access_key" value="YOUR_ACCESS_KEY_HERE" />`
3. Replace `YOUR_ACCESS_KEY_HERE` with your actual access key
4. Save the file

### Step 3: Test Your Form
- Open your website in a browser
- Fill out and submit the contact form
- Check your email for the message

## How to Preview Your Website

### Using VS Code Live Server (Recommended)
1. Install the "Live Server" extension in VS Code
2. Right-click `index.html`
3. Select "Open with Live Server"
4. Your website opens at `http://localhost:5500`
5. Changes automatically refresh in the browser

## How to Publish to GitHub Pages

### Step 1: Upload to GitHub
1. Create a new repository on GitHub
2. Upload all your files to the repository
3. Make sure the repository is public

### Step 2: Enable GitHub Pages
1. Go to your repository Settings
2. Scroll down to the "Pages" section
3. Under "Source", select "Deploy from a branch"
4. Choose "main" branch and "/ (root)" folder
5. Click "Save"

### Step 3: Your Website is Live!
- GitHub will provide a URL like: `https://yourusername.github.io/repository-name`
- It may take a few minutes to become available
- Any changes you push to GitHub will automatically update your live site

